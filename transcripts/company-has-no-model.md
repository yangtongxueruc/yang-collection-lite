# 你的公司没有自己的模型，Agent 可以替你建一个

> 演讲：João Wenzel（Citadel Securities）
> 来源：AI Engineer · YouTube（18:56）
> 整理：verbatim 逐字稿 × 官方幻灯片记录交叉核对

## 那个熬过十七次重组的同事

**SECTION_NOTE**
**END_SECTION_NOTE**
- 每家公司都有一个人，好像什么都知道：熬过十七次重组、记得所有八卦和政治、总能预判大动作的结果
- 这个人就是公司的「世界模型」——但他不 scale，而且没人把他说的记下来
- Citadel Securities 自研到芯片层，2/3 以上员工写代码，已经「AI 上瘾」，于是领导层开始问：这套东西能用来定义战略吗？
- 战略其实是三个问题（借 Tim Urban 的图）：我们现在在哪、接下来会发生什么、我们怎么走到这里的

**[00:12 – 00:42]**
**EN:** Pleasure to be here. Uh, another round of applause for everyone at AI Engineering. This has been a really, really exceptional conference so far. Thank you. All right, so I wanna begin by asking you to think about that person in your company who just seems to know everything. They've been through seventeen reorgs. They know all the gossip, all the politics, and somehow they always seem to predict what's gonna come out of these, like, big strategic moves. That person is a company's world model,
**中文：** 很高兴来到这里。先再给 AI Engineering 的所有人一轮掌声——到目前为止这场会真的非常、非常出色，谢谢。好，我想先请大家想一个人：你们公司里那个似乎什么都知道的人。他熬过了十七次重组，知道所有八卦、所有政治，而且不知怎么总能预判那些大战略动作最后会推出什么。这个人，就是一家公司的**世界模型**。

**[00:42 – 00:49]**
**EN:** essentially, and the problem is that they don't scale, and nobody really writes down what they say.
**中文：** 问题在于，他不 scale——而且没人真的把他说的东西写下来。

**[00:49 – 00:59]**
**EN:** I'm João Wenzel with Citadel Securities, and I'm gonna talk a little bit about how we try to approximate that with an agentic system.
**中文：** 我是 Citadel Securities 的 João Wenzel，今天讲讲我们怎么试着用一套 agent 系统去逼近这种东西。

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide01.webp)

**[00:59 – 01:29]**
**EN:** So a little bit about Citadel Securities. We build our own technology down to the silicon. At this point, over two-thirds of our employees write code, so naturally, we are completely AI-pilled, and agents already help us with a lot of things at the organization. So naturally, leadership started asking questions about strategy. These harnesses are really good at producing high, you know, high-quality code, but can they actually help define and refine the strategy of our company?
**中文：** 先介绍一下 Citadel Securities：我们自研技术，一路做到芯片层。到现在，超过三分之二的员工写代码，所以我们自然是彻底「AI 上瘾」的，agent 已经在组织里帮我们做很多事。于是领导层自然而然开始问战略层面的问题：这些 harness 确实很擅长产出高质量代码，但它们能不能真的帮我们**定义和打磨公司战略**？

**[01:29 – 01:29]**
**EN:** So this is one of my favorite visuals I've borrowed from Tim Urban. Strategy really comes down to three questions, right? Where do we stand right now? What's gonna happen next? And how did we get here? And to answer any of those questions, an agent has to have a really rich profile of the company that it's operating in. So this is broadly a talk about, uh, engineering, uh, a institutional memory layer. Let's, let's, let's call it that.
**中文：** 这张图是我最喜欢的视觉之一，借自 Tim Urban。战略说到底就是三个问题：**我们现在处在什么位置？接下来会发生什么？我们是怎么走到这里的？** 而要回答其中任何一个，agent 都得对它所在的公司有一份足够丰富的画像。所以这场演讲广义上讲，是在讲怎么**工程化一层「机构记忆」（institutional memory）**——我们就这么叫它吧。

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide02.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide03.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide04.webp)

**[01:29 – 02:29]**
**EN:** The agents need to have information about relationships, right? Two teams that used to work together but no longer st- talk because there was a reorg, or a project story and why it was re-scoped several times, or the politics, right? Like, who's in the room? What are they saying, and what are they not saying? There's two ways in, right? There's top-down, and there's bottom-up. Top-down, you have the decks. You have your strategy docs, your meeting and status reports, and
**中文：** agent 需要关于**关系**的信息：两个团队本来一起干活，一次重组之后就不说话了；一个项目的历史，以及它为什么被反复重新界定范围；还有政治——谁在那个房间里，他们在说什么，又在**不**说什么。进入这些信息有两条路：自上而下，和自下而上。自上而下这条，你手上是各种 deck、战略文档、会议纪要和状态报告。

## 两种视角，以及新证据的三道检验

