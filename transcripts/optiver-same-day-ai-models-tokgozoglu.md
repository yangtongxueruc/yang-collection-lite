# 交易公司如何做到新模型当天上线：Optiver 的 AI 工程负责人拆解「P&L 在线」的规模化方法论

**How a Trading Firm Ships New AI Models the Same Day - Noyan Tokgozoglu, Optiver**

> 来源：AI Engineer · YouTube | 2026-10-27 发布 | 23:18 | https://www.youtube.com/watch?v=aGIUg8zKI8A
> 讲者：Noyan Tokgozoglu（Optiver AI 工程负责人，曾在 Apple 工作）
> 说明：本文基于 **YouTube 自动字幕（DownSub 导出）** 的中英对照整理版。英文保留自动字幕的口语重复与轻微误识（讲者姓名字幕误作 "Nayan"、字幕的 "hotel logging" 实为 "total logging"）；中文按上下文校正明显误识，非逐字对译。段落时间戳由字幕时间按比例对齐生成，误差约数秒。章节时间取自视频简介。

---

## 开场：什么叫「P&L 在线」地规模化 AI（00:13 – 02:55）

**[00:13–00:30]**
**EN:** My name is Nayan. I'm the head of AI engineering at Optiver, and today I'm going to talk to you a little bit about how we scale AI with P&L on the line. Like, what does that mean though, right? So, first I think to contextualize, uh let me tell you a little bit about what we do at Optiver. So, we're a market maker.
**中文：** 我叫 Nayan，是 Optiver 的 AI 工程负责人。今天我想和大家聊聊，我们是怎么在「P&L 直接在线」的情况下规模化 AI 的。不过这句话到底什么意思呢？首先，为了给大家一点背景，我先说说 Optiver 是做什么的。我们是一家做市商。

**[00:30–00:44]**
**EN:** Uh what that means is that we facilitate trading. Uh we're a trading firm. We trade with our own money. Um and we don't have clients. Uh basically, you know, we in in a tech sense, we take a lot of data, you know, we build models, and then we make decisions with them.
**中文：** 也就是说，我们为交易提供流动性。我们是一家交易公司，用自己的钱交易，没有客户。从技术角度讲，我们摄入大量数据，构建模型，然后用这些模型做决策。

**[00:44–01:00]**
**EN:** And these decisions need to work in a very high-performance manner, you know, we make 10 million plus trades a day, pricing million plus instruments, and petabytes of data processed daily. And also, we're a pretty global firm. We have 10 plus locations across the world. Um and that comes with, you know, certain implications that we'll get into for a second.
**中文：** 这些决策必须在极高吞吐下工作——我们每天做超过 1000 万笔交易，为超过 100 万种工具定价，每天处理 PB 级数据。我们也是一家相当全球化的公司，在全球有 10 个以上的办公地点。这会带来一些特定的影响，我们稍后会讲。

**[01:01–01:26]**
**EN:** So, typically, if you look at a traditional tech company, you can think about how they think about, you know, how they measure how much money they make. Uh it's something along the lines of you implement some change, you roll it out to users, and then users use it for days and weeks, etc., and you collect some engagement metrics. Uh and then over, you know, months and quarters, maybe years, you look at like revenue, long-time value, etc. I used to be at Apple, um so I know how this works.
**中文：** 通常，如果你看一家传统科技公司，想想他们怎么衡量赚了多少钱：大致是你做了个改动，推给用户，用户用上几天几周，你收集一些参与度指标，然后在几个月、几个季度、甚至几年后看收入和长期价值。我以前在 Apple，所以我知道这套是怎么运转的。

**[01:26–01:49]**
**EN:** Um but um at Optiver, we implement something. Uh we roll out that change to our traders and our our quants, and literally within hours you can see the P&L impact. In fact, you know, at the top of every day, we basically zero out the balance sheet, and then look by the end of the day how much money we've made. So, this has certain implications around how, you know, we make decisions around how we want to scale AI and how do we want to build things.
**中文：** 但在 Optiver，我们做了某个改动，把它推给交易员和 Quant， literally 几小时内你就能看到 P&L 的影响。事实上，每天开盘时我们基本把资产负债表清零，然后到收盘看我们赚了多少。这对我们怎么做决策——怎么决定规模化 AI、怎么构建东西——有特定的影响。

**[01:49–02:13]**
**EN:** First of all, the feedback loop is much more immediate, right? Like, when you make a decision, by the end of the day you'll start seeing the impact of that decision. Of course, like, over long term, there are instruments that we trade that are, you know, longer horizon and there's more value to discover over long-term, but immediately you'll start seeing the impact of something. But, the other side of that coin is that if you miss an opportunity, then that means that opportunity loss is potentially pretty costly.
**中文：** 首先，反馈循环直接得多，对吧？你做了一个决定，当天收盘就开始看到这个决定的影响。当然，长期来看，我们交易的一些工具周期更长，长期还有更多价值可以挖掘，但你会立刻开始看到某件事的影响。但硬币的另一面是：如果你错过一个机会，那个机会损失可能非常昂贵。

