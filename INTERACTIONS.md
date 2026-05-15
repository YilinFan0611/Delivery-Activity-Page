# 交互规则文档(INTERACTIONS.md)

> 配合 CLAUDE.md 使用。本文档定义所有交互行为,实现时严格按状态机执行。
> 文档以中文描述意图,代码标识符锁定英文,避免命名歧义。

---

## 一、术语与状态对照表

### 全局状态

| 中文含义 | 代码标识符 | 取值 |
|---------|-----------|------|
| 用户是否已报名活动 | `state.userJoined` | `false` / `true` |
| 已报名人数 | `state.joinedCount` | number,初始 `186` |
| 用户在奖池中的当前份额 | `state.userPoolShare` | number,初始 `0`,单位元 |
| 用户参与活动总进度 | `state.userProgress` | 见下方"用户进度状态" |
| 当前打开的 Overlay | `state.activeOverlay` | `null` / overlay key |
| 当前激活的排序 Tab | `state.activeTab` | string,默认 `'comprehensive'` |

### 用户进度状态(`state.userProgress`)

| 中文 | 代码标识符 | 含义 |
|------|-----------|------|
| 未参与活动 | `'inactive'` | 用户连"去报名"都没点 |
| 进行中 | `'in_progress'` | 至少报名了一个商家,但还没拿到奖励 |
| 奖励已到账 | `'reward_received'` | 至少有一个商家完成全流程 |

### 商家卡片状态(`merchant.status`)

| 中文 | 代码标识符 | reference 文件 |
|------|-----------|---------------|
| 未报名 | `'not_signed'` | 03-card-not-signed.png |
| 已报名 | `'signed'` | 04-card-not-ordered.png |
| 已下单 | `'ordered'` | 05-card-not-commented.png |
| 已评价但未优质评价 | `'reviewed'` | 06-card-not-well-commented.png |
| 已参与瓜分 | `'sharing'` | 07-card-shared-pool.png |
| 奖励已到账 | `'reward_received'` | 08-card-received-reward.png |

### Overlay 标识符

| 中文 | 代码标识符 | reference 文件 |
|------|-----------|---------------|
| 活动规则 | `'rules'` | 15-overlay-detailed-rule.png |
| 下单页跳转 | `'order'` | 09-overlay-go-to-order-page.png |
| 评价页跳转 | `'comment'` | 10-overlay-go-to-comment-page.png |
| 发奖进度跳转 | `'progress'` | 11-overlay-go-to-progress-query.png |
| 参与记录跳转 | `'participation'` | 12-overlay-go-to-participation-record-page.png |
| 瓜分奖池详情 | `'pool_detail'` | 13-overlay-go-to-pool-detail.png |
| 提现跳转 | `'withdrawal'` | 14-overlay-go-to-withdrawal-page.png |

---

## 二、主动交互(用户操作触发)

### 主动交互 1:打开活动规则 Overlay

**触发**:点击页面顶部"详细规则"入口

**行为**:
1. `state.activeOverlay = 'rules'`
2. Overlay 从底部滑入,动画 `250ms ease-out`
3. 背景蒙层 `rgba(0, 0, 0, 0.5)` 淡入
4. 锁定主体滚动(`body` 添加 `overflow: hidden`)

**关闭方式**:
- 点击蒙层任意位置
- 关闭动画:反向滑出 `200ms ease-in`

---

### 主动交互 2:用户报名活动(关键转化路径)

**完整流程**:未报名页 → 点击"去报名" → 滚动到商家列表 → 点击筛选/排序 → 卡片重新呈现 → 点击"立即报名"

**步骤 1**:点击"去报名"按钮
- 触发元素:`.btn-join-activity`
- 行为:
  - 页面平滑滚动到商家列表区域(`scrollIntoView({ behavior: 'smooth' })`)
  - **不改变** `state.userJoined`(此时用户还没真正参与,只是被引导到列表)

**步骤 2**:点击筛选/排序 Tab
- 触发元素:`.sort-tab`
- 行为:
  - 切换 `state.activeTab` 值
  - 商家列表 UI 重排(本项目可仅切换视觉态,无需真实排序逻辑)
  - 选中态:文字加粗 + 底部红色下划线

**步骤 3**:点击某商家卡片的"立即报名"按钮
- 触发元素:`.merchant-card .btn-sign-up`
- 行为:
  - 该商家 `merchant.status` 由 `'not_signed'` 改为 `'signed'`
  - **首次触发时**,同时执行以下副作用:
    - `state.userJoined = true`
    - `state.userProgress = 'signed_up'`
    - 触发"被动交互 2"(规则说明区切换为已参与态)
    - 触发"被动交互 1"(已报名人数 +1)

---

### 主动交互 3:商家卡片状态推进链

每个商家卡片是一条独立的状态链,按以下顺序推进:
not_signed → signed → ordered → reviewed_normal → sharing → reward_received
立即报名     去下单    去评价      (等待优质评价)    查看进度    (终态)

| 当前状态 | 按钮文字 | 点击行为 |
|---------|---------|---------|
| `not_signed` | 立即报名 | 进入 `signed`,触发首次报名副作用(见上) |
| `signed` | 去下单 | 打开 `order` overlay |
| `ordered` | 去评价 | 打开 `review` overlay |
| `reviewed_normal` | (展示态,不可点) | — |
| `sharing` | 查看进度 | 打开 `reward_progress` overlay |
| `reward_received` | (终态展示) | — |

**Overlay 关闭后的状态推进**:
- `order` overlay 关闭 → `merchant.status` 推进到 `'ordered'`
- `review` overlay 关闭 → `merchant.status` 推进到 `'reviewed_normal'`,
  并延迟 1.5s 自动推进到 `'sharing'`(模拟系统判定为优质评价)
