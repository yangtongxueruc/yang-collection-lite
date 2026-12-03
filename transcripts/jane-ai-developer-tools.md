## 为什么在 Jane Street 做 AI 工具这么难

**SECTION_NOTE**
- 讲者 John Crepezzi 在 Jane Street 的 AI Assistance 团队，此前在 GitHub 做了很久开发者工具
- 全公司用 OCaml：网页用 js_of_ocaml、Vim 插件用 Vcaml、FPGA 用 Hardcaml，连 monorepo 都存在 Mercurial 里
- 三重困难：模型本身不擅长 OCaml、自研工具链让外部工具很难接、67% 的同事用 Emacs
**END_SECTION_NOTE**

![标题页：「Jane Street 的 AI 开发工具」，讲者 John Crepezzi —— 隶属 AI Assistance 团队，目标是让公司从大模型里拿到最大价值。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide01.webp)

**[00:00 – 00:21]**
**EN:** [on-hold music] My name is John Crepezzi, and I work on a team at Jane Street called AI Assistance.
**中文：** 我叫 John Crepezzi，在 Jane Street 一个叫 AI Assistance 的团队工作。

**[00:21 – 00:32]**
**EN:** Our group roughly, uh, is there at Jane Street to try to maximize the value that Jane Street can get from large language models. And I've spent my entire career, uh, in dev tools. Before I worked at Jane Street, I was at GitHub for a long time, and then before that, I worked at a variety of other dev tools companies. And LLMs kind of present this really amazing opportunity in that they're so open-ended that we can build kind of anything that we can imagine.
**中文：** 我们团队存在的意义，大致就是让 Jane Street 从大模型里拿到尽可能多的价值。我整个职业生涯都在做开发者工具——来 Jane Street 之前在 GitHub 待了很久，再之前也在好几家开发者工具公司。大模型带来的机会很特别：它足够开放，我们几乎可以造任何能想象出来的东西。

**[00:32 – 00:45]**
**EN:** And it seems like right now, the only thing moving faster than the progress of the models is kind of our creativity around how to employ them. Uh, at Jane Street, though, we've made some choices that make adoption of off-the-shelf tooling a little bit more difficult than it is for other companies.
**中文：** 现在唯一比模型进步更快的东西，大概就是我们「怎么用它」的创造力。不过在 Jane Street，我们的一些选择让「直接用市面上现成工具」这件事，比别的公司要难一些。

![OCaml 的 logo：Jane Street 绝大部分开发都用 OCaml，这让直接套用现成工具变得困难。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide02.webp)

**[00:45 – 01:15]**
**EN:** And kind of the biggest reason that we have this problem is that we use OCaml as a development platform. For those not familiar with OCaml, it is a functional, very powerful language, but it's also incredibly obscure language. Uh, it was built in France, and its most common applications are in things like theorem proving or formal verification. It's also used to write programming languages. Um, we use OCaml kind of for everything at Jane Street.
**中文：** 最大的原因是：我们把 OCaml 当开发平台。不熟的人可能不知道，它是一门函数式、非常强大的语言，同时也冷门到离谱。它诞生在法国，最常见的用途是定理证明、形式化验证，也被用来写编程语言。而在 Jane Street，我们几乎什么都用它写。

**[01:15 – 01:56]**
**EN:** So just a couple quick examples. When we write web applications, of course, web applications have to be written in JavaScript. But instead, we write OCaml, and we use a library called js_of_ocaml that is essentially a OCaml bytecode-to-JavaScript transpiler. When we write plugins for Vim, those have to be written in Vim script. Uh, but we actually use a library called Vcaml, which again is a OCaml to Vim script transpiler. And, uh, even people at the company that are working on FPGA code, they're not writing Verilog, they're writing in an OCaml library called Hardcaml.
**中文：** 举几个例子。写网页当然得用 JavaScript，但我们写 OCaml，用一个叫 js_of_ocaml 的库——本质上是把 OCaml 字节码转译成 JavaScript。给 Vim 写插件得用 Vim script，我们用 Vcaml，同样是 OCaml 到 Vim script 的转译器。甚至做 FPGA 的同事也不写 Verilog，而是写一个叫 Hardcaml 的 OCaml 库。

![「公共模型与工具」：模型在 OCaml 上表现不佳；我们自己也把门槛抬高了 —— 需要支持自研工具与非主流选择、monorepo 难以搜索、常用编辑器里根本没有这些工具。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide03.webp)

