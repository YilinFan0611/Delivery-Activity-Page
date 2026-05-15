# 美团"霸王餐试吃官"活动页

笔试题提交。Figma 设计稿 1:1 还原,单文件 HTML(内联 CSS / JS,无外部依赖)。
模拟设备:iPhone 17 Pro,视口 402 × 874。

## 运行方式

直接用浏览器打开 `index.html`,或本地起一个 HTTP 服务:

```bash
python3 -m http.server 8000
# 然后访问 http://localhost:8000/
```

## 文件结构

```
meituan-test/
├── index.html              # 全部交付代码
├── assets/
│   ├── banners/            # 头部装饰图、活动标题图
│   ├── icons/              # 返回箭头、星标、step 图标等
│   ├── decos/              # 小装饰 SVG
│   └── merchants/          # 6 商家头像 + 18 张菜品图
├── reference/              # 15 张 Figma frame 截图(对比基准)
├── INTERACTIONS.md         # 原始交互规范
├── INSTRUCTIONS*.md        # 各阶段开发指令
└── dev/                    # 开发期辅助脚本(对照截图、烟雾测试,非交付物)
```

---

## 一、状态管理

集中式 `state` 对象 + 单一 `render()`。所有 DOM 变更走 `setState({...})` 或直接 mutate state 后 `render({ reorder: false })`,**不允许散点 DOM 操作**。

| 字段 | 类型 | 说明 |
|---|---|---|
| `userJoined` | boolean | 是否已报过名(首签触发规则区变体切换) |
| `joinedCount` | number | **静态** 186,活动总商家数 |
| `remainingTodaySignups` | number | 当日剩余报名次数,初始 3,降至 0 后报名 no-op |
| `sortBy` | string | 当前排序模式(综合 / 返现 / 距离 / 评分 / 销量 / 瓜分奖池) |
| `activeOverlay` | string\|null | 当前打开的 toast/modal 类型 |
| `merchants[*]` | array | 6 个商家,字段见下 |

每个商家:
```js
{
  id, status,                    // 状态机
  savings,                       // 返现金额(用于 ordered/reward_received 显示)
  cashbackRate, distance,        // 排序字段
  rating, monthlySales, minOrder,
  hasShichi, hasPool,            // 决定状态机链路长度
}
```

规则卡"已参与"变体里的**所有数字**(本月累计已返 / 4 个进度格 / 瓜分奖池次数 / 预计金额)都不存独立 state — 由 `computeDerivedStats()` 每次 render 时从 `state.merchants` 实时计算。

---

## 二、商家卡片状态机

每张卡底部 CTA 按当前 `status` 决定按钮文字、颜色、点击行为。

```
not_signed
   │ click 立即报名 (红色实心 CTA)
   ▼
signed
   │ click 去下单 → order toast 1.5s (橙色实心 CTA)
   ▼
ordered                        (only if hasShichi)
   │ click 去评价 → comment toast 1.5s (橙色实心 CTA)
   ▼
reviewed                       (only if hasPool)
   │ click 再次评价 → comment toast 1.5s (橙色实心 CTA)
   ▼
sharing
   │ click 查看进度 → progress toast 1.5s (红色描边 CTA)
   ▼
reward_received                (终态)
   │ click 再来一单 → no-op (红色描边 CTA)
```

**链路长度按商家活动标签数自适应:**

| 商家 | 标签组合 | 实际链路 |
|---|---|---|
| 03 瑞幸 | 仅霸王餐 | `not_signed → signed → reward_received` |
| 05 麦当劳 | 霸王餐 + 试吃官 | `not_signed → signed → ordered → reward_received` |
| 01/02/04/06 | 霸王餐 + 试吃官 + 优质评价 | 完整 5 步链路 |

实现位:`handleGoToOrder` / `handleGoToComment` 在 toast 结束时按 `m.hasShichi` / `m.hasPool` 决定下一 status — 没有对应活动就直接跳到终态。

---

## 三、Overlay 体系

共 7 个 overlay,分两种交互风格。

### 3.1 Toast(6 个,1.5s 自动消失,无蒙层)

**样式:** 深色胶囊 370×64 / `#232526` / 999px radius / 白字 14px Semibold / 200ms opacity+scale 进出场 / `position: fixed` 锚在视口下 78%(用 `getBoundingClientRect` 计算,**不跟内容滚动**)。

