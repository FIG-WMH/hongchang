# 零基础学习 Magic / 超级麦吉 — 路线说明（3～6 个月+）

> **写给谁读**：几乎不会编程、不熟悉开发术语，但希望从零跟上本项目，将来能做**小范围**功能调整的人。  
> **配套阅读（工程师向速查）**：若 `docs` 下存在 `[PROJECT_READING_GUIDE.md](./PROJECT_READING_GUIDE.md)`，可与本文对照——那份偏「目录与链路」，本文偏「怎么学会」。

---

## 1. 为什么不要一上来就学 PHP？

本项目同时用了多种技术（例如前端 TypeScript、后端 PHP、Agent Python、网关 Go 等）。零基础若从最重的后端 DDD 起步，容易**半年仍在原地**。更稳妥的做法是：

1. **先会用产品**（知道做出来长什么样）
2. **再能本地跑起来**（建立信心）
3. **再读全局架构**（知道代码在哪一层）
4. **最后选一条轨道深入**（只做一类修改，别四条线同时开）

---

## 2. 路线全景图

```mermaid
flowchart LR
    S0[Stage0<br/>编程通识2至3周]
    S1[Stage1<br/>用产品3至5天]
    S2[Stage2<br/>本地跑起来约1周]
    S3[Stage3<br/>读懂架构1至2周]
    S4{Stage4<br/>选轨道}
    S5A[Stage5A前端]
    S5B[Stage5B超级麦吉Agent]
    S5C[Stage5C工作流]
    S5D[Stage5D后端]
    S6[Stage6<br/>第一次小修改]

    S0 --> S1 --> S2 --> S3 --> S4
    S4 --> S5A --> S6
    S4 --> S5B --> S6
    S4 --> S5C --> S6
    S4 --> S5D --> S6
```



---

## 3. 名词速查卡（最少搞懂的 20 个）


| 名词               | 大白话                                  |
| ---------------- | ------------------------------------ |
| 前端               | 在浏览器里跑的界面与交互（按钮、页面、聊天窗口）             |
| 后端               | 在服务器上跑的程序，管登录、存数据、调大模型等              |
| API              | 前端和后端之间「按约定要数据 / 交数据」的方式，常是网址 + JSON |
| JSON             | 一种用 `{}` `[]` 表示的结构化文本，方便程序交换数据      |
| 仓库（Repo）         | 项目全部代码 + 文档所在的文件夹，多半用 Git 管理         |
| Git              | 记录「谁改了什么、什么时候」的工具；提交 = 保存一个版本快照      |
| 分支               | 在同一份代码上开一条「平行时间线」，方便试改不弄坏主线          |
| Pull Request（PR） | 请别人审查你的改动、合并进主线的流程（开源常用）             |
| 终端 / 命令行         | 用键盘输入命令操作电脑的黑窗口（WSL 里也会用到）           |
| Docker           | 把程序和环境打成「集装箱」，换机器也能较一致地运行            |
| Kubernetes（K8s）  | 管理很多容器怎么部署、扩缩、重启的一套系统；本项目完整沙箱依赖它     |
| 端口               | 像「门牌号」，例如 `:38080` 表示从哪个门访问网站服务      |
| 变量               | 给一块数据起个名字，后面反复用                      |
| 函数 / 方法          | 一段「起了名字、可重复调用」的指令集合                  |
| 类 / 模块           | 把相关数据和函数打包在一起的组织方式                   |
| 数据库              | 长期存放结构化数据的地方（如用户、会话记录）               |
| 向量库              | 把文字转成向量做「相似搜索」，常用于知识库检索              |
| Token（大模型）       | 模型计价与上下文长度的单位，越长越贵、越容易超出窗口           |
| Prompt（提示词）      | 告诉模型「你是谁、要做什么、约束是什么」的文字              |
| Agent（智能体）       | 能自己多步推理、调用工具完成任务的一类 AI 程序            |
| Tool Call（工具调用）  | 模型决定「调某个工具」去查网页、跑代码、读文件等             |


**本项目术语字典（更全）**：[docs/zh/tutorial/magic-info/names.md](./zh/tutorial/magic-info/names.md)

---

## 4. 阶段总览与勾选清单（建议打印）

### Stage 0 — 编程通识打底（约 2～3 周，每天约 1 小时）

**目标**：能跟着教程敲命令；能用大白话解释上面速查卡里前一半的词。

