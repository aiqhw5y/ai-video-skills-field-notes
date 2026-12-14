# AI Video Skills Field Notes

**AI 视频生产技能与工具实测总结** — hands-on field notes on agent skills and tools for AI-assisted video production.

This repository contains only our own summaries, measurements, and verdicts. No third-party code is redistributed; every entry links to the original project and states its license. Each tool below was actually installed and run in a real production pipeline (short-form science/cultivation videos, product promos, competition entries) before being written up — "tested" means executed with evidence, not just read about.

> 中文说明：本仓库只写我们自己的实测总结，不搬运他人代码。每个工具都真实安装运行过，结论分三档：**入链**（进入生产链）/ **候选**（登记待用）/ **不装**（重叠或不适用，写明原因）。

## Index / 分类索引

### 1. Video production skills / 视频生产技能

| Tool | Upstream | License | Verdict | One-line conclusion |
|---|---|---|---|---|
| promo-creator-skills | [kangarooking/promo-creator-skills](https://github.com/kangarooking/promo-creator-skills) | MIT | ✅ 入链 | 60–90s 产品宣传片全流程（brief→分镜→素材→HyperFrames 剪辑→BGM），实测出 30s sell 样片 |
| motion-design-studio | (single-file skill, user-supplied) | — | ✅ 入链 | 产品片动效方法论：premise 一句、beat 表先行、弹簧曲线、60fps 帧级时序；与 promo 流程互补 |
| agents-video-editing-skills | [iamaanahmad/agents-video-editing-skills](https://github.com/iamaanahmad/agents-video-editing-skills) | MIT | ✅ 入链（部分） | 14 个技能指导 agent 调 ffmpeg；video-qa/captions/vertical-shorts 实用，其余与现有链重叠 |
| explainer-video | [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) (ex-kaomei) | MIT | ⚠️ 候选 | 100 种 Three.js/WebGL 讲解动画风格，零 API 费；仓库太新，运行时整包 86MB，默认英文机械音 |
| moodreel | [gnipbao/moodreel](https://github.com/gnipbao/moodreel) | MIT | ✅ 入链 | 情绪板/参考帧→蒸馏视觉+动效风格包→代码渲染；实测蒸馏出「金线灵流」风格（底色 #0c0f17、金 #f4e699、饱和面积 4%） |
| HyperFrames | [HeyGen](https://github.com/heygen-com/hyperframes) | Apache-2.0 | ✅ 入链（核心） | HTML→视频渲染引擎，时间线/字幕/导出；无 GPU 环境需专用 HOME/TMPDIR/浏览器路径配方 |
| Remotion skills | [remotion-dev](https://github.com/remotion-dev/remotion) | Remotion License | ⚠️ 辅助 | React 程序化视频，14 个官方技能；与 HyperFrames 重叠，作为辅助方法保留 |
| GSAP skills | [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | MIT | ✅ 入链 | 官方 8 技能（core/timeline/scrolltrigger/plugins…），时间轴编排与复杂联动控场 |
| Motion | [motiondivision/motion](https://github.com/motiondivision/motion) | MIT | ⚠️ 候选 | 弹簧物理曲线强，适合网页 UI 动效；视频链已有 GSAP，按需 npm 引入 |

### 2. Editing & media tools / 剪辑与媒体工具

| Tool | Upstream | License | Verdict | One-line conclusion |
|---|---|---|---|---|
| Concat | [jub0t/Concat](https://github.com/jub0t/Concat) | AGPL-3.0 | ✅ 入链（自用） | 开源剪映，headless MCP 正好 50 个工具，实测建项目/标题/时间线/预览帧全通；无 GPU 自动 CPU 回退；AGPL 不打包进作品 |
| MoneyPrinterTurbo | [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | MIT | ⚠️ 候选 | 选题→写稿配音剪片一条龙；壳免费脑收费（LLM/TTS/素材 key），量产拼接风，不适合精品线 |

### 3. Agent infrastructure / Agent 基础设施

| Tool | Upstream | License | Verdict | One-line conclusion |
|---|---|---|---|---|
| Daming-OS | [dylanma8232-art/Daming-OS](https://github.com/dylanma8232-art/Daming-OS) | (see upstream) | ✅ 入链 | 本地记忆系统（SQLite FTS5 + MCP + hooks），doctor 冒烟全过；坑：MCP 必须从工作区目录启动 |
| Parallel MCP | [mcp.parallel.ai](https://mcp.parallel.ai/mcp) | hosted service | ✅ 入链 | 免 key 联网查证（web_search/web_fetch 等 7 工具），握手实测通过；深度研究需 OAuth/key |
| Scrapling | [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) | BSD-3-Clause | ✅ 入链 | 动态网页抓取，实测抓活动页字段全对；StealthyFetcher 需另装浏览器内核 |
| mcp-builder | [anthropics/skills](https://github.com/anthropics/skills) | Apache-2.0 | ✅ 入链 | 官方 MCP 服务开发方法论 |
| webapp-testing | [anthropics/skills](https://github.com/anthropics/skills) | Apache-2.0 | ✅ 入链 | Playwright 网页自动化测试，实测游戏页合并计分正常 |
| dao-skill | [gnipbao/dao-skill](https://github.com/gnipbao/dao-skill) | MIT | ✅ 入链 | 从模糊需求生成可验证的 Agent Skill，自带 quality_check 真能拦不合格骨架 |
| muse-grok-x-search | [kgmkm/muse-grok-x-search](https://github.com/kgmkm/muse-grok-x-search) | MIT | ⛔ 阻塞 | X 实时搜索，依赖 Grok Build CLI 1.x + SuperGrok/X Premium 订阅，免费号用不了 |

### 4. Content & growth / 内容与增长

| Tool | Upstream | License | Verdict | One-line conclusion |
|---|---|---|---|---|
| self-media-content-workflow | [yanhua1010/self-media-content-workflow](https://github.com/yanhua1010/self-media-content-workflow) | MIT | ✅ 入链 | 10 模块自媒体流程（选题/简报/平台文案/发布/数据），实测出选题+三平台发布清单 |
| serenity-skill | [muxuuu/serenity-skill](https://github.com/muxuuu/serenity-skill) | MIT | ⚠️ 候选 | 供应链瓶颈选股研究方法；非视频线，按需取用 |

### 5. Rejected after review / 核查后不装

| Tool | Reason |
|---|---|
| muse-skills-collection (293 skills bundle) | 无许可聚合搬运，批量装等于塞入未审代码 |
| MuseAI-Skills (win4r) | 非官方存档 Muse 自身技能，无许可；在 Muse 内用原装即可 |
| gemini-skills (google-gemini) | 官方真品（Apache-2.0），但当前不用 Gemini 开发，装了闲置 |
| awesome-* lists | 链接目录非工具，技能已 100+ 不缺目录 |

## Method / 实测方法

1. **核真伪**：GitHub API 查星数/许可/最近更新，截断链接先还原仓库再判。
2. **装前审**：读 README/LICENSE，查网络调用与凭证索取；无许可默认不装（用户明确批准除外）。
3. **最小实测**：装完必须跑通一个真实任务（出片/抓页/握手/质检），只有文件没有调用记录 = 未证明。
4. **证据分级**：安装 ≠ 读取 ≠ 执行 ≠ 验证通过，四态分开记；调用成功不等于质量合格。
5. **缺口原则**：与现有链重叠的不装；新装必须对应真实生产缺口。

## Pipeline that emerged / 沉淀出的生产链

```
选题/简报 (self-media) → 分镜 (storyboard) → 风格包 (moodreel)
→ 动画渲染 (HyperFrames + GSAP) → 剪辑/字幕 (Concat MCP / agents-video-editing)
→ 质检 (video-qa) → sell 预告 (promo-creator + motion-design-studio) → 发布
查证层: Parallel MCP + Scrapling | 记忆层: Daming-OS | 造技能: dao-skill
```

## Maintenance, security review, and automation

I am the creator and sole maintainer. The testing work predates this repository and runs in a daily production workflow; this repo is where the verdicts get published so other creators can decide what to install without running untrusted code blindly.

Agent skills are a real attack surface, and that is the core of the review work documented here. A third-party `SKILL.md` can direct an agent's shell, file, network, and credential access: a malicious or careless skill can embed prompt injection, credential exfiltration, destructive commands, or supply-chain risk through its scripts and dependencies, all executed with the user's permissions. Before any tool is recommended above, its license, install path, network calls, and credential requests are checked, and it must pass a minimal real-task test. Verdicts separate four states — installed, read, executed, verified — and rejected tools are documented with reasons, not silently dropped.

Planned automation for this maintenance: scanning newly published skill repositories for prompt-injection patterns and unsafe commands, summarizing license terms, generating per-skill test checklists, and drafting field-note updates for human review before publication. New skills appear weekly, so this is recurring work, not a one-off write-up.

## License

The summaries in this repository are MIT-licensed. All referenced projects remain under their own licenses — see each upstream repository.