**SECTION_NOTE**
**END_SECTION_NOTE**
- 自上而下：deck 干净整齐，但人会把自己的观点灌进去 → 「西瓜项目」外绿内红
- 自下而上：会议记录、Slack、代码变更、session trace，噪音极大但信号惊人地多
- 两层在「模型」这一层汇合，证据在这里被综合——但证据往往片面甚至错
- 机器人学早有答案：状态估计器。信得越久没被观测，置信度越低、越模糊，直到有新证据把模糊「压塌」再更新
- 每次更新问三件事：距上次信号多久、信号来自哪还靠不靠得住、是否与其他传感器一致

**[02:29 – 02:29]**
**EN:** they're tidy, and they're pretty clean. But there's a unique human twist. People generally like to infuse their thoughts and opinions into these things, sometimes by design, so you end up with what, you know, things I call watermelon projects, right? They're green on the outside and red on the inside. Then you have... On the bottom, you have the really noisy stuff, which has a surprising amount of signal, but it, uh, it's hard to uncover, right? You have meeting notes, and you have Slack and code changes and even your session traces with your favorite harness.
**中文：** 它们很整齐、很干净，但有一层人类特有的扭曲：人总喜欢把自己的想法和观点灌进去，有时是故意的，于是你就得到我称之为**「西瓜项目」**的东西——外面是绿的，里面是红的。再看下面一层：真正嘈杂的东西，噪音大得离谱，但信号量惊人地多，只是很难挖出来——会议记录、Slack、代码变更，甚至你用最喜欢的 harness 跑出来的 session trace。

**[02:29 – 03:29]**
**EN:** And the model is where they meet. The evidence is synthesized at that level. Now, the evidence piece sometimes is problematic because it's either partial or wrong. But it turns out that in robotics, you actually have the solution for this, and it's called a state estimator, right? What you do is you have some sort of belief about something you care about, and the longer it's been since you've seen or observed evidence that supports it, the more you-- the less you trust it, right? The fuzzier it
**中文：** 而「模型」就是这两层相遇的地方，证据在这一层被综合。麻烦在于，证据本身常常有问题——要么片面，要么干脆是错的。有意思的是，机器人学里其实早就有解，叫**状态估计器**。它的做法是：你对某个你在意的东西先有一个信念；而距离上一次看到支持它的观测越久，你就越不敢信它——它变得越模糊。

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide05.webp)

**[03:29 – 03:59]**
**EN:** gets. Until you have a deck or if, uh, you know, some thread or some meeting note that sort of collapses that and you now have new evidence, right? And now you're more certain of it, and therefore, you produce the update. And the things that I care about when producing an update or that the agent should care about, there's three things. There's, how long has it been s- it been since some signal has been received? There's where did that signal come from, and is it still trustworthy? And then does it
**中文：** 一直到某份 deck、某个 thread、某份会议记录出现，把这个模糊「压塌」，你手上有了新证据，于是确定性回升，你就产出一次**更新**。在做这次更新时，我关心（agent 也应该关心）三件事：**距离上一次收到信号过了多久？信号来自哪里、现在还值不值得信？以及它**是否与其他传感器大体一致。

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide06.webp)

**[03:59 – 04:29]**
**EN:** broadly agree with other sensors, right? You can-- There's a lot of parallels here with, like, self-driving, for example, that I'll come back to. So let's start at the top, right? Like, a very simple example is something like a slide that is produced already by someone in biz ops, and they produce a monthly status deck. And the question is: How do you get data out of this slide, right? It's, uh... Many of you, I'm sure, have tried that. It's this-- It's deceptive actually, right? Because let's say you try to parse the file, right? Like, you unpack the PowerPoint file, and you get an
**中文：** 这跟自动驾驶有很多可以对照的地方，我后面会回来讲。先从最上面一层开始吧。一个非常简单的例子：biz ops 的某个人每月产出一份状态 deck。问题是——**你怎么从这张幻灯片里把数据取出来？** 这东西很迷惑人。你们很多人肯定试过：你解开 PowerPoint 文件，拿到一份 XML，然后

## 读一张状态幻灯片：XML 加视觉

**SECTION_NOTE**
**END_SECTION_NOTE**
- 解析 PPT 的 XML，第一个概念难题就是「绿色是什么」——绿色的 hex code 是多少
- 换成截图丢给视觉模型也不行：图是被反复粘贴过的，模型只能「眯着眼」猜 31 还是 81
- 出路不是选一种，而是把 XML 和视觉模型的输出**合成**：优雅来自叠加信息量
- 还要建立跨时间的连续性：项目会自己改名，得能沿着历史记录推断「这还是同一个 Project North Star」

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide07.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide08.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide09.webp)