**所有 toast 共用一个 `pendingToastMerchantId` single-flight guard** — 任何 toast 在飞期间,新触发都被忽略,避免重复。

| key | 文案 | 触发 | 关闭后副作用 |
|---|---|---|---|
| `order` | 正在前往「下单页」…… | 卡片 "去下单"(signed) | 推进到 ordered 或 reward_received |
| `comment` | 正在前往「评价页」…… | 卡片 "去评价"(ordered)/ "再次评价"(reviewed) | 推进到 reviewed/reward_received 或 sharing |
| `progress` | 发奖进度:评价审核通过,等待周一发奖! | 卡片 "查看进度"(sharing) | 推进到 reward_received |
| `participation` | 正在前往「我的参与记录」…… | 规则卡 "参与记录" 链接 | 无(纯导航提示) |
| `pool_detail` | 预计金额每日上午10:00更新 | 规则卡 "详情" 链接(瓜分奖池条) | 无 |
| `withdrawal` | 正在跳转「提现页」…… | 规则卡 "提现" 按钮 | 无 |

文案集中在 `TOAST_TEXTS` map,后续新增 toast 只需加一行。垂直锚点 `TOAST_VERTICAL_RATIO = 0.78`,统一调整全部 toast 位置只改这一个常量。

### 3.2 Modal(1 个,点击蒙层关闭)

**`rules`(活动规则)— 底部 sheet 风格:**

- **触发:** 点击顶部右上角 "详细规则" 胶囊
- **进场:** sheet `translateY(100%) → 0`,backdrop opacity `0 → 1`,**250ms ease-out 同步**
- **出场:** 反向,**200ms ease-in**
- **结构:** sheet 402×768(顶部 24px 圆角)+ backdrop `rgba(0,0,0,0.5)`(顶部 106px 露出,可点击关闭)
- **内容:** 4 章节 — 霸王餐 / 试吃官 / 优质评价·瓜分奖池(含 ¥38,000 高亮卡)/ 温馨提示
- **关闭:** 点击 backdrop 任意位置 → 200ms 出场 → `hidden`
- **锁滚动:** 打开时 `.phone-frame` 添加 `data-scroll-locked="true"`(CSS 设 `overflow: hidden`),关闭后移除
- **z-index:** `--z-overlay: 1000`,在 toast(`--z-toast: 100`)之上

---

## 四、规则卡的两个变体

`.rules-card[data-variant="not-joined" | "joined"]`,CSS 用 `display: none` 切换两份子内容:

- **not-joined(初始):** 标题图 + 3 个 STEP 卡 + "去报名" 主 CTA
- **joined(首次报名后):** 标题图 + 3 个 STEP 卡 + 本月累计已返条 + 我的参与进度区

STEP 卡共享 DOM,在两个变体里都显示。

**首签时的切换流程:**
1. `state.userJoined = true`
2. `.rules-card` 加 `data-transitioning="true"` → opacity 0
3. 150ms 后 swap variant + 应用 scroll 补偿 + 还原 opacity
4. **scroll 补偿:** 规则卡从 224px 长到 440px(ΔH = 216)。如果用户已滚过规则卡,JS 主动 `scrollTop += ΔH`,让下方内容(merchant-list)在 viewport 中保持同位置 — **不跳动**。
5. CSS 设 `overflow-anchor: none` 关闭浏览器自动 anchor,改用代码主动控制以保证跨浏览器一致。

---

## 五、规则区数字 derived from state

规则卡 joined 变体里的 9 个数字全部由 `computeDerivedStats()` 实时计算,**不存独立 state**:

| 显示项 | 计算逻辑 |
|---|---|
| 本月累计已返 ¥X | `status === 'reward_received'` 的商家 savings 求和 |
| 含霸王餐返现 ¥X | total × 0.658(用 Figma 示例 32 / 48.6 拆分比) |
| 试吃官返现 ¥X | total × 0.342 |
| 待下单 | `status === 'signed'` 的商家数 |
| 待评价 | `status === 'ordered'` 的商家数 |
| 待发奖 | `status ∈ {reviewed, sharing}` 的商家数 |
| 已发奖 | `status === 'reward_received'` 的商家数 |
| 已参与瓜分奖池 X 次 | `status ∈ {sharing, reward_received}` 且 `hasPool === true` 的商家数 |
| 本周预计可分 ¥X | `poolJoinCount × 6.15`(用 Figma 示例 12.3 / 2 比例) |

