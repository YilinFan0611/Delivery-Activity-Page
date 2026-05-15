报告很到位,整体方案通过。下面逐条回答你的澄清:

1. STEP 1/2/3 返现率文案
保持 Figma 中的占位写法不变。这就是设计稿的真实文案,不需要替换具体数字。
按 Figma 上看到的文字 1:1 还原即可。

2. "下单试吃得返现"装饰字 / 头部氛围区
不需要拆分书法字、装饰插画、三条要点文字逐个用代码还原。
我已经把整个头部氛围区(包含所有装饰插画、书法字、底部三条要点)
整体导出为 assets/banners/head-banner.png(透明背景 PNG)。

请直接使用这张图作为头部氛围区。

HTML 写法要求:
- 用 <img> 元素,不要用 CSS background-image
- 带语义化 alt 文本(便于无障碍和源代码审查):

<section class="hero-banner">
  <img src="assets/banners/head-banner.png" 
       alt="下单试吃得返现 - 报名享折扣 · 评价再返现 · 晒图瓜分奖池"
       class="hero-banner__img">
</section>

CSS 注意:
- 显示宽度按 Figma 中该区域的逻辑像素(请用 MCP 读取确认真实值)
- height: auto 保持纵横比
- 居中显示
- 不要直接套用 PNG 的物理像素尺寸(PNG 可能是 2x 导出的)

请同时验证该 PNG 是透明背景(应该能直接叠在粉色渐变上无缝融合)。

3. & 4. 已参加态规则区 / 参与记录 / 提现入口的布局
现在切换 Figma 选中的 frame 到"活动页面-已参加",请你重新读这个 frame 的 MCP 数据。
我等会儿就切。
完成当前 frame(未参加)之前,这两个问题先挂起,等做到已参加态时再解决。

5. reviewed → sharing 的 1.5s 自动推进
不需要在调试面板加开关。1.5s 已经是模拟用的固定值,评审能看到就行。
如果想观察延迟过程,评审可以通过调试面板手动切换 status,绕过自动推进。

6. 6 个 Overlay 跳转弹窗的尺寸
请你先打开 09-overlay-go-to-order-page.png 等截图自己核对一下。
如果它们是小弹层(不是全屏),就按看到的尺寸还原。
本笔试 demo 中,这些 overlay 都是简单的跳转提示,不需要复杂内容,
按 Figma 截图的真实尺寸做即可。

7. 调试面板视觉风格
确认做成深色半透明开发者风格,明显区别于业务 UI。
建议:
- 背景:rgba(0, 0, 0, 0.75) + backdrop-filter: blur(8px)
- 文字:浅灰白色
- 字号 11~12px
- 圆角 8px
- 位置:右下角,固定定位,默认展开

8. 402×874 视口 vs 实际 2310px 高度
确认。402×874 是视觉视口(模拟 iPhone 17 Pro 屏幕),
内容超出 874px 时垂直滚动,这是符合移动端真实体验的。

---

补充三个全局约定(请记录,后续 frame 都遵守):

A. 字体降级
中文字体优先级:'PingFang SC' → -apple-system → 'Microsoft YaHei' → sans-serif
TT ZhiHei 是商业字体,降级到 PingFang SC Semibold 即可,不需要尝试加载。
(字体处理后续可能调整,先按这个降级方案做。)

B. data 属性 + CSS 选择器的状态切换方式我确认。
用 [data-status="..."] 而不是 .is-... 类。

C. 单 HTML 文件交付,JS 内联到 <script>,CSS 内联到 <style>,
不引入任何外部 JS/CSS 库或 CDN(不要 Tailwind、不要 jQuery、不要 google fonts)。

确认完毕,可以开始实现第一个 frame:活动页面-未参加。

按你之前的工作流:
1. 创建 index.html
2. 实现 <header>、<hero>(直接用 head-banner.png 整图)、
   <rules-card>(未参加版本)、<merchant-list> 含 6 张未参加状态卡
3. 暂时不实现任何交互逻辑,JS <script> 留空
4. 完成后用 Playwright 在 402px 宽度下截图,
   保存到 dev/screenshots/01-not-joined-impl.png
5. 把你的截图和 reference/01-main-page-not-signed.png 做并排对比
6. 列出所有视觉差异(精确到像素和颜色值)
7. 暂停,等我确认后再做下一个 frame

注意:
- 商家卡片用 .merchant-card 基础类 + data-status="..." 区分状态,
  不要给每个状态写一份独立 HTML
- 6 张卡片的真实数据请从 Figma MCP 读取(商家名、菜品、价格、距离等)
- 图片路径引用 assets/ 中的真实素材,不要用占位图
- 头部氛围区严格按上面第 2 点的要求处理,不要尝试用代码还原书法字和插画