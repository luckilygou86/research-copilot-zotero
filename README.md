# Research Copilot for Zotero

面向 **Zotero 7 / 8 / 9 / 10** 的原生侧栏 AI 学术研究助手插件（零前端框架，支持任意 OpenAI 兼容 API）。

> **English Summary**: A lightweight, native-sidebar AI research assistant add-on for Zotero 7–10 with Bring-Your-Own-Key (BYOK) OpenAI-compatible API support, PDF/multi-item context retrieval, AskPDF local RAG, selection translation, AI outlines & anchored PDF annotations, Better Notes / Obsidian integration, and optional Pro membership features.

---

## 一、核心特性

- **Zotero 原生零框架集成**：直接嵌入 PDF 阅读器与主界面侧栏，同时支持独立管理大窗；启动快、内存占用低，支持自定义快捷键并自动避让同类插件快捷键冲突。
- **全面 BYOK（自带 API Key）**：支持任意 OpenAI 兼容接口（如 DeepSeek、OpenAI、中转 API 及本地兼容接口），支持多服务配置与 `/models` 模型拉取。
- **多维度文献上下文（Pro）**：支持对话模式、文档相关段落检索（Windows Zotero 9/10 支持 PDF 物理页码定位与点击回跳）、当前文档正文、指定页码范围、所在页文本、所在页截图（多模态）、多篇文献公平预算参考与固定参考。
- **AskPDF 语义检索（Pro）**：接入用户自备 Embedding 接口，建立本地持久化向量缓存，支持多文献召回与引用跳转。
- **划词浮层与多引擎翻译（Pro）**：PDF/笔记选文即弹快捷命令浮层；翻译支持当前 AI 模型及 Google、网易有道 v3、DeepL、Microsoft 与自定义接口。
- **结构化 Prompt 与科研工作流（Pro）**：全文分析、选中文字、写作与整理、文库检索 4 大分类；支持 AI 三级大纲（含页码跳转）、AI 原文锚定批注（支持一键仅清理 AI 批注）、子笔记保存/追加、AI 填充笔记（兼容 Better Notes 模板）、Obsidian 文献鸟瞰导出与网页端 AI 安全桥接。
- **全局持久多轮历史（Pro）**：切换文献不打断讨论，支持搜索、改名、批删、失败重试、编辑重发与当前对话问题目录导航。

---

## 二、免费版 vs Pro 会员权益对比

| 功能模块 | 免费版（Free） | Pro 会员 |
| :--- | :---: | :---: |
| 自备 OpenAI 兼容 API（BYOK） | 支持 | 支持 |
| 纯文字单轮对话问答 | 支持 | 支持 |
| 多轮对话 & 全局持久历史（搜索 / 改名 / 批删 / 问题目录） | 不支持 | **支持** |
| PDF 全文 / 选页 / 当前页 / 截图 / 多文献参考 | 不支持 | **支持** |
| AskPDF 语义检索（RAG）与本地向量缓存 | 不支持 | **支持** |
| PDF 划词悬浮快捷栏 & 多引擎选文翻译 | 不支持 | **支持** |
| 自定义 Prompt / AI 三级大纲 / AI 原文锚定批注 | 不支持 | **支持** |
| Better Notes 填充 / Obsidian 导出 / 网页 AI 桥接 | 不支持 | **支持** |
| 活动设备绑定数量 | 无需登录 | 单账号同时限 1 台（官网自助换机） |

---

## 三、安装与更新