**[01:56 – 02:19]**
**EN:** Uh, so why are the tools on the market available not good for working with OCaml? I think it kind of comes down to a few primary reasons. The first and the most important is that models themselves are just not very good at OCaml. And this isn't the fault of the AI labs. This is just kind of a by-product of the amount of data that exists for training. So it's-- there's a really good chance that the amount of OCaml code that we have inside of Jane Street is just more than, like, the total combined amount of OCaml code that there exists in the world, uh, outside of our walls.
**中文：** 那为什么市面上的工具对 OCaml 不好用？主要有几个原因。第一，也是最重要的：模型本身就不太擅长 OCaml。这不是 AI 实验室的锅，纯粹是训练数据量的问题——很可能我们 Jane Street 内部 OCaml 代码的总量，比全世界墙外所有 OCaml 代码加起来还多。

**[02:19 – 03:02]**
**EN:** The second is that we've made things really hard on ourselves. Partially as a by-product of working in OCaml, we've had to build our own build systems. We built our own distributed build environment. We even built our own code review system, which is called Iron. We develop all of our software on a giant monorepo application, and just for fun, instead of storing that monorepo in Git, we store it in Mercurial. [laughing]
**中文：** 第二，我们把事情搞得很复杂。一部分是 OCaml 的连带后果——我们得自己造构建系统，自己造分布式构建环境，甚至自己造了一套代码评审系统，叫 Iron。所有软件都开发在一个巨大的 monorepo 里，而且为了好玩，这个 monorepo 不用 Git 存，用 Mercurial。

**[03:02 – 03:26]**
**EN:** And, uh, s- at last count, sixty-seven percent of the firm uses Emacs instead of normal editors, maybe like VS Code. Uh, we do have people using VS Code, but Emacs is the most popular. And the last thing is we're dreamers. I mean, kind of everyone in this room hopefully is, is a dreamer in a way. Uh, and what I mean by this is we want the ability to kind of take LLMs and apply them to different parts of our development flow and light up different parts.
**中文：** 还有，最近一次统计，公司里 67% 的人用 Emacs，而不是「正常」的编辑器（比如 VS Code）。VS Code 也有人用，但最流行的是 Emacs。最后一条是：我们是做梦的人——希望这个屋子里的各位多少都是。我的意思是，我们想有能力把大模型接到开发流程的不同环节上，让各个环节都能被点亮。

![「我们的做法」三条腿：自研模型、自研编辑器集成（VS Code / Emacs / Neovim）、以及一套能可靠评估不同配置的能力。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide04.webp)

**[03:26 – 03:52]**
**EN:** So maybe we wanna use large language models to resolve merge conflicts or build better feature descriptions or figure out who reviewers for features should be. And we don't wanna be hampered by the boundaries between different systems when we do that. Over the next fifteen minutes, I'm gonna cover our approach to large language models at Jane Street, uh, particularly when it comes to developer tools. Um, I'm gonna talk about custom models that we're building and how we build them.
**中文：** 比如用大模型去解合并冲突、写更好的功能描述、或者判断某个改动该由谁来评审。做这些事的时候，我们不希望被系统之间的边界卡住。接下来十五分钟，我讲讲 Jane Street 在大模型上的做法，尤其是开发者工具这一块：我们自研的模型以及怎么把它训出来。

**[03:52 – 04:23]**
**EN:** I'm gonna talk about editor integrations. So these are the integrations into, uh, to VS Code, Emacs, and Neovim. And I will talk about, uh, the ability that we've built over time to evaluate models and figure out how to make them perform best. And I guess at first glance, it's not really obvious that training models at all is a good idea. I mean, it's a very expensive proposition. It takes a lot of time, and it can go wrong in a ton of different ways. Who here has trained a model before or tried to train something like a model? Maybe you took a foundation model and trained on top of it.
**中文：** 也会讲编辑器集成——VS Code、Emacs、Neovim 三个；以及我们慢慢建起来的「评估模型、找出它最佳配置」的能力。乍一看，「到底该不该自己训模型」并不显然：训模型非常贵、非常耗时间，而且有一万种翻车方式。在座有多少人训过模型，或者试过在基础模型上做微调？

## 先把任务定义清楚：从一句话到一份 diff