**[02:13–02:34]**
**EN:** Especially if, you know, there's like a special [clears throat] thing going on in the market, let's say that there's a SpaceX AI IPO or something like that and you miss out on that, then that's probably, you know, pretty costly. Which means that we need to make decisions pretty quickly. Uh we need to be able to measure them really effectively and really efficiently. And we got to have a bias for action.
**中文：** 尤其是市场上有特殊事件时——比方说 SpaceX 的 AI IPO 之类的，你错过了，那代价可能相当高。这意味着我们必须很快做决策，必须能真正高效、有效地度量这些决策。而且我们必须有「行动偏好」。

**[02:34–02:55]**
**EN:** Um that means like the ceiling of the value and importance of a decision decision you can make is really, really high. Um so, in the in the case of like a service, like a user-facing service business, like Spotify or whatever, like fundamentally, they're competing for a finite amount of attention of the customers. Versus with your trading, the more you trade, the more money you make, right? So, you know, the economics are a little bit more different.
**中文：** 这意味着你能做的决策，其价值和重要性的上限非常、非常高。拿 Spotify 这类面向用户的服务来说，本质上他们争夺的是用户有限的注意力；而在交易里，你交易得越多，赚得越多，对吧？所以这里的经济学有点不一样。

---

## 平台原则：快、模块化、每一层都可测量（02:55 – 05:00）

**[02:55–03:18]**
**EN:** So, to accomplish this and to be able to scale and operate at this way, we basically needed to build our own AI platform around a few core principles. Move fast. I mean, we talked about that already. But, of course, part of moving fast is that being able to be modular. Because, you know, in the AI world, every day there's a new model, there's a new product, there's a new paradigm. We're doing loops, now we're doing swarms, now we're doing graphs, etc.
**中文：** 为了做到这一点、并以这种方式规模化运作，我们基本上需要围绕几条核心原则自建 AI 平台。第一，快速行动——这个刚才已经说过了。但快速行动的一部分，是必须模块化。因为在 AI 世界里，每天都有新模型、新产品、新范式：之前做 loops，现在做 swarms，接着又做 graphs，等等。

**[03:18–03:35]**
**EN:** And we need to be able to account for that. And if that paradigm is valuable, like measure it. And if it is, bring it in. Because the moment you bring it in, you're going to start, you know, getting more value. And of course, to be able to understand that, we need to build to measure at every layer.
**中文：** 我们必须能跟得上这些变化。如果某个范式有价值，就去度量它；如果确实有价值，就把它引进来。因为你一旦引进来，就会开始获得更多价值。而为了理解这一点，我们必须把「可度量」建到每一层里。

**[03:35–03:58]**
**EN:** You know, of course, like trading means lots of backtesting, etc. But also, you know, we need to when a new model comes out, yes, there's of course external benchmarks as to how this model is performing, but we also need to be able to understand how in our internal benchmarks these things perform. Because the data distribution of the benchmarks that we have is different from what they have available externally. Now, the thing is, traders are pretty smart people. They're pretty high agency people.
**中文：** 交易当然意味着大量回测等等。但当新模型出来时，除了外部的 benchmark 告诉你这个模型表现如何，我们还必须理解它在我们的内部 benchmark 上表现如何——因为我们 benchmark 的数据分布和外部拿到的不一样。还有一点：交易员都很聪明，都是能动性很高的人。

**[03:58–04:13]**
**EN:** So, we want our platform to be very self-service. But, of course, anytime you provide something purely self-service, it can be really chaotic. So, we also need to be able to provide good defaults. Uh and one way we kind of have this um way of working with them is also being able to forward deploy.
**中文：** 所以我们希望平台高度 self-service。但当然，只要提供纯 self-service 的东西，就可能非常混乱。因此我们还需要提供好的默认值。我们和他们协作的另一种方式，是能够「前置部署」（forward deploy）。

**[04:13–04:37]**
**EN:** So, we have a fairly decently sized AI engineering team and we take our people, we have them sit down with the traders, work with them, understand how they trade, teach them how AI can add more value to them, learn and bring it back to the platform. Now, of course, you've all heard the stories of like opening eye hugging face, etc. So, of course, as we're doing more and more with AI, we also need to make sure that we're doing in a safe manner.
**中文：** 我们有一个规模还不错的 AI 工程团队，会把人派去和交易员坐在一起，和他们一起工作，理解他们怎么交易，教他们 AI 怎么带来更多价值，再把学到的东西带回平台。当然，你们都听过 OpenAI、Hugging Face 之类的故事。所以随着我们越来越多地使用 AI，也必须确保是以安全的方式在做。

**[04:37–05:00]**
**EN:** As you can imagine, there's potentially pretty negative impacts if the agents kind of go haywire and do stuff with our stack. Um but, I do want to underscore that everybody in the company is using AI. Like, everybody's using it a little bit differently, but fundamentally we're very very um AI native, I guess is the term that we're using now. Um And, of course, because we're a highly regulated industry and we value our IP deeply, everything that we do is on prem.
**中文：** 可以想象，如果 agent 失控、在我们的技术栈里乱来，可能造成相当负面的影响。但我要强调：公司里每个人都在用 AI，用法各有不同，但根本上我们非常「AI native」——我想这是现在大家用的说法。当然，因为我们处在一个高度监管的行业，而且极其看重自己的 IP，我们做的一切都在本地（on-prem）。

---

## 平台栈：从模型到用户界面（05:00 – 07:11）