1. 前往本仓库 [Releases 页面](https://github.com/luckilygou86/research-copilot-zotero/releases) 下载最新版本的 `research-copilot-*.xpi`（可对照同目录 `.sha256` 校验文件完整性）。
2. 打开 Zotero → **工具（Tools） → 插件（Plugins）** → 点击右上角齿轮图标 → **Install Plugin From File...** → 选择下载的 `.xpi` 文件安装。
3. 插件内置自动更新地址，后续发布新版本时 Zotero 将自动检测并提示更新。

### 兼容环境说明
- **已完整实机验证**：Windows 版 **Zotero 7 / 8 / 9 / 10**（7.0.32、8.0.4、9.0.6、10.0.10）。
- **macOS / Linux**：基于 Zotero 跨平台原生接口构建，但暂未完成全量实机验收，建议先安装免费版确认环境正常。

---

## 四、快速上手

### 免费版（无需登录）
1. 在 Zotero 侧栏打开 Research Copilot → 进入 **设置**；
2. 填写您自备的 OpenAI 兼容 API 地址、API Key 与模型名称并保存；
3. 即可直接进行纯文字单轮对话问答。

### Pro 会员开通（可选增值服务）
1. 在插件设置中查看「扫码购买」了解当前 Pro 套餐；
2. 获得一次性 `RC-` 开头会员激活码后，前往官方激活页 [https://mm.luckilygou.xyz/device/activate](https://mm.luckilygou.xyz/device/activate)：
   - **新用户**：填写邮箱、设置登录密码（8–128 位）、输入 `RC-` 激活码（可选填插件中的设备授权码一步完成绑定），提交即开通；
   - **老用户（续费/升级）**：在 [登录页](https://mm.luckilygou.xyz/device/login) 登录后回到激活页输入新激活码即可顺延或升级。
3. 回到 Zotero 插件设置页点击 **“我已兑换，刷新会员状态”** 即可生效。换电脑或重装系统可在 [设备管理页](https://mm.luckilygou.xyz/device) 免费自助解绑或生成换机授权。

---

## 五、定价、源码与许可披露（Disclosure）

为便于用户与 Zotero 插件社区准确评估本插件，现如实披露如下：

- **源码状态（Source Status）**：闭源专有软件，本公开仓库仅分发经过完整性与可重现构建校验的 `.xpi` 安装包、校验文件与更新清单，不公开完整源代码。
- **许可协议（License）**：见本仓库根目录 [LICENSE](./LICENSE)（All Rights Reserved，允许个人与学术用途免费安装免费版及按授权使用 Pro 功能，禁止未经许可二次分发或破解）。
- **定价与商业模式（Pricing）**：**免费 + 可选付费增值功能（Free with paid Pro features）**。
  - **免费版**：长期免费，支持自备 API 纯文字单轮问答；
  - **Pro 会员授权**：7 天体验版 ¥10 / 永久买断版 ¥100（仅授权插件本地高级功能，**不包含任何 AI 模型 API 额度或代付费用**；暂不提供官方云端 PDF→Markdown / OCR 文档转换服务，也不包含“整本 PDF 分层总结”）。
- **独立项目声明**：Research Copilot for Zotero 为独立开发插件，与 Zotero 官方及任何其他第三方插件无隶属关系。

---

## 六、隐私与数据边界

- **本地凭据保护**：用户配置的 API Key 等敏感凭据加密保存在 Zotero/Mozilla 内置凭据管理器（Login Manager）中，导出设置时不输出明文密钥。
- **论文正文不出本地业务链路**：论文正文、笔记、Prompt 与 AI 回答仅在本机与用户自备 API 接口之间直连传输。
- **会员服务器零正文存储**：官方会员服务（`https://mm.luckilygou.xyz`）仅用于账号认证、单设备绑定与 Pro 授权状态校验，**不接收、不存储任何文献正文、Prompt 或模型回答**。
- **完整法律与隐私文件**：
  - [隐私政策](https://mm.luckilygou.xyz/legal/privacy)
  - [服务条款](https://mm.luckilygou.xyz/legal/terms)
  - [账号数据导出与注销说明](https://mm.luckilygou.xyz/legal/account-data)
  - [数据处理方清单（JSON）](https://mm.luckilygou.xyz/legal/disclosures.json)

---

## 七、问题反馈

- Bug 反馈与功能建议：请在本仓库 [Issues](https://github.com/luckilygou86/research-copilot-zotero/issues) 提交（提交前请勿粘贴 API Key、私有 PDF 正文、密码或完整激活码）。
- 联系邮箱：`luckilygou@gmail.com`