- `reward_progress` overlay 关闭 → 保持当前状态

---

### 主动交互 4:其他 Overlay 触发

| 触发元素 | 打开的 Overlay |
|---------|---------------|
| 已参加页"参与记录"入口 | `participation_log` |
| 已参加页"瓜分奖池"卡片 | `pool_detail` |
| 已参加页"提现"按钮 | `withdraw` |

所有 Overlay 共用同一套动画规范(参考主动交互 1)。

---

## 三、被动交互(数据响应式更新)

被动交互不需要用户直接操作,而是由状态变化**自动触发 UI 更新**。
实现要求:状态变化通过单一渲染函数 `render()` 同步,不要手动 DOM 操作。

### 被动交互 1:今日可报名数量变化

**绑定数据**:`state.joinedCount`

**变化规则**:
- 用户首次完成"立即报名"后,`state.joinedCount += 1`
- UI 显示:`已有 {joinedCount} 商家可报名`
- 数字变化时,加 `200ms` 跳动动画(可选,锦上添花)

---

### 被动交互 2:规则说明区状态切换

**绑定数据**:`state.userJoined`

**变化规则**:
- `userJoined === false`:显示"未参加"版本规则说明
- `userJoined === true`:自动切换为"已参与"版本规则说明
  - 显示用户当前进度(`state.userProgress`)
  - 显示已获奖池份额(`state.userPoolShare`)

**重要细节**(来自需求 PS):
- 切换发生时,**不影响用户当前的浏览位置**
- 不要触发任何滚动行为
- 不要触发任何整页过渡动画
- 仅规则区内部 DOM 内容更新,可加轻微 `opacity` 过渡(150ms)

---

### 被动交互 3:商家卡片名额剩余数变化

**绑定数据**:`merchant.remainingQuota`(每个商家独立)

**变化规则**:
- 用户报名某商家后,该商家 `remainingQuota -= 1`
- UI 显示:`剩余 {remainingQuota} 个名额`
- 当 `remainingQuota <= 5` 时,数字变红色(`#FF2D55`)以制造紧迫感

---

## 四、演示用调试面板(必做)

> **重要**:此项目是笔试提交物,评审需要能看到所有状态。
> 不加调试面板,评审打开页面只能看到初始状态,无法体验完整流程,严重影响评分。

### 调试面板需求

**位置**:页面右下角,固定定位浮动

**默认状态**:首次加载时**默认展开**,带"收起"按钮

**功能区块**:

1. **全局状态控制**
   - Toggle:`userJoined` (false ↔ true)
   - 下拉选择:`userProgress` (5 个进度态)
   - 滑块:`userPoolShare` (0 ~ 100 元)

2. **商家状态控制**
   - 下拉选择某个商家(列出所有商家)
   - 下拉选择目标 `status`(6 个状态)
   - 按钮:"应用"

3. **Overlay 直达**
   - 7 个按钮,点击直接打开对应 Overlay

4. **快捷预设**
   - 按钮:"重置为初始态"
   - 按钮:"模拟全流程已完成"(把第 1 个商家推到 `reward_received`)

**样式要求**:
- 不要影响主界面视觉(可半透明、可折叠)
- 文字小一些(11~12px),信息密度高
- 在最终提交说明里注明:"此调试面板仅为评审演示用,真实产品中不会出现"

---

## 五、实现建议(给 Claude Code)

### 状态管理

集中式 state 对象 + 单一 `render()` 渲染函数,**不要散落地手动操作 DOM**:

```javascript
const state = {
  userJoined: false,
  joinedCount: 186,
  userPoolShare: 0,
  userProgress: 'signed_up',
  activeOverlay: null,
  activeTab: 'comprehensive',
  merchants: [/* ... */]
};

function setState(patch) {
  Object.assign(state, patch);
  render();
}

function render() {
  // 根据 state 重绘所有受影响的 DOM 区块
}
```

### 商家数据建模

```javascript
state.merchants = [
  {
    id: 'merchant-01',
    name: '库迪咖啡(望京店)',
    coverImage: 'assets/merchants/merchant-01-cover.png',
    rating: 4.8,
    monthlySales: 200,
    avgPrice: 19,
    distance: '3km',
    cashback: 30,
    status: 'not_signed',
    remainingQuota: 12,
    totalQuota: 20,
    dishes: [
      { name: '生椰拿铁', price: 16.9, image: '...' },
      // ...
    ]
  },
  // ...
];
```

### Overlay 统一管理

所有 Overlay 用同一个 `<div class="overlay-container">` 容器,通过 `state.activeOverlay` 决定渲染哪个内容,共用进出场动画。建议用原生 `<dialog>` 元素,焦点管理、ESC 关闭都开箱即用。

### 动画规范

- Overlay 进:`250ms ease-out` 从底部滑入
- Overlay 出:`200ms ease-in` 反向滑出
- 数字跳动:`200ms` (可选)
- 规则区内容切换:`150ms opacity 过渡`
- 页面滚动:`scroll-behavior: smooth`

---

## 六、不确定项(实现前先问我)

执行过程中如遇以下情况,**先问我再写**,不要自己发挥:

1. 某个 Overlay 的具体内容布局在 Figma 中不清晰
2. 商家从 `reviewed_normal` 到 `sharing` 的延迟时间是否合理
3. 调试面板的样式是否需要和主界面风格统一
4. 移动端 402px 基准下,某些桌面端常见的交互(hover)如何降级
5. 任何 Figma 设计稿中未体现但本文档要求的细节