- 知道「我在浏览器里看的」和「在服务器上跑的」差别  
- 在 WSL 里会用：`cd`、`pwd`、`ls`、`mkdir`、复制粘贴路径  
- 安装并打开 Docker Desktop，在 WSL 里 `docker ps` 不报致命错  
- 用 1 句话说清：前端发请求 → 后端返回 JSON  
- 浏览 `[names.md](./zh/tutorial/magic-info/names.md)` 前 8 行术语，能用自己的话复述

**阶段产出**：写 5～10 行笔记：「我以为编程是…，现在我知道其实是…」。

---

### Stage 1 — 把产品当用户用（3～5 天，不写代码）

**目标**：脑子里有画面——这个项目「做出来」长什么样。

- 注册并使用云服务（任选其一，见根目录 [README_CN.md](../README_CN.md) 里的链接）：  
  - 中国版：[letsmagic.cn](https://www.letsmagic.cn)  
  - 国际版：[magicrew.ai](https://www.magicrew.ai)
- 跟 AI 聊一次天  
- 创建一个 AI 助理并发布（或启用）  
- 拖一个最简单工作流：**开始 → 大模型调用 → 结束**  
- 上传一份文档进知识库，让助理基于文档回答  
- 触发一次「超级麦吉」类任务，观察多步执行过程（若云版本提供）

每完成一项，回看：[docs/zh/tutorial/magic-info/core-function.md](./zh/tutorial/magic-info/core-function.md) 对应小节。

**阶段产出**：用手机录屏或截图 3 张 + 每图一句话说明「这一步解决什么问题」。

---

### Stage 2 — 在 WSL 本地跑起来（约 1 周，最易卡住）

**目标**：浏览器能打开 `http://localhost:38080`，并完成一次「聊天 → 有回复」。

**推荐组合**：Windows 11/10 + **WSL2 Ubuntu 22.04** + **Docker Desktop（开启 WSL Integration）**。

- 安装 WSL2 与 Ubuntu；在 `C:\Users\<你>\.wslconfig` 给 WSL 分配 **≥8GB** 内存后执行 `wsl --shutdown` 重开  
- Docker Desktop 里勾选你的发行版的 Integration；在 WSL 里 `docker run --rm hello-world` 成功  
- 在 WSL 终端执行（与官方文档一致）：  
`curl -fsSL https://getmagicrew.sh | bash`  
或：`curl -fsSL https://dtyq.github.io/artifacts/bootstrap/latest/install.sh | bash`  
- 等待部署结束（可能很久），访问 `http://localhost:38080`  
- 按示例配置大模型相关环境变量（见仓库 `[config/.env_super_magic.example](../config/.env_super_magic.example)`）  
- 需要清理时：`magicrew teardown`

**延伸阅读**：

- [docs/zh/development/quick-start/quick-introduction.md](./zh/development/quick-start/quick-introduction.md)  
- [docs/zh/development/deploy/docker.md](./zh/development/deploy/docker.md)

**阶段产出**：写下你遇到的唯一一个最难卡点 + 你是怎么解决的（或卡在哪一步）。

---

### Stage 3 — 读懂全局架构（1～2 周，禁止钻源码细节）

**目标**：3 分钟内讲清楚「有哪些大块、谁和谁说话」。

请完整跟读（若存在）：`[PROJECT_READING_GUIDE.md](./PROJECT_READING_GUIDE.md)` 中的阶段 0～4（只看 README、目录名、路标文件，不读方法体）。

**阶段产出**：手绘或用画图工具画一张方框图：**用户 → 浏览器 → 网关？→ PHP 主服务 →（可选）超级麦吉模块 → Python Agent → 大模型 → 回到聊天窗口**。

---

### Stage 4 — 选择题：你打算深入哪条轨道？

读完 Stage 1～3 后，用下面表格做一次选择（可改选，不必一次定终身）。


| 你更想要的效果          | 轨道                | 主要学什么                      | 入门难度 | 成就感来得 |
| ---------------- | ----------------- | -------------------------- | ---- | ----- |
| 改页面文字、颜色、布局      | **A. 前端**         | TypeScript + React（先看「改哪」） | 中    | 快     |
| 改 AI 语气、流程、工具    | **B. 超级麦吉 Agent** | Python + 提示词 + 工具          | 低～中  | 快     |
| 用拖拽搭复杂业务（尽量不写代码） | **C. 工作流**        | 产品里的节点与数据流                 | 低    | 中     |
| 加接口、改数据库与权限      | **D. 后端**         | PHP + Hyperf + DDD         | 高    | 慢     |


**自检三问**（把答案写在本文件末尾「我的记录」）：

1. 「页面变了」和「AI 回答变了」，哪个更让你兴奋？
2. 你愿意先花约 1 个月啃 Python，还是约 3 个月啃 PHP + 分层架构？
3. 你的修改主要是给自己用，还是要给别人演示？

**我的轨道选择（请自行填写）**：__________（A / B / C / D）

---

## 5. Stage 5 — 分轨道学习（每条约 4～8 周）

下面四条**一次只选一条**。结构统一：**先学什么 → 在仓库里先看哪 → 练什么 → 怎么算过关**。

### 5A 前端轨道（改看得见的东西）


| 项目   | 说明                                                                                                                                                                        |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 前置   | HTML/CSS 基础 → JavaScript 入门 → React 官方入门 → TypeScript 基础语法（能看懂类型标注即可）                                                                                                     |
| 仓库入口 | `[frontend/magic-web/README.md](../frontend/magic-web/README.md)`、`[frontend/magic-web/src/pages/](../frontend/magic-web/src/pages/)`（如 `chatNew/`、`flow/`、`superMagic/`） |
| 建议练手 | 在本地开发模式改一处按钮文案或样式，保存后浏览器可见（具体命令以 `magic-web` README 为准）                                                                                                                   |
| 过关标准 | 你能说出：这个页面在哪个目录、大概调了哪个 API、不需要读懂全部依赖                                                                                                                                       |


---

### 5B 超级麦吉 Agent 轨道（改 AI 行为，相对友好）


| 项目   | 说明                                                                                                                                                                                                                                                                            |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 前置   | Python 基础语法 → 异步 `async/await` 有个印象 → 提示词工程入门                                                                                                                                                                                                                                 |
| 仓库入口 | `[backend/super-magic/README.md](../backend/super-magic/README.md)`、`[backend/super-magic/AGENTS.md](../backend/super-magic/AGENTS.md)`、`[backend/super-magic/agents/](../backend/super-magic/agents/)`、`[backend/super-magic/app/agent/](../backend/super-magic/app/agent/)` |
| 建议练手 | 只改提示词或说明文字，观察回复风格变化；再尝试找一个「工具」文件读它的 docstring 注释                                                                                                                                                                                                                              |
| 过关标准 | 能区分：哪些文件是给「模型看的英文」、哪些是给「用户看的中文文档」                                                                                                                                                                                                                                             |


---

### 5C 工作流轨道（不写代码为主）


| 项目   | 说明                                                                                       |
| ---- | ---------------------------------------------------------------------------------------- |
| 前置   | 精读节点说明表：[docs/zh/tutorial/magic-info/names.md](./zh/tutorial/magic-info/names.md)        |
| 入口   | 已部署的 Magic 里的「流程 / 工作流」编辑器；代码侧可参考 `[frontend/magic-flow/](../frontend/magic-flow/)`（不急读） |
| 建议练手 | 搭一条：「用户输入 → 知识检索 → 大模型总结 → 回复」                                                           |
| 过关标准 | 你能向同事解释每个节点的输入输出是什么、失败时怎么排查                                                              |


---

### 5D 后端轨道（最难，适合决心走工程路线的人）


| 项目   | 说明                                                                                                                                               |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 前置   | PHP 基础 → 面向对象 → MySQL 基础 → 了解 DDD 四层（接口 / 应用 / 领域 / 基础设施）→ Hyperf 文档浏览                                                                           |
| 仓库入口 | `[backend/magic-service/README.md](../backend/magic-service/README.md)`、`app/Interfaces`、`app/Application`、`app/Domain`（如 `Chat`、`Agent`、`Flow`） |
| 建议练手 | 只跟踪一条只读链路：从某个 HTTP API 文件跳到 Application 再跳到 Domain，用笔记写下文件名                                                                                      |
| 过关标准 | 能解释「为什么改业务多半在 Domain / Application，而不是随便改 Interfaces」                                                                                            |


**说明**：超级麦吉与主服务的桥接在 Composer 包 `[backend/super-magic-module/](../backend/super-magic-module/)`（命名空间常为 `Dtyq\SuperMagic\...`），后端轨道后期必读 README。

---

## 6. Stage 6 — 你的「第一次小修改」

目标：**真实改一处**，能在界面或行为上看到差异（不必提交到官方仓库）。

### 每条轨道 3 个「新手级」任务示例（任选一个完成）

**A 前端**

1. 聊天页某处固定文案改成你的昵称或公司名
2. 某个按钮增加 `title` 提示（鼠标悬停说明）
3. 调整一处间距或颜色（仅限你能找到的文件）

**B Agent**

1. 某个 Agent 的系统提示里加一条「始终用礼貌用语」
2. 把某个工具给模型看的描述改得更短、更清楚（遵守 `[AGENTS.md](../backend/super-magic/AGENTS.md)` 里关于英文上下文的规则）
3. 记录一次完整运行日志路径，能指着日志说「模型在哪一步调了工具」

**C 工作流**

1. 做一个可复用的「客服FAQ」小流程并导出/分享给同事
2. 给流程加异常分支（例如检索为空时的回复）
3. 用变量把用户输入传到下游节点

**D 后端**

1. 给某个只读 API 增加一条日志（需要会一点 PHP）
2. 抄一个现有 Controller 的结构，新建一个返回固定 JSON 的测试接口（仅在本地）
3. 读 migration 文件，理解一张表加了哪些字段（不写代码）

### 完成后建议

- 用 Git 在本地做一次提交（提交信息写中文即可）  
- 写 10 行以内：改了什么、为什么、怎么验证  
- （可选）阅读 [CONTRIBUTING_CN.md](../CONTRIBUTING_CN.md) 了解如何向官方提 PR

---

## 7. 常见卡点 FAQ

**Q：我完全看不懂代码里的英文变量名怎么办？**  
A：正常。Stage 0～3 不要求读懂实现，只要求「知道文件大概在讲哪一类事」。用编辑器全局搜索中文注释、README、`[AGENTS.md](../backend/super-magic/AGENTS.md)`。

**Q：部署一直失败怎么办？**  
A：先检查内存、Docker 是否正常、`docker info` 无报错；把**完整报错最后 30 行**复制下来，用搜索引擎或向有经验的人求助；不要同时改多个配置。

**Q：我应该四条轨道都学吗？**  
A：不要。一次一条，否则极易放弃。工作流轨道可以和 Agent 轨道「产品层面」交替体验，但**代码层面**仍建议单轨。

**Q：多久能改「大一点」的功能？**  
A：取决于轨道与功能边界。零基础走 Agent 或前端，**数月级**较现实；后端涉及权限、数据迁移时，务必有人 Code Review。

---

## 8. 免费学习资源（按需点开，不必全看完）

> 链接均为常见公开教程，按需替换为你喜欢的版本即可。


| 主题          | 建议资源方向                                    |
| ----------- | ----------------------------------------- |
| 命令行与 Git    | 搜索「Git 简明指南」「happy git for beginners」类入门文 |
| HTML/CSS/JS | freeCodeCamp 响应式网页入门（英文）或国内等价免费课          |
| React       | React 官方文档「Learn」章节                       |
| TypeScript  | TypeScript 官方 Handbook 前几章                |
| Python      | 廖雪峰 Python 教程（或其他系统化免费入门课）                |
| PHP         | PHP 官方文档语言参考 + 一个小项目跟练                    |
| Docker      | Docker 官方 Get Started                     |
| API / HTTP  | 「HTTP 是什么」「REST 入门」类 20 分钟科普文             |
| 提示词工程       | OpenAI / Anthropic 官方 Prompting 指南（英文为主）  |


---

## 9. 我的学习记录（复制下面模板填写）

```
开始日期：
当前 Stage：
所选轨道（A/B/C/D）：

Stage 0 笔记（5～10 行）：

Stage 1 三张截图说明：

Stage 2 最难卡点：

Stage 3 架构图存放位置（或附件名）：

Stage 6 第一次修改描述：
```

---

## 10. 相关仓库路径速查


| 说明            | 路径                                                                  |
| ------------- | ------------------------------------------------------------------- |
| 零基础路线（本文）     | [docs/BEGINNER_LEARNING_ROADMAP.md](./BEGINNER_LEARNING_ROADMAP.md) |
| 工程师向阅读指南（若存在） | [docs/PROJECT_READING_GUIDE.md](./PROJECT_READING_GUIDE.md)         |
| 中文文档站源码       | [docs/zh/](./zh/)                                                   |
| 根 README      | [README_CN.md](../README_CN.md)                                     |


---

*文档版本：按「零基础学习路线」计划生成；与官方部署说明不一致时，以官方文档与脚本为准。*