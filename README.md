### 你好，我是 speruu

一个人折腾一支 AI 团队。

- 在 Windows 上跑 **DS Bot**：1 个主 Bot 统筹 + 7 个执行 Bot（写代码、审方案、专门找我漏洞、出图），全部接同一条模型线路
- 常踩的坑集中在两块：**模型服务商接入** 和 **插件加载**，踩完就写下来
- 在 DS Bot / deepseek-harness 的 issue 和 discussion 里答过一些配置问题，认这个 ID

**可能帮得上你的地方**

- DS Bot 接任何 OpenAI 兼容服务商：provider 三行配置、`/v1` 陷阱、密钥放哪
- 模型 id 和 `contextWindow` 对不上的排查
- 0.4.x 插件界面不渲染的原因（`dsBot.ui` 和旧的 `dsh.client` 区别）

有具体问题直接在 issue / discussion 里回我。

---

**我在用的模型线路**：ModelGo，OpenAI 兼容中转，一个 key 接 Claude / GPT / Grok / DeepSeek / Gemini。

想试的话，这是我的邀请链接——按规则注册后我能拿一点额度，**不影响你的价格**；不想走邀请，把链接里的 `?aff=` 删掉即可：

https://console.modelgo.ai/signup?aff=KA28DST9

（邀请码 `KA28DST9`，注册送 $0.5，首充有加赠）

> 实话：中转站都有跑路风险。我自己只充小额、随用随充，没把它当唯一通道，你也别当。