**SECTION_NOTE**
- 说服他们动手的是 Meta 的 CodeCompose 论文：为单一公司内部语言 Hack 专门微调，效果显著（Hack 本身还是用 OCaml 写的）
- 早期天真假设：把代码喂给现成模型，它就「认识我们的库」——不成立；必须让模型见到**与测试时同形**的样本
- 目标定义：给一句 prompt，产出可 apply、大概率能过类型检查、100 行以内的多文件 diff
**END_SECTION_NOTE**

**[04:23 – 04:56]**
**EN:** Cool. We were more convinced after we read this paper. This is a paper from Meta about a project called CodeCompose. And in this paper, they detail the results fine-tuning a model specifically for use with Hack. Uh, Hack is actually pretty similar to OCaml, uh, not in its, like, syntax or function, but really just in the fact that it's used primarily at one company and not really used much outside of that company, even though it's open source. So... Oh, actually, a fun fact, Hack is implemented in OCaml. So I think that's just, like, a total coincidence, but... [laughing]
**中文：** 我们是读了这篇论文之后才更坚定的：Meta 的 CodeCompose，讲的是为一个内部语言 Hack 专门微调模型的效果。Hack 和 OCaml 其实很像——不是说语法或功能，而是它基本只在一家公司内部使用，外面即便开源也没什么人用。哦对，有个好玩的事实：Hack 本身就是用 OCaml 实现的，纯属巧合吧。

**[04:56 – 05:09]**
**EN:** Uh, we were pretty naive early on. We read this paper, and we decided that it would be really cool if we could, uh, replicate the results. We thought we would just take a model off the shelf, we would show it a bunch of our code, and then we would get back a model that, uh, worked like the original model but knew about our libraries and idioms. It turns out that's just not how it works. Uh, it's not that easy.
**中文：** 早期我们挺天真的。读完论文就想复现结果：拿个现成模型，喂一堆我们的代码，然后指望得到「行为和原来一样、但懂我们库和写法」的模型。事实证明根本不是这么回事，没那么容易。

![「目标」：从一条 prompt 直接产出 diff，可跨多个文件，更容易被应用并通过类型检查，且控制在 100 行以内。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide05.webp)

**[05:09 – 05:35]**
**EN:** In order to get good outcomes, you have to have the model see a bunch of examples that are in the shape of the type of question that you want to ask the model. So we needed to first create a goal, a thing that we wanted the model to be able to do. And in our, in our world, the goal that we came up with was this: We wanted to be able to generate diffs given a prompt. So what that means is we wanted ed-- a, a user inside of an editor to be able to write a description of what they wanted to happen, and then have the model suggest a potentially multi-file diff.
**中文：** 想拿到好结果，你必须让模型看到**和你将来要问的问题同形**的样本。所以先得定义目标——我们定的是：给定一段 prompt，生成 diff。也就是说，用户在编辑器里描述自己想要什么，模型回一份可能跨多个文件的 diff。

**[05:35 – 05:51]**
**EN:** So maybe you wanna modify the test file, an .ml file, and an .mli, which is kind of like a header file. We wanted the diffs to apply cleanly, and we wanted them to have a good likelihood of type checking after they had been applied. And we were kinda targeting this range of up to one hundred lines as, uh, an i-ideal zone of what we thought LLMs would actually be capable of.
**中文：** 可能同时要改测试文件、`.ml` 实现文件，还有 `.mli`——相当于头文件。我们要求 diff 能干净地应用上去，并且应用之后大概率能通过类型检查；规模上我们定了一百行以内，这是我们判断当时 LLM 真能做到的理想区间。

![「上下文 + prompt + diff」：一条训练样本 = 模型可见的源文件 + 人类口吻的需求 + 完成它的 diff；关键是训练形态要贴合测试时的任务形态。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide06.webp)

**[05:51 – 06:28]**
**EN:** And in order for that to work, we needed to collect data, like I was talking about before. We needed data of the training shape that looked just like the test shape. And this is what that shape looks like for this task. You need to be able to collect a bunch of examples of what context the model would have had beforehand, and then some prompt of what you want the model to do, written hopefully in the same way that a human would write it, and then some diff that would accomplish that goal. So context, prompt, diff, and we need a bunch of these examples.
**中文：** 要做到这点就得收集数据——训练样本的形状必须和测试时一模一样。针对这个任务，形状是这样的：一堆「模型当时能看到的上下文」，加上一句「你想让它做什么」的 prompt（最好就是人类会写的那种说法），再加一份完成它的 diff。也就是：上下文、prompt、diff，而且要很多份。

## 训练数据不在 Feature 里：工作区快照