**[05:00–05:21]**
**EN:** So, we have our own on prem GPUs, our own prem infrastructure, etc. The only thing that we phone home outside of our service really is for like third-party model inference. And, of course, in those cases, we have like things like zero data retention, etc. agreements with the companies. So, here's kind of like a very, you know, shock and awe, like a lot of information on the slide type of view of our AI platform.
**中文：** 我们有自己的本地 GPU、自己的本地基础设施。真正对外「打电话」的只有第三方模型推理这一项，而且在这些情况下，我们会和那些公司签零数据留存（zero data retention）之类的协议。接下来这张图是一种「震撼式」的展示——一张幻灯片塞了很多信息，讲的是我们 AI 平台的全貌。

**[05:21–05:43]**
**EN:** I don't expect you to, you know, digest all of this, but, you know, if you want to take a photo and talk about me afterwards, be my guest. I'll flash this slide again at the end. But, broadly, the things that I want to highlight is that um we all have to be accountable for every layer of the stack. At the bottom, you know, we have models from third-party providers. We also self-host our own models and the open-source models.
**中文：** 我不指望你们当场消化所有这些内容，但如果你想拍照、之后再讨论，请便。结尾我还会再放一次这张图。大体上，我想强调的是：我们必须对技术栈的每一层负责。最底层是第三方供应商提供的模型；我们也会自托管自己的模型和开源模型。

**[05:43–05:56]**
**EN:** We have an inference gateway that provides things like routing between these different models. Um we can uh, measure how much we're spending on each of these models. We can assign budgets, etc. I'll go to that in in a second. And of course this gives us resilience.
**中文：** 上面有一个推理网关，负责在这些不同模型之间做路由。我们能度量在每个模型上花了多少钱，可以分配预算等等——我稍后会讲。当然，这也给了我们韧性。

**[05:56–06:15]**
**EN:** Like if one provider goes down, we can always swap out to a different provider, etc. Because again, any time that we're down, you know, that's basically we're not making money. Um, and then we have our own agent platform where uh, agents have uh, registered uh, capabilities like skills, plugins, tools. Each agent in each team with the using an agent can bring in their knowledge and memory systems.
**中文：** 比如一家供应商挂了，我们随时可以换到另一家。再说一次，只要我们停机，基本就是不赚钱。再往上是我们的 agent 平台：agent 注册了各种能力，比如 skills、plugins、tools。每个团队使用 agent 时，都可以接入自己的知识和记忆系统。

**[06:15–06:31]**
**EN:** We have an agent gateway which is basically like a single ledger of all of the agents in the company being able to come in together, communicate, orchestrate humans and agents with similar identity management, uh, etc. So this kind of goes into things like the agent swarm, etc. concepts that you also may have heard about.
**中文：** 我们还有一个 agent gateway，基本上是全公司所有 agent 的统一账本：它们可以聚到一起、互相通信、编排人和 agent，并配有类似的身份管理机制。这就涉及到你们可能听说过的 agent swarm 之类的概念。

**[06:31–06:54]**
**EN:** And finally, what's really important to me, I'm a product guy as well, is that um, we have the right surfaces for our users to engage with the agents because you can build a great platform, but if nobody wants to, likes to, or knows how to use it, then it doesn't really matter. So we've built our own kind of um, web interface for people to access like their sessions, etc. Uh, we have this thing called our agent workbench which is basically persona management.
**中文：** 最后一点对我 personally 很重要——我也是个产品人——就是要有合适的用户界面，让用户和 agent 互动。因为你可以建一个很棒的平台，但如果没有人想用、喜欢用、或者知道怎么用，那就没什么意义。所以我们自建了 Web 界面，让人们访问自己的会话等等。我们还有一个叫 agent workbench 的东西，本质上是 persona 管理。

**[06:54–07:11]**
**EN:** Teams can kind of build their own profile of how they use the agents and share. Uh, we have a personal assistant that everybody in the company uh, has access to. Um, yeah. So again, I'll get back to this later, uh, but if you have questions we can talk about it afterwards. Right. So how do we move on these principles?
**中文：** 团队可以构建自己使用 agent 的 profile 并分享。我们还有一个全员都能用的个人助理。这个我后面会再讲，如果有问题也可以会后聊。好，那么我们怎么落实这些原则呢？

---

## 当天上线新前沿模型（07:11 – 08:42）

**[07:11–07:35]**
**EN:** Uh, one principle that we have is that, you know, if a new frontier model is made available publicly, uh, we want to be able to leverage it in production flows the same day because there's immense value in that if it is valuable. But is it valuable, right? We want to be able to benchmark it on golden sets. So that means that we need to have a mature evaluation framework. Um, and then we partner with key customer trading teams where we collect their benchmarks.
**中文：** 我们的一条原则是：如果一个新前沿模型公开发布了，我们希望当天就能把它用在生产流程里——如果它有价值，这其中的价值是巨大的。但问题是：它到底有没有价值？我们希望在 golden set 上给它跑分。这意味着我们必须有成熟的评测框架。然后我们和关键的「客户」交易团队合作，收集他们的 benchmark。

