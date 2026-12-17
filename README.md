# Skills

我的跨设备 agent skills 中央仓库：本机 skills 由 `/push_skills` 汇入并推送到 GitHub，
新设备用 `/pull_skills` 拉取安装（优先软链接），`/delete_skills` 按自然语言从仓库移除 skill。

## 用法

| 命令 | 作用 |
| --- | --- |
| `/push_skills` | 本机 skills → 仓库 → `origin master`；新增与更新自动纳入，README 自动刷新 |
| `/pull_skills` | 远端 → 仓库 → 本机；工作区有未提交改动时立即停止并告知，优先软链接安装（Windows 回落 junction） |
| `/delete_skills` | 用自然语言指定一个或多个 skill，从仓库删除并推送，README 同步刷新 |

引擎是 [`scripts/skill_sync.py`](scripts/skill_sync.py)，只依赖 Python 3 标准库。

```bash
git clone https://github.com/BUGLAN/skills.git
python3 scripts/skill_sync.py pull      # 新设备：装好本机缺失的 skill
python3 scripts/skill_sync.py push      # 本机有新增/更新：同步回仓库并推送
python3 scripts/skill_sync.py status    # 只读诊断
python3 scripts/skill_sync.py readme    # 按仓库当前内容重新生成技能列表
```

## 技能列表

<!-- SKILLS:START -->

共 21 个 skill，按名称排序。简介优先取 `scripts/readme-i18n.json` 的中文简介，未收录时用 `SKILL.md` 原文。

