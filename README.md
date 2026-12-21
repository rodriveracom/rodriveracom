# Rod Rivera

I build open-source software for long-running AI agents and teach modern machine learning. I'm a senior engineer at [Rasa](https://rasa.com), a Professor of the Practice in AI at ITAM and the author of [Prof Rod](https://profrod.ai). I have a PhD in machine learning.

I spend a lot of my time thinking about what happens the morning after we leave hundreds of coding agents running overnight. Which ones made progress? Which are waiting for us? If two agents made decisions based on yesterday's version of the same file, whose work needs another look?

## What I'm building

### [Dostoevsky](https://github.com/rodriveracom/dostoevsky) - Memory and event streams

An agent needs to remember that a decision was made, even after someone reverses it. How do we preserve both decisions while making sure a search for current instructions returns the right one?

Dostoevsky combines a durable event log, versioned records with lexical search and a workflow store. I'm working on keeping memory use and restart times low as the history grows.

### [Pomar](https://github.com/rodriveracom/pomar) - Isolated environments on Apple Silicon

I want to give each coding agent its own machine, disconnect while it works and come back to the same running session. Pomar uses Apple's virtualisation framework to run isolated Linux environments for coding agents and disposable CI jobs.

### Tools I use to keep track of the work

| Project | What it does |
| --- | --- |
| [HarnessDoctor](https://github.com/rodriveracom/harnessdoctor) | Shows which Claude Code, Codex and shell sessions in tmux are busy, idle, stuck or waiting for you. |
| [OpenAgentInbox](https://github.com/rodriveracom/openagentinbox) | Gives each agent an inbox so they can communicate and coordinate themselves. |
| [OpenPassword](https://github.com/rodriveracom/openpassword) | Lets us grant an agent access to specific operations for a limited time while keeping provider keys on our server. |

I'm also working on **Nonlinear**, where I explore how agents divide a project, review each other's work and bring the changes back together.

## What I'm trying to find out

- Given the same time and token budget, when does a team of agents outperform a single agent?
- How much of an improvement comes from the model, and how much comes from changing the tools, memory and control loop around it?
- If one person can delegate most of an organisation's work to agents, which decisions still need their attention? I started [Zero Employee](https://zeroemployee.org) to investigate that question.

## What I teach

I write [Prof Rod](https://profrod.ai) for aspiring research engineers and scientists.

**[Build Your Always-On AI Agent From Scratch](https://profrod.ai/book)** is my free Python book on how always-on agents use tools, remember past work and recover after interruptions. The [companion notebooks and exercises](https://github.com/profrodai/profrodai-resources) live at [@profrodai](https://github.com/profrodai).

---

[Personal site](https://rodrivera.com) * [Research notes](https://www.profrod.ai/notes) * [YouTube](https://youtube.com/@profrodai) * [LinkedIn](https://www.linkedin.com/in/profrodai)