**[07:35–08:01]**
**EN:** We onboard onto them and whenever we get a new model, we run the model on these new benchmarks, immediately know the metrics, and can share with the folks in the company to see, "Hey, is this really valuable for our use cases?" But additionally, you know, anytime there's a different model, usually that means that we have to make the model available in our gateway, we have the right APIs, interfaces, we have the cost management, etc. set up correctly. And often times new models mean like the harnesses need to be updated, etc.
**中文：** 我们把这些 benchmark 接进平台，每拿到一个新模型，就在这套新 benchmark 上跑，立刻得到指标，并分享给公司里的人看：「嘿，这对我们的用例真的有价值吗？」除此之外，每换一个模型，通常意味着要在网关里上架它、准备好相应的 API 和接口、把成本管理配好。而且新模型往往还意味着 harness 需要更新。

**[08:01–08:20]**
**EN:** and we also manage the update and delivery of that as well. And then of course, yes, we launch it, but then that also comes with the expectations. We're a global company, so we need to have round-the-clock support. So our team, you know, has in different regions support rotations to make sure that the uptime is high. I think some people here in the audience actually are in support today, but anyway.
**中文：** 我们也负责这些更新的管理和交付。然后当然，我们把它发布出去，但随之而来的是各种预期。我们是一家全球公司，所以需要 24 小时支持。我们的团队在不同区域做支持轮值，确保高 uptime。我想台下今天其实就有几位在做支持，不过总之。

**[08:20–08:42]**
**EN:** Um and then of course, like we run these benchmarks, we also need to be able to have um the people in the company understand like, okay, we looked into this model, we benchmarked it, here's how well it works, here's how you use it, here's our recommendation, and kind of keep that communication line open. Um another thing is that because we have optionality between different models, uh if any model's adding value, we want to integrate it.
**中文：** 当然，跑完这些 benchmark 之后，我们还需要让公司里的人理解：「好，我们看了这个模型，测了它，效果是这样，用法是这样，我们的建议是这样」，并保持这条沟通渠道畅通。另一件事是：因为我们在不同模型之间有可选性，只要哪个模型能带来价值，我们就想把它集成进来。

---

## 模型中立与 meta harness（08:42 – 09:55）

**[08:42–08:58]**
**EN:** Uh and we need to be able to insulate against model availability in like different regions, uh or different, you know, cloud providers, etc. Uh and also we have a requirement that some of our workloads run in a completely DMZ on-prem zone. Uh so we also there's cost reasons for that, there is um reasons of isolation for that.
**中文：** 我们还需要隔绝不同区域、不同云服务商之间模型可用性的差异。另外我们有要求：某些工作负载必须跑在完全隔离的 on-prem DMZ 区里。这既有成本上的原因，也有隔离上的原因。

**[08:58–09:16]**
**EN:** So for those reasons, we want to be able to be agnostic to the model and harness, so which means that we have the third-party providers, uh we have on-prem models, and all of it kind of goes through our inference gateway. We log everything, uh every interaction going with the models is logged, and we also automatically move them to our evaluation system.
**中文：** 基于这些原因，我们希望做到对模型和 harness 保持中立。这意味着：第三方供应商的模型、我们本地的模型，全部走推理网关。我们记录一切——与模型的每一次交互都会记日志，并自动送进评测系统。

**[09:16–09:27]**
**EN:** Uh we have a bunch of different harnesses that we support, and on top of that we have a meta harness layer that basically lets teams configure their experience on top of that and have some portability between these different harnesses. Um
**中文：** 我们支持很多不同的 harness，在它们之上还有一层 meta harness，让团队在这之上配置自己的使用体验，并在不同 harness 之间保有一定的可移植性。

**[09:27–09:55]**
**EN:** so teams can define their own harness configs in this meta harness layer, and that plugs into the team's knowledge base. Automatically knowledge is harvested over time, we look at the traces and then derive ways to uh get additional knowledge as well. Uh and then through this meta harness, you can either deploy manage the agents on our platform or you get access to them through the web portal IDE UI that I described earlier. I see some people taking photos, so I'll give it a second. All right.
**中文：** 团队可以在这层 meta harness 里定义自己的 harness 配置，并接进团队的知识库。知识会随时间自动沉淀：我们查看 traces，再从中衍生出更多知识。然后通过这个 meta harness，你既可以在我们平台上部署和管理 agent，也可以通过前面说的 Web 门户 / IDE UI 访问它们。我看到有人在拍照，所以等一下。好。

---

## 把 AI 支出摁住：从 20 万 token 说起（09:55 – 13:41）

**[09:55–10:20]**
**EN:** So, um this type of a chart may be familiar to a bunch of you. Uh this is kind of a roughly illustrated version of how much we're spending on AI, no numbers on it. Um but we are doing more with it. And this is, you know, in December you see like the Claude code moment and things go up. By the way, this inflection point here is like when I joined the company, so I don't know if I have anything to do with that.
**中文：** 这种图你们很多人可能很熟悉。这是一张粗略示意我们 AI 花了多少钱的图，上面没有数字——但我们在做更多事情。12 月你会看到「Claude Code 时刻」，曲线上去了。顺便说一句，这个拐点正好是我加入公司的时间，所以我不知道这跟我有没有关系。