| skill | 简介 |
| --- | --- |
| [agent-browser](agent-browser/) | 面向 AI agent 的浏览器自动化 CLI。当用户需要与网站交互时使用，包括打开页面、填写表单、点击按钮、截图、提取数据、测试 Web 应用，或自动化任何浏览器任务。触发场景包括「打开一个网站」「填写表单」「点一个按钮」「截一张图」「抓取页面数据」「测试这个 Web 应用」「登录某个网站」「自动化浏览器操作」等请求，以及任何需要程序化网页交互的任务。 |
| [bug-fix](bug-fix/) | 系统化的 bug 修复验证工作流，确保修复质量并防止回归... |
| [commit-and-push](commit-and-push/) | 按 Conventional Commits 规范分析当前 git 变更、智能暂存文件、生成中文提交信息、执行提交并推送当前分支。用于用户要求“用中文提交并 push”、提到 `/commit_and_push`、或要求沿用 git-commit 逻辑但最终自动推送时。支持：(1) 根据 diff 自动判断 type 和 scope，(2) 按逻辑分组暂存文件，(3) 生成中文提交信息，(4) 安全推送当前分支，(5) 在提交失败时根据 hook 或报错修正后重新创建新提交。 |
| [commit-with-chinese](commit-with-chinese/) | 按 Conventional Commits 规范分析当前 git 变更、智能暂存文件、生成中文提交信息并执行提交。用于用户要求“用中文提交”、提到 `/commit_with_chinese`、要求沿用 git-commit 逻辑但把提交信息改成中文时。支持：(1) 根据 diff 自动判断 type 和 scope，(2) 按逻辑分组暂存文件，(3) 生成中文标题、正文和 footer，(4) 在提交失败时根据 hook 或报错修正后重新创建新提交。 |
| [create-readme](create-readme/) | 为项目创建 README.md 文件 |
| [delete_skills](delete_skills/) | 按自然语言指令从 skills 仓库中删除一个或多个 skill，自动写入 .skillignore 忽略名单（防止下次 push 又把它带回来），刷新 README.md 技能列表，提交并推送到远端（默认 origin master）。用于用户要求「删除/移除某个 skill」「把 X 从 skills 仓库删掉」「skills 里不要 X 了」或提到 `/delete_skills`（skill 名为 `delete-skills`）时。 |
| [domain-modeling](domain-modeling/) | 构建并打磨项目的领域模型。适用于讨论代码库术语、编写或修改 GLOSSARY.md，或记录、修改 ADR 时。 |
| [find-skills](find-skills/) | 当用户问「怎么做 X」「帮我找个 X 的 skill」「有没有能做 X 的 skill」，或表示想扩展 agent 能力时，帮助用户发现并安装 agent skills。当用户寻找的功能可能已存在对应的可安装 skill 时，应使用本 skill。 |
| [full-output-enforcement](full-output-enforcement/) | 覆盖 LLM 默认的截断行为：强制完整生成代码、禁止占位符模式，并妥善处理触及 token 上限时的分段输出。适用于任何要求输出详尽完整、不做删节的任务。 |
| [git-commit](git-commit/) | 分析变更、智能暂存文件并生成 Conventional Commits 提交信息，执行 git commit。当用户要求提交变更、创建 git commit 或提到 "/commit" 时使用。支持：(1) 根据变更自动判断 type 与 scope，(2) 根据 diff 生成 Conventional Commits 提交信息，(3) 交互式提交，可选覆盖 type/scope/description，(4) 按逻辑分组智能暂存文件 |
| [grill-me](grill-me/) | 对计划或设计做持续追问式拷问，直到想清楚为止。开工前先把想法压测一遍时用。 |
| [grill-with-docs](grill-with-docs/) | 对计划或设计做持续追问式拷问，并在过程中产出文档（ADR 与词汇表）。 |
| [grilling](grilling/) | 就某个计划、决策或想法持续追问用户，直到达成共识。适用于用户想对自己的思路做压力测试，或出现任何 "grill"（拷问 / 追问）类触发措辞时。 |
| [handoff](handoff/) | 把当前对话压缩成一份交接文档，好让另一个代理接着干。 |
| [opennote-ingest](opennote-ingest/) | 把 Agent 生成的 Markdown 文档入库到本机 Opennote 笔记本。当用户说「入库」「存进我的笔记」「存进 Opennote」「把这些文档归档到笔记」「剪藏到 Opennote」时使用。默认投递到 Opennote 收件箱等用户确认，绝不改写或覆盖既有笔记。 |
| [product-brainstorming](product-brainstorming/) | 作为思维伙伴一起头脑风暴产品创意、探索问题空间、挑战假设。适用于：探索新机会、为产品问题构思解决方案、对想法做压力测试，或 PM 需要在收敛方向之前，与一位犀利的陪练把思路说出来。 |
| [prototype](prototype/) | 构建用完即弃的原型来回答设计问题。当用户想检验某个状态模型或逻辑是否靠谱，或想探索 UI 应该长什么样时使用。 |
| [pull_skills](pull_skills/) | 从远端拉取 skills 仓库最新内容，并把本机缺失的 skill 安装到本机 skills 目录（优先软链接，用户要求或系统不支持时才复制）。用于用户要求「拉取/同步 skills 到本机」「在新设备上装好 skills」或提到 `/pull_skills`（skill 名为 `pull-skills`）时。默认 origin master；仓库工作区有未提交改动时立即停止并告知用户，不做任何覆盖；本机有、仓库没有的 skill 一律不动。 |
| [push_skills](push_skills/) | 把本机 skills 目录中的 skill 同步进 skills 仓库（新增与更新都自动纳入），自动刷新 README.md 技能列表，提交并推送到远端（默认 origin master）。用于用户要求「把本机 skills 同步/推送上去」「推送到 GitHub」或提到 `/push_skills`（skill 名为 `push-skills`）时。支持：(1) 只处理含 SKILL.md 的 skill 目录，本机其它内容不关心；(2) 本机独有 skill 默认作为「新增」同步，本机更新过的 skill 默认先用 fetch 校验远端没有领先，然后自动覆盖仓库版本；(3) 远端领先或 fetch 失败时停下提示，不冒进；(4) 中文 Conventional Commits 提交；(5) 推送失败时保留本地提交并如实汇报；(6) README 简介保持全中文——缺中文时由 agent 译好写进 scripts/readme-i18n.json，绝不修改 skill 自己的 description；(7) 遵守 .skillignore 黑名单：名单内的 skill 不新增、不更新、不安装、不进 README，删除过的 skill 因此不会被重新上传。 |
| [research](research/) | 针对高可信度的一手来源调研问题，并将结论整理成仓库中的一个 Markdown 文件。当用户需要调研某个主题、收集文档或 API 相关事实，或希望把阅读查证这类跑腿工作交给后台代理完成时使用。 |
| [vertical-drama-storyboard](vertical-drama-storyboard/) | 把竖屏短剧剧本片段（如「3-1 日 内 恒远建筑-办公区/陈锋工位 出场人物：陈锋、银行客服（仅声音）」）转换成可直接拍摄的分镜脚本（大分镜／shot 列表），严格套用固定输出模板并遵守竖屏短剧镜头切换规则；也支持对单个 shot 做定向修改（如「shot5 改成给陈锋镜头」「shot6 改为中景」「改成 VO」）。用于用户发来短剧剧本片段要求「生成分镜／大分镜／分镜脚本」，或要求修改已有分镜镜头时。 |

<!-- SKILLS:END -->
