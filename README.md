# X 创作者收益 · 曝光计算器

一个给 X（Twitter）创作者用的小工具：追踪创作者收益计划里最难的那道门槛——
**90 天内 500,000 次「认证用户在主页时间线看到的原创帖曝光」**。

官方资格页面只给你一个累计总数，不告诉你：

- 昨天涨了多少（每日增量）
- 还差多少（剩余缺口）
- 按近 7 天的速度还要多久（预计达标日）
- 剩余窗口里每天至少要多少（所需日均）

这个计算器把这几笔账算清楚。数字难看没关系，**清楚的难看，不焦虑**。

v1.1 起，它同时记两个数：

- **初始曝光**：X 分析页的总曝光（所有人看到的次数）
- **有效曝光**：资格页的认证用户主页时间线曝光（真正算数的次数）

并算出 **转化率 = 有效 ÷ 初始**——100 次曝光里到底有几次算数，一眼看清。
转化率低，一般是路人流量太多、认证用户太少，或回复占比太高。

## 功能

- 有效曝光进度条（当前值 / 目标 / 百分比 / 剩余缺口），同时显示初始曝光
- 每日双数据录入（初始 + 有效），自动算当日有效增量（同日重复录入会覆盖）
- 转化率：最新值 + 近 7 天平均值；记录表里每天都有当日转化率
- 近 7 天有效日均增量、达标所需日均、按当前速度的预计达标日期
- 双线走势图（初始曝光灰线 / 有效曝光绿线）
- 四道门槛清单（Premium / 年满 18 岁 / 认证粉丝 ≥ 500 / 90 天曝光 ≥ 50 万），可点击标记
- 目标值与窗口起始日可自定义（不一定非得是 50 万 / 90 天）
- 数据导出 JSON；全部数据只存在本地浏览器（localStorage），不联网、不上传
- v1.0 的旧数据会自动兼容，不用重录

## 口径提醒

这道门槛只统计 **原创帖子** 被 **认证用户** 在 **主页时间线** 看到的曝光——
**回复不计入**。所以主帖才是发动机，回复只是辅助。

## 使用

直接用浏览器打开 `index.html` 即可，无需服务器、无需构建。
也可以丢到任何静态托管（GitHub Pages、Netlify、Vercel）上。

仓库里的初始数据是**演示用示例数据**，点「清空重填」后录入你自己的数字即可。

## 作者

kkoneoon（Joker小大王）

## License

MIT — 见 [LICENSE](./LICENSE)。

---

## English summary

A tiny tracker for X creators chasing the monetization gate of **500,000 verified
home-timeline impressions of original posts in 90 days**. It computes what the
official eligibility page doesn't: daily increments, remaining gap, required
daily pace for the rest of the window, and a projected completion date at your
current pace. Single `index.html`, no build, no backend — data lives in your
browser's localStorage only.