**[04:29 – 04:59]**
**EN:** XML, and all of a sudden you get into this really interesting conceptual question. What is green, right? What is the hex code for green? Um, and you sort of-- Things break down when it comes to this type of script. Then the solution is to say, "Well, I'm just gonna take a screenshot of it and throw it at a vision model." But at that point, even if it's, like, pretty high res, you're dealing with someone who copy-pasted a screenshot back into a presentation and, like, essentially you have Claude trying to squint and trying to figure out if it's a thirty-one or an eighty-one. And
**中文：** 然后就撞上一个特别有意思的概念问题：**什么叫绿色？绿色的 hex code 是多少？** 一写这种脚本就会崩。那换个思路——截个图，扔给视觉模型。可到那一步，哪怕分辨率还不错，你面对的是一张被人复制粘贴回演示文稿的截图，本质上就是让 Claude 眯着眼睛去分辨那个数字到底是 31 还是 81。

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide10.webp)

**[04:59 – 05:29]**
**EN:** so, you know, the theme of the talk really is about, like, elegance comes from just synthesizing things and adding more information. And in this example, it's very basic, but you get the true picture by taking both the XML and the output of a vision model. Now, that's pretty basic, right? But the issue is that you want to establish some continuity over time, right? Like, these a- this collateral that your company accrues is very much sort of always building up. And so in this particular example, you have a pr- a
**中文：** 这场演讲的主题其实就在这里：**优雅来自合成，来自把信息量加上去。** 这个例子很基础，但只有同时拿 XML 和视觉模型的输出，你才能得到真实的图景。不过这还是很基础——真正的问题是你需要在时间上建立连续性。公司累积下来的这些材料，本质上是不断往上堆的。

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide11.webp)

**[05:29 – 05:59]**
**EN:** project that just spontaneously changed names back in March. And so, you know, you have to establish that sort of longitudinal traceable audit layer, uh, as you, as you create this shared context layer about the sort of institutional memory of your company. The irony-- There's two things. The irony here is that even if you do this really well, you're still missing half the picture, right? You're looking at a deck, and your Slack says otherwise because that was five days ago, and now you have someone on Slack saying, "Hey, by
**中文：** 比如这个例子里，有个项目在三月突然自己改了名字。所以你在建这层共享上下文、这层公司机构记忆的时候，必须同时建一层**纵向的、可追溯的审计层**。讽刺的地方有两点。第一，就算你把这件事做得非常好，你依然缺了一半的图景：你盯着一份 deck，而 Slack 上说的完全相反——因为那份 deck 是五天前的，现在有人在 Slack 上说「顺便说一句，我觉得我们这项目能按时上线」，

**[05:59 – 06:29]**
**EN:** the way, I think we're on track for this," but then someone replies with a picture of a dashboard, and it's no longer the case. So things just start breaking down. And so- And we need to do a better job of, like, integrating all these things, right? Your company has no model of itself. So I'm proposing just a brief plan here, right? The idea is you take the three things that I described earlier about the state estimator. You have the update, age, and observe, observe, um, stages, and then you have grade. The grade
**中文：** 然后有人回了一张仪表盘截图，说完蛋了，已经不是那样了。东西就这么开始崩塌。所以我们需要把这一切更好地整合起来——**你的公司没有自己的模型。** 这里我提一个简短的方案：把前面讲的状态估计器的三个要素拿过来，你有 **update（更新）、age（老化）、observe（观测）** 三个阶段，然后是 **grade（打分）**。

## 3 月 16 日那次状态查询漏掉什么

**SECTION_NOTE**
**END_SECTION_NOTE**
- grade 阶段＝拿「实际观测」对比「原本预期」；correct 阶段＝让人把新反馈送进系统、校正行为
- Citadel Securities 的系统在这条环路的每一段都有 agent，但关键分工是：模型**提议**，代码和人**决定**记录怎么改
- 最常被问的问题：为什么不用 RAG？——真不够。问「3 月 16 日这个项目 on track 吗」，模型会抓两条 Slack 加几张 deck 说「绿的」，但缺了大量上下文
- 第一阶段是稳定、健壮地更新：拿上个月的记录 + 这个月的幻灯片，构造纵向记录；他们已经做了三年

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide12.webp)

**[06:29 – 06:59]**
**EN:** stage is basically comparing what you observed versus what you expected. And then the correct stage is basically a way for people to allow the system to get new feedback and steer the behavior of the system, right? At Citadel Securities, the system that we've built has agents at every part of this, uh, of this particular loop, right? But the key thing is that the model is proposing these changes, and then you have code and people deciding how the records are updated. And of course, you're probably asking yourself,
**中文：** grade 阶段就是拿你**观测到的**去对比你**原本预期的**。然后 correct 阶段，本质上是给人一个入口，让系统能拿到新反馈、并让人去调系统的行为。在 Citadel Securities，我们建的这套系统在这条环路的每一段都有 agent。但关键在于分工：**模型负责提议这些改动，而记录到底怎么改，是由代码和人决定的。** 你们大概已经在想——