每次任意商家状态推进都自动反映到这些数字上。

---

## 六、排序 / 筛选

6 个 sort tab(顶部商家列表区)。`state.sortBy` + `getVisibleMerchants()` 返回**派生数组**(不修改 `state.merchants` 原顺序):

| Tab | 行为 |
|---|---|
| 综合排序(默认) | 原顺序 |
| 返现最高 | `cashbackRate desc` |
| 距离最近 | `distance asc` |
| 评分最高 | `rating desc` |
| 销量最高 | `monthlySales desc` |
| 瓜分奖池 | **filter** — 仅显示 `hasPool === true` 的 4 张卡 |

切换时商家列表加 150ms opacity 淡入淡出。激活态:文字加粗 + 底部 2px 红色横线。

---

## 七、其他主动交互

### 7.1 顶部"去报名"主 CTA

非状态推进型 — 仅滚动定位:
- click → `merchant-list.scrollIntoView({ behavior: 'smooth', block: 'start' })`
- `scroll-margin-top: 16px` 避免列表头紧贴顶部
- **不改变** `state.userJoined`(此时用户还没真正报名,只被引导到列表)

### 7.2 每日报名次数限制

`state.remainingTodaySignups` 初始 3,每次首次报名 -1,降至 0 后 `handleSignUp` 直接 return(no-op)。UI 上 "今日还可报名 X 次" 数字同步减少。

---

## 八、防御性设计要点

- **toast 单例 guard** — 任何 toast 在 1.5s 生命周期内,该卡或其他卡的相关 click 都被忽略,避免重复触发或链路错乱
- **状态推进的 no-op 保护** — 每个 handler 都先验证当前 status 是否匹配预期 from-status,不匹配直接 return
- **每日报名封顶** — `remainingTodaySignups <= 0` 时 `handleSignUp` 不执行
- **零主动滚动** — 除 7.1 主 CTA 唯一一处 `scrollIntoView` 外,所有 state 变更都不触发滚动;规则卡 variant 切换的 layout 增量由代码主动补偿 scrollTop,viewport 中可见内容**逐像素稳定**
- **anchor 链接 `preventDefault`** — `<a href="#">` 类 trigger(参与记录 / 详情)调用 `e.preventDefault()` 防止浏览器跳到顶部

---

## 九、视觉资源说明

- **`assets/banners/head-banner.png`** — 头部氛围区整图(包含装饰插画 + 书法字 + 三条要点),按用户要求不拆分单独还原
- **`assets/banners/activity-title.png`** — "奖励节节高" 标题图(因为字体 TT ZhiHei 商业字体,直接出图)
- 其余素材按 Figma 导出 1:1 引用,不使用占位图

---

## 十、设计 token

CSS 变量集中在 `:root`,主要分组:

- **品牌红:** `--c-red #FF3A53` / `--c-red-deep #FF0020` / `--c-red-dark #8D0113` / `--c-cta-from #CA0B23` → `--c-cta-to #40030B`
- **粉色:** `--c-pink-top/-bot/-mid/-light/-pale`(页面背景渐变 + step badge + 装饰条)
- **橙色 CTA:** `--c-cta-orange-from #FFBE02` → `--c-cta-orange-to #FF8C03`(signed/ordered/reviewed 的 "去下单/去评价/再次评价")
- **绿色 success:** `--c-success-green #0BB927`(reward_received 的 "已到账")
- **背景:** `--c-bg-list #F5F5F5`(列表区)/ `--c-bg-progress #F6F6F6`(进度格)/ `--c-bg-cashback #FFECEE`(累计已返条)/ `--c-bg-soft #FFF6F6`(标签 fill)
- **toast:** `--c-toast-bg #232526`
- **z-index:** `--z-toast: 100` / `--z-overlay: 1000`

字体降级:`'PingFang SC' → -apple-system → 'Microsoft YaHei' → sans-serif`。"奖励节节高"标题图避免了 TT ZhiHei 商业字体的依赖。
