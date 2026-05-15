"活动页面-未参加" frame 已完成。现在进入第二阶段:实现规则说明区的"已参与"变体 + 商家卡片"已报名"状态 + 它们之间的状态联动交互。

我已经在 Figma 中选中了"活动页面-已参加" frame。

---

【重要背景说明】

注意:从"未参加"到"已参加"在视觉上不是整个页面切换,
只有【规则说明区】这一块的内容会变化。

页面其他部分(顶部 banner、商家列表区、滚动位置)完全不变。
这种局部变化是为了不打断用户的浏览流程。

---

【任务 1】实现规则说明区的"已参与"变体

请通过 MCP 读取"活动页面-已参加" frame 的规则说明区数据。

新增的子区块(对照参考图):
A. 顶部累计返现条:
   - 左侧:"本月累计已返 ¥48.6" + 副标题"含霸王餐返现 ¥32.0 + 试吃官返现 ¥16.6"
   - 右侧:"提现"按钮(深红色圆角)
B. 我的参与进度区:
   - 标题"我的参与进度" + 右侧"参与记录 >" 链接
   - 4 个数字格子:2 待下单 / 1 待评价 / 1 待发奖 / 3 已发奖
C. 瓜分奖池信息条:
   - "您已参与瓜分奖池 X 次,本周预计可分 ¥Y" + "详情 >"链接

注意:
- STEP 1/2/3 那部分在已参与版本中保留显示(参考图3 中部仍能看到 STEP 1/2/3)
- 但底部"去报名"主 CTA 按钮在已参与版本中替换为上述 A/B/C 三个新区块

HTML 实现方式:

在 .rules-card 内部,用 data-variant 切换显示内容:

<section class="rules-card" data-variant="not-joined">
  <!-- 已参与时显示的内容,默认 display: none -->
  <div class="rules-card__joined-view">
    <div class="rules-card__cashback-bar">...</div>
    <div class="rules-card__progress">...</div>
    <div class="rules-card__pool-info">...</div>
  </div>
  
  <!-- 未参与时显示的内容,默认显示 -->
  <div class="rules-card__not-joined-view">
    <img src="activity-title.png">
    <div class="rules-card__steps">...</div>
    <button class="btn-join-activity">去报名</button>
  </div>
</section>

CSS 控制:
.rules-card[data-variant="not-joined"] .rules-card__joined-view { display: none; }
.rules-card[data-variant="joined"] .rules-card__not-joined-view { display: none; }

注意 STEP 1/2/3 在两个 variant 中都要显示,
请根据 Figma 的实际布局判断 STEP 区块的 DOM 位置,
让它在两个 variant 中都可见,不要重复写两份。

---

【任务 2】实现商家卡片"已报名"状态(data-status="signed")

请告诉我:为了拿到"已报名"卡片的精确视觉,
我现在应该在 Figma 中选中"商家卡片状态-已报名" frame 给你读取吗?

如果需要,告诉我后我会去切换 Figma 选中状态。

预期的视觉变化(请用 MCP 数据确认):
- 卡片底部的"本场剩 X/30 个名额"+"立即报名"红按钮
- 替换为:"报名已生效 30分钟内下单"提示 + "去下单"按钮(可能是橙色)

实现要求:
- 复用同一份 .merchant-card 基础结构
- 通过 .merchant-card[data-status="signed"] 切换底部 CTA 区域样式
- 卡片上半部分(图片、店名、评分、菜品)完全不变

---

【任务 3】实现核心状态联动交互

这是本阶段最关键的逻辑,请严格按下面的状态机实现:

触发事件:
用户点击商家卡片的"立即报名"按钮 (.btn-sign-up)

行为流程:
1. 找到被点击的商家对象,把它的 status 从 'not_signed' 改为 'signed'
2. 检查这是不是用户的"首次报名":
   - 如果 state.userJoined === false,这就是首次:
     a. state.userJoined = true
     b. 触发规则说明区从 "not-joined" 变体切换到 "joined" 变体
     c. state.joinedCount += 1 (已报名人数加 1)
   - 如果 state.userJoined === true,不是首次,只更新该商家状态即可
3. 重新渲染受影响的 DOM 区块

【关键要求:用户滚动位置不能变】

实现这个状态切换时,绝对不能触发任何整页 reflow 或滚动:
- 不要用 location.reload()、scrollTo() 等全局动作
- 规则说明区切换 variant 时,该区块的 DOM 高度可能变化
- 这是允许的,浏览器会自然处理,但要避免任何主动 scroll 操作
- 加 150ms 的 opacity 过渡让切换不那么突兀

【数字数据的初始值】

规则说明区的"已参与"版本中,以下数字应该和 state 关联,
不要写死:

- 本月累计已返金额 → 派生计算:已签约商家数 × 单笔预估返现金额
  (暂时用固定值 ¥48.6 也可以,后续可优化)
- 4 个进度数字(2/1/1/3):暂时硬编码到 Figma 显示值
  (这些是模拟数据,真实业务由后端返回,在 demo 中保持静态)
- 瓜分奖池次数 X 和金额 Y:暂时硬编码 Figma 显示值

如果你认为某些数字应该和实际操作联动(比如用户每报名一家,某个数字+1),
告诉我你的想法,我们一起决定哪些数字要动态、哪些保持静态。

---

【工作顺序】

请按以下顺序执行,每完成一步暂停等我确认:

步骤 1:通过 MCP 读取"活动页面-已参加" frame 的规则说明区数据,
        告诉我提取到的设计 token 和你看到的不确定项

步骤 2:实现规则说明区"已参与"变体的 HTML + CSS,
        临时把 data-variant 设为 "joined" 渲染该状态,
        用 Playwright 截图和 reference/02-main-page-signed.png 中
        规则说明区那一块对比,列出差异
        
步骤 3:等我确认视觉后,告诉我下一步需要我在 Figma 选中哪个 frame
        来读"已报名"卡片状态

步骤 4:实现 .merchant-card[data-status="signed"] 的样式,
        截图对比 reference/04-card-not-ordered.png

步骤 5:实现交互逻辑(点击立即报名 → 切换状态 + 触发规则说明区变化)

步骤 6:用 Playwright 演示完整流程并截图:
        a. 初始未参与状态
        b. 点击第一家商家"立即报名"后
           (该卡片变成"已报名"样式 + 规则说明区变成"已参与"版本)
        c. 再点击第二家"立即报名"后
           (第二家也变,规则说明区数字不动因为是同一阶段)
        d. 验证滚动位置在整个过程中没有跳动

不要做下面这些事(留到后续阶段):
- 不要实现其他 4 个商家卡片状态(ordered/reviewed/sharing/reward_received)
- 不要实现任何 Overlay 弹窗
- 不要实现"去下单"按钮的点击行为
- 不要做调试面板