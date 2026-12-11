---
layout: post
title: "从整理 Downloads 开始，搭一个 Agent Harness"
date: 2026-12-11
category: tech
tags:
- AI
- agent-harness
---

![Philip Oroni 的封面作品](https://plus.unsplash.com/premium_photo-1725985758251-b49c6b581d17?q=80&w=1740&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D)

封面图片 · [Philip Oroni](https://unsplash.com/@philipsfuture)

DeepLearning.AI 有一门讲 Agent Harness 的短课，练习用的是电脑上的 `Downloads/`。我试的那次，练习环境用的是 `gpt-6-luna`，网页上看得到文件整理 Agent 调了哪些工具。我就接着问聊天窗口，这些工具方法写在哪儿？它给了一个很具体的文件名，`server.mjs`。

拿移动文件这一步来说。模型可以提出「把这份行程移到旅游目录」，真正去移动文件的是程序。程序把移动结果交回去，模型才有依据说这份文件处理好了，再去看下一份。**一次模型请求、一次工具执行，再把结果送回模型。这样一轮接一轮，就是 Agent Loop。**

那 **Agent Harness** 是什么？可以先把它理解成围在模型外面的那层程序。它把任务、工具说明和每轮执行的结果交给模型。模型给出工具名和参数，程序按规则执行。做完了就收尾，需要人来决定时就先等一等。工具权限和用户偏好，也由这层程序来管。

Anthropic 把工作流和智能体都归入 **agentic systems**。他们区分两者时，关注的是谁决定执行路径。**Workflow（工作流）** 由代码预先安排模型和工具怎么配合。**Agent（智能体）** 则让模型根据执行中拿到的信息，自己决定下一步做什么、用哪个工具。Anthropic 原文的说法是「LLMs dynamically direct their own processes and tool usage」。 [Anthropic · Building effective agents](https://www.anthropic.com/research/building-effective-agents)

还是拿 Downloads 来说。假如程序规定每份文件都依次经过「读内容、请模型选类别、移到对应目录」，这就是工作流。课程里的 Agent 会拿到目录清单后再决定先读哪一份，读完以后再看要不要建目录，遇到拿不准的分类也可以问人。

## 一份行程是怎么搬家的 -- 工具调用（Tool Call）

在课程的动手练习里，可以先请编码智能体用 OpenWorker Harness SDK 把网页和后端搭起来，再在网页里指定要整理的目录。后端要实现列目录、读文件这些函数，还得给模型一份工具说明，写清每个工具的名字、用途和参数。 [课程的动手练习](https://learn.deeplearning.ai/courses/agent-harness-engineering/lesson/jcyi75/practice-build-with-andrew)

就拿一份叫 `行程.txt` 的文件做个例子。用户说「帮我整理 Downloads」，模型先请求 `list_dir()`。有了目录清单，它才知道要处理哪些文件。如果要删除空子目录，删除工具可以在动手前再检查一次，确认它确实是空的。至于这个行程，光看文件名还不知道是开会还是出游，于是模型请程序用 `read_file()` 读一下。

读到工具返回的内容，模型才知道这是带孩子出去玩的行程。假如这次决定放进「旅游」，而目录还没建好，程序得先跑一次 `mk_dir()`。建好之后，模型才能继续请求 `move_file()`。碰到同名文件时，工具可以回一条冲突信息，模型就能停下来问用户这两份行程怎么处理。移动工具返回成功，模型才有依据说「这份行程已经放进旅游了」。

我觉得这正是整理目录这个例子好懂的地方。你能看出前一步给了模型什么，它又为什么会接着做下一步。把场景换到写代码，给模型接上 `read_file()` 和 `execute_command()`，它可以读代码，跑测试看看哪里失败了，再根据报错决定怎么修。到了客服场景，先用 `look_up_purchase()` 查到订单，再判断这笔退款能不能交给 `issue_refund()` 处理。任务和工具换了，拿结果来决定下一步的过程还在。

## 有些文件，工具得先拦下来 -- 安全护栏（Guardrail）

还是这个 Downloads。假如里面还有一份 `deploy.key`，模型可能也想看看里面写了什么。要保护这个文件，读取函数可以在打开它之前检查后缀，碰到 `.key` 或 `.token` 就跳过。程序把跳过的原因告诉模型，它可以接着整理其他文件。

普通文本里也可能夹着 API 密钥。课程演示了怎么在工具返回内容前，先遮蔽识别出的密钥。移动保密文件时，哪怕模型已经给出了源文件和目标路径，程序也要等用户确认才动手。权限检查写在代码里，每次执行工具时都会生效。 [课程的安全护栏一节](https://learn.deeplearning.ai/courses/agent-harness-engineering/lesson/rm38gd/agent-safety%3A-implementing-guardrails)

## 亲子旅行，放「旅游」还是「孩子」？-- 记忆（Memory）

确定文件可以移动以后，那份行程还有个挺实际的问题。它既是孩子的活动，也是一次旅行。要是我找车票和住宿信息时习惯先打开「旅游」，就可以告诉 Agent，以后亲子旅行的材料都往那里放。

程序可以把这条偏好写进 `memory.md`，也可以放到它会读取的 `AGENTS.md` 或数据库里。下次整理一个新目录，Harness 把这条偏好连同新任务一起交给模型。这样，再碰到亲子旅行的材料，它就知道我通常会去哪里找。这就是课程里讲的记忆。上次工具的结果帮模型继续手上的活，这条偏好留给下一次整理。

这门课标的是 1 小时 3 分钟，还可以在练习里边做边问。我挺推荐跟着做一次。读到 Agent Loop 这个词时，可以停下来选一条工具调用，从模型给出的参数追到函数的返回值，再去看这个返回值怎样影响下一步。这比单独背一遍 Agent Harness 的定义容易记得多。 [Agent Harness Engineering](https://www.deeplearning.ai/courses/agent-harness-engineering)