**[06:59 – 06:59]**
**EN:** like, why not just RAG, right? Like, probably RAG would do the trick, and in fact, it, it really doesn't, right? Like, you, you-- in this example, I asked, "Hey, what's, what's the status of this project? Is it on track?" And as of March 16th, some model would happily pick up a, a couple of Slack messages and some slides and say, "Yep, it's green." But it's missing a lot of the context, right? It's not enough. So here's how we start building this world model. The first stage is about updating information consistently and robustly.
**中文：** 「为什么不用 RAG 就好？」很可能 RAG 就够了吧——**实际上真的不够。** 看这个例子：我问「这个项目现在什么状态？能按时吗？」，截至 3 月 16 日，某个模型会很乐意抓两条 Slack 消息加几张幻灯片，然后说「是的，绿的」。但它漏掉了大量上下文，这不够。接下来讲我们怎么开始建这个世界模型。第一阶段是**一致且健壮地更新信息**。

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide13.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide14.webp)

**[06:59 – 07:59]**
**EN:** In this simple example, where I'm taking some slides and some decks, we are basically just looking at, you know, every month, you know, a new month comes around. We take last month's record and this month's slide, and you try to construct the sort of longitudinal record, right? And we've been doing this now for three years, right? We have a pretty large historical database of these records that now allow us to construct this robust, so-called institutional or enterprise world model. You start with the basics,
**中文：** 在这个简单例子里，输入是一些幻灯片和 deck，逻辑就是逐月滚动：新的一月到了，拿**上个月的记录 + 这个月的幻灯片**，构造出这份纵向记录。这件事我们已经做了三年，攒下了一个相当大的历史记录库，正是它让我们能建起这个健壮的、所谓机构级或企业级的**世界模型**。一切从最基础的开始。

## 把 Project North Star 一月一月往前带

**SECTION_NOTE**
**END_SECTION_NOTE**
- 模型连最基础的事都会错：项目自己改了名，但看历史记录集，可以靠「谁参与、目标类型是否连续」推断它其实就是 Project North Star
- 更有意思的是让系统去区分「被报告的说法」和「支持这个说法的证据」：deck 上是绿的，但有人留言说还有个依赖没解决 → 标黄、加 flag
- 铁律：**绝不改历史月份**，只向前修复（feed-forward），这样后面才能做可靠的 eval
- 更新步骤实际写下来的东西：它被报告成什么 / 证据是什么 / 证据指向哪里 / 为什么

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide15.webp)

**[07:59 – 08:29]**
**EN:** right? Like, you know, sometimes these models struggle with the most basic things, uh, but, but they're normal, right? The, the actual name of a m- of a particular project changed spontaneously, but by actually looking at that historical set of records, it can see and then infer that it actually refers to Project North Star by virtue of who was involved, by virtue of some continuity in the types of goals, those kinds of things. But more interestingly, what you want to do is you have the agentic system try to discriminate between what's being
**中文：** 这些模型有时连最基础的事都会卡住，而这很正常：某个项目的名字自己变了，但通过看那份历史记录集，它能看出来、并推断出这其实就是 **Project North Star**——依据是谁参与了、依据目标类型上存在某种连续性。但更有意思的是，你要让这套 agent 系统去区分「被报告的内容」和「

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide16.webp)

**[08:29 – 08:59]**
**EN:** reported and actual evidence for what it's saying. So you look at some status deck, for example, and here it's identifying that while it is green on the deck, in fact, it should be highlighted as a yellow and should be flagged as such because there's a comment someone left talking about how there's a dependency still outstanding. The main thing here is that you don't touch previous months, right? You just sort of heal in this sort of, uh, feed-forward mechanism, and what that allows you to do is to actually do some robust evals
**中文：** 支持这句话的真实证据」。比如看某份状态 deck，系统识别出：deck 上虽然是绿的，但实际上应该标成**黄**、还应该打上 flag——因为有人留了条评论，说还有一个依赖没解决。这里最重要的一条是：**你不去动以前的月份**。你只是用这种向前的方式「修复」，而这恰好让你能在后面做真正可靠的 eval。

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide17.webp)

**[08:59 – 09:29]**
**EN:** down the line, right? So here's what the actual update step writes. You know, very simple. This is what it was reported. This is how it, you know, the evidence. This is where the evidence points, and this is why. And then you fold in the second component, age. The reality is every fact has a half-life. We've all seen, you know, you go back at some slides and you, you see that the go-live date for a particular project keeps slipping. It was Q2 in January, then it was
**中文：** 这就是 update 这一步实际写下来的东西，很简单：**它被报告成什么、证据是什么、证据指向哪里、以及为什么。** 接着把第二个组件「age（老化）」折进来。现实是：**每个事实都有半衰期。** 我们都见过——翻回早前的幻灯片，会发现某个项目的 go-live 日期一直在往后滑：一月份说 Q2，后来变成

## 交付日期说明一条声称老化得多快

