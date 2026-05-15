"已参加"页面 + "已报名"卡片 + 状态联动交互已确认通过。

现在进入第三阶段:实现"去下单"按钮的完整交互流程。

我已经在 Figma 中选中了"下单页跳转overlay" frame(请用 MCP 验证)。

---

【交互流程总览】

用户已报名某商家(status = 'signed'),卡片底部显示"去下单"按钮。
点击"去下单"后的完整流程:

1. 弹出 overlay,显示"正在前往「下单页」……"
2. overlay 显示约 1.5 秒后自动消失
3. overlay 消失同时,该商家卡片状态推进到 'ordered'
4. 卡片底部 UI 变为"完成评价立省 ¥7.5 + 去评价"按钮
5. 滚动位置保持不变

注意:这个 overlay 是"提示型 overlay"(toast 风格),不是用户操作型:
- 不需要用户点击关闭
- 不需要"确定"按钮
- 自动出现 → 自动消失
- 在消失的同时完成状态推进

---

【任务 1】实现 order overlay 的视觉

请通过 MCP 读取"下单页跳转overlay" frame 的设计数据。

从 reference/09-overlay-go-to-order-page.png 看,这个 overlay 是:
- 一个横向的圆角胶囊/卡片
- 深色半透明背景(类似 toast)
- 白色文字"正在前往「下单页」……"
- 居中显示在屏幕中部
- 整体宽度约 370,高度约 64(请用 MCP 确认精确尺寸)

HTML 实现方式:

延续之前的 .overlay 架构,但这个 overlay 不需要遮罩、不需要从底部滑入。
建议单独建一个类:

<div class="toast-overlay" data-toast-type="order" hidden>
  <div class="toast-overlay__content">正在前往「下单页」……</div>
</div>

CSS 要求:
- position: fixed
- 居中显示(top: 50%; left: 50%; transform: translate(-50%, -50%))
- 进场动画:opacity 0 → 1 + scale(0.95) → scale(1),200ms ease-out
- 出场动画:反向 200ms ease-in
- 不需要背景蒙层(不阻塞用户视觉,符合 toast 性质)
- z-index 高于普通 overlay

请用 MCP 读到的真实颜色、字号、padding 等还原。

完成视觉后:
- 临时把 data-toast-type 设为 "order" 并去掉 hidden,渲染该 overlay
- 用 Playwright 截图 dev/screenshots/overlay-order.png
- 和 reference/09-overlay-go-to-order-page.png 对比
- 列出差异
- 暂停等我确认

---

【任务 2】实现 .merchant-card[data-status="ordered"] 视觉

等任务 1 视觉确认通过后,告诉我:
"请在 Figma 中选中'商家卡片状态-已下单' frame,我准备读取该状态的视觉。"

我切换 frame 后告诉你,你再用 MCP 读取。

从 reference/05-card-not-commented.png 初步判断的视觉变化:
- 卡片底部"报名已生效 30分钟内下单 + 去下单按钮"
- 替换为:"完成评价立省 ¥7.5 + 去评价按钮"
- 按钮颜色可能仍为橙色(和"去下单"同色)或变化(以 MCP 数据为准)

实现要求:
- 复用同一份 .merchant-card 基础结构
- 通过 .merchant-card[data-status="ordered"] 切换底部 CTA 区域
- 注意按钮文字、副文案、按钮颜色的精确还原

完成后用 Playwright 临时把第一家商家设为 ordered 状态,截图对比。

---

【任务 3】实现完整交互链

等任务 1、2 视觉都确认通过后,实现以下交互逻辑:

触发:点击商家卡片中 data-status="signed" 状态下的"去下单"按钮

行为流程:
1. 显示 order toast overlay(state.activeOverlay = 'order')
2. 记录被点击的 merchantId,用于后续状态推进
3. 1500ms 后自动:
   a. 隐藏 toast overlay
   b. 把该商家的 status 从 'signed' 推进到 'ordered'
   c. 触发该卡片重新渲染

实现要求:
- 使用 setTimeout 处理 1500ms 延迟
- 用一个 pendingOrderMerchantId 变量记录哪个商家在等待状态推进
- 防御性处理:如果用户在 1.5 秒内多次点击,不要重复触发
  (建议:点击瞬间立即把按钮临时禁用,toast 期间该卡片不响应再次点击)
- 状态推进时,绝对不能触发任何滚动
- toast 出现和消失都用 200ms 的过渡动画

state 更新:
- 新增 state.activeOverlay (string | null) 跟踪当前 overlay
- 已经有的 state.merchants 中,对应商家 status 改变
- 注意不要影响 state.userJoined (它已经是 true,这个交互不变它)

---

【任务 4】Playwright 演示完整链路

实现完成后,用 Playwright 演示并截图整个流程:

1. 初始状态:截图(应该显示"未参加"页面)
2. 模拟点击第一家商家"立即报名":截图
   - 卡片变成 signed 状态(报名已生效 / 去下单)
   - 规则说明区切换为已参与版本
3. 等 200ms 后,点击该商家"去下单"按钮:截图
   - order toast overlay 出现
4. 等 1500ms 后再截图
   - toast 已消失
   - 卡片变成 ordered 状态(完成评价立省 / 去评价)
   - 规则说明区数字保持不变(因为只是 status 推进,不是新增报名)
5. 关键验证:截图整个过程中,滚动位置 Y 坐标不应该变化

把所有截图发给我,等我确认。

---

【工作顺序提醒】

请严格按以下顺序,每步暂停等我确认:

步骤 1:读"下单页跳转overlay" MCP 数据 + 设计 token 报告
步骤 2:实现 toast overlay 视觉 + 截图对比 (任务 1)
        【等我确认】
步骤 3:告诉我:"请在 Figma 选中'商家卡片状态-已下单' frame"
        【等我切换并告诉你】
步骤 4:读"商家卡片状态-已下单" MCP 数据 + 设计 token 报告  
步骤 5:实现 ordered 卡片视觉 + 截图对比 (任务 2)
        【等我确认】
步骤 6:实现交互逻辑 (任务 3)
步骤 7:Playwright 完整演示 (任务 4)
        【等我确认整体效果】

---

【本阶段不要做的事】

- 不要实现"去评价"按钮的点击行为(下一阶段)
- 不要实现 comment overlay(下一阶段)
- 不要实现其他状态(reviewed、sharing、reward_received)
- 不要做调试面板
- 不要让规则说明区的进度数字自动更新
  (这些数字现在是静态的,等所有状态都实现后再统一接逻辑)

开始执行步骤 1。