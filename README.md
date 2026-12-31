简体中文 · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Русский](README.ru.md) · [Português](README.pt.md)

## 你好，我是 speruu 👋

一个人折腾一支 AI 团队。

平时做设计，也喜欢研究怎么把重复的工作交给 AI。最近在 Windows 上用 DS Bot 搭了一支多智能体团队，分工写代码、审方案、找漏洞、做测试、出图。我负责提需求、做决策，以及把它们做得不满意的地方打回去重做。

目前正在探索，一个人借助 AI 到底能把一个产品做到什么程度。

## 🚀 最近在做的项目

### 无限画布 · Infinite Canvas

[![DSB Stars](https://img.shields.io/github/stars/speruu/dsb-canvas?style=flat-square&logo=github&label=DSB%20Stars)](https://github.com/speruu/dsb-canvas)
[![DSH Stars](https://img.shields.io/github/stars/speruu/dsh-dsbcanvas?style=flat-square&logo=github&label=DSH%20Stars)](https://github.com/speruu/dsh-dsbcanvas)
[![Build](https://img.shields.io/github/actions/workflow/status/speruu/dsb-canvas/ci.yml?style=flat-square&logo=githubactions&label=Build)](https://github.com/speruu/dsb-canvas/actions)
[![License](https://img.shields.io/github/license/speruu/dsb-canvas?style=flat-square)](https://github.com/speruu/dsb-canvas/blob/main/LICENSE)

最开始只是想解决自己做商品图和详情页时，来回切换软件、反复上传参考图、重复填写提示词的问题。

结果越做越多，慢慢折腾成了一个完整的 AI 创作工作台。

![画布：并排比较四款香氛包装图，下方保留同一份创意描述](https://raw.githubusercontent.com/speruu/dsb-canvas/main/docs/assets/canvas.png)

*画布演示用的是合成测试素材，未调用生成服务。*

- **无限画布** · 素材整理、自由布局、图片编辑、批量排版
- **节点工作流** · 串联文案、图片、视频和音频，批量执行创作任务
- **AI 图像** · 多图参考、智能扩图、智能洗图、局部保护与高清生成
- **视频创作** · 首尾帧、多图参考、独立配音、分镜剪辑与成片导出
- **模型中心** · 自定义渠道、模型管理、价格同步与费用估算

一套核心源码，适配两个宿主，独立打包，项目可跨宿主迁移。

| 适配平台 | 项目仓库 |
| --- | --- |
| DS Bot | [dsb-canvas](https://github.com/speruu/dsb-canvas) |
| DeepSeek Harness | [dsh-dsbcanvas](https://github.com/speruu/dsh-dsbcanvas) |

目前还在持续迭代，希望以后做电商、摄影、插画、影视、自媒体的朋友都能用得顺手。

欢迎来提 Issue，尤其欢迎那些我自己平时用不到、想不到的需求。

## 🛠️ 一些折腾过的东西

- DS Bot / DSH 插件开发与双宿主适配
- 多智能体分工协作、长期记忆与 Token 成本控制
- 多模态模型接入，24 种图片、视频及音频接口模板
- 大尺寸素材处理、异步生成队列、异常恢复与重复计费防护
- AI 辅助开发、自动化测试与 GitHub Actions

偶尔也会在 DS Bot 和 DeepSeek Harness 的 Issues、Discussions 里回答一些配置问题，遇到 speruu 这个 ID 就是我。

## 🧰 日常工具

![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-111111?style=flat-square)
![DS Bot](https://img.shields.io/badge/DS_Bot-536DFE?style=flat-square)
![DSH](https://img.shields.io/badge/DSH-405DE6?style=flat-square)

## ☕ 关于我用的模型线路

目前这支 AI 团队主要跑在 **ModelGo** 上，一个 API Key 接 Claude、GPT、Grok、DeepSeek、Gemini 等模型，省得来回折腾不同平台的接口。

有人问过我用的哪家，就统一放在这里。

👉 [ModelGo · 我的邀请链接](https://console.modelgo.ai/signup?aff=KA28DST9)

第三方中转站我个人一直是随用随充，不一次充太多。通过这个链接注册有开卡和首充活动，具体优惠以平台当前活动为准，大家按自己的需求选择就好。

无限画布也支持其他兼容渠道，没有绑定这家服务。

---

<sub>自己用得顺手的东西，顺便开源给大家。还在折腾中。</sub>