**SECTION_NOTE**
**END_SECTION_NOTE**
- 交付日期 Q2 → Q3 → 10 月：把三年数据收起来，就能看出规律——平均一半的交付日期在两个月内变化，其中 90% 变得**更晚**
- 这迫使你给每条声称挂一个日期，这样 agent 在被问到某个项目、某个人、某段公司意图时，才能引入「近因偏置」
- observe 阶段：一开始的「YOLO 式」让模型一次看全部语料，很诱人，但细节大量丢失

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide18.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide19.webp)

**[09:29 – 09:58]**
**EN:** Q3, now it's October, right? And you actually observe this, right? By, by actually collecting all this data, you can have some pretty interesting beginnings of analytical insights. For example, in the last three years, you look at these delivery dates, and on average, half the delivery dates change within two months, and ninety percent of those change for-- into a date that is after what was originally proposed. Right? So far, so good. Pretty basic. But what you, what this forces you to do is then introduce this, this notion of, like, a, a date that, uh, is
**中文：** Q3，现在又变成十月了。而这件事**你是能观测到的**：只要把这些数据都收下来，就能得到一些相当有意思的分析起点。比如看过去三年的交付日期：**平均有一半的交付日期在两个月内就会变化，而这些变化里 90% 变成了比原计划更晚的日期。** 到这儿都还挺基础。但它逼着你引入一个概念——给每条声称挂上一个

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide20.webp)

**[09:58 – 10:12]**
**EN:** associated to a particular claim so that the agent can introduce some sort of recency bias when you ask about the status of a particular project, person, or, or, or all, all of the corporate intent, let's say.
**中文：** 日期，让 agent 在你问某个项目、某个人、或者整个公司意图的状态时，能引入某种「近因偏置」。

## 专家观察者记下更多值得记的东西

**SECTION_NOTE**
**END_SECTION_NOTE**
- observe 阶段最容易走偏：让模型一次性 YOLO 整个语料库，结果注意力涣散、细节大量丢失
- 改成工程化的 agent 工作流：一组「专科观察者」分工拆解材料、各找特定的东西、再互审
- 效果：对某个项目的**有洞察的更新数量翻了一倍多**——结论是要有意设计工作流，别指望 YOLO

**[10:12 – 10:42]**
**EN:** Then the observe section. The observe section here, I'm gonna pretty quickly gloss over it, but, uh, just kinda give you something very tactical. In the beginning, yeah, it was pretty seductive to just basically say, "Well, let's just YOLO this. Let's have Claude or some other model take a look at the entire corpus of things, and let's see what it does." And as it turns out, it's, it's pretty clear that a lot of, um, information is, is lost, right? It loses some attention to detail. And so what ultimately we had to
**中文：** 然后是 observe 这一段。我快速带过，只讲点很实操的东西。一开始，「直接 YOLO 一把」非常诱人：让 Claude 或别的模型把整个语料库看一遍，看它能干出什么。事实证明，很多信息就这么丢了——细节的注意力掉了。所以我们最终不得不

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide21.webp)

**[10:42 – 11:12]**
**EN:** do was engineer a simple agentic workflow where you have a series of specialists break down the collateral of these assets, look for specific things, be reviewed by other agents, and so on. And what you see here on the, on the right-hand side is that actually the amount of insightful updates to a particular project more than doubled after doing this. So I guess the takeaway here is be intentional about how you, how you build these workflows, and don't just assume that a YOLO method is going to work out. But now
**中文：** 去工程化一套简单的 agent 工作流：一组专科观察者把材料拆开、各自去找特定的东西，再被其他 agent 复核，如此往下。右边这个数据是：改成这样之后，对某个项目的**有洞察的更新数量翻了一倍多**。所以结论是——**工作流要刻意设计，别以为 YOLO 一下就能成。**

## 用 2 月的预警回测下个月的状态标签

**SECTION_NOTE**
**END_SECTION_NOTE**
- 世界模型本该能告诉你「接下来会发生什么」：哪个项目要滑、下个月哪个绿会变红
- 做法是回测：把某个过去日期做快照，跑一遍，再拿之后实际出现的标签去比
- 结果：被 agent **标黄/打 flag 的绿色状态，下一期真的转黄或转红的概率约是两倍**
- 但它不预测「具体哪里会坏」，只告诉你**该去看哪里**——这已经很值钱
- 那没被判定为 flagged 的情况呢？这才需要产品直觉：怎么把真人塞进环路

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide22.webp)

**[11:12 – 11:42]**
**EN:** you get, I think, to the really interesting stuff, right? A world model should tell you what happens next, what project is about to slip or which green turns red the next month. And it turns out that you can actually do this, right? Because you can look back and establish a snapshot as of some sort of past date and es-essentially run a back test. So, for example, if we take a snapshot as of February, we can look at the future labels that came after that and see and compare what the agent said was gonna slip or flagged versus what actually
**中文：** 接下来才到了真正有意思的部分。世界模型本该能告诉你**接下来会发生什么**：哪个项目快要滑期，下个月哪个绿会变红。而这件事居然真的能做——因为你可以回头看，把某个过去日期设为快照，然后跑一次**回测**。比如取二月的快照，再去看那之后实际出现的标签，把 agent 说「要滑」或「已 flag」的和实际

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide23.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide24.webp)