**SECTION_NOTE**
- Feature（≈PR）自带描述+diff，但描述是给人看的长文本，且动辄 500–1000 行，需要拆
- Commit 更小，但在 Jane Street 只是「回滚检查点」，没有描述、也不是孤立改动
- 解法：每 20 秒给工作站拍快照并记构建状态；green→red→green 是孤立改动，red→green 是修错，构建报错 + 修复 diff 就是「从错误里恢复」的训练数据
- 描述用 LLM 写长版，再逐步压到人类水平（幻灯片用「三只小猪」演示压缩）
**END_SECTION_NOTE**

**[06:28 – 06:54]**
**EN:** So how do we get these? How do we get these training examples? Kind of the first place to look is Features. Features is, I mentioned a code review system that we built internally. This is what it looks like. It's called Iron. Uh, Features are very similar to pull requests. I think you can just, you know, swap that term in your head. And Features at first glance have exactly the data we want. On the Description tab, they have a human-written description of a change, and on the Diff tab, they have the code that accomplishes the goal of the developer.
**中文：** 这些样本从哪来？第一反应是看 Feature。Feature 就是我刚说的自研代码评审系统（叫 Iron）里的东西，长得非常像 PR——你脑子里直接换成 PR 就行。乍看之下 Feature 里有我们要的全部数据：Description 页有人写的改动描述，Diff 页有实现目标的代码。

![「能不能用 feature？」：feature 天生自带「人类写的描述 + diff」，但描述和编辑器 prompt 不是一回事，大 feature 还得先拆成小组件才能进训练。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide07.webp)

**[06:54 – 07:19]**
**EN:** But on closer look, they're not exactly what you want, right? The way that you write a feature description or a pull request description is really very different from what you might wanna say inside of an editor. So you're not writing multiple paragraphs in the editor. You're just saying something like, "Fix that error that's happening right now," and that's just not how we write feature descriptions. Another problem with these features or pull requests is that they're really large, right? Often it's, uh, a feature is five hundred lines or a thousand lines. So in order to use it as training data, we would need to have an automated way to pull features apart into individual smaller components that we could train on.
**中文：** 但仔细看就不对了。你写 Feature 描述（或 PR 描述）的方式，和你在编辑器里想说的话差别很大——在编辑器里没人写好几段，只会说「把这个报错修一下」；而 Feature 描述根本不是这么写的。另一个问题是它们太大了，一个 Feature 常常五百行、上千行。要拿它当训练数据，我们得先有办法把 Feature 自动拆成更小的组件。

**[07:19 – 08:08]**
**EN:** So we need smaller things than features. What are those? Well, maybe commits. Commits are smaller chunks than features. Uh, this is what a typical commit log looks like at Jane Street. So this is not like a git shortlog. This is literally just, like, an actual... I want you to look at this as an actual Git log. And where it says Summary Z, that's my commit message. We don't really use commits the same way that the rest of the world uses them. So we use commits mostly as checkpoints between different parts, parts of a development cycle that you might wanna revert back to. Commits don't have a description, and they also have the same problem in that they're not isolated changes. They're, they're a collection of changes.
**中文：** 那就需要比 Feature 更小的东西。是什么？可能是 commit——它比 Feature 小。这是我们这儿典型的 commit log 长这样：不是 git shortlog，就是一条条原始记录，「Summary Z」那句就是我的 commit message。我们其实不怎么按外面那套方式用 commit：在我们这儿，commit 主要是开发周期里不同阶段之间的**检查点**，方便回滚。commit 没有描述，而且同样不是孤立改动——它是一堆改动的集合。

**[08:08 – 08:35]**
**EN:** What we actually ended up with was a approach called workspace snapshotting. And the way that that works is we take snapshots of developer workstations throughout the workday. So you can think like every twenty seconds, we just take a snapshot of what the developer's doing. And as we take the snapshots, we also take snapshots of the build status. So as the build that's running on the box, we can see what the error is or whether the build is green. And we can kinda notice these little patterns. If you have a green to red to green, that often corresponds to a place where a developer has made an isolated change, right?
**中文：** 最后我们做的方式叫「工作区快照」（workspace snapshotting）：在整个工作日里不断给开发者的工作站拍快照，可以理解成每二十秒拍一张，记录他当时在做什么。拍快照的同时也记录构建状态——机器上跑着构建，所以我们能看到报错内容，或者构建是不是绿的。于是就能看出一些模式：如果是「绿→红→绿」，往往对应开发者完成了一次**孤立改动**。

