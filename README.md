# 🧭 顶刊开题与论文骨架蓝图 Skill (`survey-driven-paper-blueprint`)

> **写给研一零论文同学的“防走弯路”科研导航 Skill**：  
> 不管你从来没写过论文，还是已经跑了一堆零散实验却拼不成故事——这套 Skill 会像“逐站闯关”一样，手把手带你 **先从 2 篇顶刊综述里找真空白 → 拆透 2 篇顶刊标杆定期刊与页数 → 画出公平客观的 Table I → 设计有据可查的创新机制 → 列出可证伪的实验检验表**，最后再动笔写论文、跑代码！

[![Version](https://img.shields.io/badge/Version-2.0.0-blue)](#)
[![Beginner Friendly](https://img.shields.io/badge/研一零基础-友好-brightgreen)](#给研一零论文同学的-1-分钟看懂指南)
[![Zero API](https://img.shields.io/badge/依赖-零第三方_API-orange)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

---

## 🎓 给研一零论文同学的 1 分钟看懂指南

如果你**一篇论文都没写过**，看到“顶刊、创新点、实验设计、对比表”头就大，别慌！你只需要明白下面这 **1 句大实话**：

> **一篇能中国际顶刊（中科院一二区 / CCF A·B）的论文，不是靠你拍脑袋想出一个“神仙算法”然后疯狂跑分，而是靠一条严丝合缝的“证据链”：**
> 1. **问题不是你瞎编的** → 从 **2 篇最近 3 年正式发表的权威综述**里，直接找出领域公认还没解决的空白；
> 2. **写法和体量不靠猜** → 找 **2 篇跟你最像的最新顶刊论文**，数清楚它们写几页、分几节、引多少文献、怎么画表、发在哪个期刊——你就直接有了**目标期刊、页数预算和写作模板**；
> 3. **打谁、怎么打清清楚楚** → 挑出这个目标期刊和同领域里最接近的 4–6 篇对比文章，做一张客观公平的 **Table I**，一眼看出别人做到了哪、缺了哪两块；
> 4. **细节照着前人精准改** → 在缺的那 1–2 个点上，先写清“具体哪篇论文是怎么做的”，再针对你的新场景动手改规则；
> 5. **实验先定“怎么验真假”再动手** → 不拍胸脯吹牛“我的方法一定赢”，而是先写清哪些用真实数据、哪些用仿真、有哪些参数、**怎么检验你的创新点到底存不存在**。

**这套 Skill 干的事，就是把上面这 5 件事拆成 7 个清晰的小站（Station 1 → Station 7）。**  
每进一站，AI 只带你做完这一站、给你人话讲明白，**你点头验收通过后才进入下一站**，绝不一口气甩给你几千字黑话！

---

## 🗺️ 七站闯关全景图（一图看懂整个流程）

```mermaid
flowchart TD
    S0["🟢 零门槛入口<br/>回复数字 1/2/3/4，告诉我你现在卡在哪"]
    S1["📍 第 1 站｜双综述定空白<br/>选 2 篇已发表顶刊/顶会综述<br/>用人话四段式写清“别人缺什么、我们怎么接”"]
    S2["📍 第 2 站｜定方向与 3 个核心关键词<br/>锁定精确研究领域 + 3 大关键词 K1–K3<br/>立下红线：主打什么、坚决不碰什么"]
    S3["📍 第 3 站｜拆 2 篇标杆定期刊与骨架<br/>精读 2 篇最像的顶刊 PDF<br/>抄作业：目标期刊、页数、章节结构、同刊近作"]
    S4["📍 第 4 站｜画一张审稿人不骂的 Table I<br/>核对作者删掉同团队旧作<br/>用公认客观维度 + ✅/◐/❌ 公平对比"]
    S5["📍 第 5 站｜细化创新机制（怎么改才够硬）<br/>拆成：分配规则 + 激励规则 + 框架支撑<br/>每句“以前怎么做”必须拿出真实论文与年份"]
    S6["📍 第 6 站｜规划可证伪实验（不提前打包票）<br/>切分真实数据 vs 受控仿真、列全属性和函数<br/>写死“怎么测才算有效/失效”+ 并行耗时预估"]
    S7["📍 第 7 站｜全部拍板冻结，一键出包<br/>输出《冻结总蓝图》+《写稿指令包》+《并行实验规格书》"]

    S0 --> S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
```

---

## ❌ 没用这个 Skill 容易踩的 5 个坑 vs ✅ 用了之后的效果

| 研一最容易踩的坑 | 用了 `survey-driven-paper-blueprint` 之后 |
|---|---|
| 看了 50 篇论文还是不知道自己到底要解决什么问题 | **第 1 站**直接用 **2 篇权威综述**把研究空白钉死，引言顺理成章 |
| 不知道该投哪个期刊、写几页、引多少篇文献 | **第 3 站**直接拆透 **2 篇标杆顶刊 PDF**，目标期刊、页数、章节骨架一次拿齐 |
| Table I 列名全是自己编的小技巧，对手全打 ❌，被审稿人骂不客观 | **第 4 站**强制**同团队去重 + 客观公认大维度 + `✅/◐/❌` 事实短注** |
| 把“链下算链上验”这种常见工程做法当成核心创新点硬吹 | **第 5 站**严格区分**核心机制创新**与**系统框架贡献**，每条对比绑定真实论文 |
| 实验还没跑就吹“一定存在甜蜜区/一定更优”，结果跑不出来全线崩盘 | **第 6 站**把每个猜想都写成**可证伪检验矩阵（H1–Hk）**，有就画效果，没有就报科学边界 |

> 👉 **强烈建议新手直接点开看一份完整手把手案例**：[`examples/example-walkthrough.md`](./examples/example-walkthrough.md)（用大白话展示从 0 到 1 每一站长什么样！）

---

## 📂 仓库目录一览（参考 `SCI-Skills` 渐进披露结构设计）

```text
survey-driven-paper-blueprint/
├── README.md                          # 👈 你正在看的超清晰中文阅读指南
├── SKILL.md                           # 🧠 Agent 核心主控指令（含新手欢迎语、4选1入口、7站门禁、7条铁律）
├── manifest.yaml                      # 📦 标准 Skill 清单元数据（名称、版本、7站索引、零API声明）
├── workflows/
│   └── seven-stages.md                # 📋 第1站到第7站的逐站操作手册与验收标准
├── templates/                         # 📝 4套开箱即用标准模板（AI按需加载，不占多余上下文）
│   ├── survey-anchoring.md            #    模板1：双综述人话四段式锚定模板
│   ├── benchmark-audit.md             #    模板2：双标杆顶刊深度审计表
│   ├── objective-table1.md            #    模板3：去重客观 ✅/◐/❌ Table I 模板
│   └── falsifiable-exp-plan.md        #    模板4：全属性仿真 + 可证伪检验矩阵模板
├── references/
│   └── research-rules.md              # 🛡️ 科研定位防跑偏红线 + 多工具协作分工规范
├── examples/
│   └── example-walkthrough.md         # 🎓 研一零论文手把手示范（含“差写法 vs 好写法”对比）
├── LICENSE                            # MIT 开源协议
└── .gitignore
```

---

## 🚀 30 秒安装与上手（支持 Antigravity / Codex / Cursor / Claude Code）

### 方法一：命令行一键全局安装（最推荐，所有未来论文都能自动调用）

**Windows（PowerShell）**：
```powershell
git clone https://github.com/Yyyzk123/survey-driven-paper-blueprint.git "$env:USERPROFILE\.agents\skills\survey-driven-paper-blueprint"
```

**macOS / Linux**：
```bash
git clone https://github.com/Yyyzk123/survey-driven-paper-blueprint.git ~/.agents/skills/survey-driven-paper-blueprint
```

### 方法二：下载 ZIP 压缩包手动放入（不懂 git 的同学用这个）
1. 在本页面右上角点击绿色按钮 **`<> Code` → `Download ZIP`**；
2. 解压后把文件夹重命名为 `survey-driven-paper-blueprint`；
3. 复制到你的 `C:\Users\<你的用户名>\.agents\skills\`（或者某个论文项目的 `.agents/skills/`）目录下即可。

### 装好后怎么启动？
打开你的 AI 编程/科研助手（Antigravity / Codex / Cursor），在新对话里直接发一句大白话：

> **“启用 `survey-driven-paper-blueprint`，帮我从零搭一篇论文的骨架和机制蓝图。”**

AI 会立刻给你发一个 **4 选 1 数字菜单**，你只需要回复 `1 / 2 / 3 / 4`，不需要懂任何科研术语，跟着它一站一站闯关就行！

---

## 📄 开源协议

基于 [MIT License](./LICENSE) 开源。欢迎研一/研二同学直接 Fork 改造成自己学科专属的开题导航 Skill！
