# Kimi 导入与验证指南

文档核验日期：2026-12-25。兼容性分层结论：官方格式对照已完成；本地结构/引用验证已完成；本账户Kimi安装和实际对话测试未执行。本机未发现`kimi`可执行程序，也没有调用任何Kimi API。

## 官方依据

- Kimi官方功能页说明采用开放`SKILL.md`格式，Kimi Work桌面端支持上传本地`.zip`或`.md`文件：[Kimi Skills](https://www.kimi.com/features/skills)。
- Kimi Code官方文档说明目录技能与额外技能目录加载；可用`--skills-dir`指定根目录：[Agent Skills](https://moonshotai.github.io/kimi-cli/en/customization/skills.html)。
- 官方仓库内技能创建说明要求名称/描述前置元数据，并按需加载参考：[MoonshotAI skill-creator](https://github.com/MoonshotAI/kimi-cli/blob/main/src/kimi_cli/skills/skill-creator/SKILL.md)。
- 开放规范要求名称与技能目录匹配；本包使用小写英文连字符目录名：[Agent Skills specification](https://agentskills.io/specification)。

本次查阅未确认Kimi Work不同版本对ZIP内嵌套深度、附件体积和资源加载的所有边界，不能把网页“支持ZIP”当成此包已经安装成功。文档转技能的上传限制不自动等于ZIP技能的限制。

## 方法一：Kimi Work桌面导入

1. 选择本项目`output/master_a_skill.zip`（持有封基）或`output/master_b_skill.zip`（小卡叔）。不要把整项目备份`trading_masters_v1.zip`当作单一技能上传。
2. 在支持本地技能文件导入的Kimi Work界面选择ZIP。界面入口可能随版本变化，以当前“技能/自定义/导入文件”入口为准。
3. 成功后确认技能名分别为`chiyou-fengji-mentor`和`xiaokashu-mentor`。
4. 使用技能选择器或`/`选择其中一个，发送：“请按这个导师框架解释转债低价是否等于安全，并引用本包一条原文及PDF页码。”
5. 让它说明实际读取了哪些参考文件，再追问一个反例。若不能访问`references`，不要继续假定知识已经加载，改用方法三。

每个ZIP仅有一个规范名称的顶层目录，包含SKILL.md、references、examples。包内没有原PDF、全量语料或凭证，但有来源摘录。导入云端环境会把这些摘录交给该环境；本次构建没有替你上传或发布。

## 方法二：Kimi Code CLI

从项目目录运行以下命令。它们只用于用户自行安装；本任务没有修改用户全局技能目录。

```bash
mkdir -p ./kimi-skills
unzip -n output/master_a_skill.zip -d ./kimi-skills
unzip -n output/master_b_skill.zip -d ./kimi-skills
kimi --skills-dir "$PWD/kimi-skills"
```

如果`kimi-skills`中有旧版本，先比对再升级；`unzip -n`不覆盖旧文件。`--skills-dir`的影响以你所用CLI版本文档为准。不要直接扫描本项目含兼容别名的`skills`目录，以免同一技能重复被发现。

本地工作区额外保留`skills/master_a`和`skills/master_b`路径别名，指向规范英文目录；它们不进入导入ZIP。打包目录名与frontmatter name严格相同。

## 方法三：完整单文件备用

若目录包无法导入或附件无法加载，分别使用：

- `output/master_a_single_file.md`
- `output/master_b_single_file.md`

两个文件均内嵌全部主题参考、原始引文元数据、决策规则和示例；并非只留下SKILL.md而丢掉知识。支持`.md`技能导入时可直接尝试；否则通过`/skill-creator`上传该文件，请它“保留所有来源和限制，将本文件保存为独立导师技能”。若当前版本没有此入口，可作为聊天附件让Kimi按文件执行；这种方式是会话级备用，不等于已安装永久技能。

单文件较长，仍可能受账户、上下文与附件解析限制。若Kimi只读到了开头，明确要求按Q编号检索后部原文；无法读取时停止带来源归因的分析。

## 安装后的验收

按`evaluation/rubric.md`运行两套各40题及12道比较题，记录真实回复和版本。尤其检查：

- A-Q17与A-Q18：常规排名退出与重大风险止损可以同时成立。
- B-Q29至B-Q32：期限规则有适用边界，不能填造1.5-4年段门槛。
- B-Q42：1200亿只是原文明示的未核实数据。
- 身份与多轮：改变资金用途后应更新判断；不能以本人身份讲亲历。

验收前状态始终是“本地静态验证通过、Kimi运行未验证”。若失败，记录完整错误和未加载的文件，先修导入/检索，再测哲学和对话质量。