![「工作区快照」：绿→红→绿可标记一次孤立改动，红→绿可标记一次修复；构建报错与修复 diff 本身就是「从错误中恢复」的免费训练数据。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide08.webp)

**[08:35 – 08:57]**
**EN:** You start writing some code, you break the build, and then you get it back to green, and that's how you make a change. Maybe this one, the red to green, this is a place where the developer encountered an error, whether that's a type error or a compilation error, and then they fixed it. So if we capture the build error at the red state and then the diff from red to green, we can use that as training data to help the model be able to recover from mistakes.
**中文：** 你开始写代码、把构建弄红，再把它修回绿——这就是一次改动的全过程。而「红→绿」这一段，说明开发者遇到了错误（类型错误也好、编译错误也好），然后修好了。所以我们把红色状态下的构建报错，加上从红到绿的 diff，一起收下来，就是教模型「从错误里恢复」的训练数据。

![「三只小猪」的六段递进摘要：从完整故事一路压到「砖头赢了」，示意用 LLM 起草详细变更描述、再压缩到人类书写长度。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide09.webp)

**[08:57 – 09:25]**
**EN:** The next thing we need is a description, and the way that we did that, we just used a large language model. So we had a large language model write a really detailed description of a change in, in as much words as it possibly could, and then we just kept filtering it down until it was something that was around the right level of what a human would write.
**中文：** 接下来需要「描述」。我们的做法很直接：让大模型先尽可能详细地写一份改动描述，然后不断压缩、过滤，直到长度和表达都接近人类会写的水准。

## 描述、好代码，与 RL 的靶子

**SECTION_NOTE**
- 监督数据只是一半，另一半是 RL：让模型对齐「人类认为的好代码」
- 好代码三级标准：能过 parser → 能过类型检查 → 能编译并通过测试（金标准）
- 金标准可直接判定，所以 RL 可以建立在「可验证任务」上
**END_SECTION_NOTE**

**[09:25 – 09:45]**
**EN:** So now we have this training data, and training data is kind of only half the picture of training a model. So you, you have the, the supervised training data, and then you need to do the second part, which is the reinforcement learning. This is really where models get a lot of their power, right? We, we align the model's ability to what humans think is actually good code. So what is good code? I guess on the surface, good code is, I mean, it's, it's code. It has to parse as code, meaning if a piece of code doesn't go through the OCaml parser and come out with a green status, that is, that is not good code [chuckles] I would say by most definitions.
**中文：** 训练数据到手，但这只是训练的一半。一半是监督数据，另一半是强化学习——模型的能力很大程度上来自这里：把模型的行为对齐到「人类认为的好代码」。那什么叫好代码？表面上，它首先是代码：得能过 parser。一段代码如果过不了 OCaml 的解析器，按大多数定义来说就不算好代码。

**[09:45 – 10:14]**
**EN:** Uh, good code in OCaml, because it's statically typed, is code that type checks. So we wanna have good code be code that when it is applied on top of a, a base revision, can go through the type checker, and the type checker agrees that the code is valid. And of course, the, the gold standard is that good code is code that compiles and passes tests. So ideally, in, during the reinforcement learning phase of a model, you could give the model a bunch of tasks that are, like, verifiable. We have the model perform some, some edit, and then we check whether or not it actually passes the test when applied to the code.
**中文：** 第二级：OCaml 是静态类型语言，所以好代码还得能过类型检查——把改动应用到某个基线版本上，类型检查器认可它是合法的。第三级是金标准：能编译、并且通过测试。所以在 RL 阶段，理想情况是给模型一堆**可验证**的任务：让它做一次编辑，然后检查应用之后测试到底过不过。

## 同一个装置两用：CES 既训练也评估

**SECTION_NOTE**
- Code Evaluation Service（CES）：预先热好一个绿色构建，工人不停把 diff 应用上去，把红/绿结果回传给奖励函数，然后 reset
- 连续用几个月，模型就被对齐到「写能编译、能过测试的代码」
- 关键洞察：同一套装置留出一部分 RL 数据，就是评估装置
**END_SECTION_NOTE**

![「什么是好代码」：能解析为合法代码 → 通过类型检查 → 编译并通过测试；强化学习正好可以对着这些可验证信号打分。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide10.webp)

![「代码评估工作流」：预热好的构建接收 diff → 等状态稳定 → 把构建状态回传给 reward function → RESET，等下一个 diff。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide11.webp)

**[10:34 – 11:00]**
**EN:** So we did that. Uh, we've done this as part of our, our training cycle, and we built this thing that is called, uh, CES. It's the Code Evaluation Service. You can think of it kinda like a build service, except with a slight modification to make it much faster, and that's that first we pre-warm a build. It sits at a, a revision and is green, and then we have these workers that all day just take diffs from the model, they apply them, and then we determine whether the build status turns red or green, and then we report that error or, or success back up to the reward function.
**中文：** 我们真做了，也接进了训练循环，这个东西叫 CES——Code Evaluation Service。可以把它理解成构建服务，但做了一点改动让它快得多：先预热一个构建，让它停在某个修订上、状态是绿的；然后一群 worker 一天到晚把模型产出的 diff 应用上去，看构建变成红还是绿，再把失败或成功回传给奖励函数。

**[11:00 – 11:19]**
**EN:** And through continued use of this service over the course of, like, months, we're able to better align the model to write code that actually does compile and pass tests. It turns out this exact same setup is the one that you would want for evaluation. So if you just hold out some of the RL data, you can also use it to evaluate model's ability to write code.
**中文：** 这么连着跑几个月，模型就被对齐得越来越会写「真能编译、真能过测试」的代码。有意思的是，同一套装置恰好就是评估需要的装置——只要留出一部分 RL 数据不用，就能拿它评估模型写代码的能力。

**[11:19 – 11:28]**
**EN:** Kinda looks like this. You give the model a problem, you let it write some code, and then you evaluate whether or not the code that it writes actually works.
**中文：** 大致是这样：给模型一个问题，让它写代码，然后评估它写的东西到底能不能用。

## 「我明天再做」：训练会以最搞笑的方式失败

**SECTION_NOTE**
- 他们训过一个代码评审模型，投入几个月，第一次上生产时模型回了句「嗯，我明天再做」
- 原因不神秘：训练语料全是人类示例，而人类确实会说「我明天再弄」
- 所以有意义的评估是底线——否则时间与钱都打水漂
- 但模型最终的真考题是：人用不用
**END_SECTION_NOTE**

![「熟能生巧」：留出一部分 RL 数据做评估 —— 给模型一道题，让它写代码，再看代码能否通过测试。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide12.webp)

**[11:28 – 12:13]**
**EN:** And training is hard, and it can have kind of, uh, catastrophic but hilarious results. So at, at one point, we were training a code review model, and this is a totally separate model, but the idea was we wanna be able to give some code to this model and have it do a first pass of code review just like a human would do to try to save some of the toil of, of code review. We trained this model, we put a bunch of data into it, we worked on it for months, we were real excited, and we put our first code in for, uh, for code review through the automated agent. It spun for a bit, and it came back with something along the lines of, "Mm, I'll do it tomorrow."
**中文：** 训练很难，而且会以灾难性但非常好笑的方式失败。有段时间我们在训一个代码评审模型——完全是另一个模型——想法是把代码丢给它，让它像人一样做第一轮评审，省掉一些评审的苦活。我们训了很久、灌了很多数据、干了几个月，特别兴奋，然后把第一段代码交给这个自动 agent 去评审。它转了一会儿，回来一句：「嗯，我明天再做吧。」

**[12:13 – 12:32]**
**EN:** And [laughs] like, of course, it did that because it's trained on a bunch of human examples, and humans write things like, "I'll do things tomo- or I'll do this tomorrow." Uh, so it's, it's, you know, not very surprising. So having evaluations that are meaningful is kind of a cornerstone of making sure that models don't go off the rails like this, and you don't waste a bunch of your time and money. In the end though, the real test of models is whether or not they work for humans. So I'm gonna talk a little bit about the editor integrations that we've built to expose these models to developers at Jane Street.
**中文：** 当然会这样——它是在一堆人类示例上训出来的，而人类真的会写「我明天再弄」。所以一点也不奇怪。也正因如此，**有意义的评估**是防止模型这样跑偏、防止你白烧时间和钱的基石。不过说到底，模型的终考是：人到底用不用。接下来讲讲我们为了让 Jane Street 的开发者用上这些模型而做的编辑器集成。

## AIDE：把智能集中在一处，编辑器只留薄薄一层

