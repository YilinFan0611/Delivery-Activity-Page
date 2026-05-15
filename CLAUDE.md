# 美团“霸王餐试吃官”活动页 - 笔试题提交

## 项目目标
将 Figma 设计稿 100% 还原为单文件 HTML,作为美团笔试题提交。

## Figma 文件
- 文件名: meituantest
- 包含 15 个 frames:
  1. 活动页面-未参加
  2. 活动页面-已参加
  3. 商家卡片状态-未参加
  4. 商家卡片状态-已报名
  5. 商家卡片状态-已下单
  6. 商家卡片状态-已评价但未优质评价
  7. 商家卡片状态-已参与瓜分
  8. 商家卡片状态-奖池奖励已到账
  9. 下单页跳转overlay
  10. 评价页跳转overlay
  11. 发奖进度跳转overlay
  12. 参与记录跳转overlay
  13. 瓜分奖池详情overlay
  14. 提现跳转overlay
  15. 活动规则overlay

## 资源说明
- `assets/`: 从 Figma 导出的 png 和 svg 素材(商家图、菜品图等)
- `reference/`: 每个 frame 的整图截图,用于像素对照检查
- `INTERACTIONS.md`: 交互逻辑规范

## 技术约束
- 单 HTML 文件,内联 CSS 和 JS,无外部依赖
- 移动端基准 402px 宽 874px 高（iPhone 17 pro 标准）
- 原生 HTML/CSS/JS,不用任何框架
- 中文字体: `-apple-system, "PingFang SC", "Microsoft YaHei", sans-serif`
- 使用 rem 或 vw 适配不同屏幕

## 还原标准(重要)
- 颜色、字号、字重、行高、间距、圆角、阴影必须 1:1
- 通过 MCP 读取每个节点的精确像素值,不要目测
- 不要"优化"或"美化"设计,逐像素还原
- 不确定的地方先问我,不要自己发挥

## 工作原则
- 每完成一个 frame 暂停,等我确认后再继续
- 写完一个状态用 Playwright 截图,和 reference/ 对比差异
- 优先保证视觉还原,再做交互