**[11:42 – 12:07]**
**EN:** happened. And you can see that as the agent, um, analyzes all this information, that for statuses that were green but flagged, they were twice as likely to actually turn yellow or red. And so again, this is encouraging because we're starting to see some beginning of an ability to say, "Well, it's not predictive of exactly what's gonna go wrong, but at least it should tell you what to look at."
**中文：** 发生的做对比。可以看到，随着 agent 分析这些信息，那些**本来是绿但被打了 flag 的状态，实际转成黄或红的可能性约是两倍**。这挺鼓舞人，因为我们开始看到一点能力：它并不能预测**具体**哪里会出问题，但至少能告诉你**该去看哪里**。

## 问干系人修正背后的规则

**SECTION_NOTE**
**END_SECTION_NOTE**
- 被 agent 判定为 flagged 的有 18 个案例；没被 flag 的呢？这里需要产品直觉
- 关键问题不是「怎么问」，而是**在哪问**：去用户本来就在的地方（他们的 app、Slack、邮件）
- 离用户越近、反馈机制越简单，这套流程越可扩展、越健壮
- 还要想清楚问什么：问一个**事实**只修一个输出；问一条**规则**，agent 学到模式后能修它覆盖的所有输出，现在和将来
- 于是记录里除了 agent 推断的内容，还多了「经人确认」这一层

**[12:07 – 12:37]**
**EN:** So, you know, you have 18 different cases where you have a verdict from a agent. It's flagged. But what about those where you don't? And this is where some product intuition comes in. First of all, how would you incorporate a very elegant sort of loop where you include, uh, an actual user, a stakeholder, a human? And what do you ask them, and where do you meet them, right? I, I put a non-trivial amount of work into finding out how best to actually capture this information. It's meeting the users where they are, whether it's the app they're using or
**中文：** 这里有 18 个案例是 agent 给出了判定、打了 flag 的。但那些**没有**被 flag 的呢？这就轮到产品直觉了。首先，你怎么优雅地把真人——真实用户、干系人——塞进这个环路？问他们什么，又在哪里见到他们？我在「怎么最好地采集这类信息」上花了不算少的功夫。答案是**到用户所在的地方去**：不管他们在用的 app，还是

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide25.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide26.webp)

**[12:37 – 13:06]**
**EN:** Slack or email, whatever. And the closer you can get to them and the simpler you can make that feedback collection mechanism, the more scalable and, and robust the process is going to be. It also matters what you ask, right? You want to understand whether, like, you're asking a fact which only fixes one output, or if you're asking about a rule. And once that an agent understands that pattern, it does a much better job of fixing every output it covers, both, uh, both now and into the future. So we have this notion
**中文：** Slack、邮件，随便哪个。你离他们越近、这套反馈采集机制做得越简单，整个流程就越可扩展、越健壮。**问什么同样重要**：你要搞清楚自己问的是一个**事实**（那只修一个输出），还是一条**规则**。一旦 agent 理解了这个模式，它就能修好这条规则覆盖的**每一个**输出，现在和将来都算。

## 读 thread、PR，还有它之前的工作

**SECTION_NOTE**
**END_SECTION_NOTE**
- 于是记录里除了 agent 推断的东西，更重要的还有「有人真的给了信号之后被确认」的部分
- 自下而上：会议里说出口的话、Slack、代码变更（能说明什么真的上线了）、以及 agent session（能说明这盘菜是怎么做出来的）
- Slack：逐条 thread 看附件、参与者、内容，抽出「什么时间、谁负责、关联哪个项目、证据链接」
- PR 显示改了什么；session trace 显示**怎么走到这一步**：需求怎么演化、测试怎么失败、开发者做了哪些决定
- 传感器有效性：车速表消失不等于时速归零。某个 channel 安静了，不等于事实为零——要记「上次尝试取数是什么时候、上次正常是什么时候」

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide27.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide28.webp)

**[13:06 – 13:36]**
**EN:** now of our record containing not just an element of what was inferred by the agent, but more importantly, confirmed after someone actually provided that signal. Okay, so now bottom up, right? You have meetings with, you know, really strong signal, what people say out loud. You have your Slack. You know, obviously it's constant, it's noisy, it's very close to the truth. Code changes describe what sh-shipped. And then of course, the agent sessions, which is how the sausage was made. And I think I encourage you all to
**中文：** 于是我们的记录里不只有 agent 推断出来的东西，更重要的是——**在有人真的给出那个信号之后被确认**的部分。好，现在看自下而上。会议信号很强：人们说出口的话。Slack 是持续的、嘈杂的、但离真相近。代码变更描述了什么真的上线了。当然还有 agent session——那是这盘香肠怎么做出来的过程。我鼓励大家

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide29.webp)

**[13:36 – 14:06]**
**EN:** explore all of these disparate data sources to kind of build such a model up. With Slack, it's relatively simple, right? Like, you're just looking at every thread and trying to understand based on attachments and participants and content, the claims that you want the agent to record or update. When was this? Who was responsible, or who does this relate to? Um, what project? What r- what's, uh, what is the sort of link to the evidence and so on. With PRs, of course, it shows you what
**中文：** 都去探索这些彼此不同的数据源，把模型建起来。Slack 相对简单：逐条 thread 看，靠附件、参与者、内容，判断出你想让 agent 记录或更新的那些声称——这是什么时候的事？谁负责、跟谁相关？哪个项目？以及到证据的链接是什么。PR 当然能显示改了什么，

**[14:06 – 14:36]**
**EN:** changed, and it's a really nice way to see how a project is evolving. But when it comes to the actual, like, subtleties of how projects are, are, are sort of run and deployed, it's really interesting to look at the actual traces, uh, you know, for users and engineers who opt into that, right? Like, you understand how the ask was w- how it evolved over time, test failures, uh, or, you know, particular decisions from the developer, those kinds of things. Ultimately, these culminate in a pull request, but the synthesis of these
**中文：** 是看项目如何演进的好办法。但要看项目到底怎么被运行、被部署这些细微之处，看真实的 trace 就很有意思了——针对那些主动选择加入的用户和工程师。你能看到需求是怎么一步步演化的、测试怎么失败、开发者做了哪些具体决定。这些最终都汇聚成一个 pull request，但把它们**综合起来**

**[14:36 – 15:05]**
**EN:** things, I think makes a big difference. The other gotcha, just, I just wanna share, is to just be mindful of how you think about the validity of signal coming from different so-called sensors. If you're driving down a highway, for example, and your speedometer just, you know, just goes, just disappears, it doesn't mean you're now going at zero miles an hour, right? It's just, like, a faulty signal. So, for example, here we ran into a couple of issues sometimes when the bottoms-up approach, you had some semblance of a claim saying, "Hey, this particular
**中文：** 才真正见差别。另一个坑我想提醒一下：要小心你如何看待来自不同「传感器」的信号有效性。比如你在高速上开车，速度表忽然消失——那不代表你现在时速为零，那只是**信号坏了**。我们就在自下而上这条路线上碰到过几次：有条声称大概是「哎，这个

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide30.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide31.webp)

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide32.webp)

**[15:05 – 15:35]**
**EN:** channel, this thing is, is going quiet. What's going on?" But in reality, you know, we were treating it as a zero, when really it shouldn't have been. And so we sort of iterated over time to understand how to incorporate when we last tried to get information from that sensor, when it was last okay, and what do you do when these diverge. So now if you look at the actual record that we constructed, the agents are gonna be much more effective in understanding the true state of the world, right? It, it,
**中文：** channel 最近安静了，怎么回事？」但实际上我们把它当成了「零」，而它本不该是零。所以我们反复迭代，最后加进了「上次尝试从这个传感器取信息是什么时候」「它上次正常是什么时候」，以及两者不一致时该怎么办。现在再看我们构造出来的那份记录，agent 理解真实世界状态就有效多了。

## 在证据不一致的地方开领导会议

**SECTION_NOTE**
**END_SECTION_NOTE**
- 真实的记录长这样：它不是绿的——go-live 滑了两次、证据说该标黄、大家在讨论测试失败，很棘手
- 用途：不再群发一份人人跳读的 deck，而是**从 deck 与证据不一致的地方开始**开领导会议；每周给管理者一份「什么推进了、什么安静了」的读本
- 更重要的是它成了所有 agent 都能依赖的上下文层，并且可复用到别的场景（比如客户 franchise 的客户模型）
- 两个还没解的问题：一个客户四条记录、四个系统、没有 canonical id 怎么优雅映射；以及怎么最高效地采集干系人信号
- 按「模型有多确定 × 赌注有多大」决定：低赌注高确定就自动应用，低赌注不确定就等更多证据，高赌注则问谁、何时问、怎么问全是学问
- 三条带走：① 把它当状态估计器，别以为索引加编目就够了 ② 用「接下来发生了什么」来打分，eval 一开始就要设计 ③ 找到让人、模型、干系人优雅共处的方案