**SECTION_NOTE**
- 三条原则：不要为三个编辑器写三遍（上下文构建、prompt 策略只写一次）、保持灵活（可换模型/换策略）、能收指标（延迟、diff 应用率）
- 架构：LLM ↔ AIDE（sidecar，跑在开发者机器上，管 prompt/上下文/构建状态）↔ 每个编辑器的极薄适配层
- 好处：改 AIDE 只需重启服务，不必求人重启编辑器
**END_SECTION_NOTE**

**[12:32 – 12:54]**
**EN:** Kind of when we were starting building these integrations, we had three ideas in mind. The first idea was, wow, we support three editors. We have Neovim, VS Code, and Emacs, and we really don't wanna write the same thing three times. So ideally, we don't wanna write all the same context building strategies and all of the same prompting strategies. We wanna just write it once.
**中文：** 开始做集成时我们有三个想法。第一：我们要支持三个编辑器——Neovim、VS Code、Emacs，而绝不想把同样的东西写三遍。也就是说，上下文怎么拼、prompt 怎么构造，这些策略只想写一次。

![「编辑器设计原则」：不要为同一件事重复造三遍，同时保留随时换模型、换 prompt 策略的灵活性。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide13.webp)

**[12:54 – 13:18]**
**EN:** The second is that we wanted to maintain flexibility, so we had a model that we were using at the time, uh, that was not a fine-tuned model. We were pretty convinced that a fine-tuned model was in our future. We wanted the ability to do things like swap the model or swap the prompting strategy out. And last, we wanted to be able to collect metrics. So in a developer, uh, in their, in their editor, developers care about latency, and they care about whether or not the diffs actually apply. So we wanted to get kind of on-the-ground, real experience of whether or not the diffs really were meaningful for people.
**中文：** 第二：保持灵活。当时用的还不是微调模型，但我们相信微调模型是未来，所以希望能随时换模型、换 prompt 策略。第三：能收指标。开发者在编辑器里最在意延迟，以及 diff 到底能不能应用成功——我们想拿到一线真实反馈，确认 diff 对人真有用。

![「AIDE 架构」：LLM 连到开发者机器上的 AIDE，AIDE 再连到 Emacs / Neovim / VS Code 各自的薄适配层。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide14.webp)

**[13:18 – 13:51]**
**EN:** This is the simplified version of the architecture that we settled on for this service, the AI development environment. Essentially, you have LLMs on one side, and then AIDE handles all of the, uh, ability to construct prompts and to construct context and to see the build status, and then we are able to just write these really thin lo- layers on top of AIDE, uh, for each of the individual editors.
**中文：** 这是我们最终定下的简化架构：AI 开发环境（AIDE）。一边是大模型，AIDE 负责拼 prompt、拼上下文、读取构建状态；然后我们在 AIDE 之上，给每个编辑器写一层薄到几乎只是一层壳的适配。

**[13:51 – 14:16]**
**EN:** And what's really neat about this is that Aid sits as a sidecar application on the developer's machine, which means that we w- when, when we wanna make changes to AIDE, we don't have to make changes to the individual editors and hope that people restart their editors. We can just restart the AIDE service on all of the boxes. So we restart AIDE, and then everyone gets the most recent copy.
**中文：** 很妙的一点是：AIDE 以 sidecar 的形式跑在开发者本机上。这意味着要改 AIDE 时，我们不需要动各个编辑器的插件、也不用祈祷大家会去重启编辑器——只要把所有机器上的 AIDE 服务重启一遍，所有人就都拿到最新版本。

## 同一个内核，两种编辑器形态

**SECTION_NOTE**
- VS Code：侧栏形态，像 Copilot，但返回多文件 diff，可视化排版
- Emacs：不改变习惯——把 AIDE 做成 markdown buffer，文本里可自由移动、复制，用快捷键在底部追加内容，`C-c C-v` 应用、`C-c C-u` 回滚
- 可插拔：换模型、改上下文、加编辑器、加领域工具；还能 50/50 分流做 A/B，比接受率
**END_SECTION_NOTE**

![「VS Code 里的 AIDE」：一次 fibonacci 请求返回跨文件 diff —— file.ml 里的 OCaml 函数与 expect test，加上 file.mli 的接口声明。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide15.webp)

**[14:16 – 14:27]**
**EN:** Uh, this is an example of AIDE working inside of VS Code. So this is the sidebar in VS Code, very similar to something like Copilot, except this thing allows you to, uh, ask for it and get back multi-file diffs. Uh, and you can see it kinda looks like what you'd expect in VS Code. It's, it's, you know, a visual interface that lays things out really nicely.
**中文：** 这是 AIDE 在 VS Code 里的样子：侧边栏，非常像 Copilot，区别是它能返回跨多个文件的 diff。看起来就是你在 VS Code 里期待的那种视觉化界面，排版很舒服。

