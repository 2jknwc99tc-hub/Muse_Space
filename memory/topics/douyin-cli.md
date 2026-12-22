# Douyin CLI and OpenAPI

Detail for Nakamura's Douyin interest-card CLI, OpenAPI trial, and the eight core functions he specified. Open when working on any Douyin CLI/OpenAPI task or deciding on the interest-card fixes.

- 抖音兴趣卡 CLI（2026-12-04）：需登录凭证时直接找 Nakamura 要，不猜不绕过。@open-dy/interest-card-cli 0.1.0-beta.42 已装，Nakamura 已在创作者中心确认授权（有效期至 2027-01-03）。第一张卡“AI旅行健身指南”（AI/旅行/健身，projectId card_7715294267761052456_ext，~/workspace/douyin-interest-card/ai-travel-fitness-card）第一版已 push，未送审：verify 仅剩 feed-card PageURL 为空；审美评审 7 项中 6 项低于 4 分。第一轮修复（去嵌套圆角面板、换掉罐子背景图、放大日出圆盘、CTA 统一暖黄）因 Nakamura 未回复是否开工而未开始；招募 2026-12-18 23:59 截止、无回复，按 Peanut 2026-12-17 的最后提醒视为放弃、已关闭，不再提起，除非 Nakamura 主动提起。
- 抖音 OpenAPI 试走（Nakamura 2026-12-04 12:44 要求也试）：只读脚手架已搭好，见 ~/workspace/custom-connectors/custom.douyin/，干跑通过，未发真实请求；OAuth2 流程，需 Nakamura 自己先在 developer.open-douyin.com 创建应用并通过审核，拿 ClientKey/Secret，配 https 回调/白名单，scope 授权后换 access_token（15 天，refresh 30 天，最多续 5 次），建好后再接通。关键限制：作品投稿 video.create.bind（代替用户发布）只对党政机关/事业单位的网站应用开放，个人/企业走不了，只能用 H5 分享（用户在抖音里自己点发布）；粉丝列表 scope 为 fans.list / following.list / fans.data；AI 分身另走定向开放。尚无 Nakamura 的开放平台应用记录，建应用需他提供主体/认证信息。
- 抖音 CLI 核心功能（Nakamura 2026-12-04 12:34 指定 8 项）：账号登录、作品投稿、评论互动、作品分析、账号记录、AI分身、内容搜索、粉丝关系。注意：兴趣卡 CLI 只覆盖其中账号登录（创作者中心）和兴趣卡自身的作品分析，其余 6 项不在其命令里，需另走抖音开放平台 OpenAPI，且多有限制（见当日核对）。