**[10:20–10:47]**
**EN:** Um and then um then we have here, you know, like the big frontier model releases of the summer. As you can see, like spend really shot up there, but then we kind of got it back under control because we built some optimizations into the process that helped us really get this thing uh in check. So, um the thing is the more we spend, the more value we can get. We are pretty confident that we can, you know, keep getting returns. We want to make sure that we're spending wisely, right?
**中文：** 然后是夏天那波前沿模型的大发布。如你所见，花费在那儿猛涨，但后来我们把它控制住了，因为我们在流程里加了一些优化，帮我们真正把这东西摁住。重点是：花得越多，能获得的价值越多。我们相当有信心能持续拿到回报。但要确保我们花得聪明，对吧？

**[10:47–11:11]**
**EN:** So, one thing that we discovered was that um we have a bunch of MCPs, we have a bunch of knowledge bases and information, etc. Um and on a fresh session, we were seeing that, you know, sometimes people have like 200k tokens worth of context like by default minimum, sometimes even more. That's That's ridiculous, right? Because everybody was kind of dumping a bunch of stuff in there. This is the kind of problem with like doing things completely self-service, right?
**中文：** 我们发现的一件事是：我们有很多 MCP、很多知识库和信息。在一个新会话里，有时默认最小就有 20 万 token 的上下文，有时甚至更多。这太荒谬了，对吧？因为所有人都在往里倒一堆东西。这正是完全 self-service 会带来的那种问题，对吧？

**[11:11–11:33]**
**EN:** We need to have skin in the game. So, we implemented a bunch of different changes. Uh we brought in MCP tool search. Uh we gave the agents the option to um rather than calling MCPs, have their own CLI that's wrapping around a bunch of the MCPs, which is like much more efficient. Um we looked at the caching characteristics of like when caches are getting invalidated, how long do we need to set these parameters?
**中文：** 我们需要让人有「切肤之痛」（skin in the game）。于是我们做了一系列改动：引入 MCP tool search；给 agent 一个选项——不去直接调 MCP，而是用自己封装了一堆 MCP 的 CLI，这样高效得多；我们还研究了缓存特性，比如缓存什么时候失效、这些参数要设多长。

**[11:33–11:53]**
**EN:** Do we need to set them differently? Do we set them dynamically? Um and then we work with the individual teams to kind of come up with further optimizations to their harnesses. You know, we do we put some things into knowledge base rather than this like massive system prompt etc. And the good thing about these improvements is that um these things all scale with token cost, right?
**中文：** 是否要用不同的设置？是否要动态设置？然后我们和各个团队一起，为他们的 harness 做进一步优化——比如把一些东西放进知识库，而不是塞进那个巨大的 system prompt。这些改进的好处是：它们都会随 token 成本放大，对吧？

**[11:53–12:15]**
**EN:** So basically if the tokens are more expensive, you're saving more on this. But the point here is that um yes, you can dump models out there, make them available to people. And I'm not even going into the work that we're doing on things like, you know, model routing or sub-agent optimizations etc. Sheer single session stuff, there's almost always value left on the table. And we're, you know, ruthlessly optimizing towards that.
**中文：** 基本上，token 越贵，你在这上面省得越多。但重点是：没错，你可以把模型丢出去让大家用。我甚至还没讲我们在模型路由、子 agent 优化等方面做的工作。单是单会话这一块，几乎总有价值留在桌上没被拿到，而我们在无情地朝这个方向优化。

**[12:15–12:27]**
**EN:** Yeah, there we go. And we shipped optimizations at this point in time, but of course there's always like roll out etc. Our tech stack is a little bit interesting when it comes to rolling out across the different global regions.
**中文：** 对，就是这样。我们在那个时间点上线了这些优化，但当然还有 rollout 之类的工作。我们的技术栈在跨全球不同区域 rollout 时，情况有点意思。

**[12:27–12:54]**
**EN:** But then also other things that really helped us spend less was that um turns out that if you tell people like how much they're spending and like give them a little bit more visibility, a little bit more alerting, and give them the agency to self-manage, they actually do a pretty good job, you know. We built a system to basically have teams kind of set their own alerting and limits. And we've seen like many teams, you know, basically set reasonable limits for themselves. Another option is, you know, exploring open-source models.
**中文：** 另一个真正帮我们少花钱的办法是：结果发现，只要你告诉人们他们花了多少，给他们多一点可见性、多一点告警，再给他们自我管理的权力，他们其实做得相当好。我们建了一个系统，让团队自己设告警和上限；我们看到很多团队给自己设了合理的限额。另一个选择是探索开源模型。

**[12:54–13:14]**
**EN:** Uh you know, there are a bunch of open-source models that are on token cost pretty competitive with the frontier models out there. It's not necessarily right for every use case, but we found opportunities where they're a good value replacement. And we've been basically making that available internally. Uh and we've seen more and more people leverage those. Then of course, like there's things like model routing etc.
**中文：** 有一些开源模型在 token 成本上和市面上的前沿模型相当有竞争力。它不一定适合每个用例，但我们找到了一些它们能很好地替代的机会，并在内部提供这些模型。我们看到越来越多人用它们。当然，还有模型路由之类的做法。

**[13:14–13:41]**
**EN:** There's we've been exploring different approaches to dynamically send the prompt to like a cheaper model etc. Or sometimes have a way where we have the like plan generated by like a more frontier model and the implementation be broken down by smaller models, etc. Um and finally, you know, I think knowledge bases are underrated, uh which yeah, I mean they're very important, but they also help get spend in control if you do your knowledge base effectively because then you're retrieving less context fundamentally if you just retrieve the right amount of context.
**中文：** 我们一直在探索不同方法，动态地把 prompt 发给更便宜的模型；或者有时让更前沿的模型生成计划，再由小模型拆解实现。最后，我觉得知识库被低估了——我的意思是它们当然非常重要，但如果你把知识库做好，也能帮助控制支出，因为从根本上说，只检索合适数量的上下文，你检索回来的上下文就更少。

---

## 在用户所在之处：Web 门户与 agent 多人协作（13:41 – 16:14）

**[13:41–14:01]**
**EN:** Um so, long story long story short is that we're still investing I mean using a lot of tokens, but this is just about getting more ROI out of the same tokens. And finally, I kind of want to talk about uh meeting the users where they're at. Um so, a few months ago we were in this place where like a bunch of people are using different harnesses.
**中文：** 长话短说：我们仍然在投入——我的意思是用大量 token——但这只是为了让同样的 token 产生更多 ROI。最后我想聊聊「在用户所在之处 meet 他们」。几个月前，我们处在这样一种状态：很多人在用不同的 harness。

**[14:01–14:28]**
**EN:** They have all these weird bespoke setups to kind of team up into their dev boxes and some people were building, you know, hacky web UIs, etc. etc. Whatever. So, basically what we said was like, "Hey, you know, there's a bunch of people doing these types of things. Why don't we just build a nice version of this and then make it available to everyone in the company?" So, that's exactly what we did. In our web portal, we built this basically system where you can manage your sessions. You can have chat windows.
**中文：** 他们有各种奇怪的定制配置，塞进自己的开发机；有人还在写 hacky 的 Web UI，等等等等。于是我们基本就是想：「嘿，既然这么多人在做这类事情，我们为什么不做一个好看的版本，给全公司用？」我们正是这么做的。在 Web 门户里，我们建了一个系统，你可以管理自己的会话、开聊天窗口。

**[14:28–14:51]**
**EN:** You can have like artifacts in there. Um there are similar products out there offered by, you know, you know, some of the different uh harness companies, but we feel that this worked very well with our infrastructure um and we can kind of iterate it at the rate that we would like to. Um so, basically this was actually uh also at a at a place where different traders in the company are now kind of contributing code.
**中文：** 你还可以在里面放 artifacts。一些 harness 公司也有类似产品，但我们觉得这个版本和我们的基础设施配合得非常好，而且能按我们想要的节奏迭代。到了这个阶段，公司里不同的交易员也开始贡献代码了。

**[14:51–15:11]**
**EN:** They find something that's valuable to their workflow and then they did they just send up a PR and we just update it and then now we have things like, you know, collaborative document editing and things like that. And in fact, we're kind of getting this to a place where uh we're doing this, you know, agent multiplayer thing where now I have my sessions in there.
**中文：** 他们发现某个东西对工作流有价值，就直接提个 PR，我们更新上去；于是现在有了协作文档编辑之类的功能。事实上，我们正把它推进到一个「agent 多人游戏」的状态——现在我自己的 sessions 就在里面。

**[15:11–15:37]**
**EN:** We can create rooms with like my agents, your agents, like other deployed agents and we can kind of have all of that in one place and this really helps uh people be more productive and uh you know, we have now a Slack client, etc. So, you can also do it on the go and whatnot. So, basically, um our users are very high agency. Uh they will go and build something if we don't build it for them. So, we just built a better version of it. Yeah.
**中文：** 我们可以建房间，把我的 agents、你的 agents、其他已部署的 agents 放进去，全都集中在一个地方。这确实帮大家提高了生产力。现在我们还有 Slack 客户端，可以随时随地用。总之，我们的用户能动性非常强：如果我们不给他们建，他们就会自己去建。所以我们只是建了个更好的版本。

**[15:37–15:56]**
**EN:** So, uh basically, this is um the overall overarching philosophy of how we did this. Uh we have a platform, very modular, uh and um we continue to iterate on it. But, so far, we're having a pretty good time. Um that's the end of the talk. Uh but, if you have questions about anything on this or any other area, we can talk.
**中文：** 基本上，这就是我们做这件事的总体顶层哲学：我们有一个非常模块化的平台，并持续迭代；到目前为止体验还不错。我的演讲到此结束。如果你对这部分或其他任何领域有问题，我们可以聊聊。

**[15:56–16:04]**
**EN:** And by the way, we have a networking event uh this evening. Uh please come to our booth and register. It's going to be fun. We have cool prizes.
**中文：** 另外，今晚我们有一场交流活动。欢迎来我们的展位登记，会很好玩，还有很棒的奖品。

**[16:12–16:14]**
**EN:** Questions?
**中文：** 有问题吗？

---

## Q&A（16:19 – 23:18）

### 知识库怎么做：没有满意解

**[16:19–16:45]**
**EN:** Yeah. So, we've um definitely been exploring a bunch of different options. Um personally, I'm not happy with any of the options out there. There's tradeoffs, but I mean, if you ask like some of the Frontier Labs what you do for knowledge base, they're like just huge markdown files, hierarchical markdown, etc. Um there's places where that works, but um there is um vector search has its own benefits and disadvantages.
**中文：** 我们确实一直在探索很多不同的选项。就我个人而言，我对市面上的任何方案都不满意。各有取舍——如果你问一些前沿实验室怎么做知识库，他们会说就是巨大的 markdown 文件、层级化的 markdown 等等。有些场景这样能用，但向量搜索也各有优缺点。