![「Emacs 里的 AIDE」：请求与 diff 都摊在一个 Markdown buffer 里，文本可正常浏览复制，再用快捷键应用或回滚。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide16.webp)

**[14:27 – 14:44]**
**EN:** This is what we built in Emacs though. So in Emacs, developers are used to working in text buffers. They move around files. They wanna be able to copy things the normal way that they copy things. So we actually built the AIDE experience in Emacs into a markdown buffer. So users can move around inside this markdown buffer, they can ask questions, and then there are key binds that essentially append extra content to the bottom of the markdown buffer.
**中文：** 而 Emacs 里我们做的是另一套。Emacs 用户习惯在文本 buffer 里工作、在文件间移动，用自己惯用的方式复制粘贴。所以我们把 AIDE 做成了一个 markdown buffer：用户在这个 buffer 里自由移动、提问，再用快捷键把新内容追加到 buffer 底部。

![「AIDE 的可插拔性」：可换模型、可改上下文构建、可接新编辑器与领域工具；这些工具一次接入，所有编辑器都能用。](https://yangtongxueruc.github.io/yang-collection/ep/jane-ai-developer-tools/slides/slide17.webp)

**[14:44 – 15:08]**
**EN:** AIDE's architecture lets us plug various pieces in and out, like I mentioned. Uh, so we can swap in new models. We can, uh, make changes to the context building. We can add support for new editors, which I think probably sounds far-fetched, but we're-- this is something we're actually just doing right now. Uh, and we can even add domain-specific tools. So different areas of the company can supply tools that are available inside of the editors, and they kind of end up in all the editors without having to write individual integrations.
**中文：** 这套架构让各种部件都能插拔：换新模型、改上下文构建方式、接入新编辑器——听起来有点远，但我们眼下就正在做；甚至能加领域专用工具。公司不同部门提供的工具可以直接出现在编辑器里，而且**在所有编辑器里都能用**，不需要各写一份集成。

**[15:08 – 15:38]**
**EN:** AIDE also allows us to A/B test different approaches, so we can do something like send fifty percent of the company to one model and fifty percent to another and then determine which one gets the higher acceptance rate. AIDE is kind of a, an investment that pays off over time. Every time something changes in large language models, we're able to change it in one place downstream of the editors and then have it available everywhere.
**中文：** AIDE 还让我们能做 A/B：比如把公司一半人分到一个模型、另一半分到另一个模型，看哪个接受率更高。AIDE 是一笔随时间回报的投资：大模型这边每有什么变化，我们只在编辑器下游的那一处改动，就能让所有地方都生效。

## 收尾：AIDE 是随时间回报的投资

**SECTION_NOTE**
- 变化发生得很频繁，所以要随时准备好
- 同一套思路正在复用到 RAG、大规模多 agent 工作流、推理模型
- 不变的三件事：保持可插拔、打好地基、让公司其他人往上加领域工具
**END_SECTION_NOTE**

**[15:38 – 16:12]**
**EN:** And things change, like, really often, and we need to be ready, uh, when things change. What I, what I've had time to show you today is only a small portion of what my team is doing. Uh, we've got a lot of other things going on, so we're finding new ways to apply RAG inside of the editors. We're applying similar approaches to what you've seen here to large scale, uh, multi-agent workflows. We are working with reasoning models more and more. But the approach is the same through all of these. We keep things pluggable. We lay a strong foundation to build on top of, and we build the ways for the rest of the company to add to our experience by adding more domain-specific tooling on top of it.
**中文：** 这个领域变得非常频繁，我们必须随时准备好。今天展示的只是我团队在做的一小部分：我们还在摸索把 RAG 用进编辑器、把这套方法用到大规模多 agent 工作流上，也越来越多地用推理模型。但所有这些东西的方法是一致的——保持可插拔、打好能往上盖的地基、并且给公司其他人留出「往上加领域工具」的路。

**[16:12 – 16:30]**
**EN:** Uh, if you think what I've said is interesting and you wanna talk more about this, I would love to hear from you. You can just find me outside, and thank you for your time. [upbeat music]
**中文：** 如果你觉得这些有意思、想再聊聊，我很乐意听——散会后在外面就能找到我。谢谢大家的时间。