**[15:35 – 15:35]**
**EN:** it, it's not green, right? It, it's, it's the go live slipped twice. The evidence says yellow. People are talking about failing tests. It's gonna be tricky. So what do we use this for, right? We use it to steer leadership conversations instead of, you know, circulating a deck to everyone and forcing everyone to just go through some slides everyone glosses over. You start with the stuff that actually, you know, matters. You start where the deck and the evidence disagree. You also produce a weekly read for managers and leaders on what stuck and what went quiet.
**中文：** 它不是绿的：go-live 滑了两次，证据说该标黄，大家在讨论测试失败，这事会很棘手。那我们拿它干什么？**用它来引导领导层的讨论**——而不是把一份 deck 群发给所有人，逼大家去过一遍所有人都只会跳读的幻灯片。你从真正重要的东西开始，**从 deck 和证据不一致的地方开始**。我们还会每周给管理者和领导层产出一份读本，讲什么推进了、什么安静下去了。

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide33.webp)

**[15:35 – 16:35]**
**EN:** But I think also most importantly, you have the sort of beginning of a context layer that every agent can rely on. And we're using this pattern and constructing it so that it's extendable to other different use cases, right? In our client franchise, for example, we're curious about how we can build similar models to help serve our clients. We know we have some client, and we want to understand who holds what, uh, what are they interested in, how can we anticipate their needs as best as possible by folding in information from all sorts of disparate
**中文：** 但我觉得最重要的是：你有了一个**所有 agent 都能依赖的上下文层的雏形**。我们按这个模式来建，就是为了它能扩展到别的用例。比如在客户业务这边，我们很想建类似的模型来帮我们服务客户：我们知道有某个客户，想搞清楚谁持有什么、他们对什么感兴趣、怎么能通过把各种彼此独立的内外部信息折进来，最好地预判他们的需求。

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide34.webp)

**[16:35 – 17:05]**
**EN:** internal and external sources. So a couple of things that are difficult to do, just to kind of maybe we can chat outside about your solutions, I'd be very curious to hear, are when you have a lot of, you know, for example, one client with four records and four different systems with no canonical identifier, how do you go about mapping those in a very elegant way? That's one thing that I don't think we have a clear answer to. The second thing is how can we bo- be most effective at capturing signal from stakeholders and
**中文：** 有两件事很难做，也许我们可以在场外聊聊你们的解法，我很想听。第一件：比如一个客户有四条记录、散在四个不同系统里、没有 canonical identifier，你怎么优雅地把它们映射到一起？这个问题我觉得我们还没有清晰的答案。第二件是怎么才能最高效地采集干系人和用户的信号。

**[17:05 – 17:35]**
**EN:** users? Where the model is sure and the stakes are pretty low, you should just apply it automatically. When, uh, those stakes are low, but you, you know, the model is unsure, just wait for more evidence. But if the stakes are high, it really matters, like, who you ask, when you ask it, and kind of the whole mechanism there. So here's the loop again, update, age, observe, grade, and correct. And three things I want you to take home. The model that your
**中文：** 模型确定、赌注又低的时候，直接自动应用就好。赌注低但模型不确定，那就等更多证据。但如果赌注很高，那么问谁、什么时候问、以及整套机制怎么设计，就真的非常关键。再把环路过一遍：**update、age、observe、grade、correct。** 三件事请大家带走。第一，你们公司

**[17:35 – 18:05]**
**EN:** company has, uh, should-- You should think about it as a state estimator, right? Don't assume that just, like, indexing everything and cataloging everything is enough, because by definition, these things are extremely nuanced, and this intrinsic information that lives almost between the lines is hard for even the best state-of-the-art models to capture. Grade it against what happens next, right? So be intentional and think through how you can integrate and implement evals from the get-go. And think about an
**中文：** 应该有的那个模型——请把它当**状态估计器**来想。别以为把一切建个索引、编个目录就够了，因为按定义，这些东西极其微妙，那些几乎活在**字里行间**的内在信息，连最好的 SOTA 模型都很难捕捉。第二，**用「接下来发生了什么」来给它打分**——要有意识，从一开始就想着怎么把 eval 集成进去、实现出来。第三，想一个

![](https://yangtongxueruc.github.io/yang-collection/ep/company-has-no-model/slides/slide35.webp)

**[18:05 – 18:56]**
**EN:** elegant solution that allows your models and your, and, and your agents and your stakeholders to kind of play nice together. So your company can have a model of itself. I encourage you to start collecting now if you're not collecting already. And certainly if you have, if you're at a bigger company and like me, you had the, I mean, fortune or misfortune of dealing with thousands of decks, uh, definitely something you should start thinking about because, uh, I've definitely seen material improvements in how these agents are able to reconstruct that sort
**中文：** 优雅的方案，让你的模型、你的 agent 和你的干系人能好好共处。这样，**你的公司就能拥有一个关于自己的模型。** 如果你还没开始收集，我建议现在就开始。如果你在一家更大的公司、像我一样「有幸」或「不幸」要面对成千上万份 deck，那这绝对是该开始考虑的事，因为我已经实实在在地看到，这些 agent 在重建这类图景上的能力有了质的提升。

---

完整 35 张幻灯片已按时间轴插入上方逐字稿；本节对照稿覆盖 00:12–18:56 全部 39 段发言。