**[16:45–17:10]**
**EN:** We have a hybrid approach that kind of uh allows us to explore these different options. Personally, I want us to spend more time around like doing things like perhaps some graph databases, etc. that are going to be uh more valuable. I mean, every day on Twitter, I see something like new way of like handling memory and knowledge. Um that's a problem that we want to spend more time on.
**中文：** 我们采用的是混合方案，可以探索这些不同选项。就我个人来说，我想让我们花更多时间在比如图数据库这类可能更有价值的事情上。我是说，每天我都能在 Twitter 上看到处理记忆和知识的新方法。这是我们想投入更多时间的问题。

**[17:10–17:13]**
**EN:** I'm not happy with our solution. Go ahead.
**中文：** 我对我们的方案并不满意。请继续。

**[17:15–17:18]**
**EN:** There's hand built or
**中文：** 有 hand built 还是——

### 为什么自建而不用 Codex

**[17:21–17:43]**
**EN:** Yeah, good question. Um, value gained from using hand built solutions versus Codex. So, there's a few things. Um, I mean, one kind of boring answer is that because everything is kind of in our own infrastructure, a lot of these tools don't work in the way that you would want them to. Um, un- until recently, Codex didn't really have the option to kind of run managed agents, etc.
**中文：** 好问题。自建方案相对 Codex 带来的价值，有几点。一个比较无聊的答案是：因为一切都在我们自己的基础设施里，很多工具并不能按你想要的方式工作。直到最近，Codex 才真正有选项去运行 managed agent 之类的东西。

**[17:43–18:03]**
**EN:** or some of these things on your own infrastructure. Now, they've started offering them and we've been working with them on it, actually. But, um that was one reason why we started this way. Secondly, I think the um most Many of the places that offer these types of solutions also try to kind of lock you into either their model or some rest of their solution.
**中文：** 或者在你自己的基础设施上做这些事。现在他们开始提供了，事实上我们也在和他们合作。但这是我们当初走这条路的原因之一。其次，我认为很多提供这类方案的地方，也会试图把你锁定在他们的模型或整套方案里。

**[18:03–18:29]**
**EN:** But, the moment we kind of go down that path, then we end up in a place where if our infrastructure is overly invested in one particular provider, we move at the speed that they let us move. Uh, we've actually encountered with um that was one of the uh inference gateway providers that we used to use. Um, and basically, we would encounter scenarios where something comes out, we need it, and they're like, "Okay, uh let's talk to our GTM team.
**中文：** 但一旦走上那条路，如果我们的基础设施过度押注在某一家供应商上，我们就只能按他们允许的速度前进。我们真的遇到过——那是我们以前用过的一家推理网关供应商。基本上，我们会遇到这种场景：出了个新东西，我们需要它，而他们说：「好，我们跟 GTM 团队谈谈。

**[18:29–18:55]**
**EN:** Let's put you on the road map." Well, it's like and then by that point, it's like, "Okay, no, we need to actually move faster." Um, so that's also one of the reasons. Uh, and finally, I think the in some of these areas, we've been um consistently ahead of the curve. Like, uh talking to some of the frontier labs, um the the way that we've been doing managed agent capabilities, etc. like, they're asking us to tell them how we did it.
**中文：** 我们把你放进 roadmap 里。」到那一步，我们只能说：「不，我们实际上需要更快。」这也是原因之一。最后，我觉得在这些领域里，我们一直走在曲线前面。跟一些前沿实验室聊的时候，我们做 managed agent 能力的方式，他们反而在问我们是怎么做到的。

**[18:55–19:13]**
**EN:** Not to be bragging too much, but I think the um we feel pretty confident in our engineering and kind of our road map. So, that's also uh been well. I don't think this approach works well for everybody, but I think we have a unique um coalition of circumstances that allow for us to do that. Good.
**中文：** 不太想吹牛，但我们对自己的工程能力和路线图相当有信心。这也是一个原因。我不认为这条路对所有人都行得通，但我认为我们有一组独特条件的组合，才让我们能这么做。好。

### 评测与记忆：世界状态快照仍未解决

**[19:13–19:16]**
**EN:** Can you talk a bit about your
**中文：** 你能谈谈你们的——

**[19:24–19:44]**
**EN:** Um yeah. So, just to make sure I understand your question correctly. What are some of the best practices of how we integrate the rest of this into eval and memory? Right. Um so, I think the we started at a place where, you know, we log everything, like I said, every tool call, input, output, etc. Just hotel logging. And that goes into our evaluation system.
**中文：** 好。为确保我理解正确：你的问题是，在把其他部分整合进评测和记忆方面，有哪些最佳实践？对。我想我们是从「记录一切」开始的——像我说的，每次工具调用、输入、输出等等，全部记日志（字幕的 "hotel logging" 应为 "total logging"），然后送进评测系统。

**[19:44–20:05]**
**EN:** Um the challenge that we found with that, and we it's kind of an open problem, I would say, is that um when you're kind of trying to evaluate like a tool call, I mean, we have like, for example, a support bot agent that we run in Slack. And we want to evaluate that agent. Let's say, what if we ran this agent on a different model?
**中文：** 我们发现的挑战——我想说这是个开放问题——是当你想评测一次工具调用时。比如我们有一个在 Slack 里运行的 support bot agent，我们想评测它：假设换一个模型来跑这个 agent 会怎样？

**[20:05–20:29]**
**EN:** Well, the support bot is leveraging a bunch of tools that depend on the state of the world that were different at the time when you ran it. And that's the pretty like typical problem. Um we've been working on basically things like, can we snapshot world states with these tools? And depending on the system that it ingresses with, it's, you know, there's different answers to that question. If you're looking at some like trading back test database, easy.
**中文：** 这个 support bot 用了一堆工具，而这些工具依赖的世界状态，和最初运行时的状态已经不一样了。这是很典型的问题。我们一直在研究：能不能给这些工具做世界状态快照？答案取决于它接入的系统。如果是交易回测数据库，很容易。

**[20:29–20:54]**
**EN:** Like that you can always point in time. That's what we do. But if you're looking at some other system, like if you're looking at Slack, for example, what was the state of Slack when this was originally evaluated? Maybe there's some ways to kind of replay Slack from a particular point in time, but other systems, not really. So, we kind of try to assign the confidence value as to how well we can point in time this particular tool invocation.
**中文：** 你总能指向某个时间点，我们就是这么做的。但如果是别的系统，比如 Slack——最初评测时 Slack 的状态是什么？也许有办法从某个时间点回放 Slack，但其他系统就真不行。所以我们试着给每次工具调用标注一个「时间点可信度」，表示我们能在多大程度上把它定位到过去某个时刻。

**[20:54–21:12]**
**EN:** And we still log it as such. And when we're rerunning the eval, we will run the tool with kind of saying, okay, I want to kind of the snapshot. We have like a proxy around the MCPs. But, you know, it's imperfect. And I don't know if there's a perfect solution other than just record, you know, everything.
**中文：** 我们仍然照原样记录下来。重跑评测时，我们会带着「我要那个快照」的意思去跑工具——我们在 MCP 外面包了一层代理。但你知道，这并不完美。除了把一切记录下来，我不知道有没有什么完美解法。

### 智能体膨胀：从功能并集到多智能体编排

**[21:15–21:20]**
**EN:** Yeah, I maybe I talk time for one more? Good.
**中文：** 好，我大概还能再讲一个，可以吗？好。

**[21:31–21:57]**
**EN:** Yeah. That's a very classic problem that we've actually run into several times. You know, we had this one team that built an agent that did like coding and like analysis with them. It was kind of scoped to their repo and it was like, well, what if we also had worked with this team and have their thing also come to us and immediately kind of explodes in complexity. Now it's checking out multiple repos that have different off, etc. like typical problem.
**中文：** 这是个非常经典的问题，我们实际上遇到过好几次。有一个团队做了一个 agent，帮他们写代码和分析，范围限定在他们自己的 repo 里。后来我们又和另一个团队合作，也想让他们的东西接进来，复杂度立刻爆炸——现在要 checkout 多个权限不同的 repo，典型问题。

**[21:57–22:17]**
**EN:** So, initially our solution was explore, okay, what if we like literally just did that? What if we just made the new agent that just had a union of the functionality, but often times that ends up, you know, a lot of tech debt, works very poorly, etc. I think our current answer to that type of paradigm is obviously every agent is version, etc.
**中文：** 起初我们的解决思路是探索：要不就直接这么干？做一个功能并集的新 agent？但这样往往带来大量技术债，跑得很差等等。我想我们目前对这类情况的答案是：当然，每个 agent 都要有版本管理等等。

**[22:17–22:35]**
**EN:** So, you can if it's small increments, you can push a new version to the agent, make make new capabilities, but going forward we would more encourage people to basically leverage our agent gateway where rather than one agent having like a 10 different things that it does, scope your agents to like a task that they're good at.
**中文：** 所以如果是小增量，你可以给 agent 推一个新版本、加新能力。但往前看，我们更鼓励大家利用我们的 agent gateway——不要让一个 agent 做十件不同的事，而是把 agent 限定在它擅长的一项任务上。

**[22:35–23:00]**
**EN:** You can easily measure them at, you can easily manage the life cycle of it and then there'll be another agent that it can talk to easily as if it was, you know, kind of operating on itself because we kind of have this construct of agents being able to go through one ledger, spin up each other, etc. And that will help us scale these types of functionality more effectively rather than just bloating one agent to do everything.
**中文：** 这样你能轻松度量它、管理它的生命周期；然后会有另一个 agent 能轻松地和它对话，就像它自己在运作一样——因为我们有这样的结构：agent 可以通过统一账本互相唤起等等。这会帮我们更有效地扩展这类功能，而不是把一个 agent 撑得什么都做。

**[23:00–23:18]**
**EN:** It becomes kind of like a multi-agent orchestration problem, but you know, that's I think keeping things more measurable is really important because if you really bloat the agent then you can end up in scenarios where like, you know, some of the functionality gets better, some gets worse, and you can't really, you know, tweak it easily.
**中文：** 这变成了一个多智能体编排问题。但我认为，保持可测量性非常重要——因为如果你真把 agent 撑得太臃肿，就可能出现某些功能变好、某些变差，而你就没法轻松调优了。
