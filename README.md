# Awesome Go with stars

<a href="https://awesome-go.com/"><img align="right" src="https://github.com/avelino/awesome-go/raw/main/tmpl/assets/logo.png" alt="awesome-go" title="awesome-go" /></a>

[![Build Status](https://github.com/avelino/awesome-go/actions/workflows/tests.yaml/badge.svg?branch=main)](https://github.com/avelino/awesome-go/actions/workflows/tests.yaml?query=branch%3Amain)
[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) ⭐ 546,375 | 🐛 102 | 📅 2026-09-02
[![Slack Widget](https://img.shields.io/badge/join-us%20on%20slack-gray.svg?longCache=true\&logo=slack\&colorB=red)](https://gophers.slack.com/messages/awesome)
[![Netlify Status](https://api.netlify.com/api/v1/badges/83a6dcbe-0da6-433e-b586-f68109286bd5/deploy-status)](https://app.netlify.com/sites/awesome-go/deploys)
[![Track Awesome List](https://www.trackawesomelist.com/badge.svg)](https://www.trackawesomelist.com/avelino/awesome-go/)
[![Last Commit](https://img.shields.io/github/last-commit/avelino/awesome-go)](https://github.com/avelino/awesome-go/commits/main)

We use the *[Golang Bridge](https://github.com/gobridge/about-us/blob/master/README.md) ⭐ 449 | 🐛 2 | 📅 2023-12-01* community Slack for instant communication, follow the [form here to join](https://invite.slack.golangbridge.org/).

<a href="https://www.producthunt.com/posts/awesome-go?utm_source=badge-featured&utm_medium=badge&utm_souce=badge-awesome-go" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=291535&theme=light" alt="awesome-go - Curated list of awesome Go frameworks, libraries and software | Product Hunt" style="width: 250px; height: 54px;" width="250" height="54" /></a>

**Sponsorships:**

*Special thanks to*

<div align="center">
<table cellpadding="5">
<tbody align="center">
<tr>
<td colspan="2">
<a href="https://bit.ly/awesome-go-digitalocean">
<img src="https://avelino.run/sponsors/do_logo_horizontal_blue-210.png" width="200" alt="Digital Ocean">
</a>
</td>
</tr>
</tbody>
</table>
</div>

**Awesome Go has no monthly fee***, but we have employees who **work hard** to keep it running. With money raised, we can repay the effort of each person involved! You can see how we calculate our billing and distribution as it is open to the entire community. Want to be a supporter of the project click [here](mailto:avelinorun+oss@gmail.com?subject=awesome-go%3A%20project%20support).*

> A curated list of awesome Go frameworks, libraries, and software. Inspired by [awesome-python](https://github.com/vinta/awesome-python) ⭐ 338,541 | 🐛 22 | 🌐 Python | 📅 2026-11-28.

**Contributing:**

Please take a quick gander at the [contribution guidelines](https://github.com/avelino/awesome-go/blob/main/CONTRIBUTING.md) first. Thanks to all [contributors](https://github.com/avelino/awesome-go/graphs/contributors); you rock!

> *If you see a package or project here that is no longer maintained or is not a good fit, please submit a pull request to improve this file. Thank you!*

## Contents

<details>
<summary>Expand contents</summary>

* [Awesome Go](#awesome-go)
  * [Contents](#contents)
  * [Actor Model](#actor-model)
  * [Artificial Intelligence](#artificial-intelligence)
  * [Audio and Music](#audio-and-music)
  * [Authentication and Authorization](#authentication-and-authorization)
  * [Blockchain](#blockchain)
  * [Bot Building](#bot-building)
  * [Build Automation](#build-automation)
  * [Command Line](#command-line)
    * [Advanced Console UIs](#advanced-console-uis)
    * [Standard CLI](#standard-cli)
  * [Configuration](#configuration)
  * [Continuous Integration](#continuous-integration)
  * [CSS Preprocessors](#css-preprocessors)
  * [Data Integration Frameworks](#data-integration-frameworks)
  * [Data Structures and Algorithms](#data-structures-and-algorithms)
    * [Bit-packing and Compression](#bit-packing-and-compression)
    * [Bit Sets](#bit-sets)
    * [Bloom and Cuckoo Filters](#bloom-and-cuckoo-filters)
    * [Data Structure and Algorithm Collections](#data-structure-and-algorithm-collections)
    * [Iterators](#iterators)
    * [Maps](#maps)
    * [Miscellaneous Data Structures and Algorithms](#miscellaneous-data-structures-and-algorithms)
    * [Nullable Types](#nullable-types)
    * [Queues](#queues)
    * [Sets](#sets)
    * [Text Analysis](#text-analysis)
    * [Trees](#trees)
    * [Pipes](#pipes)
  * [Database](#database)
    * [Caches](#caches)
    * [Databases Implemented in Go](#databases-implemented-in-go)
    * [Database Schema Migration](#database-schema-migration)
    * [Database Tools](#database-tools)
    * [SQL Query Builders](#sql-query-builders)
  * [Database Drivers](#database-drivers)
    * [Interfaces to Multiple Backends](#interfaces-to-multiple-backends)
    * [Relational Database Drivers](#relational-database-drivers)
    * [NoSQL Database Drivers](#nosql-database-drivers)
    * [Search and Analytic Databases](#search-and-analytic-databases)
  * [Date and Time](#date-and-time)
  * [Distributed Systems](#distributed-systems)
  * [Dynamic DNS](#dynamic-dns)
  * [Email](#email)
  * [Embeddable Scripting Languages](#embeddable-scripting-languages)
  * [Error Handling](#error-handling)
  * [File Handling](#file-handling)
  * [Financial](#financial)
  * [Forms](#forms)
  * [Functional](#functional)
  * [Game Development](#game-development)
  * [Generators](#generators)
  * [Geographic](#geographic)
  * [Go Compilers](#go-compilers)
  * [Goroutines](#goroutines)
  * [GUI](#gui)
  * [Hardware](#hardware)
  * [Images](#images)
  * [IoT (Internet of Things)](#iot-internet-of-things)
  * [Job Scheduler](#job-scheduler)
  * [JSON](#json)
  * [Logging](#logging)
  * [Machine Learning](#machine-learning)
  * [Messaging](#messaging)
  * [Microsoft Office](#microsoft-office)
    * [Microsoft Excel](#microsoft-excel)
    * [Microsoft Word](#microsoft-word)
  * [Miscellaneous](#miscellaneous)
    * [Dependency Injection](#dependency-injection)
    * [Project Layout](#project-layout)
    * [Strings](#strings)
    * [Uncategorized](#uncategorized)
  * [Natural Language Processing](#natural-language-processing)
    * [Language Detection](#language-detection)
    * [Morphological Analyzers](#morphological-analyzers)
    * [Slugifiers](#slugifiers)
    * [Tokenizers](#tokenizers)
    * [Translation](#translation)
    * [Transliteration](#transliteration)
  * [Networking](#networking)
    * [HTTP Clients](#http-clients)
  * [OpenGL](#opengl)
  * [ORM](#orm)
  * [Package Management](#package-management)
  * [Performance](#performance)
  * [Query Language](#query-language)
  * [Reflection](#reflection)
  * [Resource Embedding](#resource-embedding)
  * [Science and Data Analysis](#science-and-data-analysis)
  * [Security](#security)
  * [Serialization](#serialization)
  * [Server Applications](#server-applications)
  * [Stream Processing](#stream-processing)
  * [Template Engines](#template-engines)
  * [Testing](#testing)
    * [Testing Frameworks](#testing-frameworks)
    * [Mock](#mock)
    * [Fuzzing and delta-debugging/reducing/shrinking](#fuzzing-and-delta-debuggingreducingshrinking)
    * [Selenium and browser control tools](#selenium-and-browser-control-tools)
    * [Fail injection](#fail-injection)
  * [Text Processing](#text-processing)
    * [Formatters](#formatters)
    * [Markup Languages](#markup-languages)
    * [Parsers/Encoders/Decoders](#parsersencodersdecoders)
    * [Regular Expressions](#regular-expressions)
    * [Sanitation](#sanitation)
    * [Scrapers](#scrapers)
    * [RSS](#rss)
    * [Utility/Miscellaneous](#utilitymiscellaneous)
  * [Third-party APIs](#third-party-apis)
  * [Utilities](#utilities)
  * [UUID](#uuid)
  * [Validation](#validation)
  * [Version Control](#version-control)
  * [Video](#video)
  * [Web Frameworks](#web-frameworks)
    * [Middlewares](#middlewares)
      * [Actual middlewares](#actual-middlewares)
      * [Libraries for creating HTTP middlewares](#libraries-for-creating-http-middlewares)
    * [Routers](#routers)
  * [WebAssembly](#webassembly)
  * [Webhooks Server](#webhooks-server)
  * [Windows](#windows)
  * [Workflow Frameworks](#workflow-frameworks)
  * [XML](#xml)
  * [Zero Trust](#zero-trust)
  * [Code Analysis](#code-analysis)
  * [Editor Plugins](#editor-plugins)
  * [Go Generate Tools](#go-generate-tools)
  * [Go Tools](#go-tools)
  * [Software Packages](#software-packages)
    * [DevOps Tools](#devops-tools)
    * [Other Software](#other-software)
* [Resources](#resources)
  * [Benchmarks](#benchmarks)
  * [Conferences](#conferences)
  * [E-Books](#e-books)
    * [E-books for purchase](#e-books-for-purchase)
    * [Free e-books](#free-e-books)
  * [Gophers](#gophers)
  * [Meetups](#meetups)
  * [Style Guides](#style-guides)
  * [Social Media](#social-media)
    * [Twitter](#twitter)
    * [Reddit](#reddit)
  * [Websites](#websites)
    * [Tutorials](#tutorials)
    * [Guided Learning](#guided-learning)
  * [Contribution](#contribution)
  * [License](#license)

**[⬆ back to top](#contents)**

</details>

## Actor Model

*Libraries for building actor-based programs.*

* [ProtoActor](https://github.com/asynkron/protoactor-go) ⭐ 5,524 | 🐛 52 | 🌐 Go | 📅 2026-04-08 - Distributed actors for Go, C#, and Java/Kotlin.
* [Ergo](https://github.com/ergo-services/ergo) ⭐ 4,707 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - An actor-based Framework with network transparency for creating event-driven architecture in Golang. Inspired by Erlang.
* [Hollywood](https://github.com/anthdm/hollywood) ⭐ 2,349 | 🐛 28 | 🌐 Go | 📅 2026-06-06 - Blazingly fast and light-weight Actor engine written in Golang.
* [Goakt](https://github.com/Tochemey/goakt) ⭐ 397 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Fast and Distributed Actor framework using protocol buffers as message for Golang.
* [asyncmachine-go/pkg/machine](https://github.com/pancsta/asyncmachine-go/tree/main/pkg/machine) ⭐ 195 | 🐛 15 | 🌐 Go | 📅 2026-11-26 - Graph control flow library (AOP, actor, state-machine).

**[⬆ back to top](#contents)**

## Artificial Intelligence

*Libraries for building programs that leverage AI.*

* [Ollama](https://github.com/jmorganca/ollama) ⭐ 188,851 | 🐛 4,917 | 🌐 Go | 📅 2026-12-02 - Run large language models locally.
* [LocalAI](https://github.com/mudler/LocalAI) ⭐ 50,655 | 🐛 103 | 🌐 Go | 📅 2026-12-02 - Open Source OpenAI alternative, self-host AI models.
* [langchaingo](https://github.com/tmc/langchaingo) ⭐ 9,800 | 🐛 467 | 🌐 Go | 📅 2026-12-02 - LangChainGo is a framework for developing applications powered by language models.
* [mcp-go](https://github.com/mark3labs/mcp-go) ⭐ 9,276 | 🐛 71 | 🌐 Go | 📅 2026-12-01 - Go implementation of the Model Context Protocol for building MCP servers and clients in Go.
* [Genkit](https://github.com/firebase/genkit) ⭐ 6,666 | 🐛 605 | 🌐 TypeScript | 📅 2026-12-02 - Framework created by Google for building AI-powered and agentic applications in idiomatic Go.
* [trpc-agent-go](https://github.com/trpc-group/trpc-agent-go) ⭐ 1,950 | 🐛 215 | 🌐 Go | 📅 2026-12-02 - Framework for building LLM-based multi-agent systems.
* [GoModel](https://github.com/ENTERPILOT/GoModel) ⭐ 1,425 | 🐛 167 | 🌐 Go | 📅 2026-12-02 - AI gateway exposing a unified OpenAI-compatible API across OpenAI, Anthropic, Gemini, Groq, xAI, Ollama and other providers, with routing, usage tracking, rate limits, and guardrails.
* [chromem-go](https://github.com/philippgille/chromem-go) ⭐ 1,077 | 🐛 23 | 🌐 Go | 📅 2026-09-06 - Embeddable vector database for Go with Chroma-like interface and zero third-party dependencies. In-memory with optional persistence.
* [graymatter](https://github.com/angelnicolasc/graymatter) ⭐ 490 | 🐛 6 | 🌐 Go | 📅 2026-11-27 - Local persistent memory layer and MCP server for AI agents with hybrid search, knowledge graph, and TUI.
* [snip](https://github.com/edouard-claude/snip) ⭐ 487 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - CLI proxy that reduces LLM token usage by 60-90% with declarative YAML filters. Drop-in for Claude Code, Cursor, Copilot, and Gemini. rtk alternative in Go.
* [langgraphgo](https://github.com/smallnest/langgraphgo) ⭐ 311 | 🐛 5 | 🌐 Go | 📅 2026-07-16 - A Go library for building stateful, multi-actor applications with LLMs, built on the concept of LangGraph，with a lot of builtin Agent architectures.
* [ai-gateway](https://github.com/ferro-labs/ai-gateway) ⭐ 305 | 🐛 66 | 🌐 Go | 📅 2026-12-01 - OpenAI-compatible LLM gateway that routes requests across 30 providers with fallback, rate limiting, budgets, guardrails, and observability.
* [goai](https://github.com/zendev-sh/goai) ⭐ 244 | 🐛 9 | 🌐 Go | 📅 2026-11-28 - Go SDK for building AI applications. One SDK, 20+ providers. Inspired by Vercel AI SDK.
* [Cynative](https://github.com/cynative/cynative) ⭐ 236 | 🐛 51 | 🌐 Go | 📅 2026-12-02 - Framework for building security engineering AI agents in Go. Read-only by construction, built-in sandbox, 45 agent blueprints for AWS, GCP, Azure, K8s, GitHub & GitLab deep research.
* [clai](https://github.com/baalimago/clai) ⭐ 153 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Agentic harness focused on terminal workflows, following UNIX principles. No external dependencies, ideal for scripting/prototyping agentic apps, engine is also exposed as a package.
* [jargo](https://github.com/gojargo/jargo) ⭐ 117 | 🐛 7 | 🌐 Go | 📅 2026-12-02 - Framework for building real-time voice AI agents over WebRTC, wiring speech-to-text, LLMs, and text-to-speech into a streaming pipeline.
* [OllamaFarm](https://github.com/presbrey/ollamafarm) ⭐ 103 | 🐛 1 | 🌐 Go | 📅 2026-07-10 - Manage, load-balance, and failover packs of Ollamas.
* [keen-code](https://github.com/mochow13/keen-code) ⭐ 95 | 🐛 8 | 🌐 Go | 📅 2026-11-28 - A context-efficient terminal-based AI coding agent. Provider agnostic, supports MCPs, Agent Skills, Subagents, and more. Comes with a simple and straightforward TUI.
* [web-researcher-mcp](https://github.com/zoharbabin/web-researcher-mcp) ⭐ 86 | 🐛 6 | 🌐 Go | 📅 2026-12-02 - MCP server providing AI assistants with web search, content extraction, and multi-source research capabilities. Single binary, 5 search providers with circuit-breaker failover, 4-tier scraping pipeline.
* [agent-sdk-go](https://github.com/agenticenv/agent-sdk-go) ⭐ 69 | 🐛 2 | 🌐 Go | 📅 2026-12-02 - Framework for building stateful AI agents in Go.
* [skillreaper](https://github.com/thousandflowers/skillreaper) ⭐ 69 | 🐛 12 | 🌐 Go | 📅 2026-11-18 - CLI that scans AI agent session transcripts to identify and safely quarantine unused skills, MCP servers, and agents across Claude Code, Codex CLI, Hermes, OpenCode, Cursor, and OpenClaw.
* [claude-code-go](https://github.com/lancekrogers/claude-code-go) ⭐ 59 | 🐛 0 | 🌐 Go | 📅 2026-11-12 - Go library for driving the Claude Code CLI non-interactive prompt surface from Go programs.
* [zenflow](https://github.com/zendev-sh/zenflow) ⭐ 59 | 🐛 1 | 🌐 Go | 📅 2026-11-02 - Multi-agent orchestration & workflow engine. Declarative YAML workflows, LLM coordinator with hub-and-spoke mailboxes, race-safe delivery. One YAML file, one Go binary. Runs on any goai-supported provider.
* [otellix](https://github.com/oluwajubelo1/otellix) ⭐ 56 | 🐛 0 | 🌐 Go | 📅 2026-11-04 - OpenTelemetry-native LLM observability and budget guardrails for cost-constrained production environments.
* [hotplex](https://github.com/hrygo/hotplex) ⭐ 53 | 🐛 2 | 🌐 Go | 📅 2026-10-09 - AI Agent runtime engine with long-lived sessions for Claude Code, OpenCode, pi-mono and other CLI AI tools. Provides full-duplex streaming, multi-platform integrations, and secure sandbox.
* [ai](https://github.com/joakimcarlsson/ai) ⭐ 50 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - A Go toolkit for building AI agents and applications across multiple providers with unified LLM, embeddings, tool calling, and MCP integration.
* [gleann](https://github.com/tevfik/gleann) ⭐ 48 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Local vector search engine, codebase intelligence graph, and persistent memory with MCP support.
* [AegisFlow](https://github.com/saivedant169/AegisFlow) ⭐ 43 | 🐛 8 | 🌐 Go | 📅 2026-12-01 - AI gateway for routing, securing, and monitoring LLM traffic across 10+ providers. OpenAI-compatible API, WASM policy plugins, canary rollouts, real-time dashboard.
* [miro-mcp-server](https://github.com/olgasafonova/miro-mcp-server) ⭐ 33 | 🐛 1 | 🌐 Go | 📅 2026-11-30 - MCP server that lets AI assistants read and edit Miro boards, including sticky notes, shapes, connectors, frames, and mind maps.
* [agy-mcp](https://github.com/tphakala/agy-mcp) ⭐ 31 | 🐛 10 | 🌐 Go | 📅 2026-12-01 - Model Context Protocol (MCP) server wrapping the Antigravity CLI to run prompts and peer reviews.
* [codex-sdk-go](https://github.com/pmenglund/codex-sdk-go) ⭐ 25 | 🐛 4 | 🌐 Go | 📅 2026-11-24 - Go SDK for the OpenAI Codex app-server with streaming, approval callbacks, and structured output.
* [routex](https://github.com/Ad3bay0c/routex) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - YAML-driven multi-agent AI runtime for Go with Erlang-style supervision, MCP tool server support, and a CLI.
* [Aetheris](https://github.com/Colin4k1024/Aetheris) ⚠️ Archived - AI Agent execution runtime with event sourcing, checkpoint recovery, and At-Most-Once execution guarantee. Written in Go.
* [KafClaw](https://github.com/KafClaw/KafClaw) ⭐ 21 | 🐛 6 | 🌐 Go | 📅 2026-12-02 - Agent runtime that connects AI agents through Kafka topics, with groups, an orchestrator, shared memory and skill routing.
* [genieacs-mcp](https://github.com/GeiserX/genieacs-mcp) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - MCP server that lets AI assistants search and manage TR-069 routers, ONTs and other CPE devices through GenieACS.
* [crewai-go](https://github.com/rhgs/crewai-go) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2026-09-23 - Idiomatic Go port of CrewAI (multi-agent orchestration). Zero dependencies, stdlib only.
* [llm-box](https://github.com/alib8b8/llm-box) ⭐ 16 | 🐛 4 | 🌐 Go | 📅 2026-11-03 - Terminal-based AI workflow engine with YAML-driven pipelines, 20+ LLM providers (DeepSeek, Qwen, GLM, Mistral, etc.), and a TUI for workflow management.
* [localaik](https://github.com/harshaneel/localaik) ⭐ 16 | 🐛 2 | 🌐 Go | 📅 2026-08-06 - LocalStack-style local emulation of OpenAI and Gemini APIs; single Docker container, llama.cpp + Gemma 3 backend.
* [semantic-search](https://github.com/DavidBelicza/semantic-search) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2026-08-18 - Meaning-based search over PDF, Markdown, DOCX, source code, and other file types, using generative AI embedding models to vectorize files into a vector database.
* [Smeldr](https://github.com/Smeldr/core) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2026-11-24 - AI-native content backend with typed lifecycle management, native MCP tools for every content type, and zero runtime dependencies.
* [golem](https://github.com/abubakarsiddik31/golem) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-11-27 - Framework for building dependable AI agents with typed dependencies, zero external dependencies, and native MCP support.
* [dakera-go](https://github.com/dakera-ai/dakera-go) ⭐ 7 | 🐛 1 | 🌐 Go | 📅 2026-11-04 - Official Go client SDK for the Dakera self-hosted agent memory server, providing typed interfaces for memory store/recall, session management, namespace operations, and decay configuration.
* [thermal](https://github.com/jadmadi/thermal) ⭐ 4 | 🐛 1 | 🌐 Go | 📅 2026-11-07 - Terminal contribution heatmap, streak tracker, and token leaderboard for AI coding assistants.

**[⬆ back to top](#contents)**

## Audio and Music

*Libraries for manipulating audio and music.*

* [Oto](https://github.com/hajimehoshi/oto) ⭐ 1,989 | 🐛 22 | 🌐 Go | 📅 2026-11-14 - A low-level library to play sound on multiple platforms.
* [PortAudio](https://github.com/gordonklaus/portaudio) ⭐ 845 | 🐛 7 | 🌐 Go | 📅 2026-11-21 - Go bindings for the PortAudio audio I/O library.
* [beep](https://github.com/gopxl/beep) ⭐ 604 | 🐛 77 | 🌐 Go | 📅 2025-07-16 - A simple library for playback and audio manipulation.
* [music-theory](https://github.com/go-music-theory/music-theory) ⭐ 465 | 🐛 1 | 🌐 Go | 📅 2026-01-21 - Music theory models in Go.
* [GoAudio](https://github.com/DylanMeeus/GoAudio) ⭐ 442 | 🐛 9 | 🌐 Go | 📅 2024-04-23 - Native Go Audio Processing Library.
* [malgo](https://github.com/gen2brain/malgo) ⭐ 441 | 🐛 1 | 🌐 C | 📅 2026-11-14 - Mini audio library.
* [id3v2](https://github.com/bogem/id3v2) ⭐ 369 | 🐛 25 | 🌐 Go | 📅 2023-10-28 - ID3 decoding and encoding library for Go.
* [flac](https://github.com/mewkiz/flac) ⭐ 368 | 🐛 10 | 🌐 Go | 📅 2026-08-19 - Native Go FLAC encoder/decoder with support for FLAC streams.
* [gaad](https://github.com/Comcast/gaad) ⭐ 136 | 🐛 2 | 🌐 Go | 📅 2023-01-27 - Native Go AAC bitstream parser.
* [minimp3](https://github.com/tosone/minimp3) ⭐ 135 | 🐛 0 | 🌐 C | 📅 2026-10-10 - Lightweight MP3 decoder library.
* [gosamplerate](https://github.com/dh1tw/gosamplerate) ⭐ 39 | 🐛 0 | 🌐 Go | 📅 2024-01-28 - libsamplerate bindings for go.
* [go-mpris](https://github.com/leberKleber/go-mpris) ⭐ 23 | 🐛 2 | 🌐 Go | 📅 2024-11-02 - Client for mpris dbus interfaces.
* [go-audio-resampler](https://github.com/tphakala/go-audio-resampler) ⭐ 12 | 🐛 6 | 🌐 Go | 📅 2026-11-30 - Pure-Go, high-quality audio resampler with SIMD acceleration.
* [go-aac](https://github.com/tphakala/go-aac) ⭐ 8 | 🐛 5 | 🌐 Go | 📅 2026-11-26 - Pure-Go AAC-LC encoder and decoder ported from FFmpeg.
* [go-flac](https://github.com/tphakala/go-flac) ⭐ 5 | 🐛 7 | 🌐 Go | 📅 2026-11-26 - Native Go FLAC encoder and decoder with SIMD acceleration.
* [go-wav](https://github.com/tphakala/go-wav) ⭐ 5 | 🐛 6 | 🌐 Go | 📅 2026-11-30 - Pure-Go WAV/RIFF reader and writer with RF64 and BW64 support for files larger than 4 GiB.
* [go-opus](https://github.com/tphakala/go-opus) ⭐ 4 | 🐛 15 | 🌐 Go | 📅 2026-11-27 - Native Go implementation of the Opus audio codec (RFC 6716) with RFC-compliant decoder.
* [voxrai-ai](https://github.com/Voxray-AI/Voxray) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-06-15 - AI voice agents with a JSON configuration, STT → LLM → TTS pipelines over WebSocket and WebRTC.
* [go-resample](https://github.com/gojargo/go-resample) ⭐ 1 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Pure-Go (no cgo) audio sample-rate converter with sinc, linear, and zero-order-hold converters.
* [gocue](https://github.com/iSerganov/gocue) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-10-14 - Audio analysis CLI that detects cue-in, cue-out, and overlay points and measures EBU R128 loudness, emitting JSON for Liquidsoap.

**[⬆ back to top](#contents)**

## Authentication and Authorization

*Libraries for implementing authentication and authorization.*

* [casbin](https://github.com/hsluoyz/casbin) ⭐ 20,526 | 🐛 39 | 🌐 Go | 📅 2026-11-25 - Authorization library that supports access control models like ACL, RBAC, and ABAC.
* [jwt-go](https://github.com/golang-jwt/jwt) ⭐ 9,282 | 🐛 56 | 🌐 Go | 📅 2026-12-01 - A full featured implementation of JSON Web Tokens (JWT). This library supports the parsing and verification as well as the generation and signing of JWTs.
* [spicedb](https://github.com/authzed/spicedb) ⭐ 7,256 | 🐛 205 | 🌐 Go | 📅 2026-12-02 - A Zanzibar-inspired database that enables fine-grained authorization.
* [goth](https://github.com/markbates/goth) ⭐ 6,627 | 🐛 147 | 🌐 Go | 📅 2026-02-11 - provides a simple, clean, and idiomatic way to use OAuth and OAuth2. Handles multiple providers out of the box.
* [openfga](https://github.com/openfga/openfga) ⭐ 6,233 | 🐛 263 | 🌐 Go | 📅 2026-12-01 - Implementation of fine-grained authorization based on the "Zanzibar: Google's Consistent, Global Authorization System" paper. Backed by [CNCF](https://www.cncf.io/).
* [oauth2](https://github.com/golang/oauth2) ⭐ 5,911 | 🐛 64 | 🌐 Go | 📅 2026-11-09 - Successor of goauth2. Generic OAuth 2.0 package that comes with JWT, Google APIs, Compute Engine, and App Engine support.
* [keto](https://github.com/ory/keto) ⭐ 5,425 | 🐛 78 | 🌐 Go | 📅 2026-09-04 - Open Source (Go) implementation of "Zanzibar: Google's Consistent, Global Authorization System". Ships gRPC, REST APIs, newSQL, and an easy and granular permission language. Supports ACL, RBAC, and other access models.
* [authboss](https://github.com/volatiletech/authboss) ⭐ 4,203 | 🐛 41 | 🌐 Go | 📅 2026-07-10 - Modular authentication system for the web. It tries to remove as much boilerplate and "hard things" as possible so that each time you start a new web project in Go, you can plug it in, configure it, and start building your app without having to build an authentication system each time.
* [scs](https://github.com/alexedwards/scs) ⭐ 2,646 | 🐛 25 | 🌐 Go | 📅 2026-11-19 - Session Manager for HTTP servers.
* [jwx](https://github.com/lestrrat-go/jwx) ⭐ 2,447 | 🐛 2 | 🌐 Go | 📅 2026-11-30 - Go module implementing various JWx (JWA/JWE/JWK/JWS/JWT, otherwise known as JOSE) technologies.
* [gologin](https://github.com/dghubble/gologin) ⭐ 1,957 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - chainable handlers for login with OAuth1 and OAuth2 authentication providers.
* [osin](https://github.com/openshift/osin) ⭐ 1,935 | 🐛 3 | 🌐 Go | 📅 2026-08-17 - Golang OAuth2 server library.
* [oidc](https://github.com/zitadel/oidc) ⭐ 1,930 | 🐛 51 | 🌐 Go | 📅 2026-12-01 - Easy to use OpenID Connect client and server library written for Go and certified by the OpenID Foundation.
* [loginsrv](https://github.com/tarent/loginsrv) ⭐ 1,925 | 🐛 27 | 🌐 Go | 📅 2021-02-27 - JWT login microservice with pluggable backends such as OAuth2 (Github), htpasswd, osiam.
* [gorbac](https://github.com/mikespook/gorbac) ⭐ 1,674 | 🐛 4 | 🌐 Go | 📅 2026-07-21 - provides a lightweight role-based access control (RBAC) implementation in Golang.
* [paseto](https://github.com/o1egl/paseto) ⭐ 940 | 🐛 8 | 🌐 Go | 📅 2023-02-25 - Golang implementation of Platform-Agnostic Security Tokens (PASETO).
* [jwt](https://github.com/cristalhq/jwt) ⭐ 687 | 🐛 2 | 🌐 Go | 📅 2025-06-22 - Safe, simple, and fast JSON Web Tokens for Go.
* [go-guardian](https://github.com/shaj13/go-guardian) ⭐ 613 | 🐛 14 | 🌐 Go | 📅 2024-07-25 - Go-Guardian is a golang library that provides a simple, clean, and idiomatic way to create powerful modern API and web authentication that supports LDAP, Basic, Bearer token, and Certificate based authentication.
* [go-jose](https://github.com/go-jose/go-jose) ⭐ 554 | 🐛 69 | 🌐 Go | 📅 2026-11-18 - Fairly complete implementation of the JOSE working group's JSON Web Token, JSON Web Signatures, and JSON Web Encryption specs.
* [jwt](https://github.com/pascaldekloe/jwt) ⭐ 360 | 🐛 0 | 🌐 Go | 📅 2023-04-29 - Lightweight JSON Web Token (JWT) library.
* [authula](https://github.com/Authula/authula) ⭐ 283 | 🐛 11 | 🌐 Go | 📅 2026-11-22 - Authentication library and standalone auth server that can be embedded in a Go app or run as a service.
* [jeff](https://github.com/abraithwaite/jeff) ⭐ 270 | 🐛 2 | 🌐 Go | 📅 2025-01-23 - Simple, flexible, secure, and idiomatic web session management with pluggable backends.
* [gosession](https://github.com/Kwynto/gosession) ⭐ 257 | 🐛 0 | 🌐 Go | 📅 2024-07-31 - This is quick session for net/http in GoLang. This package is perhaps the best implementation of the session mechanism, or at least it tries to become one.
* [jwt-auth](https://github.com/adam-hanna/jwt-auth) ⭐ 237 | 🐛 4 | 🌐 Go | 📅 2021-08-01 - JWT middleware for Golang http servers with many configuration options.
* [goiabada](https://github.com/leodip/goiabada) ⭐ 205 | 🐛 78 | 🌐 Go | 📅 2026-12-02 - An open-source authentication and authorization server supporting OAuth2 and OpenID Connect.
* [otpgen](https://github.com/grijul/otpgen) ⭐ 146 | 🐛 1 | 🌐 Go | 📅 2024-01-17 - Library to generate TOTP/HOTP codes.
* [sessionup](https://github.com/swithek/sessionup) ⭐ 131 | 🐛 3 | 🌐 Go | 📅 2025-03-20 - Simple, yet effective HTTP session management and identification package.
* [sjwt](https://github.com/brianvoe/sjwt) ⭐ 123 | 🐛 3 | 🌐 Go | 📅 2025-11-10 - Simple jwt generator and parser.
* [melange](https://github.com/pthm/melange) ⭐ 120 | 🐛 6 | 🌐 Go | 📅 2026-12-01 - Compiles OpenFGA authorization schemas into PL/pgSQL functions that run fine-grained relationship-based access control checks inside PostgreSQL.
* [session](https://github.com/icza/session) ⭐ 119 | 🐛 4 | 🌐 Go | 📅 2024-08-24 - Go session management for web servers (including support for Google App Engine - GAE).
* [branca](https://github.com/essentialkaos/branca) ⭐ 100 | 🐛 0 | 🌐 Go | 📅 2026-11-24 - branca token [specification implementation](https://github.com/tuupola/branca-spec) ⭐ 236 | 🐛 10 | 📅 2025-05-06 for Golang 1.15+.
* [securecookie](https://github.com/chmike/securecookie) ⭐ 88 | 🐛 0 | 🌐 Go | 📅 2026-11-18 - Efficient secure cookie encoding/decoding.
* [sessions](https://github.com/adam-hanna/sessions) ⭐ 81 | 🐛 3 | 🌐 Go | 📅 2023-07-17 - Dead simple, highly performant, highly customizable sessions service for go http servers.
* [otpgo](https://github.com/jltorresm/otpgo) ⭐ 77 | 🐛 2 | 🌐 Go | 📅 2021-02-27 - Time-Based One-Time Password (TOTP) and HMAC-Based One-Time Password (HOTP) library for Go.
* [go-iam](https://github.com/melvinodsa/go-iam) ⭐ 49 | 🐛 13 | 🌐 Go | 📅 2026-08-07 - Developer-first Identity and Access Management system with a simple UI.
* [scope](https://github.com/SonicRoshan/scope) ⭐ 44 | 🐛 1 | 🌐 Go | 📅 2021-05-25 - Easily Manage OAuth2 Scopes In Go.
* [go-githubauth](https://github.com/jferrl/go-githubauth) ⭐ 36 | 🐛 2 | 🌐 Go | 📅 2026-11-30 - Utilities for GitHub authentication: generate and use GitHub application and installation tokens.
* [cookiestxt](https://github.com/mengzhuo/cookiestxt) ⭐ 23 | 🐛 1 | 🌐 Go | 📅 2026-01-12 - provides a parser of cookies.txt file format.
* [go-jwt](https://github.com/pardnchiu/go-jwt) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2026-10-30 - JWT authentication package providing access tokens and refresh tokens with fingerprinting, Redis storage, and automatic refresh capabilities.
* [permissions](https://github.com/xyproto/permissions) ⭐ 15 | 🐛 0 | 🌐 Go | 📅 2026-09-03 - Library for keeping track of users, login states, and permissions. Uses secure cookies and bcrypt.
* [x509proxy](https://github.com/vkuznet/x509proxy) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2025-01-19 - Library to handle X509 proxy certificates.
* [go-jwt](https://github.com/deatil/go-jwt) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-10-02 - A JWT (JSON Web Token) library for Go.

**[⬆ back to top](#contents)**

## Blockchain

*Tools for building blockchains.*

* [go-ethereum](https://github.com/ethereum/go-ethereum) ⭐ 51,490 | 🐛 516 | 🌐 Go | 📅 2026-12-02 - Official Go implementation of the Ethereum protocol.
* [kubo](https://github.com/ipfs/kubo) ⭐ 17,193 | 🐛 889 | 🌐 Go | 📅 2026-12-01 - An IPFS implementation in Go. It provides content-addressable storage which can be used for decentralized storage in DApps. It is based on the IPFS protocol.
* [lnd](https://github.com/lightningnetwork/lnd) ⭐ 8,220 | 🐛 952 | 🌐 Go | 📅 2026-12-02 - A complete implementation of a Lightning Network node.
* [cosmos-sdk](https://github.com/cosmos/cosmos-sdk) ⭐ 7,096 | 🐛 265 | 🌐 Go | 📅 2026-12-02 - A Framework for Building Public Blockchains in the Cosmos Ecosystem.
* [tendermint](https://github.com/tendermint/tendermint) ⭐ 5,868 | 🐛 21 | 🌐 Go | 📅 2026-12-01 - High-performance middleware for transforming a state machine written in any programming language into a Byzantine Fault Tolerant replicated state machine using the Tendermint consensus and blockchain protocols.
* [solana-go](https://github.com/gagliardetto/solana-go) ⭐ 1,587 | 🐛 14 | 🌐 Go | 📅 2026-11-25 - Go library to interface with Solana JSON RPC and WebSocket interfaces.
* [gno](https://github.com/gnolang/gno) ⭐ 1,095 | 🐛 495 | 🌐 Go | 📅 2026-12-02 - A comprehensive smart contract suite built with Golang and Gnolang, a deterministic, purpose-built Go variant for blockchains.
* [cometbft](https://github.com/cometbft/cometbft) ⭐ 941 | 🐛 321 | 🌐 Go | 📅 2026-11-30 - A distributed, Byzantine fault-tolerant, deterministic state machine replication engine. It is a fork of Tendermint Core and implements the Tendermint consensus algorithm.
* [erpc](https://github.com/erpc/erpc) ⭐ 806 | 🐛 179 | 🌐 Go | 📅 2026-12-02 - Fault-tolerant RPC proxy for EVM and Solana chains with caching, failover, hedging and rate limiting.
* [gossamer](https://github.com/ChainSafe/gossamer) ⭐ 454 | 🐛 409 | 🌐 Go | 📅 2026-11-30 - A Go implementation of the Polkadot Host.
* [pactus](https://github.com/pactus-project/pactus) ⭐ 233 | 🐛 62 | 🌐 Go | 📅 2026-11-24 - A full-node implementation of the Pactus blockchain in Go.
* [nview](https://github.com/blinklabs-io/nview) ⭐ 40 | 🐛 5 | 🌐 Go | 📅 2026-12-01 - Local monitoring tool for a Cardano Node. It's a TUI (terminal user interface) designed to fit most screens.
* [gosemble](https://github.com/LimeChain/gosemble) ⭐ 15 | 🐛 29 | 🌐 Go | 📅 2025-03-10 - A Go-based framework for building Polkadot/Substrate-compatible runtimes.
* [tronlib](https://github.com/kslamph/tronlib) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - A comprehensive, production-ready Go SDK for interacting with the TRON blockchain with TRC20 token support.
* [seed-poet](https://github.com/abkvme/seed-poet) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - BIP39 mnemonic generator that arranges 12 or 24-word seed phrases as rhyming couplets, with a JavaScript port that produces identical output.

**[⬆ back to top](#contents)**

## Bot Building

*Libraries for building and working with bots.*

* [telegram-bot-api](https://github.com/go-telegram-bot-api/telegram-bot-api) ⭐ 6,410 | 🐛 174 | 🌐 Go | 📅 2024-08-14 - Simple and clean Telegram bot client.
* [telebot](https://github.com/tucnak/telebot) ⭐ 4,654 | 🐛 59 | 🌐 Go | 📅 2026-11-30 - Telegram bot framework is written in Go.
* [wayback](https://github.com/wabarc/wayback) ⭐ 2,265 | 🐛 65 | 🌐 Go | 📅 2026-11-30 - A bot for Telegram, Mastodon, Slack, and other messaging platforms archives webpages.
* [bot](https://github.com/go-telegram/bot) ⭐ 1,897 | 🐛 7 | 🌐 Go | 📅 2026-12-02 - Zero-dependencies Telegram Bot library with additional UI components.
* [telego](https://github.com/mymmrac/telego) ⭐ 1,082 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Telegram Bot API library for Golang with full one-to-one API implementation.
* [arikawa](https://github.com/diamondburned/arikawa) ⭐ 609 | 🐛 38 | 🌐 Go | 📅 2026-11-16 - A library and framework for the Discord API.
* [echotron](https://github.com/NicoNex/echotron) ⭐ 447 | 🐛 2 | 🌐 Go | 📅 2026-11-10 - An elegant and concurrent library for Telegram Bots in Go.
* [go-twitch-irc](https://github.com/gempir/go-twitch-irc) ⭐ 405 | 🐛 9 | 🌐 Go | 📅 2026-03-11 - Library to write bots for twitch.tv chat
* [go-sarah](https://github.com/oklahomer/go-sarah) ⭐ 272 | 🐛 0 | 🌐 Go | 📅 2026-10-25 - Framework to build a bot for desired chat services including LINE, Slack, Gitter, and more.
* [slack-bot](https://github.com/innogames/slack-bot) ⭐ 211 | 🐛 3 | 🌐 Go | 📅 2026-11-30 - Ready to use Slack Bot for lazy developers: Custom commands, Jenkins, Jira, Bitbucket, Github...
* [go-tg](https://github.com/mr-linch/go-tg) ⭐ 137 | 🐛 4 | 🌐 Go | 📅 2026-11-25 - Generated from official docs Go client library for accessing Telegram Bot API, with batteries for building complex bots included.
* [slacker](https://github.com/slack-io/slacker) ⭐ 63 | 🐛 10 | 🌐 Go | 📅 2024-11-16 - Easy to use framework to create Slack bots.
* [micha](https://github.com/onrik/micha) ⭐ 35 | 🐛 0 | 🌐 Go | 📅 2026-10-24 - Go Library for Telegram bot api.
* [Wisp](https://github.com/wisp-trading/wisp) ⭐ 14 | 🐛 14 | 🌐 Go | 📅 2026-10-13 - Event-driven trading framework for Go. Spot, perpetual futures, prediction markets. Multi-exchange (Bybit, Hyperliquid, Polymarket).
* [ymsdk](https://github.com/rekurt/ymsdk) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2026-09-05 - Go SDK for Yandex Messenger Bot API with type-safe models, automatic retry, and rate-limit handling.
* [teleflow](https://github.com/kslamph/teleflow) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-08-27 - Simple, type-safe Telegram bot framework with fluent flows and automatic state management.
* [go-joe](https://joe-bot.net) - A general-purpose bot library inspired by Hubot but written in Go.

**[⬆ back to top](#contents)**

## Build Automation

*Libraries and tools help with build automation.*

* [air](https://github.com/cosmtrek/air) ⭐ 24,168 | 🐛 19 | 🌐 Go | 📅 2026-12-01 - Air - Live reload for Go apps.
* [Task](https://github.com/go-task/task) ⭐ 16,420 | 🐛 197 | 🌐 Go | 📅 2026-12-02 - simple "Make" alternative.
* [mage](https://github.com/magefile/mage) ⭐ 4,710 | 🐛 126 | 🌐 Go | 📅 2026-10-01 - Mage is a make/rake-like build tool using Go.
* [realize](https://github.com/tockins/realize) ⭐ 4,433 | 🐛 72 | 🌐 Go | 📅 2021-05-14 - Go build a system with file watchers and live to reload. Run, build and watch file changes with custom paths.
* [xc](https://github.com/joerdav/xc) ⭐ 1,417 | 🐛 18 | 🌐 Go | 📅 2026-09-18 - Task runner with README.md defined tasks, executable markdown.
* [goyek](https://github.com/goyek/goyek) ⭐ 702 | 🐛 15 | 🌐 Go | 📅 2026-11-28 - Create build pipelines in Go.
* [taskctl](https://github.com/taskctl/taskctl) ⭐ 436 | 🐛 2 | 🌐 Go | 📅 2026-07-20 - Concurrent task runner.
* [1build](https://github.com/gopinath-langote/1build) ⭐ 251 | 🐛 30 | 🌐 Go | 📅 2026-05-11 - Command line tool to frictionlessly manage project-specific commands.
* [gaper](https://github.com/maxclaus/gaper) ⭐ 82 | 🐛 2 | 🌐 Go | 📅 2023-08-08 - Builds and restarts a Go project when it crashes or some watched file changes.
* [grog](https://github.com/chrismatix/grog) ⭐ 73 | 🐛 6 | 🌐 Go | 📅 2026-11-25 - Language-agnostic monorepo build tool with caching and parallel execution.
* [anko](https://github.com/GuilhermeCaruso/anko) ⭐ 44 | 🐛 0 | 🌐 Go | 📅 2021-03-28 - Simple application watcher for multiple programming languages.
* [rex](https://github.com/rexrun-dev/rex) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - Zero-config universal project runner. Detects your stack (Go, Node, Python, Rust, PHP, Zig, Elixir) and runs the right command.
* [gilbert](https://go-gilbert.github.io) - Build system and task runner for Go projects.
* [gob](https://github.com/kcmvp/gob) - [Gradle](https://docs.gradle.org/)/[Maven](https://maven.apache.org/) like build tool for Go projects.

**[⬆ back to top](#contents)**

## Command Line

### Advanced Console UIs

*Libraries for building Console Applications and Console User Interfaces.*

* [bubbletea](https://github.com/charmbracelet/bubbletea) ⭐ 45,975 | 🐛 240 | 🌐 Go | 📅 2026-12-02 - Go framework to build terminal apps, based on The Elm Architecture.
* [vhs](https://github.com/charmbracelet/vhs) ⭐ 21,494 | 🐛 187 | 🌐 Go | 📅 2026-12-02 - Your CLI home video recorder - generate terminal GIFs from code for documentation and tutorials.
* [fx](https://github.com/antonmedv/fx) ⭐ 20,727 | 🐛 11 | 🌐 Go | 📅 2026-12-02 - Terminal JSON viewer & processor.
* [termui](https://github.com/gizak/termui) ⭐ 13,593 | 🐛 106 | 🌐 Go | 📅 2025-07-10 - Go terminal dashboard based on **termbox-go** and inspired by [blessed-contrib](https://github.com/yaronn/blessed-contrib) ⭐ 15,779 | 🐛 98 | 🌐 JavaScript | 📅 2026-11-06.
* [lipgloss](https://github.com/charmbracelet/lipgloss) ⭐ 12,119 | 🐛 167 | 🌐 Go | 📅 2026-12-02 - Declaratively define styles for color, format and layout in the terminal.
* [gocui](https://github.com/jroimartin/gocui) ⭐ 10,627 | 🐛 61 | 🌐 Go | 📅 2025-05-01 - Minimalist Go library aimed at creating Console User Interfaces.
* [bubbles](https://github.com/charmbracelet/bubbles) ⭐ 9,087 | 🐛 206 | 🌐 Go | 📅 2026-12-01 - TUI components for bubbletea.
* [huh](https://github.com/charmbracelet/huh) ⭐ 7,283 | 🐛 127 | 🌐 Go | 📅 2026-11-30 - Lightweight library for building interactive forms and prompts in the terminal.
* [pterm](https://github.com/pterm/pterm) ⭐ 5,572 | 🐛 75 | 🌐 Go | 📅 2026-10-12 - A library to beautify console output on every platform with many combinable components.
* [go-prompt](https://github.com/c-bata/go-prompt) ⭐ 5,498 | 🐛 114 | 🌐 Go | 📅 2025-08-12 - Library for building a powerful interactive prompt, inspired by [python-prompt-toolkit](https://github.com/jonathanslenders/python-prompt-toolkit) ⭐ 10,630 | 🐛 790 | 🌐 Python | 📅 2026-10-20.
* [termbox-go](https://github.com/nsf/termbox-go) ⭐ 4,786 | 🐛 50 | 🌐 Go | 📅 2026-08-23 - Termbox is a library for creating cross-platform text-based interfaces.
* [progressbar](https://github.com/schollz/progressbar) ⭐ 4,704 | 🐛 23 | 🌐 Go | 📅 2026-09-19 - Basic thread-safe progress bar that works in every OS.
* [glamour](https://github.com/charmbracelet/glamour) ⭐ 3,771 | 🐛 187 | 🌐 Go | 📅 2026-12-01 - Stylesheet-based markdown rendering for terminal applications.
* [asciigraph](https://github.com/guptarohit/asciigraph) ⭐ 3,105 | 🐛 8 | 🌐 Go | 📅 2026-10-17 - Go package to make lightweight ASCII line graph ╭┈╯ in command line apps with no other dependencies.
* [termdash](https://github.com/mum4k/termdash) ⭐ 3,049 | 🐛 49 | 🌐 Go | 📅 2026-09-14 - Go terminal dashboard based on **termbox-go** and inspired by [termui](https://github.com/gizak/termui) ⭐ 13,593 | 🐛 106 | 🌐 Go | 📅 2025-07-10.
* [spinner](https://github.com/briandowns/spinner) ⭐ 2,533 | 🐛 18 | 🌐 Go | 📅 2026-11-16 - Go package to easily provide a terminal spinner with options.
* [mpb](https://github.com/vbauerster/mpb) ⭐ 2,513 | 🐛 10 | 🌐 Go | 📅 2026-12-01 - Multi progress bar for terminal applications.
* [uiprogress](https://github.com/gosuri/uiprogress) ⭐ 2,140 | 🐛 30 | 🌐 Go | 📅 2024-02-29 - Flexible library to render progress bars in terminal applications.
* [termenv](https://github.com/muesli/termenv) ⭐ 2,032 | 🐛 67 | 🌐 Go | 📅 2025-11-21 - Advanced ANSI style & color support for your terminal applications.
* [uilive](https://github.com/gosuri/uilive) ⭐ 1,721 | 🐛 15 | 🌐 Go | 📅 2023-07-22 - Library for updating terminal output in real time.
* [gookit/color](https://github.com/gookit/color) ⭐ 1,607 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Terminal color rendering tool library, support 16 colors, 256 colors, RGB color rendering output, compatible with Windows.
* [aurora](https://github.com/logrusorgru/aurora) ⭐ 1,494 | 🐛 1 | 🌐 Go | 📅 2026-10-24 - ANSI terminal colors that support fmt.Printf/Sprintf.
* [go-isatty](https://github.com/mattn/go-isatty) ⭐ 925 | 🐛 1 | 🌐 Go | 📅 2026-07-23 - isatty for golang.
* [go-colorable](https://github.com/mattn/go-colorable) ⭐ 819 | 🐛 6 | 🌐 Go | 📅 2026-11-17 - Colorable writer for windows.
* [uitable](https://github.com/gosuri/uitable) ⭐ 739 | 🐛 8 | 🌐 Go | 📅 2022-10-18 - Library to improve readability in terminal apps using tabular data.
* [box-cli-maker](https://github.com/box-cli-maker/box-cli-maker) ⭐ 667 | 🐛 7 | 🌐 Go | 📅 2026-09-18 - Render highly customizable boxes in the terminal.
* [gommon/color](https://github.com/labstack/gommon/tree/master/color) ⭐ 597 | 🐛 21 | 🌐 Go | 📅 2026-07-23 - Style terminal text.
* [bubble-table](https://github.com/Evertras/bubble-table) ⭐ 578 | 🐛 0 | 🌐 Go | 📅 2026-11-26 - An interactive table component for bubbletea.
* [simpletable](https://github.com/alexeyco/simpletable) ⭐ 553 | 🐛 4 | 🌐 Go | 📅 2026-11-18 - Simple tables in a terminal with Go.
* [yacspin](https://github.com/theckman/yacspin) ⭐ 456 | 🐛 6 | 🌐 Go | 📅 2022-01-03 - Yet Another CLi Spinner package, for working with terminal spinners.
* [go-tui](https://github.com/grindlemire/go-tui) ⭐ 453 | 🐛 0 | 🌐 Go | 📅 2026-11-01 - A declarative terminal UI framework with templ-like templates, flexbox layout, and a language server for editor support.
* [tabby](https://github.com/cheynewallace/tabby) ⭐ 372 | 🐛 3 | 🌐 Go | 📅 2020-12-23 - A tiny library for super simple Golang tables.
* [go-colortext](https://github.com/daviddengcn/go-colortext) ⭐ 218 | 🐛 3 | 🌐 Go | 📅 2020-03-29 - Go library for color output in terminals.
* [loom](https://github.com/loom-go/loom) ⭐ 126 | 🐛 0 | 🌐 Go | 📅 2026-03-28 - Signal-based reactive components framework for building TUIs.
* [lazyenv](https://github.com/lazynop/lazyenv) ⭐ 69 | 🐛 5 | 🌐 Go | 📅 2026-11-29 - TUI for browsing, comparing, and editing .env files.
* [ctc](https://github.com/wzshiming/ctc) ⭐ 55 | 🐛 1 | 🌐 Go | 📅 2026-10-17 - The non-invasive cross-platform terminal color library does not need to modify the Print method.
* [marker](https://github.com/cyucelen/marker) ⭐ 55 | 🐛 4 | 🌐 Go | 📅 2023-10-03 - Easiest way to match and mark strings for colorful terminal outputs.
* [table](https://github.com/tomlazar/table) ⭐ 50 | 🐛 1 | 🌐 Go | 📅 2023-05-19 - Small library for terminal color based tables.
* [phoenix](https://github.com/phoenix-tui/phoenix) ⭐ 48 | 🐛 0 | 🌐 Go | 📅 2026-08-25 - High-performance TUI framework with Elm-inspired architecture, perfect Unicode rendering, and zero-allocation event system.
* [goscaf](https://github.com/iyashjayesh/goscaf) ⭐ 31 | 🐛 3 | 🌐 Go | 📅 2026-07-22 - goscaf generates opinionated, production-quality Go project boilerplate via an interactive CLI. Stop copy-pasting skeleton code between projects.
* [go-ataman](https://github.com/workanator/go-ataman) ⭐ 20 | 🐛 0 | 🌐 Go | 📅 2020-12-23 - Go library for rendering ANSI colored text templates in terminals.
* [go-palette](https://github.com/abusomani/go-palette) ⭐ 20 | 🐛 1 | 🌐 Go | 📅 2023-03-09 - Go library that provides elegant and convenient style definitions using ANSI colors. Fully compatible & wraps the [fmt library](https://pkg.go.dev/fmt) for nice terminal layouts.
* [lazyteams](https://github.com/agmonetti/lazyteams) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - Keyboard-driven terminal user interface for Microsoft Teams.
* [crab-config-files-templating](https://github.com/alfiankan/crab-config-files-templating) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2022-07-21 - Dynamic configuration file templating tool for kubernetes manifest or general configuration files.
* [eyez](https://github.com/tech-thinker/eyez) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-10-21 - eyez is a handy CLI tool that lets you view images directly in your terminal, with support for most terminal emulators.
* [rummage](https://github.com/rummage-dev/rummage) ⭐ 0 | 🐛 5 | 🌐 Go | 📅 2026-11-21 - Cross-platform terminal file/folder picker with fuzzy search, multi-select, and a preview pane.

**[⬆ back to top](#contents)**

### Standard CLI

*Libraries for building standard or basic Command Line applications.*

* [cobra](https://github.com/spf13/cobra) ⭐ 44,913 | 🐛 521 | 🌐 Go | 📅 2026-07-11 - Commander for modern Go CLI interactions.
* [urfave/cli](https://github.com/urfave/cli) ⭐ 24,339 | 🐛 56 | 🌐 Go | 📅 2026-11-16 - Simple, fast, and fun package for building command line apps in Go (formerly codegangsta/cli).
* [elvish](https://github.com/elves/elvish) ⭐ 6,401 | 🐛 350 | 🌐 Go | 📅 2026-03-31 - An expressive programming language and a versatile interactive shell.
* [kingpin](https://github.com/alecthomas/kingpin) ⭐ 3,566 | 🐛 32 | 🌐 Go | 📅 2026-12-01 - Command line and flag parser supporting sub commands (superseded by `kong`).
* [kong](https://github.com/alecthomas/kong) ⭐ 3,211 | 🐛 71 | 🌐 Go | 📅 2026-11-28 - Command-line parser with support for arbitrarily complex command-line structures (successor to `kingpin`).
* [Dnote](https://github.com/dnote/dnote) ⭐ 3,105 | 🐛 32 | 🌐 Go | 📅 2026-11-30 - A simple command line notebook with multi-device sync.
* [pflag](https://github.com/spf13/pflag) ⭐ 2,789 | 🐛 149 | 🌐 Go | 📅 2026-12-01 - Drop-in replacement for Go's flag package, implementing POSIX/GNU-style --flags.
* [go-flags](https://github.com/jessevdk/go-flags) ⭐ 2,693 | 🐛 55 | 🌐 Go | 📅 2026-10-10 - go command line option parser.
* [go-arg](https://github.com/alexflint/go-arg) ⭐ 2,297 | 🐛 43 | 🌐 Go | 📅 2026-11-14 - Struct-based argument parsing in Go.
* [carapace-bin](https://github.com/rsteube/carapace-bin) ⭐ 2,032 | 🐛 63 | 🌐 Go | 📅 2026-12-02 - Multi-shell multi-command argument completer.
* [ops](https://github.com/nanovms/ops) ⭐ 1,535 | 🐛 146 | 🌐 Go | 📅 2026-11-18 - Unikernel Builder/Orchestrator.
* [carapace](https://github.com/rsteube/carapace) ⭐ 1,501 | 🐛 44 | 🌐 Go | 📅 2026-12-01 - Command argument completion generator for spf13/cobra.
* [liner](https://github.com/peterh/liner) ⭐ 1,101 | 🐛 18 | 🌐 Go | 📅 2026-10-08 - Go readline-like library for command-line interfaces.
* [complete](https://github.com/posener/complete) ⭐ 958 | 🐛 30 | 🌐 Go | 📅 2025-03-06 - Write bash completions in Go + Go command bash completion.
* [flaggy](https://github.com/integrii/flaggy) ⭐ 955 | 🐛 5 | 🌐 Go | 📅 2026-07-29 - A robust and idiomatic flags package with excellent subcommand support.
* [mow.cli](https://github.com/jawher/mow.cli) ⭐ 882 | 🐛 34 | 🌐 Go | 📅 2024-03-07 - Go library for building CLI applications with sophisticated flag and argument parsing and validation.
* [mkideal/cli](https://github.com/mkideal/cli) ⭐ 722 | 🐛 4 | 🌐 Go | 📅 2026-09-06 - Feature-rich and easy to use command-line package based on golang struct tags.
* [argparse](https://github.com/akamensky/argparse) ⭐ 638 | 🐛 7 | 🌐 Go | 📅 2022-10-31 - Command line argument parser inspired by Python's argparse module.
* [wmenu](https://github.com/dixonwille/wmenu) ⭐ 229 | 🐛 3 | 🌐 Go | 📅 2024-11-25 - Easy to use menu structure for cli applications that prompt users to make choices.
* [climax](https://github.com/tucnak/climax) ⭐ 216 | 🐛 7 | 🌐 Go | 📅 2020-09-05 - Alternative CLI with "human face", in spirit of Go command.
* [vibecheck](https://github.com/rshdhere/vibecheck) ⭐ 213 | 🐛 3 | 🌐 Go | 📅 2026-12-02 - Cross-platform CLI that generates Git commit messages automatically from code changes.
* [clîr](https://github.com/leaanthony/clir) ⭐ 202 | 🐛 5 | 🌐 Go | 📅 2024-06-10 - A Simple and Clear CLI library. Dependency free.
* [hiboot cli](https://github.com/hidevopsio/hiboot/tree/master/pkg/app/cli) ⭐ 179 | 🐛 2 | 🌐 Go | 📅 2026-06-08 - cli application framework with auto configuration and dependency injection.
* [commandeer](https://github.com/jaffee/commandeer) ⭐ 175 | 🐛 5 | 🌐 Go | 📅 2022-09-20 - Dev-friendly CLI apps: sets up flags, defaults, and usage based on struct fields and tags.
* [sflags](https://github.com/octago/sflags) ⭐ 168 | 🐛 3 | 🌐 Go | 📅 2026-01-06 - Struct based flags generator for flag, urfave/cli, pflag, cobra, kingpin, and other libraries.
* [acmd](https://github.com/cristalhq/acmd) ⭐ 157 | 🐛 1 | 🌐 Go | 📅 2024-04-26 - Simple, useful, and opinionated CLI package in Go.
* [readline](https://github.com/reeflective/readline) ⭐ 153 | 🐛 7 | 🌐 Go | 📅 2026-09-30 - Shell library with modern and easy to use UI features.
* [job](https://github.com/liujianping/job) ⭐ 151 | 🐛 1 | 🌐 Shell | 📅 2020-06-30 - JOB, make your short-term command as a long-term job.
* [cmdr](https://github.com/hedzr/cmdr) ⭐ 143 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - A POSIX/GNU style, getopt-like command-line UI Go library.
* [teris-io/cli](https://github.com/teris-io/cli) ⭐ 132 | 🐛 2 | 🌐 Go | 📅 2021-05-09 - Simple and complete API for building command line interfaces in Go.
* [env](https://github.com/codingconcepts/env) ⭐ 125 | 🐛 2 | 🌐 Go | 📅 2024-06-18 - Tag-based environment configuration for structs.
* [console](https://github.com/reeflective/console) ⭐ 117 | 🐛 1 | 🌐 Go | 📅 2026-07-18 Closed-loop application library for Cobra commands, with oh-my-posh prompts, and more.
* [version](https://github.com/mszostok/version) ⭐ 114 | 🐛 19 | 🌐 Go | 📅 2023-07-24 - Collects and displays CLI version information in multiple formats along with upgrade notice.
* [command-chain](https://github.com/rainu/go-command-chain) ⭐ 71 | 🐛 0 | 🌐 Go | 📅 2025-07-19 - A go library for configure and run command chains - such as pipelining in unix shells.
* [gocmd](https://github.com/devfacet/gocmd) ⭐ 68 | 🐛 1 | 🌐 Go | 📅 2023-04-04 - Go library for building command line applications.
* [wlog](https://github.com/dixonwille/wlog) ⭐ 67 | 🐛 1 | 🌐 Go | 📅 2024-11-25 - Simple logging interface that supports cross-platform color and concurrency.
* [strumt](https://github.com/antham/strumt) ⭐ 63 | 🐛 0 | 🌐 Go | 📅 2026-08-22 - Library to create prompt chain.
* [go-getoptions](https://github.com/DavidGamba/go-getoptions) ⭐ 59 | 🐛 2 | 🌐 Go | 📅 2025-04-15 - Go option parser inspired by the flexibility of Perl’s GetOpt::Long.
* [boa](https://github.com/GiGurra/boa) ⭐ 48 | 🐛 2 | 🌐 Go | 📅 2026-11-11 - Declarative flags, env vars, validation, and config files from struct tags. Built on cobra.
* [flagvar](https://github.com/sgreben/flagvar) ⭐ 48 | 🐛 0 | 🌐 Go | 📅 2024-09-26 - A collection of flag argument types for Go's standard `flag` package.
* [OpenCLI](https://github.com/bcdxn/opencli) ⭐ 48 | 🐛 2 | 🌐 Go | 📅 2026-11-22 - OpenAPI-style specification for CLIs; define your interface in a language-agnostic document to generate documentation and framework boilerplate code.
* [cmd](https://github.com/posener/cmd) ⭐ 47 | 🐛 1 | 🌐 Go | 📅 2020-09-27 - Extends the standard `flag` package to support sub commands and more in idiomatic way.
* [mcli](https://github.com/jxskiss/mcli) ⭐ 47 | 🐛 1 | 🌐 Go | 📅 2026-11-07 - A minimal but very powerful cli library for Go.
* [argv](https://github.com/cosiner/argv) ⭐ 43 | 🐛 0 | 🌐 Go | 📅 2020-04-16 - Go library to split command line string as arguments array using the bash syntax.
* [hashicorp/cli](https://github.com/hashicorp/cli) ⭐ 42 | 🐛 0 | 🌐 Go | 📅 2026-09-29 - Go library for implementing command-line interfaces.
* [go-readline-ny](https://github.com/nyaosorg/go-readline-ny) ⭐ 38 | 🐛 1 | 🌐 Go | 📅 2026-10-14 - A customizable line-editing library with Emacs keybindings, Unicode support, completion, and syntax highlighting. Used in NYAGOS shell.
* [carapace-spec](https://github.com/rsteube/carapace-spec) ⭐ 37 | 🐛 20 | 🌐 Go | 📅 2026-11-16 - Define simple completions using a spec file.
* [orpheus](https://github.com/agilira/orpheus) ⭐ 34 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - CLI framework with security hardening, plugin storage system, and production observability features.
* [structcli](https://github.com/leodido/structcli) ⭐ 18 | 🐛 3 | 🌐 Go | 📅 2026-08-02 - Eliminate Cobra boilerplate: build powerful, feature-rich CLIs declaratively from Go structs.
* [memsh](https://github.com/amjadjibon/memsh) ⭐ 15 | 🐛 0 | 🌐 Go | 📅 2026-11-05 - Virtual bash shell in Go: executes shell commands against an in-memory filesystem (afero), with WASM plugin support and an embeddable HTTP server.
* [subcmd](https://github.com/bobg/subcmd) ⭐ 15 | 🐛 1 | 🌐 Go | 📅 2026-01-12 - Another approach to parsing and running subcommands. Works alongside the standard `flag` package.
* [flash-flags](https://github.com/agilira/flash-flags) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2026-11-24 - Ultra-fast, zero-dependency, POSIX-compliant flag parsing library that can be used as drop-in stdlib replacement with security hardening.
* [GoPOSIX](https://github.com/ramayac/GoPOSIX) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2026-10-11 - A Go-native, single-binary multicall with 77 POSIX tools and >97% BusyBox test compatibility.
* [getopt](https://github.com/jon-codes/getopt) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-02-18 - An accurate Go `getopt`, validated against the GNU libc implementation.
* [neuron-cli](https://github.com/steevin/neuron-cli) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-09-10 - A local-first, Obsidian-compatible terminal knowledge manager.
* [goopt](https://github.com/napalu/goopt) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-06-30 - A declarative, struct-tag based CLI framework for Go, with a broad feature set such as hierarchical commands/flags, i18n, shell completion, and validation.
* [go-arch](https://github.com/SalvucciFacundo/go-arch) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-09-08 - CLI tool for scaffolding Go applications with Minimalist, Standard, and Hexagonal architecture patterns.
* [gozen](https://github.com/tech-thinker/gozen) ⭐ 4 | 🐛 1 | 🌐 Go | 📅 2026-10-11 - gozen is a simplified golang MVC framework to generate projects and components with Support of REST, gRPC etc. Higly customizable and easy to add any api layer or worker.
* [Fling-CLI](https://github.com/SatyamKumarCS/Fling-CLI) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-09-21 - Terminal-based peer-to-peer file and message transfer tool over custom reliable UDP.

**[⬆ back to top](#contents)**

## Configuration

*Libraries for configuration parsing.*

* [viper](https://github.com/spf13/viper) ⭐ 30,591 | 🐛 151 | 🌐 Go | 📅 2026-01-12 - Go configuration with fangs.
* [godotenv](https://github.com/joho/godotenv) ⭐ 10,693 | 🐛 88 | 🌐 Go | 📅 2026-08-04 - Go port of Ruby's dotenv library (Loads environment variables from `.env`).
* [sonic](https://github.com/bytedance/sonic) ⭐ 9,667 | 🐛 60 | 🌐 Go | 📅 2026-10-27 - A blazingly fast JSON serializing & deserializing library.
* [env](https://github.com/caarlos0/env) ⭐ 6,365 | 🐛 34 | 🌐 Go | 📅 2026-12-01 - Parse environment variables to Go structs (with defaults).
* [kelseyhightower/envconfig](https://github.com/kelseyhightower/envconfig) ⭐ 5,474 | 🐛 65 | 🌐 Go | 📅 2025-06-28 - Go library for managing configuration data from environment variables.
* [koanf](https://github.com/knadh/koanf) ⭐ 4,252 | 🐛 18 | 🌐 Go | 📅 2026-11-19 - Light weight, extensible library for reading config in Go applications. Built in support for JSON, TOML, YAML, env, command line.
* [ini](https://github.com/go-ini/ini) ⭐ 3,538 | 🐛 27 | 🌐 Go | 📅 2026-11-19 - Go package to read and write INI files.
* [cleanenv](https://github.com/ilyakaznacheev/cleanenv) ⭐ 2,171 | 🐛 57 | 🌐 Go | 📅 2025-09-15 - Minimalistic configuration reader (from files, ENV, and wherever you want).
* [xdg](https://github.com/adrg/xdg) ⭐ 1,032 | 🐛 7 | 🌐 Go | 📅 2026-11-30 - Go implementation of the [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/) and [XDG user directories](https://wiki.archlinux.org/index.php/XDG_user_directories).
* [aconfig](https://github.com/cristalhq/aconfig) ⭐ 657 | 🐛 20 | 🌐 Go | 📅 2025-11-28 - Simple, useful and opinionated config loader.
* [konfig](https://github.com/lalamove/konfig) ⭐ 645 | 🐛 5 | 🌐 Go | 📅 2020-10-28 - Composable, observable and performant config handling for Go for the distributed processing era.
* [gookit/config](https://github.com/gookit/config) ⭐ 584 | 🐛 5 | 🌐 Go | 📅 2026-12-02 - application config manage(load,get,set). support JSON, YAML, TOML, INI, HCL. multi file load, data override merge.
* [confita](https://github.com/heetch/confita) ⭐ 505 | 🐛 23 | 🌐 Go | 📅 2026-03-18 - Load configuration in cascade from multiple backends into a struct.
* [konf](https://github.com/nil-go/konf) ⭐ 397 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - The simplest API for reading/watching config from file, env, flag and clouds (e.g. AWS, Azure, GCP).
* [fig](https://github.com/kkyr/fig) ⭐ 381 | 🐛 7 | 🌐 Go | 📅 2025-06-03 - Tiny library for reading configuration from a file and from environment variables (with validation & defaults).
* [GoLobby/Config](https://github.com/golobby/config) ⭐ 364 | 🐛 2 | 🌐 Go | 📅 2023-01-05 - GoLobby Config is a lightweight yet powerful configuration manager for the Go programming language.
* [hjson](https://github.com/hjson/hjson-go) ⭐ 359 | 🐛 4 | 🌐 Go | 📅 2026-12-02 - Human JSON, a configuration file format for humans. Relaxed syntax, fewer mistakes, more comments.
* [config](https://github.com/JeremyLoy/config) ⭐ 336 | 🐛 4 | 🌐 Go | 📅 2026-10-12 - Cloud native application configuration. Bind ENV to structs in only two lines.
* [envconfig](https://github.com/vrischmann/envconfig) ⭐ 250 | 🐛 2 | 🌐 Go | 📅 2025-01-31 - Read your configuration from environment variables.
* [zerocfg](https://github.com/chaindead/zerocfg) ⭐ 200 | 🐛 4 | 🌐 Go | 📅 2026-07-19 - Zero-effort, concise configuration management that avoids boilerplate and repetitive code, supports multiple sources with priority overrides.
* [argus](https://github.com/agilira/argus) ⭐ 168 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - File watching and configuration management with MPSC ring buffer, adaptive batching strategies, and universal format parsing (JSON, YAML, TOML, INI, HCL, Properties).
* [harvester](https://github.com/beatlabs/harvester) ⭐ 133 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Harvester, a easy to use static and dynamic configuration package supporting seeding, env vars and Consul integration.
* [onion](https://github.com/goraz/onion) ⭐ 119 | 🐛 10 | 🌐 Go | 📅 2023-03-07 - Layer based configuration for Go, Supports JSON, TOML, YAML, properties, etcd, env, and encryption using PGP.
* [configuration](https://github.com/BoRuDar/configuration) ⭐ 108 | 🐛 2 | 🌐 Go | 📅 2025-01-20 - Library for initializing configuration structs from env variables, files, flags and 'default' tag.
* [envh](https://github.com/antham/envh) ⭐ 101 | 🐛 2 | 🌐 Go | 📅 2026-08-31 - Helpers to manage environment variables.
* [configuro](https://github.com/sherifabdlnaby/configuro) ⭐ 92 | 🐛 2 | 🌐 Go | 📅 2026-07-11 - opinionated configuration loading & validation framework from ENV and Files focused towards 12-Factor compliant applications.
* [hocon](https://github.com/gurkankaymak/hocon) ⭐ 91 | 🐛 3 | 🌐 Go | 📅 2026-11-27 - Configuration library for working with the HOCON(a human-friendly JSON superset) format, supports features like environment variables, referencing other values, comments and multiple files.
* [env](https://github.com/junk1tm/env) ⭐ 81 | 🐛 5 | 🌐 Go | 📅 2024-08-15 - A lightweight package for loading environment variables into structs.
* [uConfig](https://github.com/omeid/uconfig) ⭐ 75 | 🐛 0 | 🌐 Go | 📅 2026-06-25 - Lightweight, zero-dependency, and extendable configuration management.
* [go-aws-ssm](https://github.com/PaddleHQ/go-aws-ssm) ⭐ 66 | 🐛 5 | 🌐 Go | 📅 2026-12-02 - Go package that fetches parameters from AWS System Manager - Parameter Store.
* [config](https://github.com/num30/config) ⭐ 61 | 🐛 4 | 🌐 Go | 📅 2025-02-23 - configure your app using file, environment variables, or flags in two lines of code.
* [gone/jconf](https://github.com/One-com/gone/tree/master/jconf) ⭐ 51 | 🐛 0 | 🌐 Go | 📅 2021-05-24 - Modular JSON configuration. Keep your config structs along with the code they configure and delegate parsing to submodules without sacrificing full config serialization.
* [go-cfg](https://github.com/dsbasko/go-cfg) ⭐ 50 | 🐛 2 | 🌐 Go | 📅 2024-08-01 - The library provides a unified way to read configuration data into a structure from various sources, such as env, flags, and configuration files (.json, .yaml, .toml, .env).
* [goconfig](https://github.com/fulldump/goconfig) ⭐ 49 | 🐛 3 | 🌐 Go | 📅 2026-06-12 - Populate Go structs from flags, environment variables, config.json and defaults with deterministic precedence. No extra dependencies.
* [genv](https://github.com/sakirsensoy/genv) ⭐ 45 | 🐛 0 | 🌐 Go | 📅 2026-01-27 - Read environment variables easily with dotenv support.
* [go-up](https://github.com/ufoscout/go-up) ⭐ 43 | 🐛 1 | 🌐 Go | 📅 2020-01-14 - A simple configuration library with recursive placeholders resolution and no magic.
* [confiq](https://github.com/greencoda/confiq) ⭐ 39 | 🐛 0 | 🌐 Go | 📅 2026-04-13 - Structured data format to config struct decoder library for Go - supporting multiple data formats.
* [enflag](https://github.com/atelpis/enflag) ⭐ 39 | 🐛 0 | 🌐 Go | 📅 2025-09-29 - Container-oriented, zero-dependency configuration library that unifies Env variable and Flag parsing. Uses generics for type safety, without reflection or struct tags.
* [conflate](https://github.com/the4thamigo-uk/conflate) ⭐ 36 | 🐛 0 | 🌐 Go | 📅 2023-07-26 - Library/tool to merge multiple JSON/YAML/TOML files from arbitrary URLs, validation against a JSON schema, and application of default values defined in the schema.
* [bcl](https://github.com/wkhere/bcl) ⭐ 34 | 🐛 4 | 🌐 Go | 📅 2026-11-24 - BCL is a configuration language similar to HCL.
* [go-array](https://github.com/deatil/go-array) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2026-06-20 - A Go package that read or set data from map, slice or json.
* [go-ssm-config](https://github.com/ianlopshire/go-ssm-config) ⭐ 23 | 🐛 7 | 🌐 Go | 📅 2023-10-09 - Go utility for loading configuration parameters from AWS SSM (Parameter Store).
* [envyaml](https://github.com/yuseferi/envyaml) ⭐ 22 | 🐛 1 | 🌐 Go | 📅 2026-05-04 - Yaml with environment variables reader. it helps to have secrets as environment variable but load them configs as structured Yaml.
* [nasermirzaei89/env](https://github.com/nasermirzaei89/env) ⭐ 22 | 🐛 0 | 🌐 Go | 📅 2026-05-24 - Simple useful package for read environment variables.
* [yamagiconf](https://github.com/romshark/yamagiconf) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2026-11-14 - The "safe subset" of YAML for Go configs.
* [go-ini](https://github.com/subpop/go-ini) ⭐ 18 | 🐛 1 | 🌐 Go | 📅 2026-07-22 - A Go package that marshals and unmarshals INI-files.
* [ini](https://github.com/wlevene/ini) ⭐ 17 | 🐛 0 | 🌐 Go | 📅 2026-09-01 - INI Parser & Write Library, Unmarshal to Struct, Marshal to Json, Write File, watch file.
* [go-conf](https://github.com/ThomasObenaus/go-conf) ⭐ 14 | 🐛 2 | 🌐 Go | 📅 2025-01-28 - Simple library for application configuration based on annotated structs. It supports reading the configuration from environment variables, config files and command line parameters.
* [nfigure](https://github.com/muir/nfigure) ⭐ 12 | 🐛 8 | 🌐 Go | 📅 2026-11-23 - Per-library struct-tag based configuration from command lines (Posix & Go-style); environment, JSON, YAML
* [typenv](https://github.com/diegomarangoni/typenv) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2025-04-02 - Minimalistic, zero dependency, typed environment variables library.
* [piper](https://github.com/Yiling-J/piper) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2021-12-03 - Viper wrapper with config inheritance and key generation.
* [go-yamlvalidator](https://github.com/Yakwilik/go-yamlvalidator) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-11-05 - Source-aware YAML validation with native Go schemas and JSON Schema support.
* [gonfig](https://github.com/milad-abbasi/gonfig) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2021-08-02 - Tag-based configuration parser which loads values from different providers into typesafe struct.
* [env](https://github.com/syntaqx/env) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-10-07 - An environment utility package with support for unmarshaling into structs.
* [hedzr/store](https://github.com/hedzr/store) ⭐ 8 | 🐛 3 | 🌐 Go | 📅 2026-11-27 - Extensible, high-performance configuration management library, optimized for hierarchical data.
* [swap](https://github.com/oblq/swap) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2025-04-04 - Instantiate/configure structs recursively, based on build environment. (YAML, TOML, JSON and env).
* [azureappconfiguration](https://github.com/Azure/AppConfiguration-GoProvider) ⭐ 6 | 🐛 3 | 🌐 Go | 📅 2026-11-12 - The configuration provider for consuming data in Azure App Configuration from Go applications.
* [go-config](https://github.com/MordaTeam/go-config) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2026-02-13 - Simple and convenient library for working with app configurations.
* [GoCfg](https://github.com/Jagerente/gocfg) ⭐ 6 | 🐛 1 | 🌐 Go | 📅 2026-08-21 - Config manager with Struct Tags based contracts, custom value providers, parsers, and documentation generation. Customizable yet simple.
* [go-external-config](https://github.com/go-external-config/go) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-10-31 - Spring-inspired configuration management library for Go.
* [go-external-config/aws](https://github.com/go-external-config/aws) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-09-01 - AWS property source support for go-external-config.
* [go-external-config/consul](https://github.com/go-external-config/consul) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-09-01 - Consul property source support for go-external-config.
* [go-external-config/vault](https://github.com/go-external-config/vault) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-09-01 - Vault property source support for go-external-config.
* [config](https://github.com/andreiavrammsd/config) ⭐ 0 | 🐛 6 | 🌐 Go | 📅 2026-11-25 - Struct-based configuration loader with a dedicated config file parser, supporting env vars, flags, defaults, and validation.
* [goenv](https://github.com/psyb0t/goenv) ⭐ 0 | 🐛 0 | 🌐 Makefile | 📅 2026-12-01 - Reads the ENV environment variable and reports whether the process is running in production or development.
* [gonfiguration](https://github.com/psyb0t/gonfiguration) ⭐ 0 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Loads configuration from environment variables into structs via reflection, with struct-tag defaults and required fields.

**[⬆ back to top](#contents)**

## Continuous Integration

*Tools for help with continuous integration.*

* [drone](https://github.com/drone/drone) ⭐ 39,011 | 🐛 135 | 🌐 Go | 📅 2026-12-02 - Drone is a Continuous Integration platform built on Docker, written in Go.
* [woodpecker](https://github.com/woodpecker-ci/woodpecker) ⭐ 8,315 | 🐛 382 | 🌐 Go | 📅 2026-12-02 - Woodpecker is a community fork of the Drone CI system.
* [CDS](https://github.com/ovh/cds) ⭐ 4,845 | 🐛 170 | 🌐 Go | 📅 2026-12-02 - Enterprise-Grade CI/CD and DevOps Automation Open Source Platform.
* [muffet](https://github.com/raviqqe/muffet) ⭐ 2,619 | 🐛 27 | 🌐 Go | 📅 2026-12-02 - Fast website link checker in Go, see [alternatives](https://github.com/lycheeverse/lychee#features) ⭐ 4,172 | 🐛 86 | 🌐 Rust | 📅 2026-11-30.
* [abstruse](https://github.com/bleenco/abstruse) ⭐ 963 | 🐛 36 | 🌐 Go | 📅 2026-09-04 - Abstruse is a distributed CI platform.
* [goveralls](https://github.com/mattn/goveralls) ⭐ 796 | 🐛 18 | 🌐 Go | 📅 2026-03-29 - Go integration for Coveralls.io continuous code coverage tracking system.
* [gotestfmt](https://github.com/GoTestTools/gotestfmt) ⭐ 594 | 🐛 8 | 🌐 Go | 📅 2023-06-06 - go test output for humans.
* [zanadir](https://github.com/MustacheCase/zanadir) ⭐ 189 | 🐛 48 | 🌐 Go | 📅 2026-12-02 - Reports which security and quality checks a repository's CI is missing, and which cannot fail the build.
* [PikoCI](https://github.com/pikoci/pikoci) ⭐ 174 | 🐛 83 | 🌐 Go | 📅 2026-12-02 - Self-hosted CI/CD inspired by Concourse. Single binary, any database, any queue. HCL pipelines, pluggable resource types and runners.
* [overalls](https://github.com/go-playground/overalls) ⭐ 116 | 🐛 2 | 🌐 Go | 📅 2019-12-30 - Multi-Package go project coverprofile for tools like goveralls.
* [gomason](https://github.com/nikogura/gomason) ⭐ 70 | 🐛 4 | 🌐 Go | 📅 2026-10-18 - Test, Build, Sign, and Publish your go binaries from a clean workspace.
* [dot](https://github.com/opnlabs/dot) ⚠️ Archived - A minimal, local first continuous integration system that uses Docker to run jobs concurrently in stages.
* [go-semver-release](https://github.com/s0ders/go-semver-release) ⭐ 27 | 🐛 2 | 🌐 Go | 📅 2026-11-28 - Automate the semantic versioning of Git repositories.
* [go-beautiful-html-coverage](https://github.com/gha-common/go-beautiful-html-coverage) ⭐ 26 | 🐛 7 | 🌐 JavaScript | 📅 2024-05-22 - A GitHub Action to track code coverage in your pull requests, with a beautiful HTML preview, for free.
* [roveralls](https://github.com/LawrenceWoodman/roveralls) ⭐ 22 | 🐛 0 | 🌐 Go | 📅 2017-11-19 - Recursive coverage testing tool.
* [go-fuzz-action](https://github.com/jidicula/go-fuzz-action) ⭐ 21 | 🐛 2 | 📅 2026-07-20 - Use Go 1.18's built-in fuzz testing in GitHub Actions.
* [Bencher](https://bencher.dev/) - A suite of continuous benchmarking tools designed to catch performance regressions in CI.
* [go-test-coverage](https://github.com/marketplace/actions/go-test-coverage) - A GitHub Action which reports issues when test coverage is below set threshold.

**[⬆ back to top](#contents)**

## CSS Preprocessors

*Libraries for preprocessing CSS files.*

* [go-libsass](https://github.com/wellington/go-libsass) ⚠️ Archived - Go wrapper to the 100% Sass compatible libsass project.
* [go-css](https://github.com/napsy/go-css) ⭐ 95 | 🐛 3 | 🌐 Go | 📅 2025-06-03 - A very simple CSS parser, written in Go.

**[⬆ back to top](#contents)**

## Data Integration Frameworks

*Frameworks for performing ELT / ETL*

* [Benthos](https://github.com/benthosdev/benthos) ⭐ 8,818 | 🐛 402 | 🌐 Go | 📅 2026-12-02 - A message streaming bridge between a range of protocols.
* [CloudQuery](http://github.com/cloudquery/cloudquery) ⭐ 6,568 | 🐛 177 | 🌐 Go | 📅 2026-12-02 - A high-performance ELT data integration framework with pluggable architecture.
* [omniparser](https://github.com/jf-tech/omniparser) ⭐ 1,083 | 🐛 0 | 🌐 Go | 📅 2026-11-27 - A versatile ETL library that parses text input (CSV/txt/JSON/XML/EDI/X12/EDIFACT/etc) in streaming fashion and transforms data into JSON output using data-driven schema.
* [confluence2md](https://github.com/gkoos/confluence2md) ⭐ 38 | 🐛 4 | 🌐 Go | 📅 2026-11-27 - Confluence to Markdown crawler and converter.

**[⬆ back to top](#contents)**

## Data Structures and Algorithms

### Bit-packing and Compression

* [roaring](https://github.com/RoaringBitmap/roaring) ⭐ 2,956 | 🐛 82 | 🌐 Go | 📅 2026-12-02 - Go package implementing compressed bitsets.
* [binpacker](https://github.com/zhuangsirui/binpacker) ⭐ 234 | 🐛 1 | 🌐 Go | 📅 2021-10-08 - Binary packer and unpacker helps user build custom binary stream.
* [bit](https://github.com/yourbasic/bit) ⭐ 169 | 🐛 1 | 🌐 Go | 📅 2022-12-29 - Golang set data structure with bonus bit-twiddling functions.
* [crunch](https://github.com/superwhiskers/crunch) ⭐ 99 | 🐛 0 | 🌐 Go | 📅 2023-01-14 - Go package implementing buffers for handling various datatypes easily.
* [bingo](https://github.com/iancmcc/bingo) ⭐ 52 | 🐛 0 | 🌐 Go | 📅 2024-12-09 - Fast, zero-allocation, lexicographical-order-preserving packing of native types to bytes.
* [go-ef](https://github.com/amallia/go-ef) ⭐ 43 | 🐛 2 | 🌐 Go | 📅 2024-06-16 - A Go implementation of the Elias-Fano encoding.

### Bit Sets

* [bitset](https://github.com/bits-and-blooms/bitset) ⭐ 1,514 | 🐛 3 | 🌐 Go | 📅 2026-12-01 - Go package implementing bitsets.
* [bitmap](https://github.com/kelindar/bitmap) ⭐ 386 | 🐛 19 | 🌐 Assembly | 📅 2026-09-23 - Dense, zero-allocation, SIMD-enabled bitmap/bitset in Go.

### Bloom and Cuckoo Filters

* [bloom](https://github.com/bits-and-blooms/bloom) ⭐ 2,838 | 🐛 12 | 🌐 Go | 📅 2026-11-19 - Go package implementing Bloom filters.
* [boomfilters](https://github.com/tylertreat/BoomFilters) ⭐ 1,645 | 🐛 14 | 🌐 Go | 📅 2025-11-17 - Probabilistic data structures for processing continuous, unbounded streams.
* [cuckoofilter](https://github.com/seiflotfy/cuckoofilter) ⭐ 1,233 | 🐛 15 | 🌐 Go | 📅 2024-07-15 - Cuckoo filter: a good alternative to a counting bloom filter implemented in Go.
* [cuckoo-filter](https://github.com/linvon/cuckoo-filter) ⭐ 305 | 🐛 3 | 🌐 Go | 📅 2023-08-16 - Cuckoo filter: a comprehensive cuckoo filter, which is configurable and space optimized compared with other implements, and all features mentioned in original paper are available.
* [bloom](https://github.com/zhenjl/bloom) ⭐ 147 | 🐛 1 | 🌐 Go | 📅 2018-04-16 - Bloom filters implemented in Go.
* [ring](https://github.com/TheTannerRyan/ring) ⭐ 147 | 🐛 0 | 🌐 Go | 📅 2026-09-13 - Go implementation of a high performance, thread safe bloom filter.
* [bloom](https://github.com/yourbasic/bloom) ⭐ 88 | 🐛 0 | 🌐 Go | 📅 2017-06-19 - Golang Bloom filter implementation.
* [bloomfilter](https://github.com/OldPanda/bloomfilter) ⭐ 21 | 🐛 1 | 🌐 Go | 📅 2026-11-24 - Yet another Bloomfilter implementation in Go, compatible with Java's Guava library.
* [ribbonGo](https://github.com/RibbonFilter/ribbonGo) ⭐ 15 | 🐛 10 | 🌐 Go | 📅 2026-08-01 - First pure Go implementation of Ribbon filters (practically smaller than Bloom and Xor) for space-efficient approximate set membership queries.

### Data Structure and Algorithm Collections

* [gods](https://github.com/emirpasic/gods) ⭐ 17,450 | 🐛 78 | 🌐 Go | 📅 2025-03-12 - Go Data Structures. Containers, Sets, Lists, Stacks, Maps, BidiMaps, Trees, HashSet etc.
* [go-datastructures](https://github.com/Workiva/go-datastructures) ⭐ 7,975 | 🐛 49 | 🌐 Go | 📅 2026-10-01 - Collection of useful, performant, and thread-safe data structures.
* [gostl](https://github.com/liyue201/gostl) ⭐ 1,145 | 🐛 7 | 🌐 Go | 📅 2025-08-28 - Data structure and algorithm library for go, designed to provide functions similar to C++ STL.
* [algorithms](https://github.com/shady831213/algorithms) ⭐ 843 | 🐛 0 | 🌐 Go | 📅 2021-03-17 - Algorithms and data structures.CLRS study.

### Iterators

* [iter](https://github.com/disksing/iter) ⭐ 197 | 🐛 0 | 🌐 Go | 📅 2026-07-30 - Go implementation of C++ STL iterators and algorithms.
* [gloop](https://github.com/alvii147/gloop) ⭐ 29 | 🐛 0 | 🌐 Go | 📅 2025-06-15 - Convenient looping using Go's range-over-func feature.
* [goterator](https://github.com/yaa110/goterator) ⭐ 20 | 🐛 0 | 🌐 Go | 📅 2025-10-15 - Iterator implementation to provide map and reduce functionalities.
* [glinq](https://github.com/CreateLab/glinq) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2025-12-21 - LINQ-like lazy evaluation library with type-safe generics, performance optimizations and zero dependencies.

### Maps

See also [Database](#database) for more complex key-value stores, and [Trees](#trees) for
additional ordered map implementations.

* [concurrent-swiss-map](https://github.com/mhmtszr/concurrent-swiss-map) ⭐ 258 | 🐛 0 | 🌐 Go | 📅 2026-03-19 - A high-performance, thread-safe generic concurrent hash map implementation with Swiss Map.
* [cmap](https://github.com/lrita/cmap) ⭐ 104 | 🐛 0 | 🌐 Go | 📅 2026-04-16 - a thread-safe concurrent map for go, support using `interface{}` as key and auto scale up shards.
* [goradd/maps](https://github.com/goradd/maps) ⭐ 54 | 🐛 2 | 🌐 Go | 📅 2026-01-07 - Go 1.18+ generic map interface for maps; safe maps; ordered maps; ordered, safe maps; etc.
* [dict](https://github.com/srfrog/dict) ⭐ 48 | 🐛 0 | 🌐 Go | 📅 2026-02-14 - Python-like dictionaries (dict) for Go.
* [go-shelve](https://github.com/lucmq/go-shelve) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2026-02-07 - A persistent, map-like object for the Go programming language. Supports multiple embedded key-value stores.
* [genericsyncmap](https://github.com/donomii/genericsyncmap) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-07-25 - Type-safe generic wrapper for `sync.Map` with full method parity and zero dependencies.
* [hmap](https://github.com/lyonnee/hmap) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2025-01-23 - HMap is a concurrent and secure, generic support Map implementation designed to provide an easy-to-use API.

### Miscellaneous Data Structures and Algorithms

* [gota](https://github.com/kniren/gota) ⚠️ Archived - Implementation of dataframes, series, and data wrangling methods for Go.
* [xsync](https://github.com/puzpuzpuz/xsync) ⭐ 1,739 | 🐛 20 | 🌐 Go | 📅 2026-12-02 - Concurrent scalable data structures like `xsync.Map`, a concurrent generic hash table.
* [hyperloglog](https://github.com/axiomhq/hyperloglog) ⭐ 1,060 | 🐛 3 | 🌐 Go | 📅 2026-10-24 - HyperLogLog implementation with Sparse, LogLog-Beta bias correction and TailCut space reduction.
* [go-geoindex](https://github.com/hailocab/go-geoindex) ⭐ 359 | 🐛 2 | 🌐 Go | 📅 2018-02-20 - In-memory geo index.
* [go-rquad](https://github.com/aurelien-rainone/go-rquad) ⭐ 141 | 🐛 1 | 🌐 Go | 📅 2022-06-22 - Region quadtrees with efficient point location and neighbour finding.
* [gogu](https://github.com/esimov/gogu) ⭐ 109 | 🐛 2 | 🌐 Go | 📅 2023-03-04 - A comprehensive, reusable and efficient concurrent-safe generics utility functions and data structures library.
* [go-rampart](https://github.com/francesconi/go-rampart) ⭐ 106 | 🐛 0 | 🌐 Go | 📅 2024-06-26 - Determine how intervals relate to each other.
* [go-tuple](https://github.com/barweiss/go-tuple) ⭐ 100 | 🐛 0 | 🌐 Go | 📅 2025-08-09 - Generic tuple implementation for Go 1.18+.
* [fsm](https://github.com/cocoonspace/fsm) ⭐ 88 | 🐛 3 | 🌐 Go | 📅 2023-02-08 - Finite-State Machine package.
* [go-generics](https://github.com/bobg/go-generics) ⭐ 87 | 🐛 0 | 🌐 Go | 📅 2026-09-04 - Generic slice, map, set, iterator, and goroutine utilities.
* [hide](https://github.com/emvi/hide) ⭐ 72 | 🐛 1 | 🌐 Go | 📅 2021-11-09 - ID type with marshalling to/from hash to prevent sending IDs to clients.
* [count-min-log](https://github.com/seiflotfy/count-min-log) ⭐ 70 | 🐛 1 | 🌐 Go | 📅 2025-03-04 - Go implementation Count-Min-Log sketch: Approximately counting with approximate counters (Like Count-Min sketch but using less memory).
* [concurrent-writer](https://github.com/free/concurrent-writer) ⭐ 62 | 🐛 0 | 🌐 Go | 📅 2017-11-17 - Highly concurrent drop-in replacement for `bufio.Writer`.
* [genfuncs](https://github.com/nwillc/genfuncs) ⭐ 50 | 🐛 0 | 🌐 Go | 📅 2022-08-07 - Go 1.18+ generics package inspired by Kotlin's Sequence and Map.
* [go18ds](https://github.com/daichi-m/go18ds) ⭐ 48 | 🐛 2 | 🌐 Go | 📅 2023-10-07 - Go Data Structures using Go 1.18 generics.
* [quadtree](https://github.com/s0rg/quadtree) ⭐ 41 | 🐛 0 | 🌐 Go | 📅 2025-04-25 - Generic, zero-alloc, 100%-test covered quadtree.
* [slices](https://github.com/twharmon/slices) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2022-07-08 - Pure, generic functions for slices.
* [gofal](https://github.com/xxjwxc/gofal) ⭐ 20 | 🐛 0 | 🌐 Go | 📅 2019-10-08 - fractional api for Go.
* [combo](https://github.com/bobg/combo) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-03-01 - Combinatorial operations including permutations, combinations, and combinations-with-replacement.

### Nullable Types

* [nan](https://github.com/kak-tus/nan) ⭐ 88 | 🐛 0 | 🌐 Go | 📅 2023-07-06 - Zero allocation Nullable structures in one library with handy conversion functions, marshallers and unmarshallers.
* [typ](https://github.com/gurukami/typ) ⭐ 46 | 🐛 0 | 🌐 Go | 📅 2021-10-15 - Null Types, Safe primitive type conversion and fetching value from complex structures.
* [null](https://github.com/emvi/null) ⭐ 40 | 🐛 0 | 🌐 Go | 📅 2021-11-09 - Nullable Go types that can be marshalled/unmarshalled to/from JSON.

### Queues

* [hatchet](https://github.com/hatchet-dev/hatchet) ⭐ 8,386 | 🐛 111 | 🌐 Go | 📅 2026-12-02 - Distributed, Fault-tolerant task queue.
* [deque](https://github.com/gammazero/deque) ⭐ 791 | 🐛 4 | 🌐 Go | 📅 2026-12-01 - Fast ring-buffer deque (double-ended queue).
* [goconcurrentqueue](https://github.com/enriquebris/goconcurrentqueue) ⭐ 433 | 🐛 5 | 🌐 Go | 📅 2023-05-12 - Concurrent FIFO queue.
* [queue](https://github.com/adrianbrad/queue) ⭐ 370 | 🐛 2 | 🌐 Go | 📅 2026-11-07 - Multiple thread-safe, generic queue implementations for Go.
* [deque](https://github.com/edwingeng/deque) ⭐ 203 | 🐛 0 | 🌐 Go | 📅 2023-09-14 - A highly optimized double-ended queue.
* [memlog](https://github.com/embano1/memlog) ⚠️ Archived - An easy to use, lightweight, thread-safe and append-only in-memory data structure inspired by Apache Kafka.
* [deheap](https://github.com/aalpar/deheap) ⭐ 18 | 🐛 1 | 🌐 Go | 📅 2026-11-25 - Doubly-ended heap (min-max heap) with O(log n) access to both minimum and maximum elements.
* [list](https://github.com/koss-null/list) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2025-10-25 - A generic, thread-safe doubly linked list with full iterator support and an intrusive singly linked list for embedded use; a feature-rich replacement for container/list.
* [dqueue](https://github.com/vodolaz095/dqueue) ⭐ 5 | 🐛 1 | 🌐 Go | 📅 2026-07-28 - Simple, in memory, zero dependency and battle tested, thread-safe deferred queue.

### Sets

* [golang-set](https://github.com/deckarep/golang-set) ⭐ 4,782 | 🐛 19 | 🌐 Go | 📅 2026-10-02 - Thread-Safe and Non-Thread-Safe high-performance sets for Go.
* [goset](https://github.com/zoumo/goset) ⭐ 52 | 🐛 0 | 🌐 Go | 📅 2020-12-11 - A useful Set collection implementation for Go.
* [set](https://github.com/StudioSol/set) ⭐ 30 | 🐛 1 | 🌐 Go | 📅 2025-10-02 - Simple set data structure implementation in Go using LinkedHashMap.
* [dsu](https://github.com/ihebu/dsu) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2022-01-29 - Disjoint Set data structure implementation in Go.
* [readyset](https://github.com/kastolars/readyset) ⭐ 0 | 🐛 1 | 🌐 Go | 📅 2026-11-16 - Generic sets, including sets of records identified by a key, with an opt-in thread-safe variant.

### Text Analysis

* [bleve](https://github.com/blevesearch/bleve) ⭐ 11,262 | 🐛 310 | 🌐 Go | 📅 2026-12-02 - Modern text indexing library for go.
* [trie](https://github.com/derekparker/trie) ⭐ 796 | 🐛 13 | 🌐 Go | 📅 2026-10-16 - Trie implementation in Go.
* [go-edlib](https://github.com/hbollon/go-edlib) ⭐ 606 | 🐛 3 | 🌐 Go | 📅 2026-11-22 - Go string comparison and edit distance algorithms library (Levenshtein, LCS, Hamming, Damerau levenshtein, Jaro-Winkler, etc.) compatible with Unicode.
* [levenshtein](https://github.com/agnivade/levenshtein) ⭐ 483 | 🐛 3 | 🌐 Go | 📅 2026-10-17 - Implementation to calculate levenshtein distance in Go.
* [go-adaptive-radix-tree](https://github.com/plar/go-adaptive-radix-tree) ⭐ 413 | 🐛 0 | 🌐 Go | 📅 2025-11-21 - Go implementation of Adaptive Radix Tree.
* [levenshtein](https://github.com/agext/levenshtein) ⭐ 93 | 🐛 2 | 🌐 Go | 📅 2020-10-15 - Levenshtein distance and similarity metrics with customizable edit costs and Winkler-like bonus for common prefix.
* [ptrie](https://github.com/viant/ptrie) ⭐ 46 | 🐛 2 | 🌐 Go | 📅 2024-04-05 - An implementation of prefix tree.
* [radixtree](https://github.com/gammazero/radixtree) ⭐ 41 | 🐛 2 | 🌐 Go | 📅 2026-10-18 - Adaptive radix tree (prefix-tree or compact-trie).
* [mspm](https://github.com/BlackRabbitt/mspm) ⭐ 30 | 🐛 0 | 🌐 Go | 📅 2026-11-08 - Multi-String Pattern Matching Algorithm for information retrieval.
* [parsefields](https://github.com/MonaxGT/parsefields) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2019-05-05 - Tools for parse JSON-like logs for collecting unique fields and events.

### Trees

* [skiplist](https://github.com/huandu/skiplist) ⭐ 427 | 🐛 0 | 🌐 Go | 📅 2024-09-23 - Fast and easy-to-use skip list for Go.
* [skiplist](https://github.com/MauriceGit/skiplist) ⭐ 296 | 🐛 5 | 🌐 Go | 📅 2023-01-31 - Very fast Go Skiplist implementation.
* [skiplist](https://github.com/gansidui/skiplist) ⭐ 84 | 🐛 0 | 🌐 Go | 📅 2014-11-21 - Skiplist implementation in Go.
* [treemap](https://github.com/igrmk/treemap) ⭐ 69 | 🐛 2 | 🌐 Go | 📅 2022-03-22 - Generic key-sorted map using a red-black tree under the hood.
* [hashsplit](http://github.com/bobg/hashsplit) ⭐ 33 | 🐛 2 | 🌐 Go | 📅 2026-11-10 - Split byte streams into chunks, and arrange chunks into trees, with boundaries determined by content, not position.
* [merkle](https://github.com/bobg/merkle) ⭐ 24 | 🐛 2 | 🌐 Go | 📅 2025-08-03 - Space-efficient computation of Merkle root hashes and inclusion proofs.
* [graphlib](https://github.com/aio-arch/graphlib) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2025-08-06 - Topological sort lib,Sorting and pruning of DAG graphs.

### Pipes

* [pipeline](https://github.com/hyfather/pipeline) ⭐ 59 | 🐛 1 | 🌐 Go | 📅 2021-11-02 - An implementation of pipelines with fan-in and fan-out.
* [ordered-concurrently](https://github.com/tejzpr/ordered-concurrently) ⭐ 48 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Go module that processes work concurrently and returns output in a channel in the order of input.
* [parapipe](https://github.com/nazar256/parapipe) ⭐ 38 | 🐛 2 | 🌐 Go | 📅 2024-12-13 - FIFO Pipeline which parallels execution on each stage while maintaining the order of messages and results.
* [pipelines](https://github.com/nxdir-s/pipelines) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2026-06-23 - Generic pipeline functions for concurrent processing.

**[⬆ back to top](#contents)**

## Database

### Caches

*Data stores with expiring records, in-memory distributed data stores, or in-memory subsets of file-based databases.*

* [groupcache](https://github.com/golang/groupcache) ⭐ 13,339 | 🐛 46 | 🌐 Go | 📅 2024-11-29 - Groupcache is a caching and cache-filling library, intended as a replacement for memcached in many cases.
* [BigCache](https://github.com/allegro/bigcache) ⭐ 8,173 | 🐛 105 | 🌐 Go | 📅 2026-11-27 - Efficient key/value cache for gigabytes of data.
* [ristretto](https://github.com/dgraph-io/ristretto) ⭐ 7,017 | 🐛 29 | 🌐 Go | 📅 2026-09-21 - A high performance memory-bound Go cache.
* [gocache](https://github.com/eko/gocache) ⭐ 2,892 | 🐛 3 | 🌐 Go | 📅 2026-11-17 - A complete Go cache library with multiple stores (memory, memcache, redis, ...), chainable, loadable, metrics cache and more.
* [GCache](https://github.com/bluele/gcache) ⭐ 2,727 | 🐛 32 | 🌐 Go | 📅 2024-03-01 - Cache library with support for expirable Cache, LFU, LRU and ARC.
* [otter](https://github.com/maypok86/otter) ⭐ 2,716 | 🐛 11 | 🌐 Go | 📅 2026-12-02 - A high performance lockless cache for Go. Many times faster than Ristretto and friends.
* [fastcache](https://github.com/VictoriaMetrics/fastcache) ⭐ 2,374 | 🐛 48 | 🌐 Go | 📅 2026-06-15 - fast thread-safe inmemory cache for big number of entries. Minimizes GC overhead.
* [cache2go](https://github.com/muesli/cache2go) ⭐ 2,150 | 🐛 35 | 🌐 Go | 📅 2024-07-02 - In-memory key:value cache which supports automatic invalidation based on timeouts.
* [ttlcache](https://github.com/jellydator/ttlcache) ⭐ 1,319 | 🐛 25 | 🌐 Go | 📅 2026-11-09 - An in-memory cache with item expiration and generics.
* [sturdyc](https://github.com/viccon/sturdyc) ⭐ 1,287 | 🐛 6 | 🌐 Go | 📅 2026-11-19 - A caching library with advanced concurrency features designed to make I/O heavy applications robust and highly performant.
* [EchoVault](https://github.com/EchoVault/EchoVault) ⭐ 538 | 🐛 21 | 🌐 Go | 📅 2025-04-24 - Embeddable Distributed in-memory data store compatible with Redis clients.
* [jetcache-go](https://github.com/mgtv-tech/jetcache-go) ⭐ 498 | 🐛 5 | 🌐 Go | 📅 2026-02-24 - Unified Go cache library supporting multi-level caching.
* [theine](https://github.com/Yiling-J/theine-go) ⭐ 381 | 🐛 5 | 🌐 Go | 📅 2026-11-04 - High performance, near optimal in-memory cache with proactive TTL expiration and generics.
* [cachego](https://github.com/faabiosr/cachego) ⚠️ Archived - Golang Cache component for multiple drivers.
* [go-freelru](https://github.com/elastic/go-freelru) ⭐ 272 | 🐛 20 | 🌐 Go | 📅 2026-11-17 A GC-less, fast and generic LRU hashmap library with optional locking, sharding, eviction and expiration.
* [pocache](https://github.com/naughtygopher/pocache) ⭐ 238 | 🐛 0 | 🌐 Go | 📅 2026-11-23 - Pocache is a minimal cache package which focuses on a preemptive optimistic caching strategy.
* [bcache](https://github.com/iwanbk/bcache) ⭐ 163 | 🐛 4 | 🌐 Go | 📅 2023-01-13 - Eventually consistent distributed in-memory cache Go library.
* [go-cache](https://github.com/viney-shih/go-cache) ⭐ 161 | 🐛 3 | 🌐 Go | 📅 2023-08-30 - A flexible multi-layer Go caching library to deal with in-memory and shared cache by adopting Cache-Aside pattern.
* [imcache](https://github.com/erni27/imcache) ⭐ 123 | 🐛 5 | 🌐 Go | 📅 2024-12-14 - A generic in-memory cache Go library. It supports expiration, sliding expiration, max entries limit, eviction callbacks and sharding.
* [easycache](https://github.com/hugocarreira/easycache) ⭐ 121 | 🐛 0 | 🌐 Go | 📅 2026-08-19 - A simple way to use in-memory cache in Golang (TTL/FIFO/LRU/LFU).
* [go-mcache](https://github.com/OrlovEvgeny/go-mcache) ⭐ 107 | 🐛 1 | 🌐 Go | 📅 2026-10-06 - Fast in-memory key:value store/cache library. Pointer caches.
* [timedmap](https://github.com/zekroTJA/timedmap) ⭐ 75 | 🐛 0 | 🌐 Go | 📅 2024-05-05 - Map with expiring key-value pairs.
* [couchcache](https://github.com/codingsince1985/couchcache) ⭐ 64 | 🐛 1 | 🌐 Go | 📅 2024-06-16 - RESTful caching micro-service backed by Couchbase server.
* [clusteredBigCache](https://github.com/oaStuff/clusteredBigCache) ⭐ 45 | 🐛 2 | 🌐 Go | 📅 2018-01-22 - BigCache with clustering support and individual item expiration.
* [gocache](https://github.com/yuseferi/gocache) ⭐ 24 | 🐛 0 | 🌐 Go | 📅 2025-12-18 - A data race free Go ache library with high performance and auto pruge functionality
* [icache](https://github.com/mdaliyan/icache) ⭐ 23 | 🐛 1 | 🌐 Go | 📅 2025-01-09 - A High Performance, Generic, thread-safe, zero-dependency cache package.
* [nscache](https://github.com/no-src/nscache) ⭐ 15 | 🐛 7 | 🌐 Go | 📅 2026-06-03 - A Go caching framework that supports multiple data source drivers.
* [coherence-go-client](https://github.com/oracle/coherence-go-client) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2026-04-27 - Full implementation of Oracle Coherence cache API for Go applications using gRPC as network transport.
* [gdcache](https://github.com/ulovecode/gdcache) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2021-10-14 - A pure non-intrusive cache library implemented by golang, you can use it to implement your own distributed cache.
* [go-gcache](https://github.com/szyhf/go-gcache) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2025-05-26 - The generic version of `GCache`, cache support for expirable Cache, LFU, LRU and ARC.
* [ttlcache](https://github.com/cheshir/ttlcache) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2022-10-02 - In-memory key value storage with TTL for each record.

### Databases Implemented in Go

* [prometheus](https://github.com/prometheus/prometheus) ⭐ 68,107 | 🐛 1,180 | 🌐 Go | 📅 2026-12-02 - Monitoring system and time series database.
* [Milvus](https://github.com/milvus-io/milvus) ⭐ 46,793 | 🐛 1,560 | 🌐 Go | 📅 2026-12-02 - Milvus is a vector database for embedding management, analytics and search.
* [tidb](https://github.com/pingcap/tidb) ⭐ 40,800 | 🐛 7,854 | 🌐 Go | 📅 2026-12-02 - TiDB is a distributed SQL database. Inspired by the design of Google F1.
* [cockroach](https://github.com/cockroachdb/cockroach) ⭐ 32,655 | 🐛 7,714 | 🌐 Go | 📅 2026-11-18 - Scalable, Geo-Replicated, Transactional Datastore.
* [influxdb](https://github.com/influxdb/influxdb) ⭐ 31,841 | 🐛 2,179 | 🌐 Rust | 📅 2026-12-02 - Scalable datastore for metrics, events, and real-time analytics.
* [dolt](https://github.com/dolthub/dolt) ⭐ 25,040 | 🐛 680 | 🌐 Go | 📅 2026-12-02 - Dolt – It's Git for Data.
* [dgraph](https://github.com/dgraph-io/dgraph) ⭐ 21,850 | 🐛 120 | 🌐 Go | 📅 2026-12-02 - Scalable, Distributed, Low Latency, High Throughput Graph Database.
* [VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics) ⭐ 18,284 | 🐛 808 | 🌐 Go | 📅 2026-12-02 - fast, resource-effective and scalable open source time series database. May be used as long-term remote storage for Prometheus. Supports PromQL.
* [rqlite](https://github.com/rqlite/rqlite) ⭐ 17,991 | 🐛 79 | 🌐 Go | 📅 2026-12-02 - The lightweight, distributed, relational database built on SQLite.
* [badger](https://github.com/dgraph-io/badger) ⭐ 15,888 | 🐛 95 | 🌐 Go | 📅 2026-11-10 - Fast key-value store in Go.
* [DiceDB](https://github.com/DiceDB/dice) ⭐ 10,776 | 🐛 132 | 🌐 C | 📅 2026-04-23 - An open-source, fast, reactive, in-memory database optimized for modern hardware. Higher throughput and lower median latencies, making it ideal for modern workloads.
* [bbolt](https://github.com/etcd-io/bbolt) ⭐ 9,913 | 🐛 67 | 🌐 Go | 📅 2026-12-02 - An embedded key/value database for Go.
* [immudb](https://github.com/codenotary/immudb) ⭐ 9,056 | 🐛 111 | 🌐 Go | 📅 2026-12-01 - immudb is a lightweight, high-speed immutable database for systems and applications written in Go.
* [goleveldb](https://github.com/syndtr/goleveldb) ⭐ 6,317 | 🐛 113 | 🌐 Go | 📅 2024-05-14 - Implementation of the [LevelDB](https://github.com/google/leveldb) ⭐ 39,593 | 🐛 442 | 🌐 C++ | 📅 2026-11-12 key/value database in Go.
* [pebble](https://github.com/cockroachdb/pebble) ⭐ 6,172 | 🐛 173 | 🌐 Go | 📅 2026-12-02 - RocksDB/LevelDB inspired key-value database in Go.
* [rosedb](https://github.com/roseduan/rosedb) ⭐ 4,887 | 🐛 14 | 🌐 Go | 📅 2026-11-06 - An embedded k-v database based on LSM+WAL, supports string, list, hash, set, zset.
* [buntdb](https://github.com/tidwall/buntdb) ⭐ 4,873 | 🐛 30 | 🌐 Go | 📅 2026-11-07 - Fast, embeddable, in-memory key/value database for Go with custom indexing and spatial support.
* [redka](https://github.com/nalgeon/redka) ⭐ 4,568 | 🐛 0 | 🌐 Go | 📅 2026-02-04 - Redis re-implemented with SQLite.
* [ledisdb](https://github.com/siddontang/ledisdb) ⭐ 4,112 | 🐛 1 | 🌐 Go | 📅 2023-10-22 - Ledisdb is a high performance NoSQL like Redis based on LevelDB.
* [godis](https://github.com/hdt3213/godis) ⭐ 3,827 | 🐛 20 | 🌐 Go | 📅 2025-09-14 - A Golang implemented high-performance Redis server and cluster.
* [nutsdb](https://github.com/xujiajun/nutsdb) ⭐ 3,588 | 🐛 54 | 🌐 Go | 📅 2026-11-30 - Nutsdb is a simple, fast, embeddable, persistent key/value store written in pure Go. It supports fully serializable transactions and many data structures such as list, set, sorted set.
* [LinDB](https://github.com/lindb/lindb) ⭐ 3,063 | 🐛 11 | 🌐 Go | 📅 2026-07-27 - LinDB is a scalable, high performance, high availability distributed time series database.
* [tiedot](https://github.com/HouzuoGuo/tiedot) ⭐ 2,723 | 🐛 27 | 🌐 Go | 📅 2021-09-05 - Your NoSQL database powered by Golang.
* [lotusdb](https://github.com/flower-corp/lotusdb) ⭐ 2,256 | 🐛 16 | 🌐 Go | 📅 2026-08-27 - Fast k/v database compatible with lsm and b+tree.
* [CovenantSQL](https://github.com/CovenantSQL/CovenantSQL) ⭐ 1,530 | 🐛 30 | 🌐 C | 📅 2026-12-01 - CovenantSQL is a SQL database on blockchain.
* [column](https://github.com/kelindar/column) ⭐ 1,515 | 🐛 26 | 🌐 Go | 📅 2025-06-28 - High-performance, columnar, embeddable in-memory store with bitmap indexing and transactions.
* [Databunker](https://github.com/paranoidguy/databunker) ⭐ 1,500 | 🐛 4 | 🌐 Go | 📅 2026-12-02 - Personally identifiable information (PII) storage service built to comply with GDPR and CCPA.
* [diskv](https://github.com/peterbourgon/diskv) ⭐ 1,455 | 🐛 14 | 🌐 Go | 📅 2021-11-10 - Home-grown disk-backed key-value store.
* [pogreb](https://github.com/akrylysov/pogreb) ⭐ 1,355 | 🐛 16 | 🌐 Go | 📅 2026-04-06 - Embedded key-value store for read-heavy workloads.
* [objectbox-go](https://github.com/objectbox/objectbox-go) ⭐ 1,273 | 🐛 19 | 🌐 Go | 📅 2025-03-12 - High-performance embedded Object Database (NoSQL) with Go API.
* [eliasdb](https://github.com/krotik/eliasdb) ⭐ 1,036 | 🐛 15 | 🌐 Go | 📅 2026-08-25 - Dependency-free, transactional graph database with REST API, phrase search and SQL-like query language.
* [moss](https://github.com/couchbase/moss) ⭐ 1,013 | 🐛 46 | 🌐 Go | 📅 2026-07-23 - Moss is a simple LSM key-value storage engine written in 100% Go.
* [NornicDB](https://github.com/orneryd/NornicDB) ⭐ 937 | 🐛 14 | 🌐 Go | 📅 2026-12-02 - High performance graph + vector database (Neo4j and qDrant compatible), focused on low latency graph-rag retreival for AI systems.
* [go-sqlite](https://github.com/glebarez/go-sqlite) ⭐ 888 | 🐛 25 | 🌐 Go | 📅 2026-08-06 – A Pure Golang implemented SQLite driver without CGO.
* [clover](https://github.com/ostafen/clover) ⭐ 836 | 🐛 20 | 🌐 Go | 📅 2025-09-09 - A lightweight document-oriented NoSQL database written in pure Golang.
* [levigo](https://github.com/jmhodges/levigo) ⭐ 420 | 🐛 6 | 🌐 Go | 📅 2022-03-07 - Levigo is a Go wrapper for LevelDB.
* [pudge](https://github.com/recoilme/pudge) ⭐ 368 | 🐛 0 | 🌐 Go | 📅 2021-07-04 - Fast and simple key/value store written using Go's standard library.
* [lynxdb](https://github.com/lynxbase/lynxdb) ⭐ 302 | 🐛 156 | 🌐 Go | 📅 2026-12-01 - Lightweight columnar log analytics database with a pipe-style query language inspired by SPL.
* [Vasto](https://github.com/chrislusf/vasto) ⭐ 262 | 🐛 4 | 🌐 Go | 📅 2019-03-07 - A distributed high-performance key-value store. On Disk. Eventual consistent. HA. Able to grow or shrink without service interruption.
* [piladb](https://github.com/fern4lvarez/piladb) ⭐ 206 | 🐛 10 | 🌐 Go | 📅 2025-12-05 - Lightweight RESTful database engine based on stack data structures.
* [libradb](https://github.com/amit-davidson/LibraDB) ⭐ 202 | 🐛 2 | 🌐 Go | 📅 2024-04-11 - LibraDB is a simple database with less than 1000 lines of code for learning.
* [nanotdb](https://github.com/aymanhs/nanotdb) ⭐ 141 | 🐛 1 | 🌐 Go | 📅 2026-08-07 - A lightweight, zero-dependency, append-only Time-Series Database and Dashboard optimized for low-power hardware.
* [unitdb](https://github.com/unit-io/unitdb) ⭐ 124 | 🐛 1 | 🌐 Go | 📅 2026-10-16 - Fast timeseries database for IoT, realtime messaging applications. Access unitdb with pubsub over tcp or websocket using [github.com/unit-io/unitd](https://github.com/unit-io/unitd) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2020-09-17 application.
* [hare](https://github.com/jameycribbs/hare) ⭐ 97 | 🐛 1 | 🌐 Go | 📅 2021-02-25 - A simple database management system that stores each table as a text file of line-delimited JSON.
* [minisql](https://github.com/RichardKnop/minisql) ⭐ 57 | 🐛 0 | 🌐 Go | 📅 2026-08-06 - Embedded single file SQL database.
* [rotom](https://github.com/xgzlucario/rotom) ⭐ 43 | 🐛 0 | 🌐 Rust | 📅 2026-12-01 - A tiny Redis server built with Golang, compatible with RESP protocols.
* [Coffer](https://github.com/claygod/coffer) ⭐ 41 | 🐛 1 | 🌐 Go | 📅 2026-10-20 - Simple ACID key-value database that supports transactions.
* [MemHop](https://github.com/qyiun666/MemHop) ⭐ 28 | 🐛 1 | 🌐 Go | 📅 2026-11-27 - Embedded cognitive memory database for AI agents. Six-layer architecture (L0-L5), Dream consolidation pipeline, three-channel RRF retrieval (BM25 + f16 vector + entity), single .meh file, pure Go, zero infrastructure.
* [gedb](https://github.com/vinicius-lino-figueiredo/gedb) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2026-02-07 - MongoDB-like embedded database, written in pure-go. Supports indexing and complex queries.
* [tempdb](https://github.com/rafaeljesus/tempdb) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2018-02-14 - Key-value store for temporary items.
* [NoKV](https://github.com/feichai0017/NoKV) ⭐ 10 | 🐛 0 | 🌐 Rust | 📅 2026-10-29 - Native metadata service for distributed filesystems, object storage, and AI dataset workloads.
* [Bitcask](https://git.mills.io/prologic/bitcask) - Bitcask is an embeddable, persistent and fast key-value (KV) database written in pure Go with predictable read/write performance, low latency and high throughput thanks to the bitcask on-disk layout (LSM+WAL).

### Database Schema Migration

* [migrate](https://github.com/golang-migrate/migrate) ⭐ 19,136 | 🐛 504 | 🌐 Go | 📅 2026-11-16 - Database migrations. CLI and Golang library.
* [bytebase](https://github.com/bytebase/bytebase) ⭐ 14,765 | 🐛 179 | 🌐 TypeScript | 📅 2026-12-02 - Safe database schema change and version control for DevOps teams.
* [goose](https://github.com/pressly/goose) ⭐ 11,827 | 🐛 151 | 🌐 Go | 📅 2026-11-30 - Database migration tool. You can manage your database's evolution by creating incremental SQL or Go scripts.
* [atlas](https://github.com/ariga/atlas) ⭐ 8,860 | 🐛 280 | 🌐 Go | 📅 2026-12-01 - A Database Toolkit. A CLI designed to help companies better work with their data.
* [dbmate](https://github.com/amacneil/dbmate) ⭐ 7,583 | 🐛 31 | 🌐 Go | 📅 2026-12-02 - A lightweight, framework-agnostic database migration tool.
* [sql-migrate](https://github.com/rubenv/sql-migrate) ⭐ 3,415 | 🐛 97 | 🌐 Go | 📅 2026-07-14 - Database migration tool. Allows embedding migrations into the application using go-bindata.
* [soda](https://github.com/gobuffalo/pop/tree/master/soda) ⭐ 1,528 | 🐛 93 | 🌐 Go | 📅 2026-12-01 - Database migration, creation, ORM, etc... for MySQL, PostgreSQL, and SQLite.
* [skeema](https://github.com/skeema/skeema) ⭐ 1,383 | 🐛 15 | 🌐 Go | 📅 2026-11-30 - Pure-SQL schema management system for MySQL, with support for sharding and external online schema change tools.
* [gormigrate](https://github.com/go-gormigrate/gormigrate) ⭐ 1,179 | 🐛 17 | 🌐 Go | 📅 2026-09-15 - Database schema migration helper for Gorm ORM.
* [goavro](https://github.com/linkedin/goavro) ⭐ 1,075 | 🐛 91 | 🌐 Go | 📅 2026-01-21 - A Go package that encodes and decodes Avro data.
* [migrator](https://github.com/lopezator/migrator) ⭐ 179 | 🐛 11 | 🌐 Go | 📅 2024-03-14 - Dead simple Go database migration library.
* [darwin](https://github.com/GuiaBolso/darwin) ⭐ 151 | 🐛 5 | 🌐 Go | 📅 2023-02-24 - Database schema evolution library for Go.
* [sqlize](https://github.com/sunary/sqlize) ⭐ 125 | 🐛 0 | 🌐 Go | 📅 2026-03-01 - Database migration generator. Allows generate sql migration from model and existing sql by differ them.
* [go-pg-migrations](https://github.com/robinjoseph08/go-pg-migrations) ⭐ 87 | 🐛 5 | 🌐 Go | 📅 2025-11-20 - A Go package to help write migrations with go-pg/pg.
* [avro](https://github.com/khezen/avro) ⭐ 49 | 🐛 0 | 🌐 Go | 📅 2024-11-27 - Discover SQL schemas and convert them to AVRO schemas. Query SQL records into AVRO bytes.
* [schema](https://github.com/adlio/schema) ⭐ 44 | 🐛 0 | 🌐 Go | 📅 2026-11-14 - Library to embed schema migrations for database/sql-compatible databases inside your Go binaries.
* [go-fixtures](https://github.com/RichardKnop/go-fixtures) ⭐ 32 | 🐛 0 | 🌐 Go | 📅 2019-12-26 - Django style fixtures for Golang's excellent built-in database/sql library.
* [migrator](https://github.com/larapulse/migrator) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2025-04-24 - MySQL database migrator designed to run migrations to your features and manage database schema update with intuitive go code.
* [db-migrator.go](https://github.com/raoptimus/db-migrator.go) ⭐ 22 | 🐛 3 | 🌐 Go | 📅 2026-07-17 - CLI for versioned database schema migrations with support for PostgreSQL, MySQL, ClickHouse, Tarantool, and Apache Iceberg.
* [libschema](https://github.com/muir/libschema) ⭐ 19 | 🐛 8 | 🌐 Go | 📅 2026-12-01 - Define your migrations separately in each library. Migrations for open source libraries. MySQL & PostgreSQL.
* [gorm-seeder](https://github.com/Kachit/gorm-seeder) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2022-11-20 - Simple database seeder for Gorm ORM.
* [godfish](https://github.com/rafaelespinoza/godfish) ⭐ 14 | 🐛 1 | 🌐 Go | 📅 2026-10-20 - Database migration manager, works with native query language. Support for cassandra, mysql, postgres, sqlite3.
* [go-pg-migrate](https://github.com/lawzava/go-pg-migrate) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2026-11-21 - PostgreSQL schema migrations for Go, with no dependencies outside the standard library.

### Database Tools

* [vitess](https://github.com/youtube/vitess) ⭐ 21,442 | 🐛 1,186 | 🌐 Go | 📅 2026-12-02 - vitess provides servers and tools which facilitate scaling of MySQL databases for large scale web services.
* [pgweb](https://github.com/sosedoff/pgweb) ⭐ 9,567 | 🐛 63 | 🌐 Go | 📅 2026-07-26 - Web-based PostgreSQL database browser.
* [go-mysql](https://github.com/siddontang/go-mysql) ⭐ 4,979 | 🐛 160 | 🌐 Go | 📅 2026-12-01 - Go toolset to handle MySQL protocol and replication.
* [pREST](https://github.com/prest/prest) ⭐ 4,639 | 🐛 140 | 🌐 Go | 📅 2026-12-01 - Simplify and accelerate development, ⚡ instant, realtime, high-performance on any Postgres application, existing or new.
* [chproxy](https://github.com/Vertamedia/chproxy) ⭐ 1,488 | 🐛 97 | 🌐 Go | 📅 2026-04-15 - HTTP proxy for ClickHouse database.
* [pg\_timetable](https://github.com/cybertec-postgresql/pg_timetable) ⭐ 1,408 | 🐛 2 | 🌐 Go | 📅 2026-11-30 - Advanced scheduling for PostgreSQL.
* [onedump](https://github.com/liweiyi88/onedump) ⭐ 1,002 | 🐛 10 | 🌐 Go | 📅 2026-10-30 - Database backup from different drivers to different destinations with one command and configuration.
* [rdb](https://github.com/HDT3213/rdb) ⭐ 634 | 🐛 14 | 🌐 Go | 📅 2026-04-19 - Redis RDB file parser for secondary development and memory analysis.
* [clickhouse-bulk](https://github.com/nikepan/clickhouse-bulk) ⭐ 511 | 🐛 14 | 🌐 Go | 📅 2026-08-25 - Collects small inserts and sends big requests to ClickHouse servers.
* [filesql](https://github.com/nao1215/filesql) ⭐ 387 | 🐛 3 | 🌐 Go | 📅 2026-12-02 - Query CSV, TSV, LTSV, JSON, JSONL, Parquet, Excel, ACH, and Fedwire files with SQL through the database/sql API, backed by in-memory SQLite.
* [wescale](https://github.com/wesql/wescale) ⭐ 316 | 🐛 21 | 🌐 Go | 📅 2026-09-12 - WeScale is a database proxy designed to enhance the scalability, performance, security, and resilience of your applications.
* [gatewayd](https://github.com/gatewayd-io/gatewayd) ⭐ 290 | 🐛 103 | 🌐 Go | 📅 2026-12-01 - Cloud-native database gateway and framework for building data-driven applications. Like API gateways, for databases.
* [clickhouse-sql-parser](https://github.com/AfterShip/clickhouse-sql-parser) ⭐ 257 | 🐛 0 | 🌐 Go | 📅 2026-11-26 - Parser for ClickHouse-dialect SQL that produces a typed AST, with traversal helpers, round-trip formatting, and a CLI.
* [octillery](https://github.com/knocknote/octillery) ⭐ 201 | 🐛 6 | 🌐 Go | 📅 2023-11-05 - Go package for sharding databases ( Supports every ORM or raw SQL ).
* [sqly](https://github.com/nao1215/sqly) ⭐ 197 | 🐛 2 | 🌐 Go | 📅 2026-12-02 - Execute SQL against CSV, TSV, LTSV, JSON, Parquet, and Excel files in an interactive shell, backed by in-memory SQLite.
* [pgrwl](https://github.com/pgrwl/pgrwl) ⭐ 187 | 🐛 54 | 🌐 Go | 📅 2026-11-29 - Cloud-native continuous backup for PostgreSQL.
* [GoSQLX](https://github.com/ajitpratap0/GoSQLX) ⭐ 127 | 🐛 8 | 🌐 Go | 📅 2026-12-02 - High-performance SQL parser, formatter, linter, and security scanner with multi-dialect support and WASM playground.
* [dbbench](https://github.com/sj14/dbbench) ⭐ 118 | 🐛 10 | 🌐 Go | 📅 2026-11-26 - Database benchmarking tool with support for several databases and scripts.
* [gorm-multitenancy](https://github.com/bartventer/gorm-multitenancy) ⭐ 89 | 🐛 18 | 🌐 Go | 📅 2025-12-08 - Multi-tenancy support for GORM managed databases.
* [pgxcli](https://github.com/Balaji01-4D/pgxcli) ⭐ 76 | 🐛 9 | 🌐 Go | 📅 2026-11-14 - PostgreSQL CLI client written in Go, inspired by pgcli.
* [dg](https://github.com/codingconcepts/dg) ⭐ 46 | 🐛 2 | 🌐 Go | 📅 2025-08-15 - A fast data generator that produces CSV files from generated relational data.
* [database-gateway](https://github.com/kazhuravlev/database-gateway) ⭐ 41 | 🐛 12 | 🌐 Go | 📅 2026-11-30 - Running SQL in production with ACLs, logs, and shared links.
* [prep](https://github.com/hexdigest/prep) ⭐ 36 | 🐛 0 | 🌐 Go | 📅 2017-12-19 - Use prepared SQL statements without changing your code.
* [rwdb](https://github.com/andizzle/rwdb) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2017-11-08 - rwdb provides read replica capability for multiple database servers setup.
* [go-postgres-s3-backup](https://github.com/nicobistolfi/go-postgres-s3-backup) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-05-27 - Serverless PostgreSQL backups to S3 using AWS Lambda, with daily, monthly, and yearly rotation.
* [pgwd](https://github.com/hrodrig/pgwd) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - CLI that monitors PostgreSQL connection counts (total, active, idle, stale) and notifies via Slack and/or Loki when thresholds are exceeded. Supports Kubernetes (kubectl port-forward) and optional run context in notifications.
* [xsql](https://github.com/zx06/xsql) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-11-09 - AI-first cross-database CLI tool with read-only protection and structured JSON output.
* [hasql](https://golang.yandex/hasql) - Library for accessing multi-host SQL database installations.

### SQL Query Builders

*Libraries for building and using SQL.*

* [sqlc](https://github.com/kyleconroy/sqlc) ⭐ 18,559 | 🐛 754 | 🌐 Go | 📅 2026-12-02 - Generate type-safe code from SQL.
* [Squirrel](https://github.com/Masterminds/squirrel) ⭐ 7,988 | 🐛 103 | 🌐 Go | 📅 2024-04-24 - Go library that helps you build SQL queries.
* [xo](https://github.com/knq/xo) ⭐ 3,899 | 🐛 71 | 🌐 Go | 📅 2026-09-08 - Generate idiomatic Go code for databases based on existing schema definitions or custom queries supporting PostgreSQL, MySQL, SQLite, Oracle, and Microsoft SQL Server.
* [jet](https://github.com/go-jet/jet) ⭐ 3,842 | 🐛 47 | 🌐 Go | 📅 2026-11-07 - Framework for writing type-safe SQL queries in Go, with ability to easily convert database query result into desired arbitrary object structure.
* [goqu](https://github.com/doug-martin/goqu) ⭐ 2,675 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - Idiomatic SQL builder and query library.
* [gendry](https://github.com/didi/gendry) ⚠️ Archived - Non-invasive SQL builder and powerful data binder.
* [Dotsql](https://github.com/gchaincl/dotsql) ⭐ 739 | 🐛 8 | 🌐 Go | 📅 2023-11-24 - Go library that helps you keep sql files in one place and use them with ease.
* [ozzo-dbx](https://github.com/go-ozzo/ozzo-dbx) ⭐ 675 | 🐛 1 | 🌐 Go | 📅 2026-10-27 - Powerful data retrieval methods as well as DB-agnostic query building capabilities.
* [sqlingo](https://github.com/lqs/sqlingo) ⭐ 456 | 🐛 5 | 🌐 Go | 📅 2026-04-01 - A lightweight DSL to build SQL in Go.
* [dbq](https://github.com/rocketlaunchr/dbq) ⭐ 417 | 🐛 1 | 🌐 Go | 📅 2021-02-22 - Zero boilerplate database operations for Go.
* [sqrl](https://github.com/elgris/sqrl) ⭐ 285 | 🐛 8 | 🌐 Go | 📅 2023-06-15 - SQL query builder, fork of Squirrel with improved performance.
* [sq](https://github.com/bokwoon95/go-structured-query) ⭐ 200 | 🐛 2 | 🌐 Go | 📅 2023-01-15 - Type-safe SQL builder and struct mapper for Go.
* [bqb](https://github.com/nullism/bqb) ⭐ 196 | 🐛 0 | 🌐 Go | 📅 2025-02-11 - Lightweight and easy to learn query builder.
* [sqlf](https://github.com/leporo/sqlf) ⭐ 189 | 🐛 1 | 🌐 Go | 📅 2025-02-24 - Fast SQL query builder.
* [buildsqlx](https://github.com/arthurkushman/buildsqlx) ⭐ 185 | 🐛 8 | 🌐 Go | 📅 2026-06-21 - Go database query builder library for PostgreSQL.
* [igor](https://github.com/galeone/igor) ⭐ 129 | 🐛 0 | 🌐 Go | 📅 2024-04-14 - Abstraction layer for PostgreSQL that supports advanced functionality and uses gorm-like syntax.
* [builq](https://github.com/cristalhq/builq) ⭐ 98 | 🐛 0 | 🌐 Go | 📅 2024-04-24 - Easily build SQL queries in Go.
* [godbal](https://github.com/xujiajun/godbal) ⭐ 60 | 🐛 0 | 🌐 Go | 📅 2019-01-30 - Database Abstraction Layer (dbal) for go. Support SQL builder and get result easily.
* [qrafter](https://github.com/SennovE/qrafter) ⭐ 53 | 🐛 1 | 🌐 Go | 📅 2026-06-22 - Type-safe SQL query builder with dialect-aware rendering, schema introspection, and migration generation.
* [gosql](https://github.com/twharmon/gosql) ⭐ 37 | 🐛 0 | 🌐 Go | 📅 2022-04-12 - SQL Query builder with better null values support.
* [qry](https://github.com/HnH/qry) ⭐ 35 | 🐛 0 | 🌐 Go | 📅 2024-02-20 - Tool that generates constants from files with raw SQL queries.
* [relica](https://github.com/coregx/relica) ⭐ 28 | 🐛 0 | 🌐 Go | 📅 2026-11-11 - Type-safe database query builder with zero production dependencies, LRU statement cache, batch operations, and support for JOINs, subqueries, CTEs, and window functions.
* [Hotcoal](https://github.com/motrboat/hotcoal) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2023-12-23 - Secure your handcrafted SQL against injection.
* [ormlite](https://github.com/pupizoid/ormlite) ⭐ 15 | 🐛 0 | 🌐 Go | 📅 2023-01-30 - Lightweight package containing some ORM-like features and helpers for sqlite databases.
* [sqlh](https://github.com/kirill-scherba/sqlh) ⭐ 15 | 🐛 1 | 🌐 Go | 📅 2026-06-19 - Zero-boilerplate SQL helper with struct tags and Go generics (CRUD, UPSERT, JOIN, benchmarks).
* [obreron](https://github.com/profe-ajedrez/obreron) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2026-02-22 - Fast and cheap SQL builder which does only one thing, SQL building.
* [patcher](https://github.com/Jacobbrewer1/patcher) ⭐ 9 | 🐛 3 | 🌐 Go | 📅 2026-04-13 - Powerful SQL Query builder that automatically generates SQL queries from structs.
* [sg](https://github.com/go-the-way/sg) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2022-05-11 - A SQL Gen for generating standard SQLs(supports: CRUD) written in Go.
* [sqlcredo](https://github.com/Klojer/sqlcredo) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-01-12 - Package for type-safe generic SQL CRUD operations with pagination, transactions, debugging, and custom raw SQL extensions.
* [dba](https://github.com/kran/dba) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-10-01 - SQL query builder for hand-written SQL, adding dynamic conditions, dialect-aware placeholders, and immutable chaining.
* [Squalus](https://gitlab.com/qosenergy/squalus) - Thin layer over the Go SQL package that makes it easier to perform queries.

**[⬆ back to top](#contents)**

## Database Drivers

### Interfaces to Multiple Backends

* [cayley](https://github.com/google/cayley) ⭐ 15,068 | 🐛 93 | 🌐 Go | 📅 2026-08-27 - Graph database with support for multiple backends.
* [gokv](https://github.com/philippgille/gokv) ⭐ 829 | 🐛 45 | 🌐 Go | 📅 2025-11-20 - Simple key-value store abstraction and implementations for Go (Redis, Consul, etcd, bbolt, BadgerDB, LevelDB, Memcached, DynamoDB, S3, PostgreSQL, MongoDB, CockroachDB and many more).
* [go-transaction-manager](https://github.com/avito-tech/go-transaction-manager) ⭐ 427 | 🐛 5 | 🌐 Go | 📅 2026-11-26 - Transaction manager with multiple adapters (sql, sqlx, gorm, mongo, ...) controls transaction boundaries.
* [dsc](https://github.com/viant/dsc) ⭐ 38 | 🐛 1 | 🌐 Go | 📅 2025-12-31 - Datastore connectivity for SQL, NoSQL, structured files.
* [dalgo](https://github.com/dal-go/dalgo) ⭐ 26 | 🐛 6 | 🌐 Go | 📅 2026-12-01 - Database abstraction layer with one API for records, queries and transactions across SQL and NoSQL backends, including Firestore, SQLite, filesystem and in-memory adapters.
* [dynamo](https://github.com/fogfish/dynamo) ⭐ 24 | 🐛 2 | 🌐 Go | 📅 2026-11-19 - A simple key-value abstraction to store algebraic and linked-data data types at AWS storage services: AWS DynamoDB and AWS S3.
* [transactor](https://github.com/metalfm/transactor) ⭐ 7 | 🐛 11 | 🌐 Go | 📅 2026-08-21 - Type-safe transaction boundary abstraction with adapters for database/sql, sqlx, and pgx.

### Relational Database Drivers

* [go-sql-driver/mysql](https://github.com/go-sql-driver/mysql) ⭐ 15,297 | 🐛 57 | 🌐 Go | 📅 2026-11-27 - MySQL driver for Go.
* [pgx](https://github.com/jackc/pgx) ⭐ 14,512 | 🐛 219 | 🌐 Go | 📅 2026-12-02 - PostgreSQL driver supporting features beyond those exposed by database/sql.
* [pq](https://github.com/lib/pq) ⭐ 9,980 | 🐛 55 | 🌐 Go | 📅 2026-11-16 - Pure Go Postgres driver for database/sql.
* [go-sqlite3](https://github.com/mattn/go-sqlite3) ⭐ 9,285 | 🐛 150 | 🌐 C | 📅 2026-11-17 - SQLite3 driver for go that uses database/sql.
* [go-mssqldb](https://github.com/denisenkom/go-mssqldb) ⭐ 1,880 | 🐛 176 | 🌐 Go | 📅 2025-04-26 - Microsoft MSSQL driver for Go.
* [go-sqlite3](https://github.com/ncruces/go-sqlite3) ⭐ 1,151 | 🐛 5 | 🌐 Go | 📅 2026-11-30 - This Go module is compatible with the database/sql driver. It allows embedding SQLite into your application, provides direct access to its C API, supports SQLite VFS, and also includes a GORM driver.
* [sqlhooks](https://github.com/qustavo/sqlhooks) ⭐ 663 | 🐛 11 | 🌐 Go | 📅 2024-06-27 - Attach hooks to any database/sql driver.
* [go-oci8](https://github.com/mattn/go-oci8) ⭐ 633 | 🐛 3 | 🌐 Go | 📅 2026-07-08 - Oracle driver for go that uses database/sql.
* [godror](https://github.com/godror/godror) ⭐ 600 | 🐛 5 | 🌐 Go | 📅 2026-11-28 - Oracle driver for Go, using the ODPI-C driver.
* [Sqinn-Go](https://github.com/cvilsmeier/sqinn-go) ⭐ 549 | 🐛 0 | 🌐 Go | 📅 2026-11-09 - SQLite with pure Go.
* [go-mssqldb](https://github.com/microsoft/go-mssqldb) ⭐ 418 | 🐛 95 | 🌐 Go | 📅 2026-11-24 - Microsoft's official Go driver for SQL Server, Azure SQL, Azure Synapse, SQL database in Fabric, and Fabric Data Warehouse. Supports Azure AD, Always Encrypted, bulk operations.
* [KSQL](https://github.com/VinGarcia/ksql) ⭐ 360 | 🐛 1 | 🌐 Go | 📅 2026-10-29 - A Simple and Powerful Golang SQL Library.
* [surrealdb.go](https://github.com/surrealdb/surrealdb.go) ⭐ 319 | 🐛 8 | 🌐 Go | 📅 2026-12-01 - SurrealDB Driver for Go.
* [firebirdsql](https://github.com/nakagami/firebirdsql) ⭐ 269 | 🐛 7 | 🌐 Go | 📅 2026-11-29 - Firebird RDBMS SQL driver for Go.
* [go-rqlite](https://github.com/rqlite/gorqlite) ⭐ 188 | 🐛 7 | 🌐 Go | 📅 2026-10-20 - A Go client for rqlite, providing easy-to-use abstractions for working with the rqlite API.
* [ydb-go-sdk](https://github.com/ydb-platform/ydb-go-sdk) ⭐ 184 | 🐛 323 | 🌐 Go | 📅 2026-12-01 - native and database/sql driver YDB (Yandex Database).
* [go-adodb](https://github.com/mattn/go-adodb) ⭐ 154 | 🐛 18 | 🌐 Go | 📅 2026-07-10 - Microsoft ActiveX Object DataBase driver for go that uses database/sql.
* [avatica](https://github.com/apache/calcite-avatica-go) ⭐ 126 | 🐛 1 | 🌐 Go | 📅 2026-10-25 - Apache Avatica/Phoenix SQL driver for database/sql.
* [gofreetds](https://github.com/minus5/gofreetds) ⭐ 114 | 🐛 18 | 🌐 Go | 📅 2020-11-30 - Microsoft MSSQL driver. Go wrapper over [FreeTDS](https://www.freetds.org).
* [bgc](https://github.com/viant/bgc) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2024-03-17 - Datastore Connectivity for BigQuery for go.
* [pig](https://github.com/alexeyco/pig) ⚠️ Archived - Simple [pgx](https://github.com/jackc/pgx) ⭐ 14,512 | 🐛 219 | 🌐 Go | 📅 2026-12-02 wrapper to execute and [scan](https://github.com/georgysavva/scany) ⭐ 1,525 | 🐛 4 | 🌐 Go | 📅 2025-03-19 query results easily.
* [sqlite](https://pkg.go.dev/modernc.org/sqlite) - Package sqlite is a sql/database driver using a CGo-free port of the C SQLite3 library.

### NoSQL Database Drivers

* [redis](https://github.com/redis/go-redis) ⭐ 22,295 | 🐛 105 | 🌐 Go | 📅 2026-12-02 - Redis client for Golang.
* [redigo](https://github.com/gomodule/redigo) ⭐ 9,844 | 🐛 30 | 🌐 Go | 📅 2025-11-02 - Redigo is a Go client for the Redis database.
* [mongo-go-driver](https://github.com/mongodb/mongo-go-driver) ⭐ 8,549 | 🐛 19 | 🌐 Go | 📅 2026-12-02 - Official MongoDB driver for the Go language.
* [rueidis](http://github.com/rueian/rueidis) ⭐ 2,996 | 🐛 43 | 🌐 Go | 📅 2026-11-16 - Fast Redis RESP3 client with auto pipelining and server-assisted client side caching.
* [mgo](https://github.com/globalsign/mgo) ⭐ 1,957 | 🐛 65 | 🌐 Go | 📅 2021-10-29 - (unmaintained) MongoDB driver for the Go language that implements a rich and well tested selection of features under a very simple API following standard Go idioms.
* [gomemcache](https://github.com/bradfitz/gomemcache/) ⭐ 1,886 | 🐛 50 | 🌐 Go | 📅 2026-07-12 - memcache client library for the Go programming language.
* [gorethink](https://github.com/dancannon/gorethink) ⭐ 1,645 | 🐛 28 | 🌐 Go | 📅 2025-10-24 - Go language driver for RethinkDB.
* [qmgo](https://github.com/qiniu/qmgo) ⭐ 1,354 | 🐛 52 | 🌐 Go | 📅 2026-06-20 - The MongoDB driver for Go. It‘s based on official MongoDB driver but easier to use like Mgo.
* [mgm](https://github.com/kamva/mgm) ⭐ 763 | 🐛 18 | 🌐 Go | 📅 2026-08-03 - MongoDB model-based ODM for Go (based on official MongoDB driver).
* [aerospike-client-go](https://github.com/aerospike/aerospike-client-go) ⭐ 459 | 🐛 49 | 🌐 Go | 📅 2026-12-02 - Aerospike client in Go language.
* [redeo](https://github.com/bsm/redeo) ⭐ 444 | 🐛 3 | 🌐 Go | 📅 2023-01-20 - Redis-protocol compatible TCP servers/services.
* [neoism](https://github.com/jmcvetta/neoism) ⭐ 387 | 🐛 12 | 🌐 Go | 📅 2020-02-16 - Neo4j client for Golang.
* [gocb](https://github.com/couchbase/gocb) ⭐ 376 | 🐛 4 | 🌐 Go | 📅 2026-12-01 - Official Couchbase Go SDK.
* [Kivik](https://github.com/go-kivik/kivik) ⭐ 346 | 🐛 36 | 🌐 Go | 📅 2026-09-22 - Kivik provides a common Go and GopherJS client library for CouchDB, PouchDB, and similar databases.
* [go-rejson](https://github.com/nitishm/go-rejson) ⭐ 339 | 🐛 17 | 🌐 Go | 📅 2024-01-17 - Golang client for redislabs' ReJSON module using Redigo golang client. Store and manipulate structs as JSON objects in redis with ease.
* [go-couchbase](https://github.com/couchbase/go-couchbase) ⭐ 321 | 🐛 40 | 🌐 Go | 📅 2026-09-25 - Couchbase client in Go.
* [go-mongox](https://github.com/chenmingyong0423/go-mongox) ⭐ 222 | 🐛 7 | 🌐 Go | 📅 2026-10-30 - A Go Mongo library based on the official driver, featuring streamlined document operations, generic binding of structs to collections, built-in CRUD, aggregation, automated field updates, struct validation, hooks, and plugin-based programming.
* [godis](https://github.com/piaohao/godis) ⭐ 111 | 🐛 0 | 🌐 Go | 📅 2020-05-12 - redis client implement by golang, inspired by jedis.
* [arangolite](https://github.com/solher/arangolite) ⭐ 72 | 🐛 5 | 🌐 Go | 📅 2021-03-10 - Lightweight golang driver for ArangoDB.
* [go-pilosa](https://github.com/pilosa/go-pilosa) ⚠️ Archived - Go client library for Pilosa.
* [forestdb](https://github.com/couchbase/goforestdb) ⭐ 36 | 🐛 7 | 🌐 Go | 📅 2016-12-15 - Go bindings for ForestDB.
* [goriak](https://github.com/zegl/goriak) ⭐ 30 | 🐛 4 | 🌐 Go | 📅 2021-09-15 - Go language driver for Riak KV.
* [neo4j](https://github.com/cihangir/neo4j) ⭐ 29 | 🐛 8 | 🌐 Go | 📅 2015-04-02 - Neo4j Rest API Bindings for Golang.
* [gomemcached](https://github.com/aliexpressru/gomemcached) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2025-12-04 - A binary Memcached client for Go with support for sharding using consistent hashing, along with SASL.
* [gocosmos](https://github.com/btnguyen2k/gocosmos) ⭐ 22 | 🐛 4 | 🌐 Go | 📅 2024-11-17 - REST client and standard `database/sql` driver for Azure Cosmos DB.
* [xredis](https://github.com/shomali11/xredis) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2019-06-08 - Typesafe, customizable, clean & easy to use Redis client.
* [godscache](https://github.com/defcronyke/godscache) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2019-02-08 - A wrapper for the Google Cloud Platform Go Datastore package that adds caching using memcached.
* [asc](https://github.com/viant/asc) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2024-09-20 - Datastore Connectivity for Aerospike for go.
* [gocql](https://gocql.github.io) - Go language driver for Apache Cassandra.

### Search and Analytic Databases

* [elastic](https://github.com/olivere/elastic) ⭐ 7,433 | 🐛 117 | 🌐 Go | 📅 2024-08-08 - Elasticsearch client for Go.
* [riot](https://github.com/vcaesar/riot) ⭐ 6,072 | 🐛 0 | 🌐 Go | 📅 2026-11-24 - Simple and fast text and vector index engine.
* [go-elasticsearch](https://github.com/elastic/go-elasticsearch) ⭐ 6,070 | 🐛 39 | 🌐 Go | 📅 2026-11-30 - Official Elasticsearch client for Go.
* [clickhouse-go](https://github.com/ClickHouse/clickhouse-go/) ⭐ 3,360 | 🐛 209 | 🌐 Go | 📅 2026-12-02 - ClickHouse SQL client for Go with a `database/sql` compatibility.
* [zoekt](https://github.com/sourcegraph/zoekt) ⭐ 2,106 | 🐛 27 | 🌐 Go | 📅 2026-11-30 - Fast trigram based code search.
* [elasticsql](https://github.com/cch123/elasticsql) ⭐ 1,187 | 🐛 13 | 🌐 Go | 📅 2023-08-06 - Convert sql to elasticsearch dsl in Go.
* [elastigo](https://github.com/mattbaird/elastigo) ⭐ 938 | 🐛 68 | 🌐 Go | 📅 2019-02-05 - Elasticsearch client library.
* [skizze](https://github.com/skizzehq/skizze) ⭐ 773 | 🐛 9 | 🌐 Go | 📅 2016-05-10 - A probabilistic data structure service and storage.
* [effdsl](https://github.com/sdqri/effdsl) ⭐ 35 | 🐛 0 | 🌐 Go | 📅 2026-02-12 - Elasticsearch query builder for Go.
* [goes](https://github.com/OwnLocal/goes) ⭐ 30 | 🐛 0 | 🌐 Go | 📅 2020-10-19 - Library to interact with Elasticsearch.
* [zedsearch](https://github.com/vcaesar/zedsearch) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - Faster lightweight hybrid search engine with Elasticsearch-compatible ingestion APIs and an embedded web UI.

**[⬆ back to top](#contents)**

## Date and Time

*Libraries for working with dates and times.*

* [carbon](https://github.com/dromara/carbon) ⭐ 5,226 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - A simple, semantic and developer-friendly time package for golang.
* [now](https://github.com/jinzhu/now) ⭐ 4,715 | 🐛 27 | 🌐 Go | 📅 2026-02-02 - Now is a time toolkit for golang.
* [dateparse](https://github.com/araddon/dateparse) ⭐ 2,141 | 🐛 67 | 🌐 Go | 📅 2023-12-30 - Parse date's without knowing format in advance.
* [carbon](https://github.com/uniplaces/carbon) ⭐ 779 | 🐛 1 | 🌐 Go | 📅 2024-01-17 - Simple Time extension with a lot of util methods, ported from PHP Carbon library.
* [durafmt](https://github.com/hako/durafmt) ⭐ 508 | 🐛 19 | 🌐 Go | 📅 2021-06-08 - Time duration formatting library for Go.
* [go-persian-calendar](https://github.com/yaa110/go-persian-calendar) ⭐ 244 | 🐛 5 | 🌐 Go | 📅 2025-09-28 - The implementation of the Persian (Solar Hijri) Calendar in Go (golang).
* [gostradamus](https://github.com/bykof/gostradamus) ⭐ 208 | 🐛 1 | 🌐 Go | 📅 2024-12-20 - A Go package for working with dates.
* [timeutil](https://github.com/leekchan/timeutil) ⭐ 193 | 🐛 2 | 🌐 Go | 📅 2019-02-03 - Useful extensions (Timedelta, Strftime, ...) to the golang's time package.
* [go-sunrise](https://github.com/nathan-osman/go-sunrise) ⭐ 178 | 🐛 4 | 🌐 Go | 📅 2024-04-23 - Calculate the sunrise and sunset times for a given location.
* [iso8601](https://github.com/relvacode/iso8601) ⭐ 170 | 🐛 3 | 🌐 Go | 📅 2026-10-29 - Efficiently parse ISO8601 date-times without regex.
* [date](https://github.com/rickb777/date) ⭐ 142 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - Augments Time for working with dates, date ranges, time spans, periods, and time-of-day.
* [go-str2duration](https://github.com/xhit/go-str2duration) ⭐ 125 | 🐛 1 | 🌐 Go | 📅 2026-09-14 - Convert string to duration. Support time.Duration returned string and more.
* [timespan](https://github.com/SaidinWoT/timespan) ⭐ 84 | 🐛 3 | 🌐 Go | 📅 2019-03-19 - For interacting with intervals of time, defined as a start time and a duration.
* [feiertage](https://github.com/wlbr/feiertage) ⭐ 55 | 🐛 0 | 🌐 Go | 📅 2026-05-18 - Set of functions to calculate public holidays in Germany, incl. specialization on the states of Germany (Bundesländer). Things like Easter, Pentecost, Thanksgiving...
* [go-anytime](https://github.com/ijt/go-anytime) ⭐ 37 | 🐛 4 | 🌐 Go | 📅 2026-09-11 - Parse dates/times like "next dec 22nd at 3pm" and ranges like "from today until next thursday" without knowing the format in advance.
* [kair](https://github.com/GuilhermeCaruso/kair) ⭐ 24 | 🐛 0 | 🌐 Go | 📅 2020-06-18 - Date and Time - Golang Formatting Library.
* [timex](https://github.com/invzhi/timex) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2026-10-27 - A Go package that extends the standard library time with dedicated date and time-of-day types.
* [approx](https://github.com/goschtalt/approx) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2026-11-09 - A Duration extension supporting parsing/printing durations in days, weeks and years.
* [cronrange](https://github.com/1set/cronrange) ⭐ 18 | 🐛 2 | 🌐 Go | 📅 2022-09-04 - Parses Cron-style time range expressions, checks if the given time is within any ranges.
* [strftime](https://github.com/awoodbeck/strftime) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2018-02-21 - C99-compatible strftime formatter.
* [tuesday](https://github.com/osteele/tuesday) ⭐ 14 | 🐛 2 | 🌐 Go | 📅 2026-08-26 - Ruby-compatible Strftime function.
* [go-week](https://github.com/stoewer/go-week) ⭐ 11 | 🐛 2 | 🌐 Go | 📅 2021-11-15 - An efficient package to work with ISO8601 week dates.
* [go-date-fns](https://github.com/chmenegatti/go-date-fns) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2026-02-28 - A comprehensive date utility library for Go, inspired by date-fns, with 140+ pure and immutable functions.
* [go-datebin](https://github.com/deatil/go-datebin) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-06-20 - A simple datetime parse pkg.
* [go-faketime](https://github.com/harkaitz/go-faketime) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2024-12-05 - A simple `time.Now()` that honors the faketime(1) utility.

**[⬆ back to top](#contents)**

## Distributed Systems

*Packages that help with building Distributed Systems.*

* [go-zero](https://github.com/tal-tech/go-zero) ⭐ 33,451 | 🐛 271 | 🌐 Go | 📅 2026-12-01 - A web and rpc framework. It's born to ensure the stability of the busy sites with resilient design. Builtin goctl greatly improves the development productivity.
* [go-kit](https://github.com/go-kit/kit) ⭐ 27,400 | 🐛 61 | 🌐 Go | 📅 2024-07-19 - Microservice toolkit with support for service discovery, load balancing, pluggable transports, request tracking, etc.
* [Kratos](https://github.com/go-kratos/kratos) ⭐ 26,050 | 🐛 104 | 🌐 Go | 📅 2026-12-01 - A modular-designed and easy-to-use microservices framework in Go.
* [grpc-go](https://github.com/grpc/grpc-go) ⭐ 23,136 | 🐛 229 | 🌐 Go | 📅 2026-12-02 - The Go language implementation of gRPC. HTTP/2 based RPC.
* [go-micro](https://github.com/micro/go-micro) ⭐ 23,072 | 🐛 6 | 🌐 Go | 📅 2026-12-01 - A distributed systems development framework.
* [NATS](https://github.com/nats-io/nats-server) ⭐ 21,284 | 🐛 478 | 🌐 Go | 📅 2026-12-02 - NATS is a simple, secure, and performant communications system for digital systems, services, and devices.
* [raft](https://github.com/hashicorp/raft) ⭐ 9,182 | 🐛 95 | 🌐 Go | 📅 2026-11-29 - Golang implementation of the Raft consensus protocol, by HashiCorp.
* [rpcx](https://github.com/smallnest/rpcx) ⭐ 8,314 | 🐛 4 | 🌐 Go | 📅 2026-09-03 - Distributed pluggable RPC service framework like alibaba Dubbo.
* [Kitex](https://github.com/cloudwego/kitex) ⭐ 8,078 | 🐛 87 | 🌐 Go | 📅 2026-12-02 - A high-performance and strong-extensibility Golang RPC framework that helps developers build microservices. If the performance and extensibility are the main concerns when you develop microservices, Kitex can be a good choice.
* [lura](https://github.com/luraproject/lura) ⭐ 6,808 | 🐛 15 | 🌐 Go | 📅 2026-12-02 - Ultra performant API Gateway framework with middlewares.
* [torrent](https://github.com/anacrolix/torrent) ⭐ 6,141 | 🐛 65 | 🌐 Go | 📅 2026-12-02 - BitTorrent client package.
* [dragonboat](https://github.com/lni/dragonboat) ⭐ 5,331 | 🐛 67 | 🌐 Go | 📅 2025-07-23 - A feature complete and high performance multi-group Raft library in Go.
* [evans](https://github.com/ktr0731/evans) ⭐ 4,490 | 🐛 39 | 🌐 Go | 📅 2023-12-26 - Evans: more expressive universal gRPC client.
* [emitter-io](https://github.com/emitter-io/emitter) ⭐ 4,010 | 🐛 16 | 🌐 Go | 📅 2026-04-29 - High performance, distributed, secure and low latency publish-subscribe platform built with MQTT, Websockets and love.
* [gleam](https://github.com/chrislusf/gleam) ⭐ 3,568 | 🐛 38 | 🌐 Go | 📅 2026-11-14 - Fast and scalable distributed map/reduce system written in pure Go and Luajit, combining Go's high concurrency with Luajit's high performance, runs standalone or distributed.
* [Dragonfly](https://github.com/dragonflyoss/Dragonfly2) ⭐ 3,372 | 🐛 43 | 🌐 Go | 📅 2026-12-02 - Provide efficient, stable and secure file distribution and image acceleration based on p2p technology to be the best practice and standard solution in cloud native architectures.
* [glow](https://github.com/chrislusf/glow) ⭐ 3,217 | 🐛 14 | 🌐 Go | 📅 2018-11-02 - Easy-to-Use scalable distributed big data processing, Map-Reduce, DAG execution, all in pure Go.
* [sponge](https://github.com/zhufuyi/sponge) ⭐ 2,864 | 🐛 42 | 🌐 Go | 📅 2025-12-15 - A distributed development framework that integrates automatic code generation, gin and grpc frameworks, base development frameworks.
* [liftbridge](https://github.com/liftbridge-io/liftbridge) ⭐ 2,806 | 🐛 47 | 🌐 Go | 📅 2026-12-01 - Lightweight, fault-tolerant message streams for NATS.
* [oras](https://github.com/oras-project/oras) ⭐ 2,522 | 🐛 45 | 🌐 Go | 📅 2026-12-02 - CLI and library for OCI Artifacts in container registries.
* [go-eagle](https://github.com/go-eagle/eagle) ⭐ 2,423 | 🐛 30 | 🌐 Go | 📅 2026-04-22 - A Go framework for the API or Microservice with handy scaffolding tools.
* [mochi mqtt](https://github.com/mochi-co/mqtt) ⭐ 1,970 | 🐛 95 | 🌐 Go | 📅 2026-09-08 - Fully spec compliant, embeddable high-performance MQTT v5/v3 broker for IoT, smarthome, and pubsub.
* [redis-lock](https://github.com/bsm/redislock) ⭐ 1,775 | 🐛 3 | 🌐 Go | 📅 2026-06-27 - Simplified distributed locking implementation using Redis.
* [K8gb](https://github.com/k8gb-io/k8gb) ⭐ 1,357 | 🐛 59 | 🌐 Go | 📅 2026-12-01 - A cloud native Kubernetes Global Balancer.
* [hprose](https://github.com/hprose/hprose-golang) ⭐ 1,254 | 🐛 5 | 🌐 Go | 📅 2024-02-18 - Very newbility RPC Library, support 25+ languages now.
* [trpc-go](https://github.com/trpc-group/trpc-go) ⭐ 1,231 | 🐛 7 | 🌐 Go | 📅 2026-12-02 - The Go language implementation of tRPC, which is a pluggable, high-performance RPC framework.
* [go-doudou](https://github.com/unionj-cloud/go-doudou) ⭐ 1,171 | 🐛 39 | 🌐 Go | 📅 2026-05-02 - A gossip protocol and OpenAPI 3.0 spec based decentralized microservice framework. Built-in go-doudou cli focusing on low-code and rapid dev can power up your productivity.
* [raft](https://github.com/etcd-io/raft) ⭐ 1,163 | 🐛 101 | 🌐 Go | 📅 2026-11-19 - Go implementation of the Raft consensus protocol, by CoreOS.
* [rain](https://github.com/cenkalti/rain) ⭐ 1,150 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - BitTorrent client and library.
* [arpc](https://github.com/lesismal/arpc) ⭐ 1,091 | 🐛 0 | 🌐 Go | 📅 2026-09-19 - More effective network communication, support two-way-calling, notify, broadcast.
* [Temporal](https://github.com/temporalio/sdk-go) ⭐ 1,006 | 🐛 236 | 🌐 Go | 📅 2026-12-02 - Durable execution system for making code fault-tolerant and simple.
* [opentelemetry-go-auto-instrumentation](https://github.com/alibaba/opentelemetry-go-auto-instrumentation) ⭐ 909 | 🐛 32 | 🌐 Go | 📅 2026-10-19 - OpenTelemetry Compile-Time Instrumentation for Golang.
* [consistent](https://github.com/buraksezer/consistent) ⭐ 789 | 🐛 6 | 🌐 Go | 📅 2026-08-29 - Consistent hashing with bounded loads.
* [gorpc](https://github.com/valyala/gorpc) ⭐ 709 | 🐛 14 | 🌐 Go | 📅 2022-10-07 - Simple, fast and scalable RPC library for high load.
* [go-sundheit](https://github.com/AppsFlyer/go-sundheit) ⭐ 561 | 🐛 7 | 🌐 Go | 📅 2026-07-14 - A library built to provide support for defining async service health checks for golang services.
* [digota](https://github.com/digota/digota) ⭐ 522 | 🐛 12 | 🌐 Go | 📅 2021-02-14 - grpc ecommerce microservice.
* [go-jump](https://github.com/dgryski/go-jump) ⭐ 389 | 🐛 1 | 🌐 Go | 📅 2021-10-18 - Port of Google's "Jump" Consistent Hash function.
* [sleuth](https://github.com/ursiform/sleuth) ⭐ 386 | 🐛 0 | 🌐 Go | 📅 2023-07-09 - Library for master-less p2p auto-discovery and RPC between HTTP services (using [ZeroMQ](https://github.com/zeromq/libzmq) ⭐ 11,078 | 🐛 406 | 🌐 C++ | 📅 2026-10-18).
* [jsonrpc](https://github.com/ybbus/jsonrpc) ⭐ 372 | 🐛 0 | 🌐 Go | 📅 2026-10-04 - JSON-RPC 2.0 HTTP client implementation.
* [dht](https://github.com/anacrolix/dht) ⭐ 363 | 🐛 5 | 🌐 Go | 📅 2026-12-01 - BitTorrent Kademlia DHT implementation.
* [Tarmac](https://github.com/tarmac-project/tarmac) ⭐ 345 | 🐛 18 | 🌐 Go | 📅 2026-11-14 - Framework for writing functions, microservices, or monoliths with WebAssembly
* [jsonrpc](https://github.com/osamingo/jsonrpc) ⭐ 193 | 🐛 7 | 🌐 Go | 📅 2025-03-28 - The jsonrpc package helps implement of JSON-RPC 2.0.
* [outboxer](https://github.com/italolelis/outboxer) ⭐ 165 | 🐛 3 | 🌐 Go | 📅 2026-11-09 - Outboxer is a go library that implements the outbox pattern.
* [outbox](https://github.com/oagudo/outbox) ⭐ 140 | 🐛 1 | 🌐 Go | 📅 2026-11-21 - Lightweight library for the transactional outbox pattern in Go, not tied to any specific relational database or broker.
* [doublejump](https://github.com/edwingeng/doublejump) ⭐ 110 | 🐛 0 | 🌐 Go | 📅 2022-10-19 - A revamped Google's jump consistent hash.
* [Semaphore](https://github.com/jexia/semaphore) ⭐ 96 | 🐛 32 | 🌐 Go | 📅 2023-03-06 - A straightforward (micro) service orchestrator.
* [cmd-stream-go](https://github.com/cmd-stream/cmd-stream-go) ⭐ 94 | 🐛 5 | 🌐 Go | 📅 2026-06-07 - High-performance distributed command pattern library for Go.
* [ygo](https://github.com/Deln0r/ygo) ⭐ 94 | 🐛 8 | 🌐 Go | 📅 2026-12-02 - Pure Go port of the Yjs CRDT, wire-compatible with JavaScript yjs clients.
* [dot](https://github.com/dotchain/dot/) ⭐ 89 | 🐛 0 | 🌐 Go | 📅 2019-09-30 - distributed sync using operational transformation/OT.
* [capillaries](https://github.com/capillariesio/capillaries) ⭐ 74 | 🐛 0 | 🌐 Go | 📅 2026-10-25 - distributed batch data processing framework.
* [flowgraph](https://github.com/vectaport/flowgraph) ⭐ 68 | 🐛 5 | 🌐 Go | 📅 2026-10-12 - flow-based programming package.
* [go-mysql-lock](https://github.com/sanketplus/go-mysql-lock) ⭐ 67 | 🐛 2 | 🌐 Go | 📅 2024-05-13 - MySQL based distributed lock.
* [drmaa](https://github.com/dgruber/drmaa) ⭐ 51 | 🐛 0 | 🌐 Go | 📅 2026-08-09 - Job submission library for cluster schedulers based on the DRMAA standard.
* [go-pdu](https://github.com/pdupub/go-pdu) ⭐ 50 | 🐛 0 | 🌐 Go | 📅 2026-04-17 - A decentralized identity-based social network.
* [committer](https://github.com/vadiminshakov/committer) ⭐ 45 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - A distributed transactions management system (2PC/3PC implementation).
* [ghoti](https://github.com/dankomiocevic/ghoti) ⭐ 37 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Centralized server for shared state across distributed instances: rate limiters, leases, atomic counters and broadcast signals.
* [consistenthash](https://github.com/mbrostami/consistenthash) ⭐ 35 | 🐛 0 | 🌐 Go | 📅 2026-06-05 - Consistent hashing with configurable replicas.
* [gmsec](https://github.com/gmsec/micro) ⭐ 27 | 🐛 3 | 🌐 Go | 📅 2026-11-10 - A Go distributed systems development framework.
* [bedrock](https://github.com/z5labs/bedrock) ⭐ 18 | 🐛 2 | 🌐 Go | 📅 2026-11-25 - Provides a minimal, modular and composable foundation for quickly developing services and more use case specific frameworks in Go.
* [dynatomic](https://github.com/tylfin/dynatomic) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2020-11-04 - A library for using DynamoDB as an atomic counter.
* [failured](https://github.com/andy2046/failured) ⭐ 15 | 🐛 0 | 🌐 Go | 📅 2021-08-02 - adaptive accrual failure detector for distributed systems.
* [health](https://github.com/schigh/health) ⭐ 12 | 🐛 4 | 🌐 Go | 📅 2026-11-14 - Health checker for Go services with Kubernetes probe support.
* [circuit](https://github.com/schigh/circuit) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-03-30 - Circuit breaker with gradual recovery via probabilistic throttling.
* [lock](https://github.com/ubgo/lock) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - Distributed lock family with one Go interface and five backends (filelock, flock, Redis, Postgres, etcd) — fencing tokens, semaphore mode, and observability hooks across all backends.
* [servicepack](https://github.com/psyb0t/servicepack) ⭐ 3 | 🐛 2 | 🌐 Go | 📅 2026-11-27 - Framework for running multiple services concurrently in a single binary, locally or distributed across machines.
* [rpcplatform](https://github.com/nexcode/rpcplatform) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-09-26 - Framework for microservices with service discovery, load balancing, and related features.
* [dynamolock](https://cirello.io/dynamolock) - DynamoDB-backed distributed locking implementation.
* [pglock](https://cirello.io/pglock) - PostgreSQL-backed distributed locking implementation.
* [pjrpc](https://gitlab.com/pjrpc/pjrpc) - Golang JSON-RPC Server-Client with Protobuf spec.
* [resgate](https://resgate.io/) - Realtime API Gateway for building REST, real time, and RPC APIs, where all clients are synchronized seamlessly.

**[⬆ back to top](#contents)**

## Dynamic DNS

*Tools for updating dynamic DNS records.*

* [GoDNS](https://github.com/timothyye/godns) ⭐ 1,788 | 🐛 3 | 🌐 Go | 📅 2026-11-05 - A dynamic DNS client tool, supports DNSPod & HE.net, written in Go.
* [DDNS](https://github.com/skibish/ddns) ⭐ 268 | 🐛 1 | 🌐 Go | 📅 2026-10-24 - Personal DDNS client with Digital Ocean Networking DNS as backend.
* [dyndns](https://gitlab.com/alcastle/dyndns) - Background Go process to regularly and automatically check your IP Address and make updates to (one or many) Dynamic DNS records for Google domains whenever your address changes.

**[⬆ back to top](#contents)**

## Email

*Libraries and tools that implement email creation and sending.*

* [MailHog](https://github.com/mailhog/MailHog) ⭐ 16,214 | 🐛 255 | 🌐 Go | 📅 2024-02-13 - Email and SMTP testing with web and API interface.
* [Mailpit](https://github.com/axllent/mailpit) ⭐ 11,101 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Email and SMTP testing tool for developers.
* [Maddy](https://github.com/foxcpp/maddy) ⭐ 6,147 | 🐛 97 | 🌐 Go | 📅 2026-11-21 - All-in-one (SMTP, IMAP, DKIM, DMARC, MTA-STS, DANE) email server
* [mox](https://github.com/mjl-/mox) ⭐ 5,989 | 🐛 236 | 🌐 Go | 📅 2026-10-27 - Modern full-featured secure mail server for low-maintenance, self-hosted email.
* [hermes](https://github.com/matcornic/hermes) ⭐ 3,049 | 🐛 23 | 🌐 Go | 📅 2025-04-04 - Golang package that generates clean, responsive HTML e-mails.
* [email](https://github.com/jordan-wright/email) ⭐ 2,796 | 🐛 60 | 🌐 Go | 📅 2024-02-21 - A robust and flexible email library for Go.
* [go-imap](https://github.com/emersion/go-imap) ⭐ 2,368 | 🐛 91 | 🌐 Go | 📅 2026-11-14 - IMAP library for clients and servers.
* [email-verifier](https://github.com/AfterShip/email-verifier) ⭐ 1,669 | 🐛 15 | 🌐 Go | 📅 2026-11-30 - A Go library for email verification without sending any emails.
* [go-mail](https://github.com/wneessen/go-mail) ⭐ 1,515 | 🐛 14 | 🌐 Go | 📅 2026-11-30 - A simple Go library for sending mails in Go.
* [SendGrid](https://github.com/sendgrid/sendgrid-go) ⭐ 1,063 | 🐛 34 | 🌐 Go | 📅 2026-10-29 - SendGrid's Go library for sending email.
* [mailgun-go](https://github.com/mailgun/mailgun-go) ⭐ 743 | 🐛 12 | 🌐 Go | 📅 2026-11-19 - Go library for sending mail with the Mailgun API.
* [go-simple-mail](https://github.com/xhit/go-simple-mail) ⭐ 699 | 🐛 12 | 🌐 Go | 📅 2026-11-26 - Very simple package to send emails with SMTP Keep Alive and two timeouts: Connect and Send.
* [go-message](https://github.com/emersion/go-message) ⭐ 461 | 🐛 32 | 🌐 Go | 📅 2025-02-16 - Streaming library for the Internet Message Format and mail messages.
* [douceur](https://github.com/aymerick/douceur) ⭐ 263 | 🐛 11 | 🌐 Go | 📅 2022-09-11 - CSS inliner for your HTML emails.
* [Hectane](https://github.com/hectane/hectane) ⭐ 226 | 🐛 16 | 🌐 Go | 📅 2020-11-29 - Lightweight SMTP client providing an HTTP API.
* [go-premailer](https://github.com/vanng822/go-premailer) ⭐ 209 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Inline styling for HTML mail in Go.
* [smtpmock](https://github.com/mocktools/go-smtp-mock) ⭐ 170 | 🐛 5 | 🌐 Go | 📅 2026-04-08 - Lightweight configurable multithreaded fake SMTP server. Mimic any SMTP behaviour for your test environment.
* [mailchain](https://github.com/mailchain/mailchain) ⚠️ Archived - Send encrypted emails to blockchain addresses written in Go.
* [truemail-go](https://github.com/truemail-rb/truemail-go) ⭐ 136 | 🐛 1 | 🌐 Go | 📅 2024-08-30 - Configurable Golang email validator/verifier. Verify email via Regex, DNS, SMTP and even more.
* [go-imap](https://github.com/BrianLeishman/go-imap) ⭐ 109 | 🐛 2 | 🌐 Go | 📅 2026-11-23 - Batteries-included IMAP client with auto-reconnect, OAuth2, IDLE support, and built-in MIME parsing.
* [go-dkim](https://github.com/toorop/go-dkim) ⭐ 99 | 🐛 5 | 🌐 Go | 📅 2025-02-26 - DKIM library, to sign & verify email.
* [go-email-normalizer](https://github.com/dimuska139/go-email-normalizer) ⭐ 79 | 🐛 0 | 🌐 Go | 📅 2025-01-26 - Golang library for providing a canonical representation of email address.
* [smtp](https://github.com/mailhog/smtp) ⭐ 76 | 🐛 7 | 🌐 Go | 📅 2021-10-20 - SMTP server protocol state machine.
* [mailx](https://github.com/valord577/mailx) ⭐ 23 | 🐛 1 | 🌐 Go | 📅 2026-06-08 - Mailx is a library that makes it easier to send email via SMTP. It is an enhancement of the golang standard library `net/smtp`.
* [tickstem/verify](https://github.com/tickstem/verify) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-04-22 - Validate email addresses before they hit your database: syntax, MX lookup, disposable domains, and role-based inboxes.
* [go-spamcheck](https://github.com/psyb0t/go-spamcheck) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - Client for Postmark's SpamCheck API that scores a raw email against SpamAssassin rules.
* [chasquid](https://blitiri.com.ar/p/chasquid) - SMTP server written in Go.

**[⬆ back to top](#contents)**

## Embeddable Scripting Languages

*Embedding other languages inside your go code.*

* [FrankenPHP](https://github.com/dunglas/frankenphp) ⭐ 11,571 | 🐛 134 | 🌐 Go | 📅 2026-12-02 - PHP embedded in Go, with a `net/http` handler.
* [expr](https://github.com/antonmedv/expr) ⭐ 8,094 | 🐛 66 | 🌐 Go | 📅 2026-11-25 - Expression evaluation engine for Go: fast, non-Turing complete, dynamic typing, static typing.
* [goja](https://github.com/dop251/goja) ⭐ 7,214 | 🐛 54 | 🌐 Go | 📅 2026-11-27 - ECMAScript 5.1(+) implementation in Go.
* [gopher-lua](https://github.com/yuin/gopher-lua) ⭐ 7,013 | 🐛 129 | 🌐 Go | 📅 2026-04-01 - Lua 5.1 VM and compiler written in Go.
* [tengo](https://github.com/d5/tengo) ⭐ 3,850 | 🐛 97 | 🌐 Go | 📅 2026-11-08 - Bytecode compiled script language for Go.
* [go-lua](https://github.com/Shopify/go-lua) ⭐ 3,468 | 🐛 58 | 🌐 Go | 📅 2026-10-07 - Port of the Lua 5.2 VM to pure Go.
* [starlark-go](https://github.com/google/starlark-go) ⭐ 2,805 | 🐛 85 | 🌐 Go | 📅 2026-11-30 - Go implementation of Starlark: Python-like language with deterministic evaluation and hermetic execution.
* [metacall](https://github.com/metacall/core) ⭐ 1,835 | 🐛 98 | 🌐 C++ | 📅 2026-12-01 - Cross-platform Polyglot Runtime which supports NodeJS, JavaScript, TypeScript, Python, Ruby, C#, WebAssembly, Java, Cobol and more.
* [Wa/凹语言](https://github.com/wa-lang/wa) ⭐ 1,771 | 🐛 6 | 🌐 Go | 📅 2026-04-30 - The Wa Programming Language embedded in Go.
* [anko](https://github.com/mattn/anko) ⭐ 1,588 | 🐛 20 | 🌐 Go | 📅 2026-07-10 - Scriptable interpreter written in Go.
* [go-php](https://github.com/deuill/go-php) ⭐ 939 | 🐛 21 | 🌐 Go | 📅 2025-01-06 - PHP bindings for Go.
* [gval](https://github.com/PaesslerAG/gval) ⭐ 819 | 🐛 33 | 🌐 Go | 📅 2026-09-13 - A highly customizable expression language written in Go.
* [prolog](https://github.com/ichiban/prolog) ⭐ 742 | 🐛 26 | 🌐 Go | 📅 2026-10-20 - Embeddable Prolog.
* [golua](https://github.com/aarzilli/golua) ⭐ 701 | 🐛 14 | 🌐 C | 📅 2026-10-10 - Go bindings for Lua C API.
* [gisp](https://github.com/jcla1/gisp) ⭐ 532 | 🐛 1 | 🌐 Go | 📅 2017-08-25 - Simple LISP in Go.
* [gentee](https://github.com/gentee/gentee) ⭐ 146 | 🐛 3 | 🌐 Go | 📅 2026-08-25 - Embeddable scripting programming language.
* [binder](https://github.com/alexeyco/binder) ⭐ 80 | 🐛 1 | 🌐 Go | 📅 2026-10-29 - Go to Lua binding library, based on [gopher-lua](https://github.com/yuin/gopher-lua) ⭐ 7,013 | 🐛 129 | 🌐 Go | 📅 2026-04-01.
* [starlet](https://github.com/1set/starlet) ⭐ 51 | 🐛 2 | 🌐 Go | 📅 2026-11-17 - Go wrapper for [starlark-go](https://github.com/google/starlark-go) ⭐ 2,805 | 🐛 85 | 🌐 Go | 📅 2026-11-30 that simplifies script execution, offers data conversion, and useful Starlark libraries and extensions.
* [ecal](https://github.com/krotik/ecal) ⭐ 47 | 🐛 0 | 🌐 Go | 📅 2021-05-23 - A simple embeddable scripting language which supports concurrent event processing.
* [purl](https://github.com/ian-kent/purl) ⭐ 41 | 🐛 2 | 🌐 Go | 📅 2014-12-07 - Perl 5.18.2 embedded in Go.
* [ngaro](https://github.com/db47h/ngaro) ⭐ 30 | 🐛 1 | 🌐 Go | 📅 2018-06-03 - Embeddable Ngaro VM implementation enabling scripting in Retro.
* [go-lua](https://github.com/speedata/go-lua) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-05-18 - Lua 5.4 VM implemented in pure Go.
* [cel-go](https://github.com/google/cel-go) ⭐ 6 | 🐛 2 | 🌐 Go | 📅 2026-09-10 - Fast, portable, non-Turing complete expression evaluation with gradual typing.
* [evie](https://github.com/hxkhan/evie) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Embeddable scripting language with classes, fibers and per-engine sandboxing.
* [goal](https://codeberg.org/anaseto/goal) - An embeddable scripting array language.

**[⬆ back to top](#contents)**

## Error Handling

*Libraries for handling errors.*

* [errors](https://gitlab.com/tozd/go/errors) - Providing errors with a stack trace and optional structured details. Compatible with [github.com/pkg/errors](https://github.com/pkg/errors) ⭐ 8,261 | 🐛 45 | 🌐 Go | 📅 2026-03-27 API but does not use it internally.
* [go-multierror](https://github.com/hashicorp/go-multierror) ⭐ 2,596 | 🐛 27 | 🌐 Go | 📅 2026-11-23 - Go (golang) package for representing a list of errors as a single error.
* [errors](https://github.com/cockroachdb/errors) ⭐ 2,484 | 🐛 27 | 🌐 Go | 📅 2026-11-11 - Go error library with error portability over the network.
* [eris](https://github.com/rotisserie/eris) ⭐ 1,795 | 🐛 4 | 🌐 Go | 📅 2025-04-03 - A better way to handle, trace, and log errors in Go. Compatible with the standard error library and [github.com/pkg/errors](https://github.com/pkg/errors) ⭐ 8,261 | 🐛 45 | 🌐 Go | 📅 2026-03-27.
* [errorx](https://github.com/joomcode/errorx) ⭐ 1,273 | 🐛 7 | 🌐 Go | 📅 2024-11-08 - A feature rich error package with stack traces, composition of errors and more.
* [multierr](https://github.com/uber-go/multierr) ⭐ 1,214 | 🐛 6 | 🌐 Go | 📅 2024-04-29 - Package for representing a list of errors as a single error.
* [tracerr](https://github.com/ztrue/tracerr) ⭐ 1,126 | 🐛 4 | 🌐 Go | 📅 2026-04-02 - Golang errors with stack trace and source fragments.
* [oops](https://github.com/samber/oops) ⭐ 997 | 🐛 16 | 🌐 Go | 📅 2026-12-01 - Error handling with context, stack trace and source fragments.
* [errlog](https://github.com/snwfdhmp/errlog) ⭐ 458 | 🐛 0 | 🌐 Go | 📅 2023-06-27 - Hackable package that determines responsible source code for an error (and some other fast-debugging features). Pluggable to any logger in-place.
* [emperror](https://github.com/emperror/emperror) ⭐ 396 | 🐛 6 | 🌐 Go | 📅 2020-10-04 - Error handling tools and best practices for Go libraries and applications.
* [Fault](https://github.com/Southclaws/fault) ⭐ 306 | 🐛 9 | 🌐 Go | 📅 2025-06-14 - An ergonomic mechanism for wrapping errors in order to facilitate structured metadata and context for error values.
* [errors](https://github.com/emperror/errors) ⭐ 203 | 🐛 12 | 🌐 Go | 📅 2022-06-20 - Drop-in replacement for the standard library errors package and [github.com/pkg/errors](https://github.com/pkg/errors) ⭐ 8,261 | 🐛 45 | 🌐 Go | 📅 2026-03-27. Provides various error handling primitives.
* [errors](https://github.com/naughtygopher/errors) ⭐ 76 | 🐛 0 | 🌐 Go | 📅 2025-09-23 - Drop-in replacement for builtin Go errors. This is a minimal error handling package with custom error types, user friendly messages, Unwrap & Is. With very easy to use and straightforward helper functions.
* [exception](https://github.com/rbrahul/exception) ⭐ 38 | 🐛 0 | 🌐 Go | 📅 2022-11-21 - A simple utility package for exception handling with try-catch in Golang.
* [Falcon](https://github.com/SonicRoshan/falcon) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2019-10-10 - A Simple Yet Highly Powerful Package For Error Handling.
* [errors](https://github.com/PumpkinSeed/errors) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2022-03-31 - The most simple error wrapper with awesome performance and minimal memory overhead.
* [errors](https://github.com/neuronlabs/errors) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2019-08-02 - Simple golang error handling with classification primitives.
* [metaerr](https://github.com/quantumcycle/metaerr) ⭐ 6 | 🐛 1 | 🌐 Go | 📅 2026-06-16 - A library to create your custom error builders producing structured errors with metadata from different sources and optional stacktraces.
* [go-bruh](https://github.com/aisbergg/go-bruh) ⭐ 3 | 🐛 2 | 🌐 Go | 📅 2026-11-27 - Error handling with stack traces, custom formatting, and observability integration.
* [go-errr](https://github.com/go-errr/go) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-10-16 - Error handling library with Catch/Recover semantics, wrapped error chains, and stack traces for Go.
* [ctxerrors](https://github.com/psyb0t/ctxerrors) ⭐ 1 | 🐛 1 | 🌐 Go | 📅 2026-11-27 - Wrap errors with the file, line, and function name of each call site.

**[⬆ back to top](#contents)**

## File Handling

*Libraries for handling files and file systems.*

* [pdfcpu](https://github.com/pdfcpu/pdfcpu) ⭐ 8,929 | 🐛 127 | 🌐 Go | 📅 2026-11-02 - PDF processor.
* [afero](https://github.com/spf13/afero) ⭐ 6,730 | 🐛 188 | 🌐 Go | 📅 2026-12-02 - FileSystem Abstraction System for Go.
* [gdu](https://github.com/dundee/gdu) ⭐ 6,238 | 🐛 61 | 🌐 Go | 📅 2026-12-02 - Disk usage analyzer with console interface.
* [go-wkhtmltopdf](https://github.com/SebastiaanKlippert/go-wkhtmltopdf) ⭐ 1,180 | 🐛 9 | 🌐 Go | 📅 2026-11-21 - A package to convert an HTML template to a PDF file.
* [notify](https://github.com/rjeczalik/notify) ⭐ 937 | 🐛 49 | 🌐 Go | 📅 2026-06-01 - File system event notification library with simple API, similar to os/signal.
* [copy](https://github.com/otiai10/copy) ⭐ 773 | 🐛 26 | 🌐 Go | 📅 2026-11-13 - Copy directory recursively.
* [gofs](https://github.com/no-src/gofs) ⚠️ Archived - A cross-platform real-time file synchronization tool out of the box.
* [afs](https://github.com/viant/afs) ⭐ 418 | 🐛 8 | 🌐 Go | 📅 2026-11-07 - Abstract File Storage (mem, scp, zip, tar, cloud: s3, gs) for Go.
* [vfs](https://github.com/C2FO/vfs) ⭐ 371 | 🐛 5 | 🌐 Go | 📅 2026-11-30 - A pluggable, extensible, and opinionated set of filesystem functionality for Go across a number of filesystem types such as os, S3, and GCS.
* [go-exiftool](https://github.com/barasher/go-exiftool) ⭐ 299 | 🐛 11 | 🌐 Go | 📅 2025-08-03 - Go bindings for ExifTool, the well-known library used to extract as much metadata as possible (EXIF, IPTC, ...) from files (pictures, PDF, office, ...).
* [iso9660](https://github.com/kdomanski/iso9660) ⭐ 287 | 🐛 16 | 🌐 Go | 📅 2024-01-23 - A package for reading and creating ISO9660 disk images
* [fastwalk](https://github.com/charlievieth/fastwalk) ⭐ 147 | 🐛 6 | 🌐 Go | 📅 2026-11-19 - Fast parallel directory traversal library (used by [fzf](https://github.com/junegunn/fzf) ⭐ 84,733 | 🐛 341 | 🌐 Go | 📅 2026-12-01).
* [go-csv-tag](https://github.com/artonge/go-csv-tag) ⭐ 130 | 🐛 1 | 🌐 Go | 📅 2025-06-17 - Load csv file using tag.
* [parquet](https://github.com/parsyl/parquet) ⭐ 127 | 🐛 2 | 🌐 Go | 📅 2025-04-17 - Read and write [parquet](https://parquet.apache.org) files.
* [checksum](https://github.com/codingsince1985/checksum) ⭐ 112 | 🐛 2 | 🌐 Go | 📅 2023-12-19 - Compute message digest, like MD5, SHA256, SHA1, CRC or BLAKE2s, for large files.
* [skywalker](https://github.com/dixonwille/skywalker) ⭐ 101 | 🐛 1 | 🌐 Go | 📅 2021-08-31 - Package to allow one to concurrently go through a filesystem with ease.
* [opc](https://github.com/qmuntal/opc) ⭐ 81 | 🐛 1 | 🌐 Go | 📅 2023-12-01 - Load Open Packaging Conventions (OPC) files for Go.
* [gulter](https://github.com/adelowo/gulter) ⭐ 73 | 🐛 0 | 🌐 Go | 📅 2026-07-19 - A simple HTTP middleware to automatically handle all your file upload needs
* [baraka](https://github.com/xis/baraka) ⭐ 65 | 🐛 4 | 🌐 Go | 📅 2022-09-30 - A library to process http file uploads easily.
* [gxpdf](https://github.com/coregx/gxpdf) ⭐ 55 | 🐛 3 | 🌐 Go | 📅 2026-11-11 - Modern full-lifecycle PDF library for Go — parse, extract tables, generate, and sign documents with zero CGO dependencies.
* [go-gtfs](https://github.com/artonge/go-gtfs) ⭐ 48 | 🐛 0 | 🌐 Go | 📅 2023-08-16 - Load gtfs files in go.
* [flop](https://github.com/homedepot/flop) ⭐ 35 | 🐛 0 | 🌐 Go | 📅 2021-12-07 - File operations library which aims to mirror feature parity with [GNU cp](https://www.gnu.org/software/coreutils/manual/html_node/cp-invocation.html).
* [gut/yos](https://github.com/1set/gut) ⭐ 28 | 🐛 13 | 🌐 Go | 📅 2020-11-17 - Simple and reliable package for file operations like copy/move/diff/list on files, directories and symbolic links.
* [higgs](https://github.com/dastoori/higgs) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2026-06-03 - A tiny cross-platform Go library to hide/unhide files and directories.
* [todotxt](https://github.com/1set/todotxt) ⭐ 25 | 🐛 1 | 🌐 Go | 📅 2023-09-21 - Go library for Gina Trapani's [*todo.txt*](http://todotxt.org/) files, supports parsing and manipulating of task lists in the [*todo.txt* format](https://github.com/todotxt/todo.txt) ⭐ 3,461 | 🐛 19 | 📅 2026-11-17.
* [go-decent-copy](https://github.com/hugocarreira/go-decent-copy) ⭐ 22 | 🐛 1 | 🌐 Go | 📅 2020-01-03 - Copy files for humans.
* [pathtype](https://github.com/jonchun/pathtype) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2021-08-12 - Treat paths as their own type instead of using strings.
* [goflat](https://github.com/lzambarda/goflat) ⭐ 10 | 🐛 1 | 🌐 Go | 📅 2026-02-19 - Context-aware generic flat file marshaler/unmarshaler.
* [go-cabinet](https://github.com/abemedia/go-cabinet) ⭐ 4 | 🐛 4 | 🌐 Go | 📅 2026-12-01 - Read, write and extract Microsoft Cabinet (.cab) files, with MSZIP and LZX compression and io/fs support.
* [gopdfrab](https://github.com/voidrab/gopdfrab) ⭐ 2 | 🐛 1 | 🌐 Go | 📅 2026-11-18 - PDF/A processing for Go.
* [go-ignore](https://github.com/Sriram-PR/go-ignore) ⭐ 0 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - Match paths against .gitignore rules and walk a tree the way git does, checked against git check-ignore.

**[⬆ back to top](#contents)**

## Financial

*Packages for accounting and finance.*

* [decimal](https://github.com/shopspring/decimal) ⭐ 7,533 | 🐛 61 | 🌐 Go | 📅 2026-11-01 - Arbitrary-precision fixed-point decimal numbers.
* [ticker](https://github.com/achannarasappa/ticker) ⭐ 6,277 | 🐛 32 | 🌐 Go | 📅 2026-06-28 - Terminal stock watcher and stock position tracker.
* [indicator](https://github.com/cinar/indicator) ⭐ 1,931 | 🐛 54 | 🌐 Go | 📅 2026-12-01 - Technical analysis library providing financial indicators, strategies, and backtesting framework.
* [go-money](https://github.com/rhymond/go-money) ⭐ 1,915 | 🐛 30 | 🌐 Go | 📅 2026-04-29 - Implementation of Fowler's Money pattern.
* [bbgo](https://github.com/c9s/bbgo) ⭐ 1,683 | 🐛 124 | 🌐 Go | 📅 2026-12-02 - A crypto trading bot framework written in Go. Including common crypto exchange API, standard indicators, back-testing and many built-in strategies.
* [ledger](https://github.com/formancehq/ledger) ⭐ 1,497 | 🐛 86 | 🌐 Go | 📅 2026-12-02 - A programmable financial ledger that provides a foundation for money-moving applications.
* [accounting](https://github.com/leekchan/accounting) ⭐ 909 | 🐛 12 | 🌐 Go | 📅 2026-09-27 - money and currency formatting for golang.
* [techan](https://github.com/sdcoffey/techan) ⭐ 905 | 🐛 17 | 🌐 Go | 📅 2026-09-04 - Technical analysis library with advanced market analysis and trading strategies.
* [currency](https://github.com/bojanz/currency) ⭐ 643 | 🐛 4 | 🌐 Go | 📅 2026-11-15 - Handles currency amounts, provides currency information and formatting.
* [ach](https://github.com/moov-io/ach) ⭐ 574 | 🐛 13 | 🌐 Go | 📅 2026-12-01 - A reader, writer, and validator for Automated Clearing House (ACH) files.
* [orderbook](https://github.com/i25959341/orderbook) ⭐ 557 | 🐛 5 | 🌐 Go | 📅 2025-04-04 - Matching Engine for Limit Order Book in Golang.
* [gobl](https://github.com/invopop/gobl) ⭐ 323 | 🐛 52 | 🌐 Go | 📅 2026-12-02 - Invoice and billing document framework. JSON Schema based. Automates tax calculations and validation, with tooling to convert into global formats.
* [decimal](https://github.com/govalues/decimal) ⭐ 251 | 🐛 8 | 🌐 Go | 📅 2025-01-18 - Immutable decimal numbers with panic-free arithmetic.
* [udecimal](https://github.com/quagmt/udecimal) ⭐ 203 | 🐛 5 | 🌐 Go | 📅 2026-11-22 - High performance, high precision, zero allocation fixed-point decimal library for financial applications.
* [go-finance](https://github.com/alpeb/go-finance) ⭐ 195 | 🐛 1 | 🌐 Go | 📅 2026-10-01 - Library of financial functions for time value of money (annuities), cash flow, interest rate conversions, bonds and depreciation calculations.
* [ofxgo](https://github.com/aclindsa/ofxgo) ⭐ 152 | 🐛 2 | 🌐 Go | 📅 2026-02-09 - Query OFX servers and/or parse the responses (with example command-line client).
* [transaction](https://github.com/claygod/transaction) ⭐ 137 | 🐛 0 | 🌐 Go | 📅 2025-04-24 - Embedded transactional database of accounts, running in multithreaded mode.
* [vat](https://github.com/dannyvankooten/vat) ⭐ 119 | 🐛 4 | 🌐 Go | 📅 2023-11-07 - VAT number validation & EU VAT rates.
* [payme](https://github.com/jovandeginste/payme) ⭐ 92 | 🐛 4 | 🌐 Go | 📅 2026-11-13 - QR code generator (ASCII & PNG) for SEPA payments.
* [currency](https://github.com/naughtygopher/currency) ⭐ 62 | 🐛 0 | 🌐 Go | 📅 2025-09-23 - High performant & accurate currency computation package.
* [money](https://github.com/govalues/money) ⭐ 57 | 🐛 0 | 🌐 Go | 📅 2025-01-25 - Immutable monetary amounts and exchange rates with panic-free arithmetic.
* [dec128](https://github.com/jokruger/dec128) ⭐ 55 | 🐛 0 | 🌐 Go | 📅 2026-10-04 - High performance 128-bit fixed-point decimal numbers.
* [bingx-go](https://github.com/tigusigalpa/bingx-go) ⭐ 41 | 🐛 0 | 🌐 Go | 📅 2026-10-07 - Go client for BingX API v3 with 260+ methods, USDT-M/Coin-M futures, spot, TradFi, WebSocket streams, and copy trading.
* [bybit-go](https://github.com/tigusigalpa/bybit-go) ⭐ 36 | 🐛 0 | 🌐 Go | 📅 2026-11-03 - Go client for Bybit V5 API with HMAC/RSA authentication, WebSocket streams, demo trading, and TradFi instruments.
* [fpmoney](https://github.com/nikolaydubina/fpmoney) ⭐ 36 | 🐛 4 | 🌐 Go | 📅 2026-11-03 - Fast and simple ISO4217 fixed-point decimal money.
* [okx-go](https://github.com/tigusigalpa/okx-go) ⭐ 36 | 🐛 2 | 🌐 Go | 📅 2026-12-02 - Go client for OKX v5 API with 335 REST endpoints, 53 WebSocket channels, generics support and auto-reconnect.
* [fpdecimal](https://github.com/nikolaydubina/fpdecimal) ⭐ 34 | 🐛 2 | 🌐 Go | 📅 2026-11-03 - Fast and precise serialization and arithmetic for small fixed-point decimals
* [go-finance](https://github.com/pieterclaerhout/go-finance) ⭐ 32 | 🐛 0 | 🌐 Go | 📅 2026-08-24 - Module to fetch exchange rates, check VAT numbers via VIES and check IBAN bank account numbers.
* [orderbook](https://github.com/intrepidkarthi/orderbook) ⭐ 31 | 🐛 7 | 🌐 Go | 📅 2026-11-29 - Embeddable limit order book and matching engine with integer-exact pricing, a single-writer core, and write-ahead-log crash recovery.
* [telegram-wallet-go](https://github.com/tigusigalpa/telegram-wallet-go) ⭐ 26 | 🐛 0 | 🌐 Go | 📅 2026-10-04 - Go client for Telegram Wallet Pay API with HMAC-SHA256 webhook verification, middleware for net/http, Gin, and Echo.
* [bitget-go](https://github.com/tigusigalpa/bitget-go) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2026-10-07 - Go client for Bitget UTA API v3 with typed models, string-based prices, auto-reconnecting WebSocket, and demo trading.
* [glassnode-go](https://github.com/tigusigalpa/glassnode-go) ⭐ 23 | 🐛 3 | 🌐 Go | 📅 2026-10-03 - Go client for Glassnode Basic API with 25 metric categories, typed structs, bulk endpoints, Point-in-Time data, and zero dependencies.
* [kucoin-go](https://github.com/tigusigalpa/kucoin-go) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2026-10-03 - Go client for KuCoin UTA and Classic REST & WebSocket APIs with HMAC-SHA256 auth, string-typed prices, and typed error hierarchy.
* [canary](https://github.com/osauer/canary) ⭐ 12 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - Clean-room client for the Interactive Brokers TWS socket protocol, in pkg/ibkr.
* [go-nowpayments](https://github.com/matm/go-nowpayments) ⭐ 5 | 🐛 1 | 🌐 Go | 📅 2023-01-24 - Library for the crypto NOWPayments API.
* [paystack-sdk-go](https://github.com/samaasi/paystack-sdk-go) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-06-20 - A comprehensive, zero-dependency, and fully typed Go SDK for the Paystack API.
* [openbymadata](https://github.com/carvalab/openbymadata) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-10-16 - Client for the BYMA (Buenos Aires stock exchange) Open Data API with stocks, CEDEARs, bonds, options, quotes and historical OHLCV.
* [cnn-fear-and-greed-parse](https://github.com/wildsurfer/cnn-fear-and-greed-parse) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-09-07 - Client for CNN's Fear & Greed Index with the seven component indicators and about a year of daily history.
* [decimal](https://github.com/aytechnet/decimal) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-11-19 - High performance 64-bit decimal partially compatible with [shopspring/decimal](https://github.com/shopspring/decimal) ⭐ 7,533 | 🐛 61 | 🌐 Go | 📅 2026-11-01 and int64, including Weight and Length.
* [eu-vat-rates-data-go](https://github.com/vatnode/eu-vat-rates-data-go) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - VAT rates and VAT number formats for 45 European countries, embedded at compile time and refreshed daily from the European Commission TEDB.
* [decimal](https://github.com/klokare/decimal) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-08-24 - A fixed-size, no allocation decimal type for when you don't need arbitrary precision.
* [swift](https://code.pfad.fr/swift/) - Offline validity check of IBAN (International Bank Account Number) and retrieval of BIC (for some countries).

**[⬆ back to top](#contents)**

## Forms

*Libraries for working with forms.*

* [nosurf](https://github.com/justinas/nosurf) ⭐ 1,759 | 🐛 17 | 🌐 Go | 📅 2025-05-13 - CSRF protection middleware for Go.
* [gorilla/csrf](https://github.com/gorilla/csrf) ⭐ 1,212 | 🐛 40 | 🌐 Go | 📅 2025-04-14 - CSRF protection for Go web applications & services.
* [form](https://github.com/go-playground/form) ⭐ 939 | 🐛 18 | 🌐 Go | 📅 2026-10-31 - Decodes url.Values into Go value(s) and Encodes Go value(s) into url.Values. Dual Array and Full map support.
* [httpin](https://github.com/ggicci/httpin) ⭐ 391 | 🐛 13 | 🌐 Go | 📅 2026-11-13 - Decode an HTTP request into a custom struct, including querystring, forms, HTTP headers, etc.
* [conform](https://github.com/leebenson/conform) ⭐ 323 | 🐛 2 | 🌐 Go | 📅 2026-11-13 - Keeps user input in check. Trims, sanitizes & scrubs data based on struct tags.
* [formam](https://github.com/monoculum/formam) ⭐ 191 | 🐛 3 | 🌐 Go | 📅 2022-11-06 - decode form's values into a struct.
* [forms](https://github.com/albrow/forms) ⭐ 141 | 🐛 2 | 🌐 Go | 📅 2022-12-16 - Framework-agnostic library for parsing and validating form/JSON data which supports multipart forms and files.
* [qs](https://github.com/sonh/qs) ⭐ 82 | 🐛 0 | 🌐 Go | 📅 2026-10-10 - Go module for encoding structs into URL query parameters.
* [go-form](https://github.com/donseba/go-form) ⭐ 46 | 🐛 0 | 🌐 Go | 📅 2026-11-01 - Render HTML forms from Go structs with struct tags, bind and validate submissions.
* [bind](https://github.com/robfig/bind) ⭐ 32 | 🐛 0 | 🌐 Go | 📅 2014-08-16 - Bind form data to any Go values.
* [queryparam](https://github.com/tomwright/queryparam) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2020-09-23 - Decode `url.Values` into usable struct values of standard or custom types.
* [gbind](https://github.com/bdjimmy/gbind) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2022-06-14 - Bind data to any Go value. Can use built-in and custom expression binding capabilities; supports data validation
* [roamer](https://github.com/slipros/roamer) ⭐ 6 | 🐛 4 | 🌐 Go | 📅 2026-09-17 - Eliminates boilerplate code for parsing HTTP requests by binding cookies, headers, query params, path params, body to structs and more by using simple tags.

**[⬆ back to top](#contents)**

## Functional

*Packages to support functional programming in Go.*

* [mo](https://github.com/samber/mo) ⭐ 3,438 | 🐛 26 | 🌐 Go | 📅 2026-12-01 - Monads and popular FP abstractions, based on Go 1.18+ Generics (Option, Result, Either...).
* [go-underscore](https://github.com/tobyhede/go-underscore) ⭐ 1,297 | 🐛 4 | 🌐 Go | 📅 2023-02-28 - Useful collection of helpfully functional Go collection utilities.
* [go-functional](https://github.com/BooleanCat/go-functional) ⭐ 536 | 🐛 1 | 🌐 Go | 📅 2026-09-09 - Functional programming in Go using generics
* [fpGo](https://github.com/TeaEntityLab/fpGo) ⭐ 355 | 🐛 0 | 🌐 Go | 📅 2026-10-14 - Monad, Functional Programming features for Golang.
* [fp-go](https://github.com/repeale/fp-go) ⭐ 322 | 🐛 4 | 🌐 Go | 📅 2022-12-01 - Collection of Functional Programming helpers powered by Golang 1.18+ generics.
* [FuncFrog](https://github.com/koss-null/FuncFrog) ⭐ 286 | 🐛 0 | 🌐 Go | 📅 2026-10-12 - Functional helpers library providing Map, Filter, Reduce and other stream operations on generic slices Go1.18+ with lazy evaluation and error handling mechanisms.
* [gofp](https://github.com/rbrahul/gofp) ⭐ 152 | 🐛 0 | 🌐 Go | 📅 2021-02-23 - A lodash like powerful utility library for Golang.
* [fuego](https://github.com/seborama/fuego) ⭐ 145 | 🐛 0 | 🌐 Go | 📅 2024-04-13 - Functional Experiment in Go.
* [underscore](https://github.com/rjNemo/underscore) ⭐ 118 | 🐛 1 | 🌐 Go | 📅 2025-11-16 - Functional programming helpers for Go 1.18 and beyond.
* [valor](https://github.com/phelmkamp/valor) ⭐ 20 | 🐛 3 | 🌐 Go | 📅 2023-07-27 - Generic option and result types that optionally contain a value.

**[⬆ back to top](#contents)**

## Game Development

*Awesome game development libraries.*

* [Ebitengine](https://github.com/hajimehoshi/ebiten) ⭐ 13,678 | 🐛 294 | 🌐 Go | 📅 2026-12-02 - dead simple 2D game engine in Go.
* [Leaf](https://github.com/name5566/leaf) ⭐ 5,508 | 🐛 26 | 🌐 Go | 📅 2024-05-23 - Lightweight game server framework.
* [nano](https://github.com/lonng/nano) ⭐ 3,230 | 🐛 33 | 🌐 Go | 📅 2026-02-26 - Lightweight, facility, high performance golang based game server framework.
* [g3n](https://github.com/g3n/engine) ⭐ 3,136 | 🐛 37 | 🌐 Go | 📅 2026-11-21 - Go 3D Game Engine.
* [Pitaya](https://github.com/topfreegames/pitaya) ⭐ 2,856 | 🐛 70 | 🌐 Go | 📅 2026-12-01 - Scalable game server framework with clustering support and client libraries for iOS, Android, Unity and others through the C SDK.
* [goworld](https://github.com/xiaonanln/goworld) ⭐ 2,721 | 🐛 27 | 🌐 Go | 📅 2025-11-14 - Scalable game server engine, featuring space-entity framework and hot-swapping.
* [raylib-go](https://github.com/gen2brain/raylib-go) ⭐ 2,585 | 🐛 2 | 🌐 C | 📅 2026-11-17 - Go bindings for [raylib](https://www.raylib.com/), a simple and easy-to-use library to learn videogames programming.
* [go-sdl2](https://github.com/veandco/go-sdl2) ⭐ 2,327 | 🐛 92 | 🌐 C | 📅 2025-02-20 - Go bindings for the [Simple DirectMedia Layer](https://www.libsdl.org/).
* [engo](https://github.com/EngoEngine/engo) ⭐ 1,822 | 🐛 54 | 🌐 Go | 📅 2026-03-30 - Engo is an open-source 2D game engine written in Go. It follows the Entity-Component-System paradigm.
* [Oak](https://github.com/oakmound/oak) ⭐ 1,668 | 🐛 14 | 🌐 Go | 📅 2026-08-10 - Pure Go game engine.
* [termloop](https://github.com/JoelOtter/termloop) ⭐ 1,478 | 🐛 6 | 🌐 Go | 📅 2024-07-29 - Terminal-based game engine for Go, built on top of Termbox.
* [due](https://github.com/dobyte/due) ⭐ 1,002 | 🐛 22 | 🌐 Go | 📅 2026-11-16 - Distributed game server framework with a modular component design, providing tcp, kcp, ws and quic gateways.
* [go-astar](https://github.com/beefsack/go-astar) ⭐ 629 | 🐛 3 | 🌐 Go | 📅 2022-01-27 - Go implementation of the A\* path finding algorithm.
* [gogpu](https://github.com/gogpu/gogpu) ⭐ 453 | 🐛 40 | 🌐 Go | 📅 2026-11-28 - GPU application framework with windowing, input, and rendering built on WebGPU — reduces 480+ lines of GPU code to \~20, zero CGO (GoGPU ecosystem: [gg](https://github.com/gogpu/gg) ⭐ 173 | 🐛 19 | 🌐 Go | 📅 2026-11-28, [ui](https://github.com/gogpu/ui) ⭐ 551 | 🐛 33 | 🌐 Go | 📅 2026-11-29, [wgpu](https://github.com/gogpu/wgpu) ⭐ 208 | 🐛 7 | 🌐 Go | 📅 2026-11-25, [naga](https://github.com/gogpu/naga) ⭐ 61 | 🐛 0 | 🌐 Go | 📅 2026-11-23).
* [Pixel](https://github.com/gopxl/pixel) ⭐ 393 | 🐛 36 | 🌐 Go | 📅 2025-03-07 - Hand-crafted 2D game library in Go.
* [go3d](https://github.com/ungerik/go3d) ⭐ 345 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Performance oriented 2D/3D math package for Go.
* [Ark](https://github.com/mlange-42/ark) ⭐ 313 | 🐛 9 | 🌐 Go | 📅 2026-12-01 - Archetype-based Entity Component System (ECS) for Go.
* [tile](https://github.com/kelindar/tile) ⭐ 227 | 🐛 2 | 🌐 Go | 📅 2025-08-17 - Data-oriented and cache-friendly 2D Grid library (TileMap), includes pathfinding, observers and import/export.
* [gogpu/wgpu](https://github.com/gogpu/wgpu) ⭐ 208 | 🐛 7 | 🌐 Go | 📅 2026-11-25 - Pure Go WebGPU implementation with Vulkan, DX12, and Metal backends, zero CGO (part of [GoGPU](https://github.com/gogpu) ecosystem).
* [ecs](https://github.com/andygeiss/ecs) ⭐ 177 | 🐛 0 | 🌐 Go | 📅 2026-09-06 - Build your own Game-Engine based on the Entity Component System concept in Golang.
* [go-sdl3](https://github.com/Zyko0/go-sdl3) ⭐ 158 | 🐛 2 | 🌐 Go | 📅 2026-11-29 - Go bindings for [SDL3](https://www.libsdl.org/).
* [prototype](https://github.com/gonutz/prototype) ⭐ 109 | 🐛 2 | 🌐 C | 📅 2025-08-05 - Cross-platform (Windows/Linux/Mac) library for creating desktop games using a minimal API.
* [GOKe](https://github.com/kjkrol/goke) ⭐ 99 | 🐛 5 | 🌐 Go | 📅 2026-11-21 - Data-Oriented (DOD), archetype-based ECS engine utilizing an L1 cache-aligned chunked SoA layout for predictable, stepless memory growth and zero-allocation execution paths.
* [Pi](https://github.com/elgopher/pi) ⭐ 72 | 🐛 4 | 🌐 Go | 📅 2026-10-12 - Game engine for creating retro games for modern computers. Inspired by Pico-8 and powered by Ebitengine.
* [fantasyname](https://github.com/s0rg/fantasyname) ⭐ 44 | 🐛 0 | 🌐 Go | 📅 2025-10-26 - Fantasy names generator.
* [grid](https://github.com/s0rg/grid) ⭐ 27 | 🐛 0 | 🌐 Go | 📅 2025-12-09 - Generic 2D grid with ray-casting, shadow-casting and path finding.
* [hexagon](https://github.com/gravitton/hexagon) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Hexagonal grid math: coordinates, ranges, lines and field of view.
* [sceneCamera](https://github.com/donomii/sceneCamera) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-11-20 - Camera movement and view/projection matrices for museum, FPS, RTS, and stereo rendering modes.

**[⬆ back to top](#contents)**

## Generators

*Tools that generate Go code.*

* [oapi-codegen](https://github.com/deepmap/oapi-codegen) ⭐ 8,678 | 🐛 241 | 🌐 Go | 📅 2026-11-29 - This package contains a set of utilities for generating Go boilerplate code for services based on OpenAPI 3.0 API definitions.
* [go-linq](https://github.com/ahmetalpbalkan/go-linq) ⭐ 3,788 | 🐛 2 | 🌐 Go | 📅 2026-10-27 - .NET LINQ-like query methods for Go.
* [jennifer](https://github.com/dave/jennifer) ⭐ 3,641 | 🐛 20 | 🌐 Go | 📅 2026-10-07 - Generate arbitrary Go code without templates.
* [GoWrap](https://github.com/hexdigest/gowrap) ⭐ 1,342 | 🐛 20 | 🌐 Go | 📅 2026-10-21 - Generate decorators for Go interfaces using simple templates.
* [goderive](https://github.com/awalterschulze/goderive) ⚠️ Archived - Derives functions from input types
* [go-enum](https://github.com/abice/go-enum) ⭐ 963 | 🐛 27 | 🌐 Go | 📅 2026-11-09 - Code generation for enums from code comments.
* [goverter](https://github.com/jmattheis/goverter) ⭐ 890 | 🐛 24 | 🌐 Go | 📅 2026-10-10 - Generate converters by defining an interface.
* [interfaces](https://github.com/rjeczalik/interfaces) ⭐ 431 | 🐛 15 | 🌐 Go | 📅 2025-06-03 - Command line tool for generating interface definitions.
* [copygen](https://github.com/switchupcb/copygen) ⭐ 406 | 🐛 3 | 🌐 Go | 📅 2025-03-06 - Generate any code based on Go types, including type-to-type converters (copy code) without reflection by default.
* [apispec](https://github.com/ehabterra/apispec) ⭐ 101 | 🐛 85 | 🌐 Go | 📅 2026-12-02 - Generate OpenAPI 3.1 specs from Go code without annotations, plus a browser UI to configure, preview, and explore the call graph.
* [convergen](https://github.com/reedom/convergen) ⭐ 51 | 🐛 1 | 🌐 Go | 📅 2025-09-20 - Feature rich type-to-type copy code generator.
* [generis](https://github.com/senselogic/GENERIS) ⭐ 47 | 🐛 0 | 🌐 D | 📅 2022-02-22 - Code generation tool providing generics, free-form macros, conditional compilation and HTML templating.
* [go-apispec](https://github.com/antst/go-apispec) ⭐ 39 | 🐛 17 | 🌐 Go | 📅 2026-09-18 - Generate OpenAPI 3.1 specs from Go source code via static analysis with automatic framework detection.
* [protoc-gen-httpgo](https://github.com/MUlt1mate/protoc-gen-httpgo) ⭐ 27 | 🐛 1 | 🌐 Go | 📅 2026-04-22 - Generate HTTP server and client from protobuf.
* [typeregistry](https://github.com/xiaoxin01/typeregistry) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2020-02-20 - A library to create type dynamically.
* [go-enum-encoding](https://github.com/nikolaydubina/go-enum-encoding) ⭐ 16 | 🐛 2 | 🌐 Go | 📅 2026-11-03 - Code generation for enum encoding from code comments.
* [protoc-gen-mcp](https://github.com/easyp-tech/protoc-gen-mcp) ⭐ 8 | 🐛 1 | 🌐 Go | 📅 2026-11-20 - Generate typed MCP tools, prompts, and resources from Protocol Buffers.

**[⬆ back to top](#contents)**

## Geographic

*Geographic tools and servers*

* [Tile38](https://github.com/tidwall/tile38) ⭐ 9,763 | 🐛 160 | 🌐 Go | 📅 2026-11-24 - Geolocation DB with spatial index and realtime geofencing.
* [S2 geometry](https://github.com/golang/geo) ⭐ 1,855 | 🐛 36 | 🌐 Go | 📅 2026-12-01 - S2 geometry library in Go.
* [mbtileserver](https://github.com/consbio/mbtileserver) ⭐ 796 | 🐛 23 | 🌐 Go | 📅 2025-05-21 - A simple Go-based server for map tiles stored in mbtiles format.
* [geoos](https://github.com/spatial-go/geoos) ⭐ 532 | 🐛 22 | 🌐 Go | 📅 2024-07-03 - A library provides spatial data and geometric algorithms.
* [osm](https://github.com/paulmach/osm) ⭐ 471 | 🐛 13 | 🌐 Go | 📅 2026-09-09 - Library for reading, writing and working with OpenStreetMap data and APIs.
* [H3](https://github.com/uber/h3-go) ⭐ 462 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Go bindings for H3, a hierarchical hexagonal geospatial indexing system.
* [godal](https://github.com/airbusgeo/godal) ⭐ 184 | 🐛 7 | 🌐 Go | 📅 2026-11-27 - Go wrapper for GDAL.
* [simplefeatures](https://github.com/peterstace/simplefeatures) ⭐ 176 | 🐛 42 | 🌐 Go | 📅 2026-11-24 - simplesfeatures is a 2D geometry library that provides Go types that model geometries, as well as algorithms that operate on them.
* [WGS84](https://github.com/wroge/wgs84) ⭐ 142 | 🐛 1 | 🌐 Go | 📅 2026-09-03 - Library for Coordinate Conversion and Transformation (ETRS89, OSGB36, NAD83, RGF93, Web Mercator, UTM).
* [geoserver](https://github.com/hishamkaram/geoserver) ⭐ 94 | 🐛 1 | 🌐 Go | 📅 2026-10-19 - geoserver Is a Go Package For Manipulating a GeoServer Instance via the GeoServer REST API.
* [pbf](https://github.com/maguro/pbf) ⭐ 57 | 🐛 14 | 🌐 Go | 📅 2026-12-01 - OpenStreetMap PBF golang encoder/decoder.
* [gismanager](https://github.com/hishamkaram/gismanager) ⭐ 54 | 🐛 3 | 🌐 Go | 📅 2026-07-27 - Publish Your GIS Data(Vector Data) to PostGIS and Geoserver.
* [S2 geojson](https://github.com/pantrif/s2-geojson) ⭐ 37 | 🐛 2 | 🌐 Go | 📅 2024-08-16 - Convert geojson to s2 cells & demonstrating some S2 geometry features on map.
* [Web-Mercator-Projection](https://github.com/jorelosorio/web-mercator-projection) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2022-03-24 A project to easily use and convert LonLat, Point and Tile to display info, markers, etc, in a map using the Web Mercator Projection.
* [H3 GeoJSON](https://github.com/mmadfox/go-geojson2h3) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-05-15 - Conversion utilities between H3 indexes and GeoJSON.
* [H3GeoDist](https://github.com/mmadfox/go-h3geo-dist) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2022-05-11 - Distribution of Uber H3geo cells by virtual nodes.
* [borders](https://github.com/kpfaulkner/borders) ⭐ 1 | 🐛 1 | 🌐 Go | 📅 2026-05-23 - Detects image borders and converts to GeoJSON for GIS operations.
* [geo-engine-go](https://github.com/AlexG695/geo-engine-go) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-14 - Official Go SDK for GeoEngine, offering high-performance geospatial data ingestion with single-digit millisecond latency.

**[⬆ back to top](#contents)**

## Go Compilers

*Tools for compiling Go to other languages and vice-versa.*

* [gopherjs](https://github.com/gopherjs/gopherjs) ⭐ 13,203 | 🐛 189 | 🌐 Go | 📅 2026-12-01 - Compiler from Go to JavaScript.
* [bunster](https://github.com/yassinebenaid/bunster) ⭐ 2,680 | 🐛 17 | 🌐 Go | 📅 2026-04-28 - Compile shell scripts to Go.
* [cxgo](https://github.com/gotranspile/cxgo) ⭐ 400 | 🐛 36 | 🌐 Go | 📅 2025-03-18 - Transpile C code to Go code.
* [c4go](https://github.com/Konstantin8105/c4go) ⭐ 377 | 🐛 27 | 🌐 C | 📅 2024-09-19 - Transpile C code to Go code.
* [go2hx](https://github.com/go2hx/go2hx) ⭐ 156 | 🐛 22 | 🌐 Haxe | 📅 2026-09-06 - Compiler from Go to Haxe to Javascript/C++/Java/C#.
* [esp32](https://github.com/andygeiss/esp32-transpiler) ⭐ 101 | 🐛 1 | 🌐 Go | 📅 2026-09-07 - Transpile Go into Arduino code.
* [f4go](https://github.com/Konstantin8105/f4go) ⭐ 51 | 🐛 7 | 🌐 Go | 📅 2023-08-17 - Transpile FORTRAN 77 code to Go code.

**[⬆ back to top](#contents)**

## Goroutines

*Tools for managing and working with Goroutines.*

* [ants](https://github.com/panjf2000/ants) ⭐ 14,524 | 🐛 2 | 🌐 Go | 📅 2026-09-19 - A high-performance and low-cost goroutine pool in Go.
* [conc](https://github.com/sourcegraph/conc) ⭐ 10,431 | 🐛 33 | 🌐 Go | 📅 2026-11-12 - `conc` is your toolbelt for structured concurrency in go, making common tasks easier and safer.
* [tunny](https://github.com/Jeffail/tunny) ⭐ 4,016 | 🐛 8 | 🌐 Go | 📅 2023-03-09 - Goroutine pool for golang.
* [goworker](https://github.com/benmanns/goworker) ⭐ 2,845 | 🐛 35 | 🌐 Go | 📅 2026-09-26 - goworker is a Go-based background worker.
* [pond](https://github.com/alitto/pond) ⭐ 2,202 | 🐛 10 | 🌐 Go | 📅 2026-10-24 - Minimalistic and High-performance goroutine worker pool written in Go.
* [rill](https://github.com/destel/rill) ⭐ 1,896 | 🐛 0 | 🌐 Go | 📅 2026-09-29 - Go toolkit for clean, composable, channel-based concurrency.
* [workerpool](https://github.com/gammazero/workerpool) ⭐ 1,458 | 🐛 3 | 🌐 Go | 📅 2026-10-20 - Goroutine pool that limits the concurrency of task execution, not the number of tasks queued.
* [grpool](https://github.com/ivpusic/grpool) ⭐ 731 | 🐛 5 | 🌐 Go | 📅 2019-01-27 - Lightweight Goroutine pool.
* [pool](https://github.com/go-playground/pool) ⭐ 720 | 🐛 4 | 🌐 Go | 📅 2021-06-28 - Limited consumer goroutine or unlimited goroutine pool for easier goroutine handling and cancellation.
* [gowp](https://github.com/xxjwxc/gowp) ⭐ 515 | 🐛 2 | 🌐 Go | 📅 2024-09-29 - gowp is concurrency limiting goroutine pool.
* [flowmatic](https://github.com/carlmjohnson/flowmatic) ⭐ 406 | 🐛 1 | 🌐 Go | 📅 2025-08-29 - Structured concurrency made easy.
* [agilePool](https://github.com/Yiming1997/agilePool) ⭐ 323 | 🐛 3 | 🌐 Go | 📅 2026-12-02 - Goroutine pool with adaptive worker scaling, bounded concurrency, and overflow task buffering.
* [async](https://github.com/reugn/async) ⭐ 315 | 🐛 0 | 🌐 Go | 📅 2026-01-23 - An alternative sync library for Go (Future, Promise, Locks).
* [go-actor](https://github.com/vladopajic/go-actor) ⭐ 313 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - A tiny library for writing concurrent programs using actor model.
* [routine](https://github.com/timandy/routine) ⭐ 292 | 🐛 5 | 🌐 Go | 📅 2026-07-31 - `routine` is a `ThreadLocal` for go library. It encapsulates and provides some easy-to-use, non-competitive, high-performance `goroutine` context access interfaces, which can help you access coroutine context information more gracefully.
* [go-floc](https://github.com/workanator/go-floc) ⭐ 268 | 🐛 1 | 🌐 Go | 📅 2021-08-10 - Orchestrate goroutines with ease.
* [go-flow](https://github.com/kamildrazkiewicz/go-flow) ⭐ 221 | 🐛 1 | 🌐 Go | 📅 2019-05-14 - Control goroutines execution order.
* [artifex](https://github.com/borderstech/artifex) ⭐ 214 | 🐛 2 | 🌐 Go | 📅 2026-05-20 - Simple in-memory job queue for Golang using worker-based dispatching.
* [semaphore](https://github.com/marusama/semaphore) ⭐ 178 | 🐛 0 | 🌐 Go | 📅 2021-03-28 - Fast resizable semaphore implementation based on CAS (faster than channel-based semaphore implementations).
* [neilotoole/errgroup](https://github.com/neilotoole/errgroup) ⭐ 163 | 🐛 5 | 🌐 Go | 📅 2023-01-10 - Drop-in alternative to `sync/errgroup`, limited to a pool of N worker goroutines.
* [cyclicbarrier](https://github.com/marusama/cyclicbarrier) ⭐ 158 | 🐛 0 | 🌐 Go | 📅 2020-06-30 - CyclicBarrier for golang.
* [async](https://github.com/studiosol/async) ⭐ 138 | 🐛 2 | 🌐 Go | 📅 2020-11-19 - A safe way to execute functions asynchronously, recovering them in case of panic.
* [gollback](https://github.com/vardius/gollback) ⭐ 122 | 🐛 3 | 🌐 Go | 📅 2026-11-21 - asynchronous simple function utilities, for managing execution of closures and callbacks.
* [go-future](https://github.com/jizhuozhi/go-future) ⭐ 107 | 🐛 2 | 🌐 Go | 📅 2026-09-27 - A Future/Promise library with generic combinators and a DAG execution engine.
* [Hunch](https://github.com/AaronJan/Hunch) ⚠️ Archived - Hunch provides functions like: `All`, `First`, `Retry`, `Waterfall` etc., that makes asynchronous flow control more intuitive.
* [threadpool](https://github.com/shettyh/threadpool) ⭐ 103 | 🐛 2 | 🌐 Go | 📅 2020-03-23 - Golang threadpool implementation.
* [semaphore](https://github.com/kamilsk/semaphore) ⭐ 102 | 🐛 6 | 🌐 Go | 📅 2026-11-09 - Semaphore pattern implementation with timeout of lock/unlock operations based on channel and context.
* [worker-pool](https://github.com/vardius/worker-pool) ⭐ 93 | 🐛 2 | 🌐 Go | 📅 2026-11-21 - goworker is a Go simple async worker pool.
* [gpool](https://github.com/Sherifabdlnaby/gpool) ⭐ 89 | 🐛 1 | 🌐 Go | 📅 2026-07-11 - manages a resizeable pool of context-aware goroutines to bound concurrency.
* [gowl](https://github.com/hamed-yousefi/gowl) ⭐ 76 | 🐛 5 | 🌐 Go | 📅 2026-10-13 - Gowl is a process management and process monitoring tool at once. An infinite worker pool gives you the ability to control the pool and processes and monitor their status.
* [goccm](https://github.com/zenthangplus/goccm) ⭐ 73 | 🐛 3 | 🌐 Go | 📅 2023-01-18 - Go Concurrency Manager package limits the number of goroutines that allowed to run concurrently.
* [nursery](https://github.com/arunsworld/nursery) ⭐ 71 | 🐛 1 | 🌐 Go | 📅 2021-07-08 - Structured concurrency in Go.
* [routine](https://github.com/x-mod/routine) ⭐ 63 | 🐛 0 | 🌐 Go | 📅 2026-05-18 - go routine control with context, support: Main, Go, Pool and some useful Executors.
* [gohive](https://github.com/loveleshsharma/gohive) ⭐ 54 | 🐛 2 | 🌐 Go | 📅 2023-11-19 - A highly performant and easy to use Goroutine pool for Go.
* [kyoo](https://github.com/dirkaholic/kyoo) ⭐ 50 | 🐛 1 | 🌐 Go | 📅 2026-03-09 - Provides an unlimited job queue and concurrent worker pools.
* [go-waitgroup](https://github.com/pieterclaerhout/go-waitgroup) ⭐ 49 | 🐛 0 | 🌐 Go | 📅 2026-08-25 - Like `sync.WaitGroup` with error handling and concurrency control.
* [parallel-fn](https://github.com/rafaeljesus/parallel-fn) ⭐ 37 | 🐛 0 | 🌐 Go | 📅 2018-01-01 - Run functions in parallel.
* [go-trylock](https://github.com/subchen/go-trylock) ⭐ 35 | 🐛 1 | 🌐 Go | 📅 2021-05-07 - TryLock support on read-write lock for Golang.
* [channelify](https://github.com/ddelizia/channelify) ⭐ 34 | 🐛 0 | 🌐 Go | 📅 2026-09-20 - Transform your function to return channels for easy and powerful parallel processing.
* [execpool](https://github.com/hexdigest/execpool) ⭐ 30 | 🐛 1 | 🌐 Go | 📅 2021-07-06 - A pool built around exec.Cmd that spins up a given number of processes in advance and attaches stdin and stdout to them when needed. Very similar to FastCGI or Apache Prefork MPM but works for any command.
* [stl](https://github.com/ssgreg/stl) ⭐ 30 | 🐛 0 | 🌐 Go | 📅 2020-07-24 - Software transactional locks based on Software Transactional Memory (STM) concurrency control mechanism.
* [goscade](https://github.com/ognick/goscade) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2026-11-18 - Minimalistic lifecycle orchestrator for Go components with dependency graphs, startup sequencing, readiness coordination, and graceful shutdown.
* [breaker](https://github.com/kamilsk/breaker) ⭐ 21 | 🐛 0 | 📅 2021-07-11 - Flexible mechanism to make execution flow interruptible.
* [concurrency-limiter](https://github.com/vivek-ng/concurrency-limiter) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2026-03-29 - Concurrency limiter with support for timeouts, dynamic priority and context cancellation of goroutines.
* [conexec](https://github.com/ITcathyh/conexec) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2026-05-31 - A concurrent toolkit to help execute funcs concurrently in an efficient and safe way. It supports specifying the overall timeout to avoid blocking and uses goroutine pool to improve efficiency.
* [go-tools/multithreading](https://github.com/nikhilsaraf/go-tools) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2019-03-27 - Manage a pool of goroutines using this lightweight library with a simple API.
* [async](https://github.com/yaitoo/async) ⭐ 17 | 🐛 1 | 🌐 Go | 📅 2024-11-25 - An asynchronous task package with async/await style for Go.
* [go-workerpool](https://github.com/zenthangplus/go-workerpool) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2022-08-20 - Inspired from Java Thread Pool, Go WorkerPool aims to control heavy Go Routines.
* [async-job](https://github.com/lab210-dev/async-job) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2022-05-30 - AsyncJob is an asynchronous queue job manager with light code, clear and speed.
* [go-accumulator](https://github.com/nar10z/go-accumulator) ⭐ 11 | 🐛 1 | 🌐 Go | 📅 2026-11-02 - Solution for accumulation of events and their subsequent processing.
* [hands](https://github.com/duanckham/hands) ⭐ 10 | 🐛 1 | 🌐 Go | 📅 2025-08-26 - A process controller used to control the execution and return strategies of multiple goroutines.
* [autopool](https://github.com/AshvinBambhaniya/autopool) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-07-17 - Zero-config, auto-scaling worker pool for Go with priority-aware scheduling.
* [anchor](https://github.com/kyuff/anchor) ⭐ 6 | 🐛 2 | 🌐 Go | 📅 2026-11-15 - Library to manage component lifecycle in microservice architectures.
* [powerlock](https://github.com/donomii/powerlock) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-10-26 - Named FIFO mutexes with context cancellation, bounded wait queues, watchdog diagnostics, pprof profiles, and Prometheus metrics.
* [oversight](https://pkg.go.dev/cirello.io/oversight) - Oversight is a complete implementation of the Erlang supervision trees.

**[⬆ back to top](#contents)**

## GUI

*Libraries for building GUI Applications.*

*Toolkits*

* [fyne](https://github.com/fyne-io/fyne) ⭐ 28,876 | 🐛 750 | 🌐 Go | 📅 2026-12-02 - Cross platform native GUIs designed for Go based on Material Design. Supports: Linux, macOS, Windows, BSD, iOS and Android.
* [webview](https://github.com/zserge/webview) ⭐ 14,352 | 🐛 216 | 🌐 C++ | 📅 2026-10-22 - Cross-platform webview window with simple two-way JavaScript bindings (Windows / macOS / Linux).
* [qt](https://github.com/therecipe/qt) ⭐ 10,802 | 🐛 371 | 🌐 Go | 📅 2024-03-04 - Qt binding for Go (support for Windows / macOS / Linux / Android / iOS / Sailfish OS / Raspberry Pi).
* [app](https://github.com/murlokswarm/app) ⭐ 8,988 | 🐛 51 | 🌐 Go | 📅 2026-11-03 - Package to create apps with GO, HTML and CSS. Supports: MacOS, Windows in progress.
* [ui](https://github.com/andlabs/ui) ⭐ 8,350 | 🐛 127 | 🌐 Go | 📅 2022-05-19 - Platform-native GUI library for Go. Cross platform.
* [walk](https://github.com/lxn/walk) ⭐ 7,102 | 🐛 345 | 🌐 Go | 📅 2024-01-21 - Windows application library kit for Go.
* [DarwinKit](https://github.com/progrium/darwinkit) ⭐ 5,442 | 🐛 41 | 🌐 Go | 📅 2025-03-08 - Build native macOS applications using Go.
* [go-sciter](https://github.com/sciter-sdk/go-sciter) ⭐ 2,608 | 🐛 97 | 🌐 C++ | 📅 2023-05-13 - Go bindings for Sciter: the Embeddable HTML/CSS/script engine for modern desktop UI development. Cross platform.
* [Cogent Core](https://github.com/cogentcore/core) ⭐ 2,358 | 🐛 221 | 🌐 Go | 📅 2026-11-30 - A framework for building 2D and 3D apps that run on macOS, Windows, Linux, iOS, Android, and the web.
* [gotk3](https://github.com/gotk3/gotk3) ⭐ 2,212 | 🐛 126 | 🌐 Go | 📅 2025-11-24 - Go bindings for GTK3.
* [Spot](https://github.com/roblillack/spot) ⭐ 1,248 | 🐛 7 | 🌐 Go | 📅 2024-12-19 - Reactive, cross-platform desktop GUI toolkit.
* [energy](https://github.com/energye/energy) ⭐ 623 | 🐛 9 | 🌐 Go | 📅 2026-11-24 - Cross-platform based on LCL(Native System UI Control Library) and CEF(Chromium Embedded Framework) (Windows/ macOS / Linux)
* [gogpu/ui](https://github.com/gogpu/ui) ⭐ 551 | 🐛 33 | 🌐 Go | 📅 2026-11-29 - GPU-accelerated GUI toolkit with 22 widgets, 3 design systems (Material, Fluent, Cupertino), reactive signals, and zero CGO (part of [GoGPU](https://github.com/gogpu) ecosystem).
* [cimgui-go](https://github.com/AllenDang/cimgui-go) ⭐ 544 | 🐛 23 | 🌐 C++ | 📅 2026-11-26 - Auto generated Go wrapper for [Dear ImGui](https://github.com/ocornut/imgui) ⭐ 77,330 | 🐛 1,209 | 🌐 C++ | 📅 2026-12-01 via [cimgui](https://github.com/cimgui/cimgui) ⭐ 1,988 | 🐛 16 | 🌐 Lua | 📅 2026-10-18.
* [gowd](https://github.com/dtylman/gowd) ⭐ 437 | 🐛 6 | 🌐 Go | 📅 2023-02-24 - Rapid and simple desktop UI development with GO, HTML, CSS and NW\.js. Cross platform.
* [unison](https://github.com/richardwilkes/unison) ⭐ 355 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - A unified graphical user experience toolkit for Go desktop applications. macOS, Windows, and Linux are supported.
* [proton](https://github.com/CzaxStudio/proton) ⭐ 57 | 🐛 0 | 🌐 Go | 📅 2026-09-25 - Pure Go immediate-mode GUI framework built on Gio with zero Cgo dependencies.
* [goradd/html5tag](https://github.com/goradd/html5tag) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2023-12-10 - Library for outputting HTML5 tags.
* [gio](https://gioui.org) - Gio is a library for writing cross-platform immediate mode GUI-s in Go. Gio supports all the major platforms: Linux, macOS, Windows, Android, iOS, FreeBSD, OpenBSD and WebAssembly.
* [go-gtk](https://mattn.github.io/go-gtk/) - Go bindings for GTK.
* [Goey](https://bitbucket.org/rj/goey/src/master/) - Cross platform UI toolkit aggregator for Windows / Linux / Mac. GTK, Cocoa, Windows API
* [Wails](https://wails.io) - Mac, Windows, Linux desktop apps with HTML UI using built-in OS HTML renderer.

*Interaction*

* [robotgo](https://github.com/go-vgo/robotgo) ⭐ 10,913 | 🐛 4 | 🌐 Go | 📅 2026-12-01 - Go Native cross-platform GUI system automation. Control the mouse, keyboard and other.
* [systray](https://github.com/getlantern/systray) ⭐ 3,731 | 🐛 114 | 🌐 Go | 📅 2024-07-03 - Cross platform Go library to place an icon and menu in the notification area.
* [zenity](https://github.com/ncruces/zenity) ⭐ 936 | 🐛 2 | 🌐 Go | 📅 2026-10-29 - Cross-platform Go library and CLI to create simple dialogs that interact graphically with the user.
* [gosx-notifier](https://github.com/deckarep/gosx-notifier) ⭐ 590 | 🐛 10 | 🌐 Go | 📅 2020-02-27 - OSX Desktop Notifications library for Go.
* [trayhost](https://github.com/shurcooL/trayhost) ⭐ 261 | 🐛 7 | 🌐 Go | 📅 2023-11-26 - Cross-platform Go library to place an icon in the host operating system's taskbar.
* [gogpu/systray](https://github.com/gogpu/systray) ⭐ 87 | 🐛 28 | 🌐 Go | 📅 2026-11-22 - Pure Go system tray library for Windows, macOS, and Linux with zero CGO (part of [GoGPU](https://github.com/gogpu) ecosystem).
* [mac-sleep-notifier](https://github.com/prashantgupta24/mac-sleep-notifier) ⭐ 41 | 🐛 0 | 🌐 Go | 📅 2019-06-17 - OSX Sleep/Wake notifications in golang.
* [mac-activity-tracker](https://github.com/prashantgupta24/activity-tracker) ⭐ 33 | 🐛 3 | 🌐 Go | 📅 2023-10-13 - OSX library to notify about any (pluggable) activity on your machine.
* [AppIndicator Go](https://github.com/gopherlibs/appindicator) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2025-02-18 - Go bindings for libappindicator3 C library.

**[⬆ back to top](#contents)**

## Hardware

*Libraries, tools, and tutorials for interacting with hardware.*

* [arduino-cli](https://github.com/arduino/arduino-cli) ⭐ 5,108 | 🐛 300 | 🌐 Go | 📅 2026-12-02 - Official Arduino CLI and library. Can run standalone, or be incorporated into larger Go projects.
* [go-rpio](https://github.com/stianeikeland/go-rpio) ⭐ 2,289 | 🐛 44 | 🌐 Go | 📅 2023-09-30 - GPIO for Go, doesn't require cgo.
* [ghw](https://github.com/jaypipes/ghw) ⭐ 1,878 | 🐛 60 | 🌐 Go | 📅 2026-11-06 - Golang hardware discovery/inspection library.
* [emgo](https://github.com/ziutek/emgo) ⭐ 1,099 | 🐛 13 | 🌐 C | 📅 2021-12-05 - Go-like language for programming embedded systems (e.g. STM32 MCU).
* [sysinfo](https://github.com/zcalusic/sysinfo) ⭐ 582 | 🐛 3 | 🌐 Go | 📅 2026-11-08 - A pure Go library providing Linux OS / kernel / hardware system information.
* [goroslib](https://github.com/aler9/goroslib) ⚠️ Archived - Robot Operating System (ROS) library for Go.
* [go-osc](https://github.com/hypebeast/go-osc) ⭐ 234 | 🐛 19 | 🌐 Go | 📅 2023-01-15 - Open Sound Control (OSC) bindings for Go.
* [joystick](https://github.com/0xcafed00d/joystick) ⭐ 79 | 🐛 3 | 🌐 Go | 📅 2026-10-19 - a polled API to read the state of an attached joystick.
* [moody](https://github.com/dinakars777/moody) ⭐ 5 | 🐛 2 | 🌐 Go | 📅 2026-05-26 - Hardware event personality daemon for macOS. Monitors USB, charger, lid, and other hardware events and responds with customizable personalities.
* [ctm](https://github.com/chicks-net/ctm) ⭐ 0 | 🐛 2 | 🌐 Go | 📅 2026-11-23 - Control Time Machines Corp. PoE network clocks from the command line: status, timers, colors, and brightness over UDP.

**[⬆ back to top](#contents)**

## Images

*Libraries for manipulating images.*

* [gocv](https://github.com/hybridgroup/gocv) ⭐ 7,520 | 🐛 360 | 🌐 Go | 📅 2026-05-28 - Go package for computer vision using OpenCV 3.3+.
* [imaginary](https://github.com/h2non/imaginary) ⭐ 6,091 | 🐛 136 | 🌐 Go | 📅 2025-11-08 - Fast and simple HTTP microservice for image resizing.
* [imaging](https://github.com/disintegration/imaging) ⭐ 5,767 | 🐛 37 | 🌐 Go | 📅 2023-09-21 - Simple Go image processing package.
* [gg](https://github.com/fogleman/gg) ⭐ 4,803 | 🐛 95 | 🌐 Go | 📅 2023-12-14 - 2D rendering in pure Go.
* [gowitness](https://github.com/sensepost/gowitness) ⭐ 4,571 | 🐛 43 | 🌐 Go | 📅 2026-12-01 - Screenshoting webpages using go and headless chrome on command line.
* [bild](https://github.com/anthonynsimon/bild) ⭐ 4,222 | 🐛 21 | 🌐 Go | 📅 2026-09-07 - Collection of image processing algorithms in pure Go.
* [imagor](https://github.com/cshum/imagor) ⭐ 4,066 | 🐛 2 | 🌐 Go | 📅 2026-11-27 - Fast, secure image processing server and Go library, using libvips.
* [ln](https://github.com/fogleman/ln) ⭐ 3,525 | 🐛 12 | 🌐 Go | 📅 2019-07-19 - 3D line art rendering in Go.
* [bimg](https://github.com/h2non/bimg) ⭐ 3,042 | 🐛 178 | 🌐 Go | 📅 2025-01-23 - Small package for fast and efficient image processing using libvips.
* [picfit](https://github.com/thoas/picfit) ⭐ 2,341 | 🐛 15 | 🌐 Go | 📅 2026-11-14 - An image resizing server written in Go.
* [svgo](https://github.com/ajstarks/svgo) ⭐ 2,256 | 🐛 16 | 🌐 Go | 📅 2022-12-09 - Go Language Library for SVG generation.
* [pt](https://github.com/fogleman/pt) ⭐ 2,107 | 🐛 11 | 🌐 Go | 📅 2019-03-21 - Path tracing engine written in Go.
* [imagick](https://github.com/gographics/imagick) ⭐ 1,877 | 🐛 3 | 🌐 Go | 📅 2026-05-31 - Go binding to ImageMagick's MagickWand C API.
* [smartcrop](https://github.com/muesli/smartcrop) ⭐ 1,855 | 🐛 11 | 🌐 Go | 📅 2023-07-06 - Finds good crops for arbitrary images and crop sizes.
* [canvas](https://github.com/tdewolff/canvas) ⭐ 1,848 | 🐛 28 | 🌐 Go | 📅 2026-11-18 - Vector graphics to PDF, SVG or rasterized image.
* [gift](https://github.com/disintegration/gift) ⭐ 1,798 | 🐛 9 | 🌐 Go | 📅 2023-09-20 - Package of image processing filters.
* [govips](https://github.com/davidbyttow/govips) ⭐ 1,684 | 🐛 7 | 🌐 Go | 📅 2026-10-16 - A lightning fast image processing and resizing library for Go.
* [geopattern](https://github.com/pravj/geopattern) ⭐ 1,286 | 🐛 3 | 🌐 Go | 📅 2019-01-08 - Create beautiful generative image patterns from a string.
* [stegify](https://github.com/DimitarPetrov/stegify) ⭐ 1,268 | 🐛 1 | 🌐 Go | 📅 2023-04-11 - Go tool for LSB steganography, capable of hiding any file within an image.
* [image2ascii](https://github.com/qeesung/image2ascii) ⭐ 981 | 🐛 13 | 🌐 Go | 📅 2022-08-29 - Convert image to ASCII.
* [go-qrcode](https://github.com/yeqown/go-qrcode) ⭐ 869 | 🐛 5 | 🌐 Go | 📅 2026-08-06 - Generate QR codes with personalized styles, allowing adjustments to color, block size, shape, and icons.
* [goimagehash](https://github.com/corona10/goimagehash) ⭐ 841 | 🐛 13 | 🌐 Go | 📅 2024-01-21 - Go Perceptual image hashing package.
* [govatar](https://github.com/o1egl/govatar) ⭐ 607 | 🐛 1 | 🌐 Go | 📅 2022-10-04 - Library and CMD tool for generating funny avatars.
* [mort](https://github.com/aldor007/mort) ⭐ 523 | 🐛 8 | 🌐 Go | 📅 2025-12-19 - Storage and image processing server written in Go.
* [nativewebp](https://github.com/HugoSmits86/nativewebp) ⭐ 461 | 🐛 1 | 🌐 Go | 📅 2026-05-10 - Go native WebP encoder with zero external dependencies.
* [go-nude](https://github.com/koyachi/go-nude) ⭐ 422 | 🐛 3 | 🌐 Go | 📅 2023-10-11 - Nudity detection with Go.
* [steganography](https://github.com/auyer/steganography) ⭐ 353 | 🐛 0 | 🌐 Go | 📅 2026-05-08 - Pure Go Library for LSB steganography.
* [go-webp](https://github.com/kolesa-team/go-webp) ⭐ 319 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Pure Go WebP encoder and decoder (lossy, lossless, alpha) with SIMD for amd64 and arm64.
* [transformimgs](https://github.com/Pixboost/transformimgs) ⭐ 293 | 🐛 9 | 🌐 Go | 📅 2025-11-28 - Transformimgs resizes and optimises images for Web using next-generation formats.
* [gltf](https://github.com/qmuntal/gltf) ⭐ 290 | 🐛 2 | 🌐 Go | 📅 2026-11-11 - Efficient and robust glTF 2.0 reader, writer and validator.
* [mergi](https://github.com/noelyahan/mergi) ⭐ 245 | 🐛 2 | 🌐 Go | 📅 2024-11-05 - Tool & Go library for image manipulation (Merge, Crop, Resize, Watermark, Animate).
* [darkroom](https://github.com/gojek/darkroom) ⭐ 235 | 🐛 13 | 🌐 Go | 📅 2026-05-13 - An image proxy with changeable storage backends and image processing engines with focus on speed and resiliency.
* [gogpu/gg](https://github.com/gogpu/gg) ⭐ 173 | 🐛 19 | 🌐 Go | 📅 2026-11-28 - GPU-accelerated 2D rendering with Canvas-like API, zero CGO (part of [GoGPU](https://github.com/gogpu) pure Go graphics ecosystem).
* [img](https://github.com/hawx/img) ⭐ 158 | 🐛 4 | 🌐 Go | 📅 2015-05-01 - Selection of image manipulation tools.
* [go-cairo](https://github.com/ungerik/go-cairo) ⭐ 152 | 🐛 3 | 🌐 Go | 📅 2026-04-28 - Go binding for the cairo graphics library.
* [cameron](https://github.com/aofei/cameron) ⭐ 131 | 🐛 0 | 🌐 Go | 📅 2026-07-24 - An avatar generator for Go.
* [color-extractor](https://github.com/marekm4/color-extractor) ⭐ 131 | 🐛 0 | 🌐 Go | 📅 2023-07-19 - Dominant color extractor with no external dependencies.
* [webp-server](https://github.com/mehdipourfar/webp-server) ⭐ 82 | 🐛 0 | 🌐 Go | 📅 2021-01-14 - Simple and minimal image server capable of storing, resizing, converting and caching images.
* [gridder](https://github.com/shomali11/gridder) ⭐ 80 | 🐛 0 | 🌐 Go | 📅 2021-09-30 - A Grid based 2D Graphics library.
* [go-gd](https://github.com/bolknote/go-gd) ⭐ 60 | 🐛 0 | 🌐 Go | 📅 2026-05-28 - Go binding for GD library.
* [goimghdr](https://github.com/corona10/goimghdr) ⭐ 40 | 🐛 0 | 🌐 Go | 📅 2019-06-14 - The imghdr module determines the type of image contained in a file for Go.
* [eagle-image-api](https://github.com/nicobistolfi/eagle-image-api) ⭐ 31 | 🐛 7 | 🌐 Go | 📅 2026-09-05 - Image optimization and transformation API using libvips, deployable to AWS Lambda and CloudFront.
* [scout](https://github.com/jonoton/scout) ⭐ 30 | 🐛 0 | 🌐 Go | 📅 2026-11-18 - Scout is a standalone open source software solution for DIY video security.
* [go-webcolors](https://github.com/jyotiska/go-webcolors) ⭐ 29 | 🐛 0 | 🌐 Go | 📅 2015-08-21 - Port of webcolors library from Python to Go.
* [mpo](https://github.com/donatj/mpo) ⭐ 28 | 🐛 2 | 🌐 Go | 📅 2026-11-12 - Decoder and conversion tool for MPO 3D Photos.

**[⬆ back to top](#contents)**

## IoT (Internet of Things)

*Libraries for programming devices of the IoT.*

* [gobot](https://github.com/hybridgroup/gobot/) ⭐ 9,503 | 🐛 102 | 🌐 Go | 📅 2026-01-07 - Gobot is a framework for robotics, physical computing, and the Internet of Things.
* [flogo](https://github.com/tibcosoftware/flogo) ⭐ 2,485 | 🐛 128 | 🌐 CSS | 📅 2024-04-24 - Project Flogo is an Open Source Framework for IoT Edge Apps & Integration.
* [ekuiper](https://github.com/lf-edge/ekuiper) ⭐ 1,755 | 🐛 39 | 🌐 Go | 📅 2026-11-25 - Lightweight data stream processing engine for IoT edge.
* [rulego](https://github.com/rulego/rulego) ⭐ 1,642 | 🐛 7 | 🌐 Go | 📅 2026-12-01 - RuleGo is a lightweight, high-performance, embedded, orchestrable component-based rule engine for IoT edge.
* [shifu](https://github.com/Edgenesis/shifu) ⭐ 1,436 | 🐛 21 | 🌐 Go | 📅 2026-12-02 - Kubernetes native IoT development framework.
* [gatt](https://github.com/paypal/gatt) ⭐ 1,165 | 🐛 49 | 🌐 Go | 📅 2022-08-17 - Gatt is a Go package for building Bluetooth Low Energy peripherals.
* [connectordb](https://github.com/connectordb/connectordb) ⭐ 425 | 🐛 22 | 🌐 Go | 📅 2022-06-27 - Open-Source Platform for Quantified Self & IoT.
* [devices](https://github.com/goiot/devices) ⭐ 266 | 🐛 9 | 🌐 Go | 📅 2016-07-10 - Suite of libraries for IoT devices, experimental for x/exp/io.
* [huego](https://github.com/amimof/huego) ⭐ 263 | 🐛 10 | 🌐 Go | 📅 2023-06-30 - An extensive Philips Hue client library for Go.
* [sensorbee](https://github.com/sensorbee/sensorbee) ⭐ 231 | 🐛 39 | 🌐 Go | 📅 2019-11-04 - Lightweight stream processing engine for IoT.
* [smart-home](https://github.com/e154/smart-home) ⭐ 101 | 🐛 6 | 🌐 Go | 📅 2025-11-30 - Software package for IoT automation.
* [iot](https://github.com/vaelen/iot/) ⭐ 68 | 🐛 0 | 🌐 Go | 📅 2019-11-08 - IoT is a simple framework for implementing a Google IoT Core device.
* [eywa](https://github.com/xcodersun/eywa) ⭐ 66 | 🐛 9 | 🌐 Go | 📅 2017-04-12 - Project Eywa is essentially a connection manager that keeps track of connected devices.
* [periph](https://periph.io/) - Peripherals I/O to interface with low-level board facilities.

**[⬆ back to top](#contents)**

## Job Scheduler

*Libraries for scheduling jobs.*

* [gocron](https://github.com/go-co-op/gocron) ⭐ 7,199 | 🐛 10 | 🌐 Go | 📅 2026-11-30 - Easy and fluent Go job scheduling. This is an actively maintained fork of [jasonlvhit/gocron](https://github.com/jasonlvhit/gocron) ⭐ 3,493 | 🐛 45 | 🌐 Go | 📅 2023-11-27.
* [go-quartz](https://github.com/reugn/go-quartz) ⭐ 2,015 | 🐛 7 | 🌐 Go | 📅 2026-01-20 - Simple, zero-dependency scheduling library for Go.
* [JobRunner](https://github.com/bamzi/jobrunner) ⭐ 1,083 | 🐛 11 | 🌐 Go | 📅 2020-11-14 - Smart and featureful cron job scheduler with job queuing and live monitoring built in.
* [gron](https://github.com/roylee0704/gron) ⭐ 1,032 | 🐛 9 | 🌐 Go | 📅 2023-05-05 - Define time-based tasks using a simple Go API and Gron’s scheduler will run them accordingly.
* [gronx](https://github.com/adhocore/gronx) ⭐ 514 | 🐛 5 | 🌐 Go | 📅 2026-12-01 - Cron expression parser, task runner and daemon consuming crontab like task list.
* [goflow](https://github.com/fieldryand/goflow) ⭐ 484 | 🐛 11 | 🌐 Go | 📅 2025-02-20 - A simple but powerful DAG scheduler and dashboard.
* [scheduler](https://github.com/carlescere/scheduler) ⭐ 465 | 🐛 6 | 🌐 Go | 📅 2022-06-23 - Cronjobs scheduling made easy.
* [tasks](https://github.com/madflojo/tasks) ⭐ 334 | 🐛 7 | 🌐 Go | 📅 2026-11-29 - An easy to use in-process scheduler for recurring tasks in Go.
* [go-cron](https://github.com/rk/go-cron) ⭐ 240 | 🐛 0 | 🌐 Go | 📅 2020-02-10 - Simple Cron library for go that can execute closures or functions at varying intervals, from once a second to once a year on a specific date and time. Primarily for web applications and long running daemons.
* [cheek](https://github.com/bart6114/cheek) ⭐ 201 | 🐛 14 | 🌐 Go | 📅 2026-03-12 - A simple crontab like scheduler that aims to offer a KISS approach to job scheduling.
* [clockwerk](https://github.com/onatm/clockwerk) ⭐ 183 | 🐛 0 | 🌐 Go | 📅 2024-11-05 - Go package to schedule periodic jobs using a simple, fluent syntax.
* [RunWisp](https://github.com/runwisp/runwisp) ⭐ 111 | 🐛 7 | 🌐 Go | 📅 2026-12-02 - Single-binary replacement for cron and supervisord that keeps the exit code and output of every run, with a web UI and a TUI.
* [leprechaun](https://github.com/kilgaloon/leprechaun) ⭐ 106 | 🐛 12 | 🌐 Go | 📅 2022-07-12 - Job scheduler that supports webhooks, crons and classic scheduling.
* [ofelia](https://github.com/netresearch/ofelia) ⭐ 74 | 🐛 29 | 🌐 Go | 📅 2026-11-28 - Docker job scheduler (crontab for Docker); fork of mcuadros/ofelia that adds a web UI, job dependencies, retries, and job persistence.
* [go-cron](https://github.com/netresearch/go-cron) ⭐ 66 | 🐛 14 | 🌐 Go | 📅 2026-12-02 - Cron job scheduler with runtime schedule updates, per-entry context, resilience middleware (retry, circuit breaker, rate limiting), and observability hooks; successor to robfig/cron.
* [cdule](https://github.com/deepaksinghvi/cdule) ⭐ 61 | 🐛 6 | 🌐 Go | 📅 2025-08-20 - Job scheduler library with database support
* [go-scheduler](https://github.com/pardnchiu/go-scheduler) ⭐ 37 | 🐛 0 | 🌐 Go | 📅 2026-10-06 - Job scheduler supporting standard cron expressions, custom descriptors, intervals, and task dependencies.
* [sched](https://github.com/romshark/sched) ⭐ 30 | 🐛 0 | 🌐 Go | 📅 2025-02-01 - A job scheduler with the ability to fast-forward time.
* [cronticker](https://github.com/krayzpipes/cronticker) ⭐ 20 | 🐛 0 | 🌐 Go | 📅 2021-01-02 - A ticker implementation to support cron schedules.
* [pending](https://github.com/kahoon/pending) ⭐ 7 | 🐛 8 | 🌐 Go | 📅 2026-04-19 - ID-based debounced task scheduler for deferred tasks with cancellation, graceful shutdown, and optional concurrency limits.
* [scheduler](https://github.com/yuseferi/scheduler) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-04-07 - Go-native distributed job scheduler with delayed tasks, batched Redis coordination, retries, lease-based recovery, and versioned queue partitioning.
* [go-job](https://github.com/cybergarage/go-job) ⭐ 3 | 🐛 1 | 🌐 Go | 📅 2026-11-10 - A flexible and extensible job scheduling and execution library for Go.
* [tickstem/cron](https://github.com/tickstem/cron) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-04-25 - Go client for scheduling HTTP cron jobs, with execution history, failure alerts, and tsk-local for testing handlers without live credentials.
* [tickstem/heartbeat](https://github.com/tickstem/heartbeat) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-05-03 - Go client for dead-man's switch heartbeat monitoring: ping a URL after each job run and get alerted by email if pings stop arriving.

**[⬆ back to top](#contents)**

## JSON

*Libraries for working with JSON.*

* [GJSON](https://github.com/tidwall/gjson) ⭐ 15,582 | 🐛 13 | 🌐 Go | 📅 2026-11-25 - Get a JSON value with one line of code.
* [gabs](https://github.com/Jeffail/gabs) ⭐ 3,522 | 🐛 37 | 🌐 Go | 📅 2024-06-06 - For parsing, creating and editing unknown or dynamic JSON in Go.
* [SJSON](https://github.com/tidwall/sjson) ⭐ 2,742 | 🐛 4 | 🌐 Go | 📅 2026-11-20 - Set a JSON value with one line of code.
* [gojson](https://github.com/ChimeraCoder/gojson) ⭐ 2,682 | 🐛 41 | 🌐 Go | 📅 2021-07-30 - Automatically generate Go (golang) struct definitions from example JSON.
* [fastjson](https://github.com/valyala/fastjson) ⭐ 2,468 | 🐛 82 | 🌐 Go | 📅 2026-02-21 - Fast JSON parser and validator for Go. No custom structs, no code generation, no reflection.
* [OjG](https://github.com/ohler55/ojg) ⭐ 955 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Optimized JSON for Go is a high performance parser with a variety of additional JSON tools including JSONPath.
* [jsondiff](https://github.com/wI2L/jsondiff) ⭐ 632 | 🐛 0 | 🌐 Go | 📅 2026-11-27 - JSON diff library for Go based on RFC6902 (JSON Patch).
* [ajson](https://github.com/spyzhov/ajson) ⭐ 295 | 🐛 20 | 🌐 Go | 📅 2024-11-25 - Abstract JSON for golang with JSONPath support.
* [kazaam](https://github.com/Qntfy/kazaam) ⭐ 295 | 🐛 23 | 🌐 Go | 📅 2022-06-06 - API for arbitrary transformation of JSON documents.
* [jsonvalue](https://github.com/Andrew-M-C/go.jsonvalue) ⭐ 201 | 🐛 0 | 🌐 Go | 📅 2026-08-28 - A fast and convenient library for unstructured JSON data, replacing `encoding/json`.
* [gojq](https://github.com/elgs/gojq) ⭐ 189 | 🐛 1 | 🌐 Go | 📅 2023-06-28 - JSON query in Golang.
* [jettison](https://github.com/wI2L/jettison) ⭐ 180 | 🐛 0 | 🌐 Go | 📅 2023-07-28 - Fast and flexible JSON encoder for Go.
* [json2go](https://github.com/m-zajac/json2go) ⭐ 142 | 🐛 5 | 🌐 Go | 📅 2026-04-06 - Advanced JSON to Go struct conversion. Provides package that can parse multiple JSON documents and create struct to fit them all.
* [gjo](https://github.com/skanehira/gjo) ⭐ 132 | 🐛 1 | 🌐 Go | 📅 2021-04-18 - Small utility to create JSON objects.
* [JayDiff](https://github.com/yazgazan/jaydiff) ⭐ 111 | 🐛 2 | 🌐 Go | 📅 2026-04-21 - JSON diff utility written in Go.
* [jsongo](https://github.com/ricardolonga/jsongo) ⭐ 108 | 🐛 1 | 🌐 Go | 📅 2021-10-04 - Fluent API to make it easier to create Json objects.
* [jscan](https://github.com/romshark/jscan) ⭐ 101 | 🐛 8 | 🌐 Go | 📅 2026-07-28 - High performance zero-allocation JSON iterator.
* [ujson](https://github.com/olvrng/ujson) ⭐ 85 | 🐛 1 | 🌐 Go | 📅 2025-01-04 - Fast and minimal JSON parser and transformer that works on unstructured JSON.
* [silentjson](https://github.com/GenshIv/silentjson) ⭐ 77 | 🐛 0 | 🌐 Go | 📅 2026-11-14 - Zero-allocation JSON boundary scanner and splitter utilizing AVX2 SIMD instructions.
* [jsonf](https://github.com/miolini/jsonf) ⭐ 64 | 🐛 0 | 🌐 Go | 📅 2020-12-13 - Console tool for highlighted formatting and struct query fetching JSON.
* [ask](https://github.com/simonnilsson/ask) ⭐ 59 | 🐛 1 | 🌐 Go | 📅 2026-07-04 - Easy access to nested values in maps and slices. Works in combination with encoding/json and other packages that "Unmarshal" arbitrary data into Go data-types.
* [go-respond](https://github.com/nicklaw5/go-respond) ⭐ 55 | 🐛 1 | 🌐 Go | 📅 2021-09-24 - Go package for handling common HTTP JSON responses.
* [jsoncolor](https://github.com/neilotoole/jsoncolor) ⭐ 54 | 🐛 5 | 🌐 Go | 📅 2026-11-16 - Drop-in replacement for `encoding/json` that outputs colorized JSON.
* [mp](https://github.com/sanbornm/mp) ⭐ 47 | 🐛 1 | 🌐 Go | 📅 2016-05-11 - Simple cli email parser. It currently takes stdin and outputs JSON.
* [vjson](https://github.com/miladibra10/vjson) ⭐ 41 | 🐛 3 | 🌐 Go | 📅 2025-07-31 - Go package for validating JSON objects with declaring a JSON schema with fluent API.
* [gojmapr](https://github.com/limiu82214/gojmapr) ⭐ 22 | 🐛 0 | 🌐 Go | 📅 2023-06-21 - Get simple struct from complex json by json path.
* [mapslice-json](https://github.com/mickep76/mapslice-json) ⭐ 20 | 🐛 6 | 🌐 Go | 📅 2024-03-08 - Go MapSlice for ordered marshal/ unmarshal of maps in JSON.
* [epoch](https://github.com/vtopc/epoch) ⭐ 17 | 🐛 1 | 🌐 Go | 📅 2024-02-25 - Contains primitives for marshaling/unmarshalling Unix timestamp/epoch to/from build-in time.Time type in JSON.
* [dynjson](https://github.com/cocoonspace/dynjson) ⭐ 16 | 🐛 1 | 🌐 Go | 📅 2023-04-12 - Client-customizable JSON formats for dynamic APIs.
* [go-jsonerror](https://github.com/ddymko/go-jsonerror) ⭐ 16 | 🐛 1 | 🌐 Go | 📅 2019-10-09 - Go-JsonError is meant to allow us to easily create json response errors that follow the JsonApi spec.
* [llmjsonrepair](https://github.com/qdxiao/llmjsonrepair) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - Repairs malformed or truncated JSON from large language models.
* [jsonapi-errors](https://github.com/AmuzaTkts/jsonapi-errors) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2016-11-17 - Go bindings based on the JSON API errors reference.
* [jsonhal](https://github.com/RichardKnop/jsonhal) ⭐ 13 | 🐛 1 | 🌐 Go | 📅 2020-03-24 - Simple Go package to make custom structs marshal into HAL compatible JSON responses.
* [jsonic](https://github.com/sinhashubham95/jsonic) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2021-01-15 - Utilities to handle and query JSON without defining structs in a type safe manner.
* [jzon](https://github.com/zerosnake0/jzon) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2024-10-30 - JSON library with standard compatible API/behavior.
* [ej](https://github.com/lucassscaravelli/ej) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2020-04-07 - Write and read JSON from different sources succinctly.
* [htmljson](https://github.com/nikolaydubina/htmljson) ⚠️ Archived - Rich rendering of JSON as HTML in Go.
* [omg.jsonparser](https://github.com/dedalqq/omg.jsonparser) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2021-10-12 - Simple JSON parser with validation by condition via golang struct fields tags.
* [jsonhandlers](https://github.com/abusomani/jsonhandlers) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2023-03-09 - JSON library to expose simple handlers that lets you easily read and write json from various sources.
* [jseq](https://github.com/bobg/jseq) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-08-29 - Streaming JSON parser.
* [marshmallow](https://github.com/PerimeterX/marshmallow) ⚠️ Archived - Performant JSON unmarshalling for flexible use cases.

**[⬆ back to top](#contents)**

## Logging

*Libraries for generating and working with log files.*

* [logrus](https://github.com/Sirupsen/logrus) ⭐ 25,782 | 🐛 68 | 🌐 Go | 📅 2026-11-18 - Structured logger for Go.
* [zap](https://github.com/uber-go/zap) ⭐ 24,715 | 🐛 213 | 🌐 Go | 📅 2026-09-16 - Fast, structured, leveled logging in Go.
* [zerolog](https://github.com/rs/zerolog) ⭐ 12,534 | 🐛 181 | 🌐 Go | 📅 2026-11-10 - Zero-allocation JSON logger.
* [spew](https://github.com/davecgh/go-spew) ⭐ 6,425 | 🐛 72 | 🌐 Go | 📅 2024-04-06 - Implements a deep pretty printer for Go data structures to aid in debugging.
* [lumberjack](https://github.com/natefinch/lumberjack) ⭐ 5,480 | 🐛 104 | 🌐 Go | 📅 2024-08-05 - Simple rolling logger, implements io.WriteCloser.
* [glog](https://github.com/golang/glog) ⭐ 3,595 | 🐛 3 | 🌐 Go | 📅 2025-04-29 - Leveled execution logs for Go.
* [tail](https://github.com/hpcloud/tail) ⭐ 2,780 | 🐛 78 | 🌐 Go | 📅 2022-10-25 - Go package striving to emulate the features of the BSD tail program.
* [pp](https://github.com/k0kubun/pp) ⭐ 2,055 | 🐛 6 | 🌐 Go | 📅 2026-12-01 - Colored pretty printer for Go language.
* [seelog](https://github.com/cihub/seelog) ⭐ 1,632 | 🐛 41 | 🌐 Go | 📅 2019-03-04 - Logging functionality with flexible dispatching, filtering, and formatting.
* [lazyjournal](https://github.com/Lifailon/lazyjournal) ⭐ 1,460 | 🐛 3 | 🌐 Go | 📅 2026-12-02 - A TUI for reading and filtering logs from journalctl, file system, Docker and Podman containers, as well Kubernetes pods.
* [tint](https://github.com/lmittmann/tint) ⭐ 1,376 | 🐛 1 | 🌐 Go | 📅 2026-11-26 - A slog.Handler that writes tinted logs.
* [log](https://github.com/apex/log) ⭐ 1,370 | 🐛 50 | 🌐 Go | 📅 2023-11-03 - Structured logging package for Go.
* [sentry-go](https://github.com/getsentry/sentry-go) ⭐ 1,109 | 🐛 62 | 🌐 Go | 📅 2026-12-02 - Sentry SDK for Go. Helps monitor and track errors with real-time alerts and performance monitoring.
* [log15](https://github.com/inconshreveable/log15) ⭐ 1,103 | 🐛 45 | 🌐 Go | 📅 2026-05-13 - Simple, powerful logging for Go.
* [phuslu/log](https://github.com/phuslu/log) ⭐ 880 | 🐛 11 | 🌐 Go | 📅 2026-10-09 - High performance structured logging.
* [slog-multi](https://github.com/samber/slog-multi) ⭐ 646 | 🐛 7 | 🌐 Go | 📅 2026-10-23 - Chain of slog.Handler (pipeline, fanout...).
* [slog](https://github.com/gookit/slog) ⭐ 557 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Lightweight, configurable, extensible logger for Go.
* [httpretty](https://github.com/henvic/httpretty) ⭐ 457 | 🐛 4 | 🌐 Go | 📅 2026-11-17 - Pretty-prints your regular HTTP requests on your terminal for debugging (similar to http.DumpRequest).
* [onelog](https://github.com/francoispqt/onelog) ⭐ 414 | 🐛 2 | 🌐 Go | 📅 2019-03-06 - Onelog is a dead simple but very efficient JSON logger. It is the fastest JSON logger out there in all scenarios. Also, it is one of the logger with the lowest allocation.
* [sqldb-logger](https://github.com/simukti/sqldb-logger) ⭐ 379 | 🐛 12 | 🌐 Go | 📅 2025-12-05 - A logger for Go SQL database driver without modify existing \*sql.DB stdlib usage.
* [logutils](https://github.com/hashicorp/logutils) ⭐ 372 | 🐛 5 | 🌐 Go | 📅 2026-05-11 - Utilities for slightly better logging in Go (Golang) extending the standard logger.
* [logxi](https://github.com/mgutz/logxi) ⭐ 354 | 🐛 20 | 🌐 Go | 📅 2020-04-14 - 12-factor app logger that is fast and makes you happy.
* [log](https://github.com/go-playground/log) ⭐ 293 | 🐛 1 | 🌐 Go | 📅 2023-08-17 - Simple, configurable and scalable Structured Logging for Go.
* [rollingwriter](https://github.com/arthurkiller/rollingWriter) ⭐ 292 | 🐛 11 | 🌐 Go | 📅 2023-10-16 - RollingWriter is an auto-rotate `io.Writer` implementation with multi policies to provide log file rotation.
* [go-logger](https://github.com/apsdehal/go-logger) ⭐ 287 | 🐛 3 | 🌐 Go | 📅 2019-05-15 - Simple logger of Go Programs, with level handlers.
* [slog-formatter](https://github.com/samber/slog-formatter) ⭐ 230 | 🐛 6 | 🌐 Go | 📅 2026-11-01 - Common formatters for slog and helpers to build your own.
* [glg](https://github.com/kpango/glg) ⭐ 193 | 🐛 11 | 🌐 Go | 📅 2026-01-14 - glg is simple and fast leveled logging library for Go.
* [timberjack](https://github.com/DeRuina/timberjack) ⭐ 175 | 🐛 0 | 🌐 Go | 📅 2026-11-08 - Rolling logger with size-based, time-based, and scheduled clock-based rotation, supporting compression and cleanup.
* [logger](https://github.com/azer/logger) ⭐ 159 | 🐛 0 | 🌐 Go | 📅 2026-01-29 - Minimalistic logging library for Go.
* [xlog](https://github.com/rs/xlog) ⭐ 141 | 🐛 3 | 🌐 Go | 📅 2024-07-04 - Structured logger for `net/context` aware HTTP handlers with flexible dispatching.
* [ozzo-log](https://github.com/go-ozzo/ozzo-log) ⭐ 123 | 🐛 10 | 🌐 Go | 📅 2026-10-27 - High performance logging supporting log severity, categorization, and filtering. Can send filtered log messages to various targets (e.g. console, network, mail).
* [slog-loki](https://github.com/samber/slog-loki) ⭐ 82 | 🐛 11 | 🌐 Go | 📅 2026-12-01 - A slog handler for Grafana Loki.
* [slog-zerolog](https://github.com/samber/slog-zerolog) ⭐ 77 | 🐛 5 | 🌐 Go | 📅 2026-08-01 - A slog handler for Zerolog.
* [caarlos0/log](https://github.com/caarlos0/log) ⭐ 65 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Colorful CLI logger.
* [go-cronowriter](https://github.com/utahta/go-cronowriter) ⭐ 56 | 🐛 3 | 🌐 Go | 📅 2021-03-16 - Simple writer that rotate log files automatically based on current date and time, like cronolog.
* [slog-zap](https://github.com/samber/slog-zap) ⭐ 55 | 🐛 4 | 🌐 Go | 📅 2026-08-01 - A slog handler for Zap.
* [slog-sentry](https://github.com/samber/slog-sentry) ⭐ 54 | 🐛 5 | 🌐 Go | 📅 2026-11-01 - A slog handler for Sentry.
* [gone/log](https://github.com/One-com/gone/tree/master/log) ⭐ 51 | 🐛 0 | 🌐 Go | 📅 2021-05-24 - Fast, extendable, full-featured, std-lib source compatible log library.
* [stdlog](https://github.com/alexcesaro/log) ⭐ 48 | 🐛 1 | 🌐 Go | 📅 2015-09-15 - Stdlog is an object-oriented library providing leveled logging. It is very useful for cron jobs.
* [journald](https://github.com/ssgreg/journald) ⭐ 46 | 🐛 0 | 🌐 Go | 📅 2021-03-05 - Go implementation of systemd Journal's native API for logging.
* [noodlog](https://github.com/gyozatech/noodlog) ⭐ 43 | 🐛 8 | 🌐 Go | 📅 2023-04-19 - Parametrized JSON logging library which lets you obfuscate sensitive data and marshal any kind of content. No more printed pointers instead of values, nor escape chars for the JSON strings.
* [go-log](https://github.com/ian-kent/go-log) ⭐ 42 | 🐛 3 | 🌐 Go | 📅 2018-03-31 - Log4j implementation in Go.
* [logex](https://github.com/chzyer/logex) ⭐ 42 | 🐛 2 | 🌐 Go | 📅 2024-04-02 - Golang log lib, supports tracking and level, wrap by standard log lib.
* [go-log](https://github.com/siddontang/go-log) ⭐ 41 | 🐛 3 | 🌐 Go | 📅 2019-02-21 - Log lib supports level and multi handlers.
* [zax](https://github.com/yuseferi/zax) ⭐ 39 | 🐛 2 | 🌐 Go | 📅 2026-09-07 - Integrate Context with Zap logger, which leads to more flexibility in Go logging.
* [mlog](https://github.com/jbrodriguez/mlog) ⭐ 33 | 🐛 2 | 🌐 Go | 📅 2018-08-05 - Simple logging module for go, with 5 levels, an optional rotating logfile feature and stdout/stderr output.
* [slog-logrus](https://github.com/samber/slog-logrus) ⭐ 33 | 🐛 5 | 🌐 Go | 📅 2026-09-01 - A slog handler for Logrus.
* [distillog](https://github.com/amoghe/distillog) ⭐ 32 | 🐛 1 | 🌐 Go | 📅 2018-07-26 - distilled levelled logging (think of it as stdlib + log levels).
* [logrusly](https://github.com/sebest/logrusly) ⭐ 29 | 🐛 3 | 🌐 Go | 📅 2021-07-27 - [logrus](https://github.com/sirupsen/logrus) ⭐ 25,782 | 🐛 68 | 🌐 Go | 📅 2026-11-18 plug-in to send errors to a [Loggly](https://www.loggly.com/).
* [zkits-logger](https://github.com/edoger/zkits-logger) ⭐ 28 | 🐛 1 | 🌐 Go | 📅 2023-05-19 - A powerful zero-dependency JSON logger.
* [log](https://github.com/teris-io/log) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2017-12-04 - Structured log interface for Go cleanly separates logging facade from its implementation.
* [slog-slack](https://github.com/samber/slog-slack) ⭐ 23 | 🐛 5 | 🌐 Go | 📅 2026-11-01 - A slog handler for Slack.
* [kemba](https://github.com/clok/kemba) ⭐ 18 | 🐛 9 | 🌐 Go | 📅 2026-11-10 - A tiny debug logging tool inspired by [debug](https://github.com/visionmedia/debug) ⭐ 11,468 | 🐛 99 | 🌐 JavaScript | 📅 2026-10-14, great for CLI tools and applications.
* [log](https://github.com/heartwilltell/log) ⭐ 17 | 🐛 0 | 🌐 Go | 📅 2022-12-06 - Simple leveled logging wrapper around standard log package.
* [xylog](https://github.com/xybor-x/xylog) ⭐ 17 | 🐛 4 | 🌐 Go | 📅 2023-04-24 - Leveled and structured logging, dynamic fields, high performance, zone management, simple configuration, and readable syntax.
* [glo](https://github.com/lajosbencz/glo) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2019-01-23 - PHP Monolog inspired logging facility with identical severity levels.
* [logrusiowriter](https://github.com/cabify/logrusiowriter) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2024-10-09 - `io.Writer` implementation using [logrus](https://github.com/sirupsen/logrus) ⭐ 25,782 | 🐛 68 | 🌐 Go | 📅 2026-11-18 logger.
* [slog-datadog](https://github.com/samber/slog-datadog) ⭐ 16 | 🐛 4 | 🌐 Go | 📅 2026-11-01 - A slog handler for Datadog.
* [go-log](https://github.com/subchen/go-log) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2018-05-19 - Simple and configurable Logging in Go, with level, formatters and writers.
* [logo](https://github.com/mbndr/logo) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2020-12-27 - Golang logger to different configurable writers.
* [go-log](https://github.com/pieterclaerhout/go-log) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2026-08-24 - A logging library with stack traces, object dumping and optional timestamps.
* [zl](https://github.com/nkmr-jp/zl) ⭐ 11 | 🐛 4 | 🌐 Go | 📅 2026-11-24 - High Developer Experience, zap based logger. It offers rich functionality but is easy to configure.
* [log](https://github.com/aerogo/log) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2019-10-26 - An O(1) logging system that allows you to connect one log to multiple writers (e.g. stdout, a file and a TCP connection).
* [logdump](https://github.com/ewwwwwqm/logdump) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2018-04-02 - Package for multi-level logging.
* [GoLogX](https://github.com/AyoubTadlaoui/GoLogX) ⭐ 8 | 🐛 1 | 🌐 Go | 📅 2026-06-10 - Append-only, hash-chained, optionally Ed25519-signed slog handler with offline verification of tampering.
* [xlog](https://github.com/xfxdev/xlog) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2019-01-15 - Plugin architecture and flexible log system for Go, with level ctrl, multiple log target and custom log format.
* [slf4g](https://github.com/echocat/slf4g) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - Simple Logging Facade for Golang: Simple structured logging; but powerful, extendable and customizable, with huge amount of learnings from decades of past logging frameworks.
* [structy/log](https://github.com/structy/log) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2022-01-27 - A simple to use log system, minimalist but with features for debugging and differentiation of messages.
* [log](https://github.com/no-src/log) ⭐ 4 | 🐛 2 | 🌐 Go | 📅 2026-06-22 - A simple logging framework out of the box.
* [gslog](https://github.com/maguro/gslog) ⭐ 3 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - Google Cloud Logging handler for log/slog, with OpenTelemetry trace and baggage, and Kubernetes podinfo labels.
* [go-log4g](https://github.com/go-log4g/core) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-11-26 - Log4g provides Log4j-style configuration and pattern layouts for Go's standard log/slog logging facade.
* [yell](https://github.com/jfcg/yell) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2022-03-01 - Yet another minimalistic logging library.
* [slog-configurator](https://github.com/psyb0t/slog-configurator) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-27 - Configures the standard library log/slog logger from environment variables: level, format, source location, and stdout/stderr split.
* [slogor](https://gitlab.com/greyxor/slogor) - A colorful slog handler.

**[⬆ back to top](#contents)**

## Machine Learning

*Libraries for Machine Learning.*

* [gorse](https://github.com/gorse-io/gorse) ⭐ 9,942 | 🐛 124 | 🌐 Go | 📅 2026-12-02 - An offline recommender system backend based on collaborative filtering written in Go.
* [GoLearn](https://github.com/sjwhitworth/golearn) ⭐ 9,422 | 🐛 89 | 🌐 Go | 📅 2024-01-15 - General Machine Learning library for Go.
* [gorgonia](https://github.com/gorgonia/gorgonia) ⭐ 5,927 | 🐛 126 | 🌐 Go | 📅 2024-08-12 - graph-based computational library like Theano for Go that provides primitives for building various machine learning and neural network algorithms.
* [gosseract](https://github.com/otiai10/gosseract) ⭐ 3,152 | 🐛 32 | 🌐 Go | 📅 2026-01-16 - Go package for OCR (Optical Character Recognition), by using Tesseract C++ library.
* [m2cgen](https://github.com/BayesWitnesses/m2cgen) ⭐ 3,001 | 🐛 62 | 🌐 Python | 📅 2024-08-03 - A CLI tool to transpile trained classic ML models into a native Go code with zero dependencies, written in Python with Go language support.
* [tfgo](https://github.com/galeone/tfgo) ⭐ 2,491 | 🐛 20 | 🌐 Go | 📅 2024-03-13 - Easy to use Tensorflow bindings: simplifies the usage of the official Tensorflow Go bindings. Define computational graphs in Go, load and execute models trained in Python.
* [GoMLX](https://github.com/gomlx/gomlx) ⭐ 1,698 | 🐛 3 | 🌐 Go | 📅 2026-12-02 - An accelerated Machine Learning framework for Go.
* [goml](https://github.com/cdipaolo/goml) ⭐ 1,612 | 🐛 4 | 🌐 Go | 📅 2022-07-15 - On-line Machine Learning in Go.
* [eaopt](https://github.com/MaxHalford/eaopt) ⭐ 908 | 🐛 8 | 🌐 Go | 📅 2025-01-27 - An evolutionary optimization library.
* [onnx-go](https://github.com/owulveryck/onnx-go) ⭐ 908 | 🐛 44 | 🌐 Go | 📅 2024-09-02 - Go Interface to Open Neural Network Exchange (ONNX).
* [bayesian](https://github.com/jbrukh/bayesian) ⭐ 817 | 🐛 0 | 🌐 Go | 📅 2025-12-07 - Naive Bayesian Classification for Golang.
* [ocrserver](https://github.com/otiai10/ocrserver) ⭐ 770 | 🐛 4 | 🌐 Go | 📅 2021-08-05 - A simple OCR API server, seriously easy to be deployed by Docker and Heroku.
* [CloudForest](https://github.com/ryanbressler/CloudForest) ⭐ 748 | 🐛 34 | 🌐 Go | 📅 2022-02-05 - Fast, flexible, multi-threaded ensembles of decision trees for machine learning in pure Go.
* [hugot](https://github.com/knights-analytics/hugot) ⭐ 668 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Huggingface transformer pipelines for golang with onnxruntime.
* [gobrain](https://github.com/goml/gobrain) ⭐ 569 | 🐛 1 | 🌐 Go | 📅 2020-12-12 - Neural Networks written in go.
* [go-deep](https://github.com/patrikeh/go-deep) ⭐ 554 | 🐛 3 | 🌐 Go | 📅 2026-11-24 - A feature-rich neural network library in Go.
* [regommend](https://github.com/muesli/regommend) ⭐ 312 | 🐛 0 | 🌐 Go | 📅 2019-08-07 - Recommendation & collaborative filtering engine.
* [Goptuna](https://github.com/c-bata/goptuna) ⭐ 282 | 🐛 19 | 🌐 Go | 📅 2025-08-12 - Bayesian optimization framework for black-box functions written in Go. Everything will be optimized.
* [goga](https://github.com/tomcraven/goga) ⭐ 224 | 🐛 2 | 🌐 Go | 📅 2022-04-13 - Genetic algorithm library for Go.
* [goRecommend](https://github.com/timkaye11/goRecommend) ⭐ 205 | 🐛 0 | 🌐 Go | 📅 2014-07-29 - Recommendation Algorithms library written in Go.
* [go-galib](https://github.com/thoj/go-galib) ⭐ 202 | 🐛 0 | 🌐 Go | 📅 2015-12-28 - Genetic Algorithms library written in Go / golang.
* [shield](https://github.com/eaigner/shield) ⭐ 160 | 🐛 5 | 🌐 Go | 📅 2020-03-04 - Bayesian text classifier with flexible tokenizers and storage backends for Go.
* [born](https://github.com/born-ml/born) ⭐ 145 | 🐛 2 | 🌐 Go | 📅 2026-11-06 - Deep learning framework inspired by Burn (Rust), with autograd, type-safe tensors, and zero-CGO GPU acceleration.
* [go-fann](https://github.com/white-pony/go-fann) ⭐ 121 | 🐛 2 | 🌐 Go | 📅 2015-02-03 - Go bindings for Fast Artificial Neural Networks(FANN) library.
* [goscore](https://github.com/asafschers/goscore) ⭐ 101 | 🐛 3 | 🌐 Go | 📅 2019-08-23 - Go Scoring API for PMML.
* [GoMind](https://github.com/surenderthakran/gomind) ⭐ 98 | 🐛 7 | 🌐 Go | 📅 2022-05-08 - A simplistic Neural Network Library in Go.
* [fonet](https://github.com/Fontinalis/fonet) ⭐ 86 | 🐛 2 | 🌐 Go | 📅 2021-06-01 - A Deep Neural Network library written in Go.
* [gonet](https://github.com/dathoangnd/gonet) ⭐ 82 | 🐛 0 | 🌐 Go | 📅 2020-04-05 - Neural Network for Go.
* [libsvm](https://github.com/datastream/libsvm) ⭐ 73 | 🐛 1 | 🌐 Go | 📅 2016-05-09 - libsvm golang version derived work based on LIBSVM 3.14.
* [neural-go](https://github.com/schuyler/neural-go) ⭐ 73 | 🐛 1 | 🌐 Go | 📅 2020-08-31 - Multilayer perceptron network implemented in Go, with training via backpropagation.
* [go-pr](https://github.com/daviddengcn/go-pr) ⭐ 70 | 🐛 0 | 🌐 Go | 📅 2013-06-08 - Pattern recognition package in Go lang.
* [randomforest](https://github.com/malaschitz/randomForest) ⭐ 62 | 🐛 1 | 🌐 Go | 📅 2025-11-01 - Easy to use Random Forest library for Go.
* [Varis](https://github.com/Xamber/Varis) ⭐ 55 | 🐛 0 | 🌐 Go | 📅 2018-08-02 - Golang Neural Network.
* [go-cluster](https://github.com/e-XpertSolutions/go-cluster) ⭐ 44 | 🐛 0 | 🌐 Go | 📅 2022-11-29 - Go implementation of the k-modes and k-prototypes clustering algorithms.
* [godist](https://github.com/e-dard/godist) ⭐ 44 | 🐛 0 | 🌐 Go | 📅 2015-05-11 - Various probability distributions, and associated methods.
* [ddt](https://github.com/sgrodriguez/ddt) ⭐ 42 | 🐛 1 | 🌐 Go | 📅 2021-02-22 - Dynamic decision tree, create trees defining customizable rules.
* [Anneal](https://github.com/georgebuilds/anneal) ⭐ 36 | 🐛 0 | 🌐 Go | 📅 2026-06-26 - Machine learning compiler in Go, a from-scratch tinygrad port with a WebGPU backend.
* [evoli](https://github.com/khezen/evoli) ⭐ 33 | 🐛 21 | 🌐 Go | 📅 2021-10-27 - Genetic Algorithm and Particle Swarm Optimization library.
* [catboost-cgo](https://github.com/mirecl/catboost-cgo) ⭐ 26 | 🐛 7 | 🌐 C | 📅 2026-11-29 - Fast, scalable, high performance Gradient Boosting on Decision Trees library. Golang using Cgo for blazing fast inference CatBoost Model.
* [probab](https://github.com/ThePaw/probab) ⭐ 22 | 🐛 3 | 🌐 Go | 📅 2015-09-14 - Probability distribution functions. Bayesian inference. Written in pure Go.
* [datatrax](https://github.com/rbmuller/datatrax) ⭐ 10 | 🐛 13 | 🌐 Go | 📅 2026-05-01 - Data engineering and classic ML toolkit with batch processing, type coercion, and 7 algorithms in pure Go with zero dependencies.

**[⬆ back to top](#contents)**

## Messaging

*Libraries that implement messaging systems.*

* [Asynq](https://github.com/hibiken/asynq) ⭐ 13,858 | 🐛 292 | 🌐 Go | 📅 2026-11-11 - A simple, reliable, and efficient distributed task queue for Go built on top of Redis.
* [sarama](https://github.com/Shopify/sarama) ⭐ 12,527 | 🐛 26 | 🌐 Go | 📅 2026-12-01 - Go library for Apache Kafka.
* [Centrifugo](https://github.com/centrifugal/centrifugo) ⭐ 11,061 | 🐛 34 | 🌐 Go | 📅 2026-12-02 - Real-time messaging (Websockets or SockJS) server in Go.
* [Watermill](https://github.com/ThreeDotsLabs/watermill) ⭐ 9,980 | 🐛 90 | 🌐 Go | 📅 2026-11-20 - Working efficiently with message streams. Building event driven applications, enabling event sourcing, RPC over messages, sagas. Can use conventional pub/sub implementations like Kafka or RabbitMQ, but also HTTP or MySQL binlog.
* [gorush](https://github.com/appleboy/gorush) ⭐ 8,806 | 🐛 72 | 🌐 Go | 📅 2026-07-25 - Push notification server using [APNs2](https://github.com/sideshow/apns2) ⭐ 3,191 | 🐛 33 | 🌐 Go | 📅 2025-07-22 and google [GCM](https://github.com/google/go-gcm) ⚠️ Archived.
* [machinery](https://github.com/RichardKnop/machinery) ⭐ 7,979 | 🐛 247 | 🌐 Go | 📅 2025-11-15 - Asynchronous task queue/job queue based on distributed message passing.
* [NATS Go Client](https://github.com/nats-io/nats.go) ⭐ 6,822 | 🐛 123 | 🌐 Go | 📅 2026-12-02 - Go client for the NATS
  messaging system.
* [Mercure](https://github.com/dunglas/mercure) ⭐ 5,369 | 🐛 22 | 🌐 Go | 📅 2026-12-02 - Server and library to dispatch server-sent updates using the Mercure protocol (built on top of Server-Sent Events).
* [Confluent Kafka Golang Client](https://github.com/confluentinc/confluent-kafka-go) ⭐ 5,177 | 🐛 281 | 🌐 HTML | 📅 2026-12-01 - confluent-kafka-go is Confluent's Golang client for Apache Kafka and the Confluent Platform.
* [melody](https://github.com/olahol/melody) ⭐ 4,076 | 🐛 14 | 🌐 Go | 📅 2025-10-28 - Minimalist framework for dealing with websocket sessions, includes broadcasting and automatic ping/pong handling.
* [APNs2](https://github.com/sideshow/apns2) ⭐ 3,191 | 🐛 33 | 🌐 Go | 📅 2025-07-22 - HTTP/2 Apple Push Notification provider for Go - Send push notifications to iOS, tvOS, Safari and OSX apps.
* [go-nsq](https://github.com/nsqio/go-nsq) ⭐ 2,658 | 🐛 29 | 🌐 Go | 📅 2025-07-23 - the official Go package for NSQ.
* [gopush-cluster](https://github.com/Terry-Mao/gopush-cluster) ⭐ 2,066 | 🐛 5 | 🌐 Go | 📅 2017-06-07 - gopush-cluster is a go push server cluster.
* [amqp](https://github.com/rabbitmq/amqp091-go) ⭐ 2,046 | 🐛 30 | 🌐 Go | 📅 2026-12-02 - Go RabbitMQ Client Library.
* [EventBus](https://github.com/asaskevich/EventBus) ⭐ 1,984 | 🐛 31 | 🌐 Go | 📅 2024-06-19 - The lightweight event bus with async compatibility.
* [Beaver](https://github.com/Clivern/Beaver) ⭐ 1,584 | 🐛 20 | 🌐 Go | 📅 2026-10-13 - A real time messaging server to build a scalable in-app notifications, multiplayer games, chat apps in web and mobile apps.
* [Uniqush-Push](https://github.com/uniqush/uniqush-push) ⭐ 1,568 | 🐛 4 | 🌐 Go | 📅 2026-11-27 - Redis backed unified push service for server-side notifications to mobile devices.
* [Chanify](https://github.com/chanify/chanify) ⭐ 1,320 | 🐛 15 | 🌐 Go | 📅 2026-11-22 - A push notification server send message to your iOS devices.
* [zmq4](https://github.com/pebbe/zmq4) ⚠️ Archived - Go interface to ZeroMQ version 4. Also available for [version 3](https://github.com/pebbe/zmq3) ⚠️ Archived and [version 2](https://github.com/pebbe/zmq2) ⚠️ Archived.
* [dbus](https://github.com/godbus/dbus) ⭐ 1,223 | 🐛 70 | 🌐 Go | 📅 2026-10-13 - Native Go bindings for D-Bus.
* [Gollum](https://github.com/trivago/gollum) ⚠️ Archived - A n:m multiplexer that gathers messages from different sources and broadcasts them to a set of destinations.
* [mangos](https://github.com/nanomsg/mangos) ⭐ 764 | 🐛 26 | 🌐 Go | 📅 2026-11-27 - Pure go implementation of the Nanomsg ("Scalability Protocols") with transport interoperability.
* [golongpoll](https://github.com/jcuga/golongpoll) ⭐ 666 | 🐛 0 | 🌐 Go | 📅 2023-08-20 - HTTP longpoll server library that makes web pub-sub simple.
* [emitter](https://github.com/olebedev/emitter) ⭐ 527 | 🐛 4 | 🌐 Go | 📅 2023-04-11 - Emits events using Go way, with wildcard, predicates, cancellation possibilities and many other good wins.
* [Quamina](https://github.com/timbray/quamina) ⭐ 510 | 🐛 21 | 🌐 Go | 📅 2026-11-29 - Fast pattern-matching for filtering messages and events.
* [pubsub](https://github.com/tuxychandru/pubsub) ⭐ 453 | 🐛 1 | 🌐 Go | 📅 2026-11-12 - Simple pubsub package for go.
* [Glue](https://github.com/desertbit/glue) ⭐ 421 | 🐛 4 | 🌐 Go | 📅 2020-05-20 - Robust Go and Javascript Socket Library (Alternative to Socket.io).
* [Bus](https://github.com/mustafaturan/bus) ⭐ 368 | 🐛 0 | 🌐 Go | 📅 2023-05-14 - Minimalist message bus implementation for internal communication.
* [rabtap](https://github.com/jandelgado/rabtap) ⭐ 289 | 🐛 5 | 🌐 Go | 📅 2026-11-24 - RabbitMQ swiss army knife cli app.
* [messagebus](https://github.com/vardius/message-bus) ⭐ 287 | 🐛 5 | 🌐 Go | 📅 2026-11-21 - messagebus is a Go simple async message bus, perfect for using as event bus when doing event sourcing, CQRS, DDD.
* [Go-MediatR](https://github.com/mehdihadeli/Go-MediatR) ⭐ 283 | 🐛 3 | 🌐 Go | 📅 2025-05-08 - A library for handling mediator patterns and simplified CQRS patterns within an event-driven architecture, inspired by csharp MediatR library.
* [varmq](https://github.com/goptics/varmq) ⭐ 210 | 🐛 12 | 🌐 Go | 📅 2026-12-02 - A storage-agnostic message queue and worker pool for concurrent Go programs.
* [guble](https://github.com/smancke/guble) ⭐ 161 | 🐛 5 | 🌐 Go | 📅 2017-10-31 - Messaging server using push notifications (Google Firebase Cloud Messaging, Apple Push Notification services, SMS) as well as websockets, a REST API, featuring distributed operation and message-persistence.
* [backlite](https://github.com/mikestefanello/backlite) ⭐ 157 | 🐛 1 | 🌐 Go | 📅 2026-10-06 - Type-safe, persistent, embedded task queues and background job runner w/ SQLite.
* [hub](https://github.com/leandro-lugaresi/hub) ⭐ 150 | 🐛 0 | 🌐 Go | 📅 2026-07-17 - A Message/Event Hub for Go applications, using publish/subscribe pattern with support for alias like rabbitMQ exchanges.
* [redisqueue](https://github.com/robinjoseph08/redisqueue) ⭐ 138 | 🐛 7 | 🌐 Go | 📅 2024-03-08 - redisqueue provides a producer and consumer of a queue that uses Redis streams.
* [Ratus](https://github.com/hyperonym/ratus) ⭐ 127 | 🐛 14 | 🌐 Go | 📅 2025-11-20 - Ratus is a RESTful asynchronous task queue server.
* [rabbitroutine](https://github.com/furdarius/rabbitroutine) ⭐ 115 | 🐛 2 | 🌐 Go | 📅 2024-03-03 - Lightweight library that handles RabbitMQ auto-reconnect and publishing retries. The library takes into account the need to re-declare entities in RabbitMQ after reconnection.
* [oplog](https://github.com/dailymotion/oplog) ⭐ 111 | 🐛 3 | 🌐 Go | 📅 2024-09-27 - Generic oplog/replication system for REST APIs.
* [rabbus](https://github.com/rafaeljesus/rabbus) ⭐ 98 | 🐛 6 | 🌐 Go | 📅 2019-07-23 - A tiny wrapper over amqp exchanges and queues.
* [go-mq](https://github.com/cheshir/go-mq) ⭐ 91 | 🐛 1 | 🌐 Go | 📅 2023-10-09 - RabbitMQ client with declarative configuration.
* [drone-line](https://github.com/appleboy/drone-line) ⚠️ Archived - Sending [Line](https://at.line.me/en) notifications using a binary, docker or Drone CI.
* [nsq-event-bus](https://github.com/rafaeljesus/nsq-event-bus) ⭐ 80 | 🐛 2 | 🌐 Go | 📅 2018-02-15 - A tiny wrapper around NSQ topic and channel.
* [GoEventBus](https://github.com/Raezil/GoEventBus) ⭐ 77 | 🐛 0 | 🌐 Go | 📅 2026-10-05 - A blazing‑fast, in‑memory, lock‑free event bus library
* [go-notify](https://github.com/TheCreeper/go-notify) ⭐ 72 | 🐛 2 | 🌐 Go | 📅 2020-12-11 - Native implementation of the freedesktop notification spec.
* [go-res](https://github.com/jirenius/go-res) ⭐ 70 | 🐛 8 | 🌐 Go | 📅 2026-05-12 - Package for building REST/real-time services where clients are synchronized seamlessly, using NATS and Resgate.
* [RapidMQ](https://github.com/sybrexsys/RapidMQ) ⭐ 70 | 🐛 1 | 🌐 Go | 📅 2017-12-07 - RapidMQ is a lightweight and reliable library for managing of the local messages queue.
* [Commander](https://github.com/jeroenrinzema/commander) ⭐ 68 | 🐛 4 | 🌐 Go | 📅 2025-12-05 - A high-level event driven consumer/producer supporting various "dialects" such as Apache Kafka.
* [event](https://github.com/agoalofalife/event) ⭐ 61 | 🐛 0 | 🌐 Go | 📅 2018-02-19 - Implementation of the pattern observer.
* [KafScale](https://github.com/KafScale/platform) ⭐ 59 | 🐛 4 | 🌐 Go | 📅 2026-12-02 - Kafka-compatible streaming platform with stateless brokers that store data in S3.
* [hare](https://github.com/leozz37/hare) ⭐ 55 | 🐛 1 | 🌐 Go | 📅 2026-08-13 - A user friendly library for sending messages and listening to TCP sockets.
* [goncordia](https://github.com/kirimatt/goncordia) ⭐ 52 | 🐛 3 | 🌐 Go | 📅 2026-11-30 - Background job queue on the database you already use (Postgres, MySQL, SQLite, MongoDB, Redis and more), with transactional enqueue and typed futures.
* [hypermatch](https://github.com/SchwarzDigits/hypermatch) ⭐ 40 | 🐛 1 | 🌐 Go | 📅 2026-09-16 - Matches events against large sets of rules, with rules written in Go or as JSON.
* [ami](https://github.com/kak-tus/ami) ⭐ 34 | 🐛 0 | 🌐 Go | 📅 2020-04-02 - Go client to reliable queues based on Redis Cluster Streams.
* [gosd](https://github.com/alexsniffin/gosd) ⭐ 26 | 🐛 0 | 🌐 Go | 📅 2022-08-17 - A library for scheduling when to dispatch a message to a channel.
* [go-vitotrol](https://github.com/maxatome/go-vitotrol) ⭐ 24 | 🐛 0 | 🌐 Go | 📅 2025-11-21 - Client library to Viessmann Vitotrol web service.
* [rmqconn](https://github.com/sbabiv/rmqconn) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2020-01-27 - RabbitMQ Reconnection. Wrapper over amqp.Connection and amqp.Dial. Allowing to do a reconnection when the connection is broken before forcing the call to the Close () method to be closed.
* [jazz](https://github.com/socifi/jazz) ⭐ 18 | 🐛 1 | 🌐 Go | 📅 2019-03-21 - A simple RabbitMQ abstraction layer for queue administration and publishing and consuming of messages.
* [broker](https://github.com/qvcloud/broker) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2026-10-30 - Production-grade messaging abstraction with a unified API for various brokers and built-in OpenTelemetry integration.
* [gaurun-client](https://github.com/osamingo/gaurun-client) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2021-08-03 - Gaurun Client written in Go.
* [go-eventbus](https://github.com/stanipetrosyan/go-eventbus) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2025-10-29 - Simple Event Bus package for Go.
* [kiln](https://github.com/rafaelaugustos/kiln) ⭐ 8 | 🐛 1 | 🌐 Go | 📅 2026-11-21 - Persistent background jobs in PostgreSQL, MySQL or SQLite, with retries, workflows, recurring jobs and a dashboard.
* [bus](https://github.com/korableg/bus) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-11-12 - Kafka event bus framework with protobuf-typed producer and consumer groups, retries, batch handlers and automatic offset commits.

**[⬆ back to top](#contents)**

## Microsoft Office

* [unioffice](https://github.com/unidoc/unioffice) ⭐ 4,949 | 🐛 7 | 🌐 Go | 📅 2026-11-13 - Pure go library for creating and processing Office Word (.docx), Excel (.xlsx) and Powerpoint (.pptx) documents.

### Microsoft Excel

*Libraries for working with Microsoft Excel.*

* [excelize](https://github.com/xuri/excelize) ⭐ 21,163 | 🐛 178 | 🌐 Go | 📅 2026-12-02 - Golang library for reading and writing Microsoft Excel™ (XLSX) files.
* [xlsx](https://github.com/tealeg/xlsx) ⚠️ Archived - Library to simplify reading the XML format used by recent version of Microsoft Excel in Go programs.
* [go-excel](https://github.com/szyhf/go-excel) ⭐ 198 | 🐛 1 | 🌐 Go | 📅 2025-10-01 - A simple and light reader to read a relate-db-like excel as a table.
* [xlsx](https://github.com/plandem/xlsx) ⭐ 177 | 🐛 13 | 🌐 Go | 📅 2020-11-04 - Fast and safe way to read/update your existing Microsoft Excel files in Go programs.
* [exl](https://github.com/go-the-way/exl) ⭐ 33 | 🐛 0 | 🌐 Go | 📅 2025-10-16 - Excel binding to struct written in Go.(Only supports Go1.18+)
* [cellwalker](https://github.com/chonla/cellwalker) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2024-10-17 - Virtually traverse Excel cell by cell's name.

### Microsoft Word

*Libraries for working with Microsoft Word.*

* [godocx](https://github.com/gomutex/godocx) ⭐ 276 | 🐛 25 | 🌐 Go | 📅 2025-08-11 - Library for reading and writing Microsoft Word (Docx) files.

**[⬆ back to top](#contents)**

## Miscellaneous

### Dependency Injection

*Libraries for working with dependency injection.*

* [fx](https://github.com/uber-go/fx) ⭐ 7,736 | 🐛 86 | 🌐 Go | 📅 2025-12-27 - A dependency injection based application framework for Go (built on top of dig).
* [dig](https://github.com/uber-go/dig) ⭐ 4,512 | 🐛 37 | 🌐 Go | 📅 2025-05-13 - A reflection based dependency injection toolkit for Go.
* [do](https://github.com/samber/do) ⭐ 2,842 | 🐛 65 | 🌐 Go | 📅 2026-11-05 - A dependency injection framework based on Generics.
* [GoLobby/Container](https://github.com/golobby/container) ⭐ 608 | 🐛 6 | 🌐 Go | 📅 2025-08-28 - GoLobby Container is a lightweight yet powerful IoC dependency injection container for the Go programming language.
* [goioc/di](https://github.com/goioc/di) ⭐ 378 | 🐛 0 | 🌐 Go | 📅 2026-10-30 - Spring-inspired Dependency Injection Container.
* [kod](https://github.com/go-kod/kod) ⭐ 200 | 🐛 3 | 🌐 Go | 📅 2026-08-07 - A generics based dependency injection framework for Go.
* [dingo](https://github.com/i-love-flamingo/dingo) ⭐ 189 | 🐛 18 | 🌐 Go | 📅 2026-11-22 - A dependency injection toolkit for Go, based on Guice.
* [gontainer](https://github.com/NVIDIA/gontainer) ⭐ 156 | 🐛 2 | 🌐 Go | 📅 2026-11-23 - A dependency injection service container for Go projects.
* [Go-Spring](https://github.com/go-spring/spring-core) ⚠️ Archived - A high-performance Go framework inspired by Spring Boot, offering DI, auto-configuration, and lifecycle management while maintaining Go's simplicity and efficiency.
* [godi](https://github.com/junioryono/godi) ⭐ 78 | 🐛 7 | 🌐 Go | 📅 2026-11-26 - Microsoft-style dependency injection for Go with scoped lifetimes and generics.
* [alice](https://github.com/magic003/alice) ⭐ 51 | 🐛 0 | 🌐 Go | 📅 2017-04-26 - Additive dependency injection container for Golang.
* [wire](https://github.com/Fs02/wire) ⭐ 40 | 🐛 1 | 🌐 Go | 📅 2021-08-22 - Strict Runtime Dependency Injection for Golang.
* [boot-go](http://github.com/boot-go/boot) ⭐ 37 | 🐛 0 | 🌐 Go | 📅 2024-01-29 - Component-based development with dependency injection using reflections for Go developers.
* [parsley](https://github.com/matzefriedrich/parsley) ⭐ 37 | 🐛 3 | 🌐 Go | 📅 2026-11-25 - A flexible and modular reflection-based DI library with advanced features like scoped contexts and proxy generation, designed for large-scale Go applications.
* [linker](https://github.com/logrange/linker) ⭐ 35 | 🐛 0 | 🌐 Go | 📅 2025-01-09 - A reflection based dependency injection and inversion of control library with components lifecycle support.
* [nject](https://github.com/muir/nject) ⭐ 33 | 🐛 9 | 🌐 Go | 📅 2026-10-09 - A type safe, reflective framework for libraries, tests, http endpoints, and service startup.
* [componego](https://github.com/componego/componego) ⭐ 29 | 🐛 1 | 🌐 Go | 📅 2024-09-29 - A dependency injection framework based on components, allowing dynamic dependency replacement without duplicating code in tests.
* [ore](https://github.com/firasdarwish/ore) ⭐ 28 | 🐛 0 | 🌐 Go | 📅 2026-03-07 - Lightweight, generic & simple dependency injection (DI) container.
* [gocontainer](https://github.com/vardius/gocontainer) ⭐ 21 | 🐛 1 | 🌐 Go | 📅 2026-11-21 - Simple Dependency Injection Container.
* [gontainer/gontainer](https://github.com/gontainer/gontainer) ⭐ 17 | 🐛 5 | 🌐 Go | 📅 2024-08-05 - A YAML-based Dependency Injection container for GO. It supports dependencies' scopes, and auto-detection of circular dependencies. Gontainer is concurrent-safe.
* [autowire](https://github.com/tiendc/autowire) ⚠️ Archived - Dependency injection using Generics and reflection.
* [kinit](https://github.com/go-kata/kinit) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2021-06-12 - Customizable dependency injection container with the global mode, cascade initialization and panic-safe finalization.
* [HnH/di](https://github.com/HnH/di) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2025-11-30 - DI container library that is focused on clean API and flexibility.
* [go-beans](https://github.com/go-beans/go) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - Spring-inspired dependency injection and application lifecycle framework for Go.
* [floatdrop/di](https://github.com/floatdrop/di) ⭐ 0 | 🐛 0 | 📅 2026-11-11 - Dependency injection container built on generic methods, with child scopes, lifecycle hooks and graph validation before anything is built.
* [vessel](https://github.com/xraph/vessel) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-18 - Generics-based dependency injection container with constructor injection, value groups, scopes and service lifecycle management.
* [yama](https://github.com/livetribe/yama) ⭐ 0 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Compile-time dependency injection and lifecycle framework that generates start, quiesce, and stop code for Google Wire graphs.
* [cosban/di](https://gitlab.com/cosban/di) - A code generation based dependency injection wiring tool.

**[⬆ back to top](#contents)**

### Project Layout

***Unofficial** set of patterns for structuring projects.*

* [golang-standards/project-layout](https://github.com/golang-standards/project-layout) ⭐ 56,757 | 🐛 93 | 🌐 Makefile | 📅 2026-04-28 - Set of common historical and emerging project layout patterns in the Go ecosystem. Note: despite the org-name they do not represent official golang standards, see [this issue](https://github.com/golang-standards/project-layout/issues/117) ⭐ 56,757 | 🐛 93 | 🌐 Makefile | 📅 2026-04-28 for more information. Nonetheless, some may find the layout useful.
* [go-blueprint](https://github.com/Melkeydev/go-blueprint) ⭐ 8,984 | 🐛 42 | 🌐 Go | 📅 2026-11-22 - Allows users to spin up a quick Go project using a popular framework.
* [ardanlabs/service](https://github.com/ardanlabs/service) ⭐ 4,137 | 🐛 5 | 🌐 Go | 📅 2026-11-16 - A [starter kit](https://github.com/ardanlabs/service/wiki) ⭐ 4,137 | 🐛 5 | 🌐 Go | 📅 2026-11-16 for building production grade scalable web service applications.
* [goxygen](https://github.com/shpota/goxygen) ⭐ 3,583 | 🐛 16 | 🌐 Go | 📅 2024-12-18 - Generate a modern Web project with Go and Angular, React, or Vue in seconds.
* [pagoda](https://github.com/mikestefanello/pagoda) ⭐ 2,966 | 🐛 2 | 🌐 Go | 📅 2026-10-30 - Rapid, easy full-stack web development starter kit built in Go.
* [nunu](https://github.com/go-nunu/nunu) ⭐ 2,614 | 🐛 3 | 🌐 Go | 📅 2026-08-14 - Nunu is a scaffolding tool for building Go applications.
* [modern-go-application](https://github.com/sagikazarmark/modern-go-application) ⭐ 1,944 | 🐛 23 | 🌐 Go | 📅 2024-11-01 - Go application boilerplate and example applying modern practices.
* [goapp](https://github.com/naughtygopher/goapp) ⭐ 1,075 | 🐛 0 | 🌐 Go | 📅 2026-09-06 - An opinionated guideline to structure & develop a Go web application/service.
* [go-ddd](https://github.com/sklinkert/go-ddd) ⭐ 830 | 🐛 9 | 🌐 Go | 📅 2026-12-01 - Domain-Driven Design template with CQRS, value objects, idempotent commands, and a transactional outbox.
* [cookiecutter-golang](https://github.com/lacion/cookiecutter-golang) ⭐ 735 | 🐛 4 | 🌐 Go | 📅 2026-04-13 - A Go application boilerplate template for quick starting projects following production best practices.
* [go-starter](https://github.com/allaboutapps/go-starter) ⭐ 624 | 🐛 6 | 🌐 Go | 📅 2026-11-10 - An opinionated production-ready RESTful JSON backend template, highly integrated with VSCode DevContainers.
* [golang-templates/seed](https://github.com/golang-templates/seed) ⭐ 563 | 🐛 16 | 🌐 Makefile | 📅 2026-11-26 - Go application GitHub repository template.
* [go-todo-backend](https://github.com/Fs02/go-todo-backend) ⭐ 339 | 🐛 5 | 🌐 Go | 📅 2026-10-28 - Go Todo Backend example using modular project layout for product microservice.
* [go-rest-template](https://github.com/antoniopaya22/go-rest-template) ⭐ 176 | 🐛 4 | 🌐 Go | 📅 2026-12-02 - REST API template with chi, an OpenAPI 3.1 contract, JWT authentication, PostgreSQL or SQLite, and an init tool that removes the features you do not need.
* [scaffold](https://github.com/catchplay/scaffold) ⭐ 150 | 🐛 2 | 🌐 Go | 📅 2019-01-10 - Scaffold generates a starter Go project layout. Lets you focus on business logic implemented.
* [go-sample](https://github.com/zitryss/go-sample) ⭐ 138 | 🐛 0 | 🌐 Go | 📅 2019-01-24 - A sample layout for Go application projects with the real code.
* [kickstart.go](https://github.com/raeperd/kickstart.go) ⭐ 112 | 🐛 1 | 🌐 Go | 📅 2026-11-09 - Minimalistic single-file Go HTTP server template without third-party dependencies.
* [go-rest-api-boilerplate](https://github.com/vahiiiid/go-rest-api-boilerplate) ⭐ 74 | 🐛 10 | 🌐 Go | 📅 2026-08-17 - AI-friendly, production-ready Go REST API boilerplate with clean architecture, JWT authentication, RBAC, PostgreSQL, Docker hot-reload, and Swagger documentation.
* [gobase](https://github.com/wajox/gobase) ⭐ 66 | 🐛 0 | 🌐 Go | 📅 2023-06-21 - A simple skeleton for golang application with basic setup for real golang application.
* [go-module](https://github.com/octomation/go-module) ⭐ 40 | 🐛 54 | 🌐 Shell | 📅 2026-12-01 - Template for a typical module written on Go.
* [wangyoucao577/go-project-layout](https://github.com/wangyoucao577/go-project-layout) ⭐ 26 | 🐛 1 | 🌐 Go | 📅 2025-01-28 - Set of practices and discussions on how to structure Go project layout.
* [insidieux/inizio](https://github.com/insidieux/inizio) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2023-03-17 - Golang project layout generator with plugins.
* [go-grpc-bazel-example](https://github.com/esurdam/go-grpc-bazel-example) ⭐ 3 | 🐛 2 | 🌐 Starlark | 📅 2026-10-19 - Example monorepo for Go gRPC microservices with Bazel, grpc-gateway, OpenAPI, and Kubernetes.

**[⬆ back to top](#contents)**

### Strings

*Libraries for working with strings.*

* [xstrings](https://github.com/huandu/xstrings) ⭐ 1,414 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Collection of useful string functions ported from other languages.
* [sttr](https://github.com/abhimanyu003/sttr) ⭐ 1,349 | 🐛 13 | 🌐 Go | 📅 2025-12-25 - cross-platform, cli app to perform various operations on string.
* [gobeam/Stringy](https://github.com/gobeam/Stringy) ⭐ 249 | 🐛 0 | 🌐 Go | 📅 2025-05-19 - String manipulation library to convert string to camel case, snake case, kebab case / slugify etc.
* [strutil](https://github.com/ozgio/strutil) ⭐ 206 | 🐛 2 | 🌐 Go | 📅 2025-05-21 - String utilities.
* [stringFormatter](https://github.com/Wissance/stringFormatter) ⭐ 141 | 🐛 8 | 🌐 Go | 📅 2026-07-26 - String formatting like in Python or C# manner with the additional text formatting features.
* [caps](https://github.com/chanced/caps) ⭐ 61 | 🐛 0 | 🌐 Go | 📅 2023-12-30 - A case conversion library.
* [bexp](https://github.com/happy-sdk/happy/tree/main/pkg/strings/bexp) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2026-11-20 - Go implementation of Brace Expansion mechanism to generate arbitrary strings.
* [strcase](https://github.com/charlievieth/strcase) ⭐ 16 | 🐛 1 | 🌐 Go | 📅 2026-11-10 - Case-insensitive implementation of the standard library's strings/bytes packages.
* [str](https://github.com/schigh/str) ⭐ 10 | 🐛 1 | 🌐 Go | 📅 2026-03-30 - Pipeline-first string toolkit for composing transformations.
* [go-formatter](https://gitlab.com/tymonx/go-formatter) - Implements **replacement fields** surrounded by curly braces `{}` format strings.

**[⬆ back to top](#contents)**

### Uncategorized

*These libraries were placed here because none of the other categories seemed to fit.*

* [gatus](https://github.com/TwinProduction/gatus) ⭐ 13,014 | 🐛 457 | 🌐 Go | 📅 2026-12-02 - Automated service health dashboard.
* [gopsutil](https://github.com/shirou/gopsutil) ⭐ 11,944 | 🐛 229 | 🌐 Go | 📅 2026-12-01 - Cross-platform library for retrieving process and system utilization(CPU, Memory, Disks, etc).
* [gofakeit](https://github.com/brianvoe/gofakeit) ⭐ 5,409 | 🐛 6 | 🌐 Go | 📅 2026-11-28 - Random data generator written in go.
* [purego](https://github.com/ebitengine/purego) ⭐ 4,149 | 🐛 36 | 🌐 Assembly | 📅 2026-11-26 - A library for calling C functions from Go without Cgo.
* [go-resiliency](https://github.com/eapache/go-resiliency) ⭐ 2,369 | 🐛 2 | 🌐 Go | 📅 2025-02-23 - Resiliency patterns for golang.
* [base64Captcha](https://github.com/mojocn/base64Captcha) ⭐ 2,364 | 🐛 9 | 🌐 Go | 📅 2025-09-29 - Base64captch supports digit, number, alphabet, arithmetic, audio and digit-alphabet captcha.
* [shoutrrr](https://github.com/containrrr/shoutrrr) ⭐ 1,728 | 🐛 74 | 🌐 Go | 📅 2026-12-01 - Notification library providing easy access to various messaging services like slack, mattermost, gotify and smtp among others.
* [gosms](https://github.com/haxpax/gosms) ⭐ 1,462 | 🐛 5 | 🌐 Go | 📅 2021-02-05 - Your own local SMS gateway in Go that can be used to send SMS.
* [stateless](https://github.com/qmuntal/stateless) ⭐ 1,400 | 🐛 24 | 🌐 Go | 📅 2026-02-10 - A fluent library for creating state machines.
* [llvm](https://github.com/llir/llvm) ⭐ 1,285 | 🐛 18 | 🌐 Go | 📅 2024-12-06 - Library for interacting with LLVM IR in pure Go.
* [go-commons-pool](https://github.com/jolestar/go-commons-pool) ⭐ 1,234 | 🐛 4 | 🌐 Go | 📅 2023-05-30 - Generic object pool for Golang.
* [shortid](https://github.com/teris-io/shortid) ⭐ 957 | 🐛 4 | 🌐 Go | 📅 2022-06-17 - Distributed generation of super short, unique, non-sequential, URL friendly IDs.
* [health](https://github.com/alexliesenfeld/health) ⭐ 835 | 🐛 6 | 🌐 Go | 📅 2026-06-15 - A simple and flexible health check library for Go.
* [xz](https://github.com/ulikunitz/xz) ⭐ 563 | 🐛 25 | 🌐 Go | 📅 2026-11-29 - Pure golang package for reading and writing xz-compressed files.
* [banner](https://github.com/dimiro1/banner) ⭐ 462 | 🐛 0 | 🌐 Go | 📅 2021-01-04 - Add beautiful banners into your Go applications.
* [archives](https://github.com/mholt/archives) ⭐ 456 | 🐛 26 | 🌐 Go | 📅 2026-08-05 - a cross-platform, multi-format Go library for working with archives and compression formats with a unified API and as virtual file systems compatible with io/fs.
* [health](https://github.com/dimiro1/health) ⭐ 449 | 🐛 11 | 🌐 Go | 📅 2023-11-18 - Easy to use, extensible health check library.
* [gountries](https://github.com/pariz/gountries) ⭐ 435 | 🐛 22 | 🌐 Go | 📅 2026-04-27 - Package that exposes country and subdivision data.
* [lk](https://github.com/hyperboloide/lk) ⭐ 425 | 🐛 0 | 🌐 Go | 📅 2025-12-20 - A simple licensing library for golang.
* [conv](https://github.com/cstockton/go-conv) ⭐ 380 | 🐛 1 | 🌐 Go | 📅 2021-08-23 - Package conv provides fast and intuitive conversions across Go types.
* [gtree](https://github.com/ddddddO/gtree) ⭐ 366 | 🐛 39 | 🌐 Go | 📅 2026-11-13 - Provide CLI, Package and Web for tree output and directories creation from Markdown or programmatically.
* [ffmt](https://github.com/go-ffmt/ffmt) ⭐ 317 | 🐛 2 | 🌐 Go | 📅 2021-11-19 - Beautify data display for Humans.
* [go-unarr](https://github.com/gen2brain/go-unarr) ⭐ 310 | 🐛 2 | 🌐 Go | 📅 2026-11-13 - Decompression library for RAR, TAR, ZIP and 7z archives.
* [battery](https://github.com/distatus/battery) ⭐ 276 | 🐛 6 | 🌐 Go | 📅 2023-09-27 - Cross-platform, normalized battery information library.
* [healthcheck](https://github.com/etherlabsio/healthcheck) ⭐ 274 | 🐛 4 | 🌐 Go | 📅 2023-12-13 - An opinionated and concurrent health-check HTTP handler for RESTful services.
* [antch](https://github.com/antchfx/antch) ⭐ 264 | 🐛 5 | 🌐 Go | 📅 2020-05-31 - A fast, powerful and extensible web crawling & scraping framework.
* [bitio](https://github.com/icza/bitio) ⭐ 258 | 🐛 1 | 🌐 Go | 📅 2026-11-26 - Highly optimized bit-level Reader and Writer for Go.
* [stats](https://github.com/go-playground/stats) ⭐ 172 | 🐛 1 | 🌐 Go | 📅 2016-09-07 - Monitors Go MemStats + System stats such as Memory, Swap and CPU and sends via UDP anywhere you want for logging etc...
* [turtle](https://github.com/hackebrot/turtle) ⭐ 165 | 🐛 3 | 🌐 Go | 📅 2021-10-04 - Emojis for Go.
* [captcha](https://github.com/steambap/captcha) ⭐ 163 | 🐛 0 | 🌐 Go | 📅 2025-08-20 - Package captcha provides an easy to use, unopinionated API for captcha generation.
* [gommit](https://github.com/antham/gommit) ⭐ 115 | 🐛 0 | 🌐 Go | 📅 2026-11-13 - Analyze git commit messages to ensure they follow defined patterns.
* [indigo](https://github.com/osamingo/indigo) ⭐ 111 | 🐛 0 | 🌐 Go | 📅 2025-03-22 - Distributed unique ID generator of using Sonyflake and encoded by Base58.
* [gotoprom](https://github.com/cabify/gotoprom) ⭐ 109 | 🐛 1 | 🌐 Go | 📅 2024-10-09 - Type-safe metrics builder wrapper library for the official Prometheus client.
* [goffi](https://github.com/go-webgpu/goffi) ⭐ 108 | 🐛 15 | 🌐 Go | 📅 2026-11-13 - Pure Go FFI with libffi-style typed call interface and structured error handling for calling C libraries without CGO.
* [faker](https://github.com/pioz/faker) ⭐ 102 | 🐛 0 | 🌐 Go | 📅 2023-10-06 - Random fake data and struct generator for Go.
* [persian](https://github.com/mavihq/persian) ⭐ 95 | 🐛 2 | 🌐 Go | 📅 2024-01-28 - Some utilities for Persian language in go.
* [morse](https://github.com/alwindoss/morse) ⭐ 88 | 🐛 5 | 🌐 Go | 📅 2022-08-30 - Library to convert to and from morse code.
* [pdfgen](https://github.com/hyperboloide/pdfgen) ⭐ 75 | 🐛 0 | 🌐 Go | 📅 2018-02-19 - HTTP service to generate PDF from Json requests.
* [xkg](https://github.com/go-xkg/xkg) ⭐ 61 | 🐛 1 | 🌐 Go | 📅 2015-01-08 - X Keyboard Grabber.
* [url-shortener](https://github.com/pantrif/url-shortener) ⭐ 52 | 🐛 1 | 🌐 Go | 📅 2023-02-06 - A modern, powerful, and robust URL shortener microservice with mysql support.
* [datacounter](https://github.com/miolini/datacounter) ⭐ 50 | 🐛 2 | 🌐 Go | 📅 2023-04-13 - Go counters for readers/writer/http.ResponseWriter.
* [xdg](https://github.com/rkoesters/xdg) ⭐ 50 | 🐛 4 | 🌐 Go | 📅 2026-08-03 - FreeDesktop.org (xdg) Specs implemented in Go.
* [browscap\_go](https://github.com/digitalcrab/browscap_go) ⚠️ Archived - GoLang Library for [Browser Capabilities Project](https://browscap.org/).
* [sandid](https://github.com/aofei/sandid) ⚠️ Archived - Every grain of sand on earth has its own ID.
* [autoflags](https://github.com/artyom/autoflags) ⭐ 42 | 🐛 0 | 🌐 Go | 📅 2022-06-11 - Go package to automatically define command line flags from struct fields.
* [numa](https://github.com/lrita/numa) ⭐ 40 | 🐛 1 | 🌐 Go | 📅 2024-10-31 - NUMA is a utility library, which is written in go. It help us to write some NUMA-AWARED code.
* [gosh](https://github.com/osamingo/gosh) ⭐ 37 | 🐛 0 | 🌐 Go | 📅 2025-03-22 - Provide Go Statistics Handler, Struct, Measure Method.
* [metrics](https://github.com/pascaldekloe/metrics) ⭐ 27 | 🐛 3 | 🌐 Go | 📅 2023-03-22 - Library for metrics instrumentation and Prometheus exposition.
* [shellwords](https://github.com/Wing924/shellwords) ⭐ 27 | 🐛 0 | 🌐 Go | 📅 2023-04-20 - A Golang library to manipulate strings according to the word parsing rules of the UNIX Bourne shell.
* [fake-useragent](https://github.com/lib4u/fake-useragent) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2026-02-16 - Up-to-date simple useragent faker with real world database in Golang
* [avgRating](https://github.com/kirillDanshin/avgRating) ⭐ 17 | 🐛 0 | 🌐 Go | 📅 2017-08-05 - Calculate average score and rating based on Wilson Score Equation.
* [anagent](https://github.com/mudler/anagent) ⭐ 15 | 🐛 0 | 🌐 Go | 📅 2018-08-12 - Minimalistic, pluggable Golang evloop/timer handler with dependency-injection.
* [go-commandbus](https://github.com/lana/go-commandbus) ⭐ 15 | 🐛 0 | 🌐 Go | 📅 2022-01-26 - A slight and pluggable command-bus for Go.
* [varint](https://github.com/chmike/varint) ⭐ 15 | 🐛 0 | 🌐 Go | 📅 2023-10-07 - A faster varying length integer encoder/decoder than the one provided in the standard library.
* [hostutils](https://github.com/Wing924/hostutils) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2024-06-05 - A golang library for packing and unpacking FQDNs list.
* [VarHandler](https://github.com/azr/generators/tree/master/varhandler) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2016-12-30 - Generate boilerplate http input and output handling.
* [basexx](https://github.com/bobg/basexx) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2025-08-03 - Convert to, from, and between digit strings in various number bases.
* [sitemap-format](https://github.com/mingard/sitemap-format) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2022-11-16 - A simple sitemap generator, with a little syntactic sugar.
* [common](https://github.com/kubeservice-stack/common) ⭐ 5 | 🐛 14 | 🌐 Go | 📅 2026-09-23 - A library for server framework.
* [fejkdata](https://github.com/larvit/fejkdata) ⭐ 1 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - CLI and library that render fake test data from JSON templates, with related values that match.
* [go-openapi](https://github.com/go-openapi) - Collection of packages to parse and utilize open-api schemas.

**[⬆ back to top](#contents)**

## Natural Language Processing

*Libraries for working with human languages.*

See also [Text Processing](#text-processing) and [Text Analysis](#text-analysis).

### Language Detection

* [lingua-go](https://github.com/pemistahl/lingua-go) ⭐ 1,372 | 🐛 8 | 🌐 Go | 📅 2025-02-06 - An accurate natural language detection library, suitable for long and short text alike. Supports detecting multiple languages in mixed-language text.
* [whatlanggo](https://github.com/abadojack/whatlanggo) ⭐ 698 | 🐛 16 | 🌐 Go | 📅 2023-03-28 - Natural language detection package for Go. Supports 84 languages and 24 scripts (writing systems e.g. Latin, Cyrillic, etc).
* [getlang](https://github.com/rylans/getlang) ⭐ 174 | 🐛 4 | 🌐 Go | 📅 2020-12-27 - Fast natural language detection package.
* [guesslanguage](https://github.com/endeveit/guesslanguage) ⭐ 58 | 🐛 1 | 🌐 Go | 📅 2017-11-08 - Functions to determine the natural language of a unicode text.
* [detectlanguage](https://github.com/detectlanguage/detectlanguage-go) ⭐ 26 | 🐛 0 | 🌐 Go | 📅 2025-08-20 - Language Detection API Go Client. Supports batch requests, short phrase or single word language detection.

### Morphological Analyzers

* [spaGO](https://github.com/nlpodyssey/spago) ⭐ 1,852 | 🐛 13 | 🌐 Go | 📅 2025-04-01 - Self-contained Machine Learning and Natural Language Processing library in Go.
* [kagome](https://github.com/ikawaha/kagome) ⭐ 989 | 🐛 1 | 🌐 Go | 📅 2026-11-27 - JP morphological analyzer written in pure Go.
* [nlp](https://github.com/james-bowman/nlp) ⭐ 477 | 🐛 5 | 🌐 Go | 📅 2021-05-11 - Go Natural Language Processing library supporting LSA (Latent Semantic Analysis).
* [RAKE.go](https://github.com/afjoseph/RAKE.Go) ⭐ 124 | 🐛 2 | 🌐 Go | 📅 2025-06-12 - Go port of the Rapid Automatic Keyword Extraction Algorithm (RAKE).
* [go-stem](https://github.com/agonopol/go-stem) ⭐ 81 | 🐛 1 | 🌐 Go | 📅 2018-06-16 - Implementation of the porter stemming algorithm.
* [go2vec](https://github.com/danieldk/go2vec) ⚠️ Archived - Reader and utility functions for word2vec embeddings.
* [govader](https://github.com/jonreiter/govader) ⭐ 55 | 🐛 1 | 🌐 Go | 📅 2025-04-29 - Go implementation of [VADER Sentiment Analysis](https://github.com/cjhutto/vaderSentiment) ⭐ 5,107 | 🐛 59 | 🌐 Python | 📅 2026-03-02.
* [porter2](https://github.com/zhenjl/porter2) ⭐ 48 | 🐛 1 | 🌐 Go | 📅 2020-10-07 - Really fast Porter 2 stemmer.
* [snowball](https://github.com/goodsign/snowball) ⭐ 38 | 🐛 0 | 🌐 C | 📅 2017-06-27 - Snowball stemmer port (cgo wrapper) for Go. Provides word stem extraction functionality [Snowball native](http://snowball.tartarus.org/).
* [paicehusk](https://github.com/rookii/paicehusk) ⭐ 29 | 🐛 2 | 🌐 Go | 📅 2013-12-16 - Golang implementation of the Paice/Husk Stemming Algorithm.
* [golibstemmer](https://github.com/rjohnsondev/golibstemmer) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2014-06-17 - Go bindings for the snowball libstemmer library including porter 2.
* [porter](https://github.com/a2800276/porter) ⭐ 14 | 🐛 1 | 🌐 Go | 📅 2026-02-09 - This is a fairly straightforward port of Martin Porter's C implementation of the Porter stemming algorithm.
* [libtextcat](https://github.com/goodsign/libtextcat) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2012-12-27 - Cgo binding for libtextcat C library. Guaranteed compatibility with version 2.2.
* [gosentiwordnet](https://github.com/dinopuguh/gosentiwordnet) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2021-03-11 - Sentiment analyzer using sentiwordnet lexicon in Go.
* [govader-backend](https://github.com/PIMPfiction/govader_backend) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2024-02-25 - Microservice implementation of [GoVader](https://github.com/jonreiter/govader) ⭐ 55 | 🐛 1 | 🌐 Go | 📅 2025-04-29.
* [go-propisyu](https://github.com/rekurt/go-propisyu) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-10-30 - Convert numbers to Russian words with correct grammatical gender and noun declension.
* [spelling-corrector](https://github.com/jorelosorio/spellingcorrector) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2022-03-23 - A spelling corrector for the Spanish language or create your own.

### Slugifiers

* [slug](https://github.com/gosimple/slug) ⭐ 1,337 | 🐛 16 | 🌐 Go | 📅 2024-12-23 - URL-friendly slugify with multiple languages support.
* [go-slugify](https://github.com/mozillazg/go-slugify) ⭐ 95 | 🐛 2 | 🌐 Go | 📅 2020-05-13 - Make pretty slug with multiple languages support.
* [Slugify](https://github.com/avelino/slugify) ⭐ 35 | 🐛 0 | 🌐 Go | 📅 2018-05-01 - Go slugify application that handles string.

### Tokenizers

* [gse](https://github.com/go-ego/gse) ⭐ 2,847 | 🐛 12 | 🌐 Go | 📅 2026-11-28 - Go efficient text segmentation; support english, chinese, japanese and other.
* [gojieba](https://github.com/yanyiwu/gojieba) ⭐ 2,649 | 🐛 0 | 🌐 Go | 📅 2026-07-20 - This is a Go implementation of [jieba](https://github.com/fxsjy/jieba) ⭐ 35,266 | 🐛 707 | 🌐 Python | 📅 2024-08-21 which a Chinese word splitting algorithm.
* [sentences](https://github.com/neurosnap/sentences) ⭐ 472 | 🐛 5 | 🌐 Go | 📅 2026-10-05 - Sentence tokenizer: converts text into a list of sentences.
* [segment](https://github.com/blevesearch/segment) ⭐ 90 | 🐛 6 | 🌐 Go | 📅 2026-07-29 - Go library for performing Unicode Text Segmentation as described in [Unicode Standard Annex #29](https://www.unicode.org/reports/tr29/)
* [textcat](https://github.com/pebbe/textcat) ⭐ 73 | 🐛 1 | 🌐 Go | 📅 2024-12-06 - Go package for n-gram based text categorization, with support for utf-8 and raw text.
* [MMSEGO](https://github.com/awsong/MMSEGO) ⭐ 62 | 🐛 1 | 🌐 Go | 📅 2012-04-18 - This is a GO implementation of [MMSEG](http://technology.chtsai.org/mmseg/) which a Chinese word splitting algorithm.
* [stemmer](https://github.com/dchest/stemmer) ⭐ 56 | 🐛 0 | 🌐 Go | 📅 2016-12-07 - Stemmer packages for Go programming language. Includes English and German stemmers.
* [gotokenizer](https://github.com/xujiajun/gotokenizer) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2019-04-10 - A tokenizer based on the dictionary and Bigram language models for Golang. (Now only support chinese segmentation)
* [shamoji](https://github.com/osamingo/shamoji) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2025-03-22 - The shamoji is word filtering package written in Go.

### Translation

* [go-i18n](https://github.com/nicksnyder/go-i18n/) ⭐ 3,558 | 🐛 6 | 🌐 Go | 📅 2026-12-01 - Package and an accompanying tool to work with localized text.
* [go-pinyin](https://github.com/mozillazg/go-pinyin) ⭐ 1,795 | 🐛 22 | 🌐 Go | 📅 2026-03-08 - CN Hanzi to Hanyu Pinyin converter.
* [gotext](https://github.com/leonelquinteros/gotext) ⭐ 515 | 🐛 9 | 🌐 Go | 📅 2026-10-14 - GNU gettext utilities for Go.
* [ctxi18n](https://github.com/invopop/ctxi18n/) ⭐ 96 | 🐛 6 | 🌐 Go | 📅 2024-12-04 - Context aware i18n with a short and consise API, pluralization, interpolation, and `fs.FS` support. YAML locale definitions are based on [Rails i18n](https://guides.rubyonrails.org/i18n.html).
* [spreak](https://github.com/vorlif/spreak) ⭐ 95 | 🐛 4 | 🌐 Go | 📅 2025-09-28 - Flexible translation and humanization library for Go, based on the concepts behind gettext.
* [iuliia-go](https://github.com/mehanizm/iuliia-go) ⭐ 56 | 🐛 0 | 🌐 Go | 📅 2025-01-08 - Transliterate Cyrillic → Latin in every possible way.
* [go-mystem](https://github.com/dveselov/mystem) ⭐ 36 | 🐛 0 | 🌐 Go | 📅 2016-10-05 - CGo bindings to Yandex.Mystem - russian morphology analyzer.
* [t](https://github.com/youthlin/t) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2026-06-26 - Another i18n pkg for golang, which follows GNU gettext style and supports .po/.mo files: `t.T (gettext)`, `t.N (ngettext)`, etc. And it contains a cmd tool [xtemplate](https://github.com/youthlin/t/blob/main/cmd/xtemplate) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2026-06-26, which can extract messages as a pot file from text/html template.
* [go-translator](https://github.com/donseba/go-translator) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2026-11-01 - Gettext PO catalogues with plural forms, contexts and html/template helpers.
* [go-words](https://github.com/saleh-rahimzadeh/go-words) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2024-02-26 - A words table and text resource library for Golang projects.

### Transliteration

* [go-unidecode](https://github.com/mozillazg/go-unidecode) ⭐ 146 | 🐛 4 | 🌐 Go | 📅 2023-05-14 - ASCII transliterations of Unicode text.
* [gounidecode](https://github.com/fiam/gounidecode) ⭐ 79 | 🐛 2 | 🌐 Go | 📅 2015-09-23 - Unicode transliterator (also known as unidecode) for Go.
* [transliterator](https://github.com/alexsergivan/transliterator) ⭐ 46 | 🐛 2 | 🌐 Go | 📅 2024-06-05 - Provides one-way string transliteration with supporting of language-specific transliteration rules.
* [enca](https://github.com/endeveit/enca) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2016-03-15 - Minimal cgo bindings for [libenca](https://cihar.com/software/enca/), which detects character encodings.

**[⬆ back to top](#contents)**

## Networking

*Libraries for working with various layers of the network.*

* [fasthttp](https://github.com/valyala/fasthttp) ⭐ 23,528 | 🐛 70 | 🌐 Go | 📅 2026-12-01 - Package fasthttp is a fast HTTP implementation for Go, up to 10 times faster than net/http.
* [webrtc](https://github.com/pions/webrtc) ⭐ 16,937 | 🐛 108 | 🌐 Go | 📅 2026-12-02 - A pure Go implementation of the WebRTC API.
* [cloudflared](https://github.com/cloudflare/cloudflared) ⭐ 16,864 | 🐛 596 | 🌐 Go | 📅 2026-11-30 - Cloudflare Tunnel client (formerly Argo Tunnel).
* [quic-go](https://github.com/lucas-clemente/quic-go) ⭐ 11,868 | 🐛 202 | 🌐 Go | 📅 2026-11-30 - An implementation of the QUIC protocol in pure Go.
* [gnet](https://github.com/panjf2000/gnet) ⭐ 11,278 | 🐛 6 | 🌐 Go | 📅 2026-07-09 - `gnet` is a high-performance, lightweight, non-blocking, event-driven networking framework written in pure Go.
* [dns](https://github.com/miekg/dns) ⭐ 8,827 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Go library for working with DNS.
* [gopacket](https://github.com/google/gopacket) ⭐ 6,800 | 🐛 370 | 🌐 Go | 📅 2025-03-19 - Go library for packet processing with libpcap bindings.
* [GoProxy](https://github.com/elazarl/goproxy) ⭐ 6,780 | 🐛 74 | 🌐 Go | 📅 2026-11-30 - A library to create a customized HTTP/HTTPS proxy server using Go.
* [tun2socks](https://github.com/xjasonlyu/tun2socks) ⭐ 5,603 | 🐛 15 | 🌐 Go | 📅 2026-12-01 - A pure go implementation of tun2socks powered by [gVisor](https://gvisor.dev/) TCP/IP stack.
* [netpoll](https://github.com/cloudwego/netpoll) ⭐ 4,618 | 🐛 8 | 🌐 Go | 📅 2026-08-06 - A high-performance non-blocking I/O networking framework, which focused on RPC scenarios, developed by ByteDance.
* [kcp-go](https://github.com/xtaci/kcp-go) ⭐ 4,554 | 🐛 18 | 🌐 Go | 📅 2026-11-30 - KCP - Fast and Reliable ARQ Protocol.
* [ssh](https://github.com/gliderlabs/ssh) ⭐ 4,199 | 🐛 67 | 🌐 Go | 📅 2025-01-27 - Higher-level API for building SSH servers (wraps crypto/ssh).
* [HTTPLab](https://github.com/gchaincl/httplab) ⭐ 4,140 | 🐛 13 | 🌐 Go | 📅 2024-02-05 - HTTPLabs let you inspect HTTP requests and forge responses.
* [gobgp](https://github.com/osrg/gobgp) ⭐ 4,124 | 🐛 105 | 🌐 Go | 📅 2026-12-02 - BGP implemented in the Go Programming Language.
* [fortio](https://github.com/fortio/fortio) ⭐ 3,739 | 🐛 76 | 🌐 Go | 📅 2026-11-18 - Load testing library and command line tool, advanced echo server and web UI. Allows to specify a set query-per-second load and record latency histograms and other useful stats and graph them. Tcp, Http, gRPC.
* [nbio](https://github.com/lesismal/nbio) ⭐ 2,756 | 🐛 0 | 🌐 Go | 📅 2026-11-02 - Pure Go 1000k+ connections solution, support tls/http1.x/websocket and basically compatible with net/http, with high-performance and low memory cost, non-blocking, event-driven, easy-to-use.
* [water](https://github.com/songgao/water) ⭐ 2,167 | 🐛 30 | 🌐 Go | 📅 2024-07-30 - Simple TUN/TAP library.
* [go-getter](https://github.com/hashicorp/go-getter) ⭐ 1,829 | 🐛 169 | 🌐 Go | 📅 2026-11-29 - Go library for downloading files or directories from various sources using a URL.
* [gws](https://github.com/lxzan/gws) ⭐ 1,812 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - High-Performance WebSocket Server & Client With AsyncIO Supporting .
* [gev](https://github.com/Allenxuxu/gev) ⭐ 1,775 | 🐛 14 | 🌐 Go | 📅 2025-06-07 - gev is a lightweight, fast non-blocking TCP network library based on Reactor mode.
* [sftp](https://github.com/pkg/sftp) ⭐ 1,672 | 🐛 63 | 🌐 Go | 📅 2026-12-01 - Package sftp implements the SSH File Transfer Protocol as described in <https://filezilla-project.org/specs/draft-ietf-secsh-filexfer-02.txt>.
* [grab](https://github.com/cavaliercoder/grab) ⭐ 1,486 | 🐛 31 | 🌐 Go | 📅 2026-08-23 - Go package for managing file downloads.
* [NFF-Go](https://github.com/intel-go/nff-go) ⭐ 1,413 | 🐛 65 | 🌐 Go | 📅 2022-11-22 - Framework for rapid development of performant network functions for cloud and bare-metal (former YANFF).
* [ftp](https://github.com/jlaffaye/ftp) ⭐ 1,406 | 🐛 33 | 🌐 Go | 📅 2026-11-23 - Package ftp implements a FTP client as described in [RFC 959](https://tools.ietf.org/html/rfc959).
* [mdns](https://github.com/hashicorp/mdns) ⭐ 1,406 | 🐛 40 | 🌐 Go | 📅 2026-11-22 - Simple mDNS (Multicast DNS) client/server library in Golang.
* [sdns](https://github.com/semihalev/sdns) ⭐ 1,091 | 🐛 8 | 🌐 Go | 📅 2026-12-02 - A high-performance, recursive DNS resolver server with DNSSEC support, focused on preserving privacy.
* [gmqtt](https://github.com/DrmagicE/gmqtt) ⭐ 1,052 | 🐛 1 | 🌐 Go | 📅 2026-04-05 - Gmqtt is a flexible, high-performance MQTT broker library that fully implements the MQTT protocol V3.1.1.
* [vssh](https://github.com/yahoo/vssh) ⭐ 987 | 🐛 6 | 🌐 Go | 📅 2023-12-07 - Go library for building network and server automation over SSH protocol.
* [cidranger](https://github.com/yl2chen/cidranger) ⭐ 968 | 🐛 9 | 🌐 Go | 📅 2023-06-05 - Fast IP to CIDR lookup for Go.
* [gaio](https://github.com/xtaci/gaio) ⭐ 916 | 🐛 11 | 🌐 Go | 📅 2026-11-15 - High performance async-io networking for Golang in proactor mode.
* [easytcp](https://github.com/DarthPestilane/easytcp) ⭐ 819 | 🐛 3 | 🌐 Go | 📅 2026-01-20 - A light-weight TCP framework written in Go (Golang), built with message router. EasyTCP helps you build a TCP server easily fast and less painful.
* [go-stun](https://github.com/ccding/go-stun) ⭐ 721 | 🐛 1 | 🌐 Go | 📅 2026-10-12 - Go implementation of the STUN client (RFC 3489 and RFC 5389).
* [lhttp](https://github.com/fanux/lhttp) ⭐ 687 | 🐛 7 | 🌐 Go | 📅 2018-04-08 - Powerful websocket framework, build your IM server more easily.
* [peerdiscovery](https://github.com/schollz/peerdiscovery) ⭐ 678 | 🐛 6 | 🌐 Go | 📅 2025-01-09 - Pure Go library for cross-platform local peer discovery using UDP multicast.
* [gotcp](https://github.com/gansidui/gotcp) ⭐ 509 | 🐛 0 | 🌐 Go | 📅 2023-08-08 - Go package for quickly writing tcp applications.
* [gopcap](https://github.com/akrennmair/gopcap) ⭐ 489 | 🐛 11 | 🌐 Go | 📅 2021-05-17 - Go wrapper for libpcap.
* [stun](https://github.com/go-rtc/stun) ⚠️ Archived - Go implementation of RFC 5389 STUN protocol.
* [winrm](https://github.com/masterzen/winrm) ⭐ 481 | 🐛 47 | 🌐 Go | 📅 2026-12-01 - Go WinRM client to remotely execute commands on Windows machines.
* [ftpserverlib](https://github.com/fclairamb/ftpserverlib) ⭐ 480 | 🐛 3 | 🌐 Go | 📅 2026-12-02 - Fully featured FTP server library.
* [arp](https://github.com/mdlayher/arp) ⭐ 392 | 🐛 7 | 🌐 Go | 📅 2026-09-23 - Package arp implements the ARP protocol, as described in RFC 826.
* [dnsmonster](https://github.com/mosajjal/dnsmonster) ⭐ 363 | 🐛 7 | 🌐 Go | 📅 2026-12-01 - Passive DNS Capture/Monitoring Framework.
* [nodepass](https://github.com/NodePassProject/nodepass) ⭐ 299 | 🐛 0 | 🌐 Go | 📅 2026-10-13 - A secure, efficient TCP/UDP tunneling solution that delivers fast, reliable access across network restrictions using pre-established TCP/QUIC/WebSocket or HTTP/2 connections.
* [ethernet](https://github.com/mdlayher/ethernet) ⭐ 289 | 🐛 1 | 🌐 Go | 📅 2022-02-21 - Package ethernet implements marshaling and unmarshalling of IEEE 802.3 Ethernet II frames and IEEE 802.1Q VLAN tags.
* [gNxI](https://github.com/google/gnxi) ⭐ 288 | 🐛 29 | 🌐 Python | 📅 2026-08-25 - A collection of tools for Network Management that use the gNMI and gNOI protocols.
* [buffstreams](https://github.com/stabbycutyou/buffstreams) ⭐ 255 | 🐛 5 | 🌐 Go | 📅 2020-08-14 - Streaming protocolbuffer data over TCP made easy.
* [psql-wire](https://github.com/jeroenrinzema/psql-wire) ⭐ 241 | 🐛 18 | 🌐 Go | 📅 2026-09-24 - PostgreSQL server wire protocol. Build your own server and start serving connections..
* [jazigo](https://github.com/udhos/jazigo) ⭐ 230 | 🐛 1 | 🌐 Go | 📅 2023-11-02 - Jazigo is a tool written in Go for retrieving configuration for multiple network devices.
* [utp](https://github.com/anacrolix/utp) ⭐ 179 | 🐛 5 | 🌐 Go | 📅 2026-12-02 - Go uTP micro transport protocol implementation.
* [bart](https://github.com/gaissmai/bart) ⭐ 178 | 🐛 1 | 🌐 Go | 📅 2026-11-16 - Package bart provides a Balanced-Routing-Table (BART) for very fast IP to CIDR lookups and more.
* [tcpack](https://github.com/lim-yoona/tcpack) ⭐ 164 | 🐛 0 | 🌐 Go | 📅 2023-10-16 - tcpack is an application protocol based on TCP to Pack and Unpack bytes stream in go program.
* [xtcp](https://github.com/xfxdev/xtcp) ⭐ 160 | 🐛 0 | 🌐 Go | 📅 2020-02-29 - TCP Server Framework with simultaneous full duplex communication, graceful shutdown, and custom protocol.
* [canopus](https://github.com/zubairhamed/canopus) ⭐ 156 | 🐛 43 | 🌐 Go | 📅 2018-03-25 - CoAP Client/Server implementation (RFC 7252).
* [iplib](https://github.com/c-robinson/iplib) ⭐ 153 | 🐛 2 | 🌐 Go | 📅 2024-04-06 - Library for working with IP addresses (net.IP, net.IPNet), inspired by python [ipaddress](https://docs.python.org/3/library/ipaddress.html) and ruby [ipaddr](https://ruby-doc.org/stdlib-2.5.1/libdoc/ipaddr/rdoc/IPAddr.html)
* [sslb](https://github.com/eduardonunesp/sslb) ⭐ 152 | 🐛 12 | 🌐 Go | 📅 2024-02-18 - It's a Super Simples Load Balancer, just a little project to achieve some kind of performance.
* [gldap](https://github.com/jimlambrt/gldap) ⭐ 122 | 🐛 5 | 🌐 Go | 📅 2026-06-23 - gldap provides an ldap server implementation and you provide handlers for its ldap operations.
* [event](https://github.com/cheng-zhongliang/event) ⭐ 119 | 🐛 0 | 🌐 Go | 📅 2024-12-27 - Simple I/O event notification library written in Golang.
* [go-powerdns](https://github.com/joeig/go-powerdns) ⭐ 106 | 🐛 0 | 🌐 Go | 📅 2026-11-12 - PowerDNS API bindings for Golang.
* [natiu-mqtt](https://github.com/soypat/natiu-mqtt) ⭐ 106 | 🐛 2 | 🌐 Go | 📅 2026-07-06 - A dead-simple, non-allocating, low level implementation of MQTT well suited for embedded systems.
* [ether](https://github.com/songgao/ether) ⭐ 82 | 🐛 0 | 🌐 Go | 📅 2016-04-05 - Cross-platform Go package for sending and receiving ethernet frames.
* [fullproxy](https://github.com/shoriwe/fullproxy) ⭐ 81 | 🐛 0 | 🌐 Go | 📅 2023-08-13 - A fully featured scriptable and daemon configurable proxy and pivoting toolkit with SOCKS5, HTTP, raw ports and reverse proxy protocols.
* [dhcp6](https://github.com/mdlayher/dhcp6) ⭐ 80 | 🐛 3 | 🌐 Go | 📅 2023-02-24 - Package dhcp6 implements a DHCPv6 server, as described in RFC 3315.
* [fwdctl](https://github.com/alegrey91/fwdctl) ⭐ 72 | 🐛 12 | 🌐 Go | 📅 2026-07-10 - A simple and intuitive CLI to manage IPTables forwards in your Linux server.
* [portproxy](https://github.com/aybabtme/portproxy) ⭐ 58 | 🐛 0 | 🌐 Go | 📅 2014-12-13 - Simple TCP proxy which adds CORS support to API's which don't support it.
* [linkio](https://github.com/ian-kent/linkio) ⭐ 53 | 🐛 0 | 🌐 Go | 📅 2017-08-07 - Network link speed simulation for Reader/Writer interfaces.
* [httpproxy](https://github.com/wzshiming/httpproxy) ⭐ 33 | 🐛 0 | 🌐 Go | 📅 2026-11-27 - HTTP proxy handler and dialer.
* [go-multiproxy](https://github.com/presbrey/go-multiproxy) ⭐ 31 | 🐛 0 | 🌐 Go | 📅 2025-07-03 - Library for making HTTP requests through a pool of proxies offering fault tolerance, load balancing, automatic retries, cookie management, and more, via http.Get/Post replacement or http.Client RoundTripper drop-in
* [publicip](https://github.com/polera/publicip) ⭐ 29 | 🐛 0 | 🌐 Go | 📅 2016-12-29 - Package publicip returns your public facing IPv4 address (internet egress).
* [graval](https://github.com/koofr/graval) ⭐ 28 | 🐛 0 | 🌐 Go | 📅 2020-10-02 - Experimental FTP server framework.
* [gnet](https://github.com/fish-tennis/gnet) ⭐ 27 | 🐛 0 | 🌐 Go | 📅 2026-09-15 - `gnet` is a high-performance networking framework,especially for game servers.
* [expose](https://github.com/kernelshard/expose) ⭐ 25 | 🐛 16 | 🌐 Go | 📅 2026-11-29 - Lightweight, open-source secure tunneling tool to expose local servers to the internet.
* [goshark](https://github.com/sunwxg/goshark) ⭐ 17 | 🐛 0 | 🌐 Go | 📅 2017-10-24 - Package goshark use tshark to decode IP packet and create data struct to analyse packet.
* [nethawk](https://github.com/Flowtriq/nethawk) ⭐ 17 | 🐛 0 | 🌐 Go | 📅 2026-06-26 - Terminal UI for real-time network traffic capture, analysis, and attack detection with JSON output mode.
* [llb](https://github.com/kirillDanshin/llb) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2016-04-04 - It's a very simple but quick backend for proxy servers. Can be useful for fast redirection to predefined domain with zero memory allocation and fast response.
* [go-sse](https://github.com/lampctl/go-sse) ⭐ 15 | 🐛 2 | 🌐 Go | 📅 2025-04-18 - Go client and server implementation of HTML server-sent events.
* [tspool](https://github.com/two/tspool) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2018-10-29 - A TCP Library use worker pool to improve performance and protect your server.
* [go-pcaplite](https://github.com/alexcfv/go-pcaplite) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-05-29 - Lightweight live packet capture library with HTTPS SNI extraction.
* [netchan](https://github.com/matveynator/netchan) ⭐ 9 | 🐛 5 | 🌐 Go | 📅 2026-12-02 - Network Channels (netchan) for Golang: Secure, cluster-ready, supports nested channels & any data type. Inspired by Rob Pike.
* [roamr](https://github.com/sourabh-khot65/roamr) ⭐ 9 | 🐛 7 | 🌐 Go | 📅 2026-08-08 - CLI that scores nearby saved WiFi networks and tells you which to use, and why.
* [macwifi](https://github.com/jaisonerick/macwifi) ⭐ 8 | 🐛 6 | 🌐 Go | 📅 2026-07-21 - Wi-Fi scanning and Keychain password retrieval for macOS 13+.
* [godownload](https://github.com/saromanov/godownload) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-11-22 - Resumable, multi-segment download manager with checksum verification, mirrors and HuggingFace model support.
* [cdns](https://github.com/junevm/cdns) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-05-31 - Change DNS servers effortlessly via terminal.
* [chicha-ip-proxy](https://github.com/matveynator/chicha-ip-proxy) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-08-16 - Zero-configuration TCP/UDP port proxy with autostart, IP-based access control, and OS-level network stack tuning.
* [telepath](https://github.com/tech-thinker/telepath) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-10-11 - telepath is a powerful CLI tool for secure port forwarding with support for multiple jump hosts and flexible authentication.
* [fibersse](https://github.com/vinod-morya/fibersse) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-08-24 - Production-grade Server-Sent Events (SSE) for Fiber v3 with event coalescing, priority lanes, topic wildcards, adaptive throttling, and built-in auth.
* [corsproxy](https://github.com/melihbirim/corsproxy) ⭐ 2 | 🐛 9 | 🌐 Go | 📅 2026-11-16 - CORS proxy server with SSRF protection, host allow/blocklisting, and optional API key authentication.
* [proxq](https://github.com/psyb0t/docker-proxq) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-11-27 - Asynchronous reverse proxy that queues each request in Redis and returns a job ID to poll for the response, with path-prefix routing, retries, and caching.
* [go-socket.io](https://github.com/sshaplygin/go-socket.io) ⭐ 1 | 🐛 5 | 🌐 Go | 📅 2026-11-30 - Socket.IO server and client with namespaces, rooms and acknowledgements, for socket.io-client 1.x and 2.x.
* [gosnmp](https://github.com/soniah/gosnmp) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-10-23 - Native Go library for performing SNMP actions.
* [drainwatch](https://github.com/jaynirmal15/drainwatch) ⭐ 0 | 🐛 1 | 🌐 Go | 📅 2026-10-01 - Measures what actually happens to established TCP and UDP connections when a Kubernetes pod terminates.
* [ws-reconnect](https://github.com/sing198/ws-reconnect) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-08-30 - Resilient WebSocket client with automatic reconnection, exponential backoff, and heartbeat management.
* [mqttPaho](https://eclipse.org/paho/clients/golang/) - The Paho Go Client provides an MQTT client library for connection to MQTT brokers via TCP, TLS or WebSockets.
* [net](https://golang.org/x/net) - This repository holds supplementary Go networking libraries.

**[⬆ back to top](#contents)**

### HTTP Clients

*Libraries for making HTTP requests.*

* [resty](https://github.com/go-resty/resty) ⭐ 11,830 | 🐛 45 | 🌐 Go | 📅 2026-11-15 - Simple HTTP and REST client for Go inspired by Ruby rest-client.
* [req](https://github.com/imroc/req) ⭐ 4,876 | 🐛 39 | 🌐 Go | 📅 2026-09-11 - Simple Go HTTP client with Black Magic (Less code and More efficiency).
* [heimdall](https://github.com/gojektech/heimdall) ⭐ 2,776 | 🐛 25 | 🌐 Go | 📅 2026-07-01 - An enhanced http client with retry and hystrix capabilities.
* [go-retryablehttp](https://github.com/hashicorp/go-retryablehttp) ⭐ 2,364 | 🐛 100 | 🌐 Go | 📅 2026-11-16 - Retryable HTTP client in Go.
* [grequests](https://github.com/levigross/grequests) ⚠️ Archived - A Go "clone" of the great and famous Requests library.
* [tls-client](https://github.com/bogdanfinn/tls-client) ⭐ 1,959 | 🐛 25 | 🌐 Go | 📅 2026-11-29 - net/http.Client like HTTP Client with options to select specific client TLS Fingerprints to use for requests.
* [sling](https://github.com/dghubble/sling) ⭐ 1,719 | 🐛 3 | 🌐 Go | 📅 2026-11-09 - Sling is a Go HTTP client library for creating and sending API requests.
* [requests](https://github.com/carlmjohnson/requests) ⭐ 1,671 | 🐛 1 | 🌐 Go | 📅 2026-11-19 - HTTP requests for Gophers. Uses context.Context and doesn't hide the underlying net/http.Client, making it compatible with standard Go APIs. Also includes testing tools.
* [gentleman](https://github.com/h2non/gentleman) ⭐ 1,136 | 🐛 32 | 🌐 Go | 📅 2023-12-17 - Full-featured plugin-driven HTTP client library.
* [pester](https://github.com/sethgrid/pester) ⭐ 651 | 🐛 6 | 🌐 Go | 📅 2022-02-09 - Go HTTP client calls with retries, backoff, and concurrency.
* [azuretls-client](https://github.com/Noooste/azuretls-client) ⭐ 475 | 🐛 34 | 🌐 Go | 📅 2026-04-17 - An easy-to-use HTTP client 100% in Go to spoof TLS/JA3 and HTTP2 fingerprint.
* [go-cleanhttp](https://github.com/hashicorp/go-cleanhttp) ⭐ 448 | 🐛 3 | 🌐 Go | 📅 2026-11-26 - Get easily stdlib HTTP client, which does not share any state with other clients.
* [request](https://github.com/monaco-io/request) ⭐ 295 | 🐛 2 | 🌐 Go | 📅 2025-11-24 - HTTP client for golang. If you have experience about axios or requests, you will love it. No 3rd dependency.
* [hedge](https://github.com/bhope/hedge) ⭐ 289 | 🐛 8 | 🌐 Go | 📅 2026-11-09 - Adaptive hedged requests for Go. Cuts p99 latency with zero configuration, based on Google's "The Tail at Scale" paper.
* [fast-shot](https://github.com/opus-domini/fast-shot) ⭐ 127 | 🐛 1 | 🌐 Go | 📅 2026-11-23 - Hit your API targets with rapid-fire precision using Go's fastest and simple HTTP Client.
* [go-zoox/fetch](https://github.com/go-zoox/fetch) ⭐ 91 | 🐛 3 | 🌐 Go | 📅 2026-07-02 - A Powerful, Lightweight, Easy Http Client, inspired by Web Fetch API.
* [go-otelroundtripper](https://github.com/NdoleStudio/go-otelroundtripper) ⭐ 88 | 🐛 0 | 🌐 Go | 📅 2026-11-01 - Go http.RoundTripper that emits open telemetry metrics for HTTP requests.
* [go-http-client](https://github.com/bozd4g/go-http-client) ⭐ 85 | 🐛 0 | 🌐 Go | 📅 2024-01-28 - Make http calls simply and easily.
* [httpretry](https://github.com/ybbus/httpretry) ⭐ 56 | 🐛 0 | 🌐 Go | 📅 2024-05-18 - Enriches the default go HTTP client with retry functionality.
* [rq](https://github.com/ddo/rq) ⭐ 52 | 🐛 1 | 🌐 Go | 📅 2019-08-28 - A nicer interface for golang stdlib HTTP client.
* [axios4go](https://github.com/rezmoss/axios4go) ⭐ 39 | 🐛 3 | 🌐 Go | 📅 2026-12-01 - A Go HTTP client library inspired by Axios, providing a simple and intuitive API for making HTTP requests.
* [failnext](https://github.com/yermakovsa/failnext) ⭐ 29 | 🐛 0 | 🌐 Go | 📅 2026-11-25 - HTTP transport for client-side failover across priority-ordered endpoints.
* [go-ipmux](https://github.com/optimus-hft/go-ipmux) ⭐ 28 | 🐛 0 | 🌐 Go | 📅 2024-03-06 - A library for Multiplexing HTTP requests based on multiple Source IPs.
* [go-req](https://github.com/wenerme/go-req) ⭐ 24 | 🐛 0 | 🌐 Go | 📅 2026-03-28 - Declarative golang HTTP client.
* [Grequest](https://github.com/lib4u/grequest) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2025-01-31 - Simple and lightweight golang package for http requests. based on powerful net/http
* [impersonate-http](https://github.com/North-web-dev/impersonate-http) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-10-25 - Drop-in net/http.Client with a byte-exact browser TLS (JA3/JA4) and HTTP/2 (Akamai) fingerprint.

**[⬆ back to top](#contents)**

## OpenGL

*Libraries for using OpenGL in Go.*

* [glfw](https://github.com/go-gl/glfw) ⭐ 1,695 | 🐛 29 | 🌐 C | 📅 2026-08-23 - Go bindings for GLFW 3.
* [gl](https://github.com/go-gl/gl) ⭐ 1,210 | 🐛 21 | 🌐 C | 📅 2026-03-31 - Go bindings for OpenGL (generated via glow).
* [mathgl](https://github.com/go-gl/mathgl) ⭐ 611 | 🐛 10 | 🌐 Go | 📅 2024-11-03 - Pure Go math package specialized for 3D math, with inspiration from GLM.
* [goxjs/gl](https://github.com/goxjs/gl) ⭐ 174 | 🐛 8 | 🌐 Go | 📅 2023-07-05 - Go cross-platform OpenGL bindings (OS X, Linux, Windows, browsers, iOS, Android).
* [goxjs/glfw](https://github.com/goxjs/glfw) ⭐ 84 | 🐛 6 | 🌐 Go | 📅 2023-07-04 - Go cross-platform glfw library for creating an OpenGL context and receiving events.
* [go-glmatrix](https://github.com/technohippy/go-glmatrix) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2021-02-05 - Go port of [glMatrix](https://glmatrix.net/) library.

**[⬆ back to top](#contents)**

## ORM

*Libraries that implement Object-Relational Mapping or datamapping techniques.*

* [GORM](https://github.com/go-gorm/gorm) ⭐ 40,009 | 🐛 578 | 🌐 Go | 📅 2026-10-24 - The fantastic ORM library for Golang, aims to be developer friendly.
* [ent](https://github.com/facebook/ent) ⭐ 17,244 | 🐛 637 | 🌐 Go | 📅 2026-12-01 - An entity framework for Go. Simple, yet powerful ORM for modeling and querying data.
* [SQLBoiler](https://github.com/volatiletech/sqlboiler) ⭐ 6,978 | 🐛 114 | 🌐 Go | 📅 2026-11-08 - ORM generator. Generate a featureful and blazing-fast ORM tailored to your database schema.
* [bun](https://github.com/uptrace/bun) ⭐ 5,010 | 🐛 34 | 🌐 Go | 📅 2026-11-27 - SQL-first Golang ORM. Successor of go-pg.
* [gorp](https://github.com/go-gorp/gorp) ⭐ 3,741 | 🐛 146 | 🌐 Go | 📅 2024-11-19 - Go Relational Persistence, ORM-ish library for Go.
* [upper.io/db](https://github.com/upper/db) ⭐ 3,663 | 🐛 166 | 🌐 Go | 📅 2026-11-29 - Single interface for interacting with different data sources through the use of adapters that wrap mature database drivers.
* [gormt](https://github.com/xxjwxc/gormt) ⭐ 2,421 | 🐛 60 | 🌐 Go | 📅 2026-07-10 - Mysql database to golang gorm struct.
* [Prisma](https://github.com/prisma/prisma-client-go) ⚠️ Archived - Prisma Client Go, Typesafe database access for Go.
* [bob](https://github.com/stephenafamo/bob) ⭐ 1,809 | 🐛 32 | 🌐 Go | 📅 2026-11-26 - SQL query builder and ORM/Factory generator for Go. Successor of SQLBoiler.
* [go-sqlbuilder](https://github.com/huandu/go-sqlbuilder) ⭐ 1,730 | 🐛 9 | 🌐 Go | 📅 2026-11-25 - A flexible and powerful SQL string builder library plus a zero-config ORM.
* [pop/soda](https://github.com/gobuffalo/pop) ⭐ 1,528 | 🐛 93 | 🌐 Go | 📅 2026-12-01 - Database migration, creation, ORM, etc... for MySQL, PostgreSQL, and SQLite.
* [reform](https://github.com/go-reform/reform) ⭐ 1,453 | 🐛 88 | 🌐 Go | 📅 2026-10-19 - Better ORM for Go, based on non-empty interfaces and code generation.
* [rel](https://github.com/go-rel/rel) ⭐ 788 | 🐛 37 | 🌐 Go | 📅 2026-12-01 - Modern Database Access Layer for Golang - Testable, Extendable and Crafted Into a Clean and Elegant API.
* [Zoom](https://github.com/albrow/zoom) ⭐ 311 | 🐛 2 | 🌐 Go | 📅 2023-02-02 - Blazing-fast datastore and querying engine built on Redis.
* [go-sql](https://github.com/rushteam/gosql) ⭐ 178 | 🐛 7 | 🌐 Go | 📅 2022-06-17 - A easy ORM for mysql.
* [golobby/orm](https://github.com/golobby/orm) ⭐ 162 | 🐛 6 | 🌐 Go | 📅 2026-06-22 - Simple, fast, type-safe, generic orm for developer happiness.
* [GoooQo](https://github.com/doytowin/goooqo) ⭐ 162 | 🐛 8 | 🌐 Go | 📅 2026-08-31 - A database access framework based on declarative query model.
* [grimoire](https://github.com/Fs02/grimoire) ⭐ 161 | 🐛 0 | 🌐 Go | 📅 2021-10-25 - Grimoire is a database access layer and validation for golang. (Support: MySQL, PostgreSQL and SQLite3).
* [go-store](https://github.com/gosuri/go-store) ⭐ 114 | 🐛 1 | 🌐 Go | 📅 2017-02-23 - Simple and fast Redis backed key-value store library for Go.
* [go-firestorm](https://github.com/jschoedt/go-firestorm) ⭐ 53 | 🐛 0 | 🌐 Go | 📅 2021-12-13 - A simple ORM for Google/Firebase Cloud Firestore.
* [cacheme](https://github.com/Yiling-J/cacheme-go) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2021-12-18 - Schema based, typed Redis caching/memoize framework for Go.
* [go-dbw](https://github.com/hashicorp/go-dbw) ⭐ 19 | 🐛 2 | 🌐 Go | 📅 2026-07-10 - A simple package that encapsulates database operations.
* [CQL](https://github.com/FrancoLiberali/cql) ⭐ 17 | 🐛 3 | 🌐 Go | 📅 2026-09-23 - Built on top of GORM, adds compile-time verified queries based on auto-generated code.
* [lore](https://github.com/abrahambotros/lore) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2017-10-21 - Simple and lightweight pseudo-ORM/pseudo-struct-mapping environment for Go.
* [marlow](https://github.com/marlow/marlow) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2020-08-18 - Generated ORM from project structs for compile time safety assurances.
* [XORM](https://gitea.com/xorm/xorm) - Simple and powerful ORM for Go. (Support: MySQL, MyMysql, PostgreSQL, Tidb, SQLite3, MsSql and Oracle).

**[⬆ back to top](#contents)**

## Package Management

*Official tooling for dependency and package management*

* [go modules](https://golang.org/cmd/go/#hdr-Modules__module_versions__and_more) - Modules are the unit of source code interchange and versioning. The go command has direct support for working with modules, including recording and resolving dependencies on other modules.

*Unofficial libraries for package and dependency management.*

* [syft](https://github.com/anchore/syft) ⭐ 10,014 | 🐛 786 | 🌐 Go | 📅 2026-11-27 - A CLI tool and Go library for generating a Software Bill of Materials (SBOM) from container images and filesystems.
* [gup](https://github.com/nao1215/gup) ⭐ 633 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Update binaries installed by "go install".
* [modup](https://github.com/chaindead/modup) ⭐ 65 | 🐛 0 | 🌐 Go | 📅 2025-08-22 - Terminal UI for Go dependency updates with outdated module detection and selective upgrading.

**[⬆ back to top](#contents)**

## Performance

* [jaeger](https://github.com/jaegertracing/jaeger) ⭐ 23,480 | 🐛 591 | 🌐 Go | 📅 2026-12-02 - A distributed tracing system.
* [ebpf-go](https://github.com/cilium/ebpf) ⭐ 8,053 | 🐛 30 | 🌐 Go | 📅 2026-12-01 - Provides utilities for loading, compiling, and debugging eBPF programs.
* [pixie](https://github.com/pixie-labs/pixie) ⭐ 6,567 | 🐛 402 | 🌐 C++ | 📅 2026-11-09 - No instrumentation tracing for Golang applications via eBPF.
* [statsviz](https://github.com/arl/statsviz) ⭐ 3,647 | 🐛 14 | 🌐 Go | 📅 2026-12-01 - Live visualization of your Go application runtime statistics.
* [profile](https://github.com/pkg/profile) ⭐ 2,054 | 🐛 13 | 🌐 Go | 📅 2022-10-20 - Simple profiling support package for Go.
* [go-instrument](https://github.com/nikolaydubina/go-instrument) ⭐ 302 | 🐛 3 | 🌐 Go | 📅 2026-11-03 - Automatically add spans to all methods and functions.
* [mm-go](https://github.com/joetifa2003/mm-go) ⭐ 196 | 🐛 1 | 🌐 Go | 📅 2025-01-05 - Generic manual memory management for golang.
* [tracer](https://github.com/kamilsk/tracer) ⭐ 89 | 🐛 11 | 🌐 Go | 📅 2026-11-09 - Simple, lightweight tracing.
* [otelinji](https://github.com/hedhyw/otelinji) ⭐ 29 | 🐛 10 | 🌐 Go | 📅 2026-11-01 - OpenTelemetry auto-instrumentation tool for adding spans to functions.
* [go-perfstat](https://github.com/go-perfstat/go) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-08-20 - Lightweight performance statistics and execution time aggregation for Go.

**[⬆ back to top](#contents)**

## Query Language

* [gqlgen](https://github.com/99designs/gqlgen) ⭐ 10,776 | 🐛 454 | 🌐 Go | 📅 2026-11-26 - go generate based graphql server library.
* [graphql-go](https://github.com/graphql-go/graphql) ⭐ 10,145 | 🐛 247 | 🌐 Go | 📅 2026-06-23 - Implementation of GraphQL for Go.
* [dasel](https://github.com/tomwright/dasel) ⭐ 8,166 | 🐛 34 | 🌐 Go | 📅 2026-11-02 - Query and update data structures using selectors from the command line. Comparable to jq/yq but supports JSON, YAML, TOML and XML with zero runtime dependencies.
* [graphql](https://github.com/neelance/graphql-go) ⭐ 4,751 | 🐛 23 | 🌐 Go | 📅 2026-12-02 - GraphQL server with a focus on ease of use.
* [gojsonq](https://github.com/thedevsaddam/gojsonq) ⭐ 2,218 | 🐛 26 | 🌐 Go | 📅 2022-11-28 - A simple Go package to Query over JSON Data.
* [play](https://github.com/paololazzari/play) ⭐ 600 | 🐛 3 | 🌐 Go | 📅 2025-03-28 - A TUI playground to experiment with your favorite programs, such as grep, sed, awk, jq and yq.
* [rql](https://github.com/a8m/rql) ⭐ 366 | 🐛 16 | 🌐 Go | 📅 2024-07-25 - Resource Query Language for REST API.
* [jsonql](https://github.com/elgs/jsonql) ⭐ 280 | 🐛 4 | 🌐 Go | 📅 2026-02-21 - JSON query expression library in Golang.
* [gnata](https://github.com/RecoLabs/gnata) ⭐ 260 | 🐛 0 | 🌐 Go | 📅 2026-11-27 - Pure-Go implementation of the JSONata 2.x query and transformation language.
* [jsonslice](https://github.com/bhmj/jsonslice) ⭐ 91 | 🐛 4 | 🌐 Go | 📅 2024-10-25 - Jsonpath queries with advanced filters.
* [rqp](https://github.com/timsolov/rest-query-parser) ⭐ 91 | 🐛 2 | 🌐 Go | 📅 2023-12-04 - Query Parser for REST API. Filtering, validations, both `AND`, `OR` operations are supported directly in the query.
* [mql](https://github.com/hashicorp/mql) ⭐ 67 | 🐛 2 | 🌐 Go | 📅 2026-05-25 - Model Query Language (mql) is a query language for your database models.
* [goven](https://github.com/SeldonIO/goven) ⭐ 61 | 🐛 0 | 🌐 Go | 📅 2022-04-14 - A drop-in query language for any database schema.
* [api-fu](https://github.com/ccbrown/api-fu) ⭐ 58 | 🐛 3 | 🌐 Go | 📅 2024-08-29 - Comprehensive GraphQL implementation.
* [straf](https://github.com/SonicRoshan/straf) ⭐ 40 | 🐛 0 | 🌐 Go | 📅 2020-05-16 - Easily Convert Golang structs to GraphQL objects.
* [jsonpath](https://github.com/AsaiYusuke/jsonpath) ⭐ 32 | 🐛 2 | 🌐 Go | 📅 2026-11-14 - A query library for retrieving part of JSON based on JSONPath syntax.
* [gws](https://github.com/Zaba505/gws) ⭐ 6 | 🐛 2 | 🌐 Go | 📅 2020-09-04 - Apollos' "GraphQL over Websocket" client and server implementation.
* [grapher](https://github.com/reaganiwadha/grapher) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2025-10-22 - A GraphQL field builder utilizing Go generics with extra utilities and features.

**[⬆ back to top](#contents)**

## Reflection

* [Deepcopier](https://github.com/ulule/deepcopier) ⭐ 457 | 🐛 7 | 🌐 Go | 📅 2020-04-30 - Simple struct copying for Go.
* [go-deepcopy](https://github.com/tiendc/go-deepcopy) ⭐ 129 | 🐛 0 | 🌐 Go | 📅 2025-11-28 - Fast deep copy library.
* [gotype](https://github.com/wzshiming/gotype) ⭐ 65 | 🐛 2 | 🌐 Go | 📅 2026-07-10 - Golang source code parsing, usage like reflect package.
* [copy](https://github.com/gotidy/copy) ⭐ 51 | 🐛 4 | 🌐 Go | 📅 2020-12-28 - Package for fast copying structs of different types.
* [gpath](https://github.com/tenntenn/gpath) ⭐ 41 | 🐛 0 | 🌐 Go | 📅 2017-06-04 - Library to simplify access struct fields with Go's expression in reflection.
* [goenum](https://github.com/lvyahui8/goenum) ⭐ 17 | 🐛 1 | 🌐 Go | 📅 2024-09-22 - A common enumeration struct based on generics and reflection that allows you to quickly define enumerations and use a set of useful default methods.
* [reflectutils](https://github.com/muir/reflectutils) ⭐ 10 | 🐛 1 | 🌐 Go | 📅 2026-09-09 - Helpers for working with reflection: struct tag parsing; recursive walking; fill value from string.
* [reflectpro](https://github.com/gontainer/reflectpro) ⭐ 9 | 🐛 2 | 🌐 Go | 📅 2024-10-01 - Callers, copiers, getters and setters for go.
* [objwalker](https://github.com/rekby/objwalker) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2022-03-04 - Walk by go objects with reflection.

**[⬆ back to top](#contents)**

## Resource Embedding

* [vfsgen](https://github.com/shurcooL/vfsgen) ⭐ 978 | 🐛 31 | 🌐 Go | 📅 2023-11-26 - Generates a vfsdata.go file that statically implements the given virtual filesystem.
* [debme](https://github.com/leaanthony/debme) ⭐ 37 | 🐛 4 | 🌐 Go | 📅 2021-06-06 - Create an `embed.FS` from an existing `embed.FS` subdirectory.
* [rebed](https://github.com/soypat/rebed) ⭐ 30 | 🐛 0 | 🌐 Go | 📅 2022-02-18 - Recreate folder structures and files from Go 1.16's `embed.FS` type
* [embed](https://pkg.go.dev/embed) - Package embed provides access to files embedded in the running Go program.

**[⬆ back to top](#contents)**

## Science and Data Analysis

*Libraries for scientific computing and data analyzing.*

* [gonum](https://github.com/gonum/gonum) ⭐ 8,467 | 🐛 275 | 🌐 Go | 📅 2026-11-17 - Gonum is a set of numeric libraries for the Go programming language. It contains libraries for matrices, statistics, optimization, and more.
* [stats](https://github.com/montanaflynn/stats) ⭐ 3,032 | 🐛 2 | 🌐 Go | 📅 2026-11-30 - Statistics package with common functions missing from the Golang standard library.
* [gonum/plot](https://github.com/gonum/plot) ⭐ 2,971 | 🐛 95 | 🌐 Go | 📅 2026-04-22 - gonum/plot provides an API for building and drawing plots in Go.
* [gosl](https://github.com/cpmech/gosl) ⭐ 1,889 | 🐛 0 | 🌐 Go | 📅 2026-10-25 - Go scientific library for linear algebra, FFT, geometry, NURBS, numerical methods, probabilities, optimisation, differential equations, and more.
* [streamtools](https://github.com/nytlabs/streamtools) ⭐ 1,311 | 🐛 48 | 🌐 Go | 📅 2023-10-19 - general purpose, graphical tool for dealing with streams of data.
* [dataframe-go](https://github.com/rocketlaunchr/dataframe-go) ⭐ 1,295 | 🐛 18 | 🌐 Go | 📅 2022-04-02 - Dataframes for machine-learning and statistics (similar to pandas).
* [orb](https://github.com/paulmach/orb) ⭐ 1,144 | 🐛 24 | 🌐 Go | 📅 2026-11-01 - 2D geometry types with clipping, GeoJSON and Mapbox Vector Tile support.
* [go-dsp](https://github.com/mjibson/go-dsp) ⭐ 912 | 🐛 5 | 🌐 Go | 📅 2026-01-29 - Digital Signal Processing for Go.
* [chart](https://github.com/vdobler/chart) ⭐ 774 | 🐛 6 | 🌐 Go | 📅 2021-06-03 - Simple Chart Plotting library for Go. Supports many graphs types.
* [graph](https://github.com/yourbasic/graph) ⭐ 751 | 🐛 5 | 🌐 Go | 📅 2023-05-11 - Library of basic graph algorithms.
* [goraph](https://github.com/gyuho/goraph) ⭐ 745 | 🐛 5 | 🌐 Go | 📅 2022-04-10 - Pure Go graph theory library(data structure, algorithm visualization).
* [Poly](https://github.com/bebop/poly) ⭐ 741 | 🐛 33 | 🌐 Go | 📅 2026-08-01 - A Go package for engineering organisms.
* [taxonkit](https://github.com/shenwei356/taxonkit) ⭐ 486 | 🐛 10 | 🌐 Go | 📅 2026-12-02 - A practical and efficient NCBI taxonomy toolkit; supports querying lineage, reformatting, filtering, and creating custom taxdump files.
* [ewma](https://github.com/VividCortex/ewma) ⭐ 447 | 🐛 5 | 🌐 Go | 📅 2023-12-14 - Exponentially-weighted moving averages.
* [calendarheatmap](https://github.com/nikolaydubina/calendarheatmap) ⚠️ Archived - Calendar heatmap in plain Go inspired by Github contribution activity.
* [go-hep](https://github.com/go-hep/hep) ⚠️ Archived - A set of libraries and tools for performing High Energy Physics analyses with ease.
* [TextRank](https://github.com/DavidBelicza/TextRank) ⭐ 225 | 🐛 1 | 🌐 Go | 📅 2026-08-10 - TextRank implementation in Golang with extendable features (summarization, weighting, phrase extraction) and multithreading (goroutine) support.
* [sparse](https://github.com/james-bowman/sparse) ⭐ 170 | 🐛 3 | 🌐 Go | 📅 2026-02-16 - Go Sparse matrix formats for linear algebra supporting scientific and machine learning applications, compatible with gonum matrix libraries.
* [gograph](https://github.com/hmdsefi/gograph) ⭐ 151 | 🐛 25 | 🌐 Go | 📅 2026-12-01 - A golang generic graph library that provides mathematical graph-theory and algorithms.
* [go-estimate](https://github.com/milosgajdos/go-estimate) ⭐ 123 | 🐛 4 | 🌐 Go | 📅 2026-03-30 - State estimation and filtering algorithms in Go.
* [pagerank](https://github.com/alixaxel/pagerank) ⭐ 87 | 🐛 3 | 🌐 Go | 📅 2021-06-19 - Weighted PageRank algorithm implemented in Go.
* [jsonl-graph](https://github.com/nikolaydubina/jsonl-graph) ⚠️ Archived - Tool to manipulate JSONL graphs with graphviz support.
* [insyra](https://github.com/HazelnutParadise/insyra) ⭐ 58 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - Data analysis library with statistics, visualization, Parquet support, and Python integration.
* [geom](https://github.com/skelterjohn/geom) ⭐ 55 | 🐛 1 | 🌐 Go | 📅 2018-01-03 - 2D geometry for golang.
* [evaler](https://github.com/soniah/evaler) ⭐ 50 | 🐛 5 | 🌐 Go | 📅 2018-07-27 - Simple floating point arithmetic expression evaluator.
* [decimal](https://github.com/db47h/decimal) ⭐ 45 | 🐛 0 | 🌐 Go | 📅 2022-08-12 - Package decimal implements arbitrary-precision decimal floating-point arithmetic.
* [triangolatte](https://github.com/tchayen/triangolatte) ⭐ 38 | 🐛 4 | 🌐 Go | 📅 2021-08-04 - 2D triangulation library. Allows translating lines and polygons (both based on points) to the language of GPUs.
* [goent](https://github.com/kzahedi/goent) ⭐ 36 | 🐛 0 | 🌐 Go | 📅 2019-04-03 - GO Implementation of Entropy Measures.
* [hdf5](https://github.com/scigolib/hdf5) ⭐ 33 | 🐛 5 | 🌐 Go | 📅 2026-11-20 - Pure Go implementation of the HDF5 file format for scientific data storage and exchange.
* [piecewiselinear](https://github.com/sgreben/piecewiselinear) ⭐ 28 | 🐛 0 | 🌐 Go | 📅 2023-12-10 - Tiny linear interpolation library.
* [simd](https://github.com/tphakala/simd) ⭐ 27 | 🐛 15 | 🌐 Go | 📅 2026-11-07 - Native Go vector and SIMD operations on slices with multi-architecture assembly acceleration.
* [godesim](https://github.com/soypat/godesim) ⭐ 23 | 🐛 1 | 🌐 Go | 📅 2022-06-04 - Extended/multivariable ODE solver framework for event-based simulations with simple API.
* [GoStats](https://github.com/OGFris/GoStats) ⭐ 22 | 🐛 0 | 🌐 Go | 📅 2019-01-14 - GoStats is an Open Source GoLang library for math statistics mostly used in Machine Learning domains, it covers most of the Statistical measures functions.
* [ode](https://github.com/ChristopherRabotin/ode) ⭐ 22 | 🐛 1 | 🌐 Go | 📅 2017-03-18 - Ordinary differential equation (ODE) solver which supports extended states and channel-based iteration stop conditions.
* [topk](https://github.com/keilerkonzept/topk) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2025-04-30 - Sliding-window and regular top-K sketches, based on the HeavyKeeper algorithm.
* [PiHex](https://github.com/claygod/PiHex) ⭐ 20 | 🐛 1 | 🌐 Go | 📅 2026-04-15 - Implementation of the "Bailey-Borwein-Plouffe" algorithm for the hexadecimal number Pi.
* [bradleyterry](https://github.com/seanhagen/bradleyterry) ⭐ 12 | 🐛 1 | 🌐 Go | 📅 2019-05-02 - Provides a Bradley-Terry Model for pairwise comparisons.
* [matlab](https://github.com/scigolib/matlab) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2026-11-20 - Pure Go library for reading and writing MATLAB .mat files (v5-v7.3) without CGO.
* [rootfinding](https://github.com/khezen/rootfinding) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2020-03-22 - root-finding algorithms library for finding roots of quadratic functions.
* [go-gt](https://github.com/ThePaw/go-gt) ⭐ 10 | 🐛 2 | 🌐 Go | 📅 2015-09-14 - Graph theory algorithms written in "Go" language.
* [MatProInterface.go](https://github.com/MatProGo-dev/MatProInterface.go) ⭐ 3 | 🐛 2 | 🌐 Go | 📅 2026-02-20 - MatProInterface.go is an open source package for defining mathematical programs (e.g., convex optimization problems) in Go.
* [entitydebs](https://github.com/ndabAP/entitydebs) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2025-11-03 - A social science tool to programmatically analyze entities in non-fictional texts with a built-in dependency parser.
* [capigraph](https://github.com/capillariesio/capigraph) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-07-06 - Go library for visualizing DAGs using Sugiyama-style (layered, hierarchical) technique.

**[⬆ back to top](#contents)**

## Security

*Libraries that are used to help make your application more secure.*

* [age](https://github.com/FiloSottile/age) ⭐ 24,618 | 🐛 27 | 🌐 Go | 📅 2026-12-01 - A simple, modern and secure encryption tool (and Go library) with small explicit keys, no config options, and UNIX-style composability.
* [osv-scanner](https://github.com/google/osv-scanner) ⭐ 11,686 | 🐛 115 | 🌐 Go | 📅 2026-12-01 - Vulnerability scanner written in Go which uses the data provided by OSV.
* [lego](https://github.com/go-acme/lego) ⭐ 10,068 | 🐛 99 | 🌐 Go | 📅 2026-12-02 - Pure Go ACME client library and CLI tool (for use with Let's Encrypt).
* [CertMagic](https://github.com/caddyserver/certmagic) ⭐ 5,623 | 🐛 48 | 🌐 Go | 📅 2026-10-01 - Mature, robust, and powerful ACME client integration for fully-managed TLS certificate issuance and renewal.
* [Cameradar](https://github.com/Ullaakut/cameradar) ⭐ 5,413 | 🐛 21 | 🌐 Go | 📅 2026-11-24 - Tool and library to remotely hack RTSP streams from surveillance cameras.
* [Coraza](https://github.com/corazawaf/coraza) ⭐ 4,073 | 🐛 160 | 🌐 Go | 📅 2026-12-02 - Enterprise-ready, modsecurity and OWASP CRS compatible WAF library.
* [memguard](https://github.com/awnumar/memguard) ⭐ 2,771 | 🐛 12 | 🌐 Go | 📅 2026-05-08 - A pure Go library for handling sensitive values in memory.
* [secure](https://github.com/unrolled/secure) ⭐ 2,359 | 🐛 0 | 🌐 Go | 📅 2026-11-10 - HTTP middleware for Go that facilitates some quick security wins.
* [beelzebub](https://github.com/mariocandela/beelzebub) ⭐ 2,273 | 🐛 9 | 🌐 Go | 📅 2026-12-01 - A secure low code honeypot framework, leveraging AI for System Virtualization.
* [acmetool](https://github.com/hlandau/acme) ⭐ 2,094 | 🐛 72 | 🌐 Go | 📅 2023-05-27 - ACME (Let's Encrypt) client tool with automatic renewal.
* [themis](https://github.com/cossacklabs/themis) ⭐ 1,985 | 🐛 31 | 🌐 C | 📅 2026-04-24 - high-level cryptographic library for solving typical data security tasks (secure data storage, secure messaging, zero-knowledge proof authentication), available for 14 languages, best fit for multi-platform apps.
* [acra](https://github.com/cossacklabs/acra) ⭐ 1,502 | 🐛 30 | 🌐 Go | 📅 2026-04-23 - Network encryption proxy to protect database-based applications from data leaks: strong selective encryption, SQL injections prevention, intrusion detection system.
* [SafeDep/vet](https://github.com/safedep/vet) ⭐ 1,126 | 🐛 116 | 🌐 Go | 📅 2026-11-30 - Protect against malicious open source packages.
* [dongle](https://github.com/golang-module/dongle) ⭐ 1,103 | 🐛 0 | 🌐 Go | 📅 2026-10-20 - A simple, semantic and developer-friendly golang package for encoding\&decoding and encryption\&decryption.
* [caddy-waf](https://github.com/fabriziosalmi/caddy-waf) ⭐ 904 | 🐛 3 | 🌐 Go | 📅 2026-12-01 - Web Application Firewall middleware for the Caddy server, with a regex rule engine, anomaly scoring, IP/DNS/ASN/country blacklists and rate limiting.
* [booster](https://github.com/anatol/booster) ⭐ 694 | 🐛 81 | 🌐 Go | 📅 2026-11-02 - Fast initramfs generator with full-disk encryption support.
* [go-password-validator](https://github.com/lane-c-wagner/go-password-validator) ⭐ 595 | 🐛 6 | 🌐 Go | 📅 2022-09-22 - Password validator based on raw cryptographic entropy values.
* [nacl](https://github.com/kevinburke/nacl) ⭐ 552 | 🐛 8 | 🌐 Go | 📅 2026-07-22 - Go implementation of the NaCL set of API's.
* [ssh-vault](https://github.com/ssh-vault/ssh-vault) ⭐ 512 | 🐛 0 | 🌐 Rust | 📅 2026-12-02 - encrypt/decrypt using ssh keys.
* [teler-waf](https://github.com/kitabisa/teler-waf) ⭐ 409 | 🐛 8 | 🌐 Go | 📅 2025-03-18 - teler-waf is a Go HTTP middleware that provide teler IDS functionality to protect against web-based attacks and improve the security of Go-based web applications. It is highly configurable and easy to integrate into existing Go applications.
* [go-yara](https://github.com/hillu/go-yara) ⭐ 390 | 🐛 7 | 🌐 Go | 📅 2025-07-01 - Go Bindings for [YARA](https://github.com/plusvic/yara) ⭐ 139 | 🐛 1 | 🌐 C | 📅 2020-03-13, the "pattern matching swiss knife for malware researchers (and everyone else)".
* [optimus-go](https://github.com/pjebs/optimus-go) ⭐ 368 | 🐛 1 | 🌐 Go | 📅 2020-05-04 - ID hashing and Obfuscation using Knuth's Algorithm.
* [firewalld-rest](https://github.com/prashantgupta24/firewalld-rest) ⭐ 341 | 🐛 3 | 🌐 Go | 📅 2024-01-13 - A rest application to dynamically update firewalld rules on a linux server.
* [BadActor](https://github.com/jaredfolkins/badactor) ⭐ 328 | 🐛 0 | 🌐 Go | 📅 2020-05-28 - In-memory, application-driven jailer built in the spirit of fail2ban.
* [go-peer](https://github.com/number571/go-peer) ⭐ 326 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - A software library for creating secure and anonymous decentralized systems.
* [FCaptcha](https://github.com/WebDecoy/FCaptcha) ⭐ 300 | 🐛 3 | 🌐 JavaScript | 📅 2026-11-30 - Self-hosted CAPTCHA server and Go client that detects bots, AI agents, and headless browsers through behavioral analysis and proof of work.
* [passlib](https://github.com/hlandau/passlib) ⭐ 289 | 🐛 3 | 🌐 Go | 📅 2021-03-23 - Futureproof password hashing library.
* [simple-scrypt](https://github.com/elithrar/simple-scrypt) ⭐ 205 | 🐛 0 | 🌐 Go | 📅 2026-08-10 - Scrypt package with a simple, obvious API and automatic cost calibration built-in.
* [urusai](https://github.com/calpa/urusai) ⭐ 182 | 🐛 0 | 🌐 Go | 📅 2026-08-01 - Urusai ("noisy" in Japanese) is a Go implementation of a random HTTP/DNS traffic noise generator that helps protect privacy by creating digital smokescreens while browsing.
* [pii-shield](https://github.com/pii-shield/pii-shield) ⭐ 179 | 🐛 25 | 🌐 Go | 📅 2026-11-30 - Zero-code log sanitization sidecar for Kubernetes that redacts PII from logs.
* [luks.go](https://github.com/anatol/luks.go) ⭐ 100 | 🐛 5 | 🌐 Go | 📅 2026-06-15 - Pure Golang library to manage LUKS partitions.
* [fort](https://github.com/djadmin/fort) ⭐ 82 | 🐛 0 | 🌐 Go | 📅 2026-07-09 - Audits macOS security settings across 16 checks, reports a score, and fixes issues where it safely can. Single binary, installable via Homebrew.
* [passwap](https://github.com/zitadel/passwap) ⭐ 78 | 🐛 16 | 🌐 Go | 📅 2026-12-02 - Provides a unified implementation between different password hashing algorithms
* [procscope](https://github.com/Mutasem-mk4/procscope) ⭐ 78 | 🐛 6 | 🌐 C | 📅 2026-10-04 - Process-scoped runtime investigator using eBPF to trace process lifecycle, file activity, and network connections.
* [acme-proxy](https://github.com/esnet/acme-proxy) ⭐ 77 | 🐛 7 | 🌐 Go | 📅 2026-11-30 - Solve ACME http-01 challenge without opening port 80 to the internet, obtain certs from an external certificate authority.
* [goSecretBoxPassword](https://github.com/dwin/goSecretBoxPassword) ⭐ 61 | 🐛 2 | 🌐 Go | 📅 2026-05-16 - A probably paranoid package for securely hashing and encrypting passwords.
* [go-generate-password](https://github.com/m1/go-generate-password) ⭐ 57 | 🐛 0 | 🌐 Go | 📅 2022-04-17 - Password generator that can be used on the cli or as a library.
* [go-htpasswd](https://github.com/tg123/go-htpasswd) ⭐ 50 | 🐛 4 | 🌐 Go | 📅 2026-11-27 - Apache htpasswd Parser for Go.
* [y509](https://github.com/kanywst/y509) ⭐ 42 | 🐛 3 | 🌐 Go | 📅 2026-12-02 - TUI for X.509 certificate chains that reports whether a chain verifies and, separately, whether a server served it correctly.
* [deidentify](https://github.com/aliengiraffe/deidentify) ⭐ 41 | 🐛 1 | 🌐 Go | 📅 2026-08-20 - Deterministic, format-preserving removal of personally identifiable information from text and structured data.
* [gmrtd](https://github.com/gmrtd/gmrtd) ⭐ 41 | 🐛 4 | 🌐 Go | 📅 2026-12-02 - Library for reading and verifying ePassports and ID cards (ICAO Doc 9303) over NFC, including PACE/BAC access control and passive, active and chip authentication.
* [certificates](https://github.com/mvmaasakkers/certificates) ⭐ 38 | 🐛 0 | 🌐 Go | 📅 2022-12-27 - An opinionated tool for generating tls certificates.
* [secureio](https://github.com/xaionaro-go/secureio) ⚠️ Archived - An keyexchanging+authenticating+encrypting wrapper and multiplexer for `io.ReadWriteCloser` based on XChaCha20-poly1305, ECDH and ED25519.
* [secret](https://github.com/rsjethani/secret) ⭐ 33 | 🐛 2 | 🌐 Go | 📅 2024-08-16 - Prevent your secrets from leaking into logs, std\* etc.
* [sslmgr](https://github.com/adrianosela/sslmgr) ⭐ 33 | 🐛 1 | 🌐 Go | 📅 2025-06-02 - SSL certificates made easy with a high level wrapper around acme/autocert.
* [Crenox](https://github.com/crenoxhq/crenox) ⭐ 32 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Zero-dependency pre-commit secret scanner using Aho-Corasick for high-performance credentials leak detection.
* [nurago/pkg/redact](https://github.com/tecnickcom/nurago/tree/main/pkg/redact) ⭐ 26 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - Removes secrets from log lines and HTTP dumps in a single pass, covering headers, JSON, XML, URL-encoded data, JWTs, PEM keys, and vendor tokens.
* [argon2-hashing](https://github.com/andskur/argon2-hashing) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2025-05-13 - light wrapper around Go's argon2 package that closely mirrors with Go's standard library Bcrypt and simple-scrypt package.
* [goArgonPass](https://github.com/dwin/goArgonPass) ⚠️ Archived - Argon2 password hash and verification designed to be compatible with existing Python and PHP implementations.
* [Razify](https://github.com/Hossiy21/razify) ⭐ 20 | 🐛 1 | 🌐 Go | 📅 2026-11-12 - CLI to scan, validate and audit .env files for leaked secrets and environment drift.
* [leakhound](https://github.com/nilpoona/leakhound) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2026-09-02 - Static analysis tool to detect accidental logging of sensitive struct fields, preventing data leaks in logs.
* [qrand](https://github.com/bitfield/qrand) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2024-02-08 - Client for the ANU Quantum Numbers (AQN) API, providing quantum-mechanically secure random data.
* [multikey](https://github.com/adrianosela/multikey) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2024-05-20 - An n-out-of-N keys encryption/decryption framework based on Shamir's Secret Sharing algorithm.
* [ITB](https://github.com/everanium/itb) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2026-11-27 - Experimental symmetric cipher construction with Lean 4 formal proofs of its design.
* [embargo](https://github.com/nao1215/embargo) ⭐ 11 | 🐛 4 | 🌐 Go | 📅 2026-12-02 - Detect and mask personal data, payment data and secrets in Go logs, errors and traces.
* [veil](https://github.com/getveil/veil) ⭐ 11 | 🐛 2 | 🌐 Go | 📅 2026-05-21 - Local HTTPS proxy that hides API credentials from AI coding agents. OS keychain integration, format-aware placeholders, SQLite audit log.
* [secretgenerator](https://github.com/rafaelperoco/secretgenerator) ⭐ 10 | 🐛 9 | 🌐 Go | 📅 2026-11-27 - CSPRNG-backed credential generator with a versioned JSON schema for passwords, passphrases, secrets, API keys, and PINs.
* [aes-ctr-drbg](https://github.com/sixafter/aes-ctr-drbg) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-11-09 - A Deterministic Random Bit Generator based on AES in Counter mode (AES-CTR-DRBG) as specified in NIST SP 800-90A.
* [canery](https://github.com/rluders/canery) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-10-23 - Minimal, stateless authorization engine with a pluggable evaluation model.
* [Interpol](https://github.com/avahidi/interpol) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2025-07-05 - Rule-based data generator for fuzzing and penetration testing.
* [encid](https://github.com/bobg/encid) ⭐ 7 | 🐛 1 | 🌐 Go | 📅 2026-10-11 - Encode and decode encrypted integer IDs.
* [entpassgen](https://github.com/andreimerlescu/entpassgen) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-04-19 - Entropy Password Generator with extensive command line arguments to generate random strings securely including digits, passwords, and passwords built using obscure dictionary words mixed with symbols and digits.
* [dotlock](https://github.com/ahmadraza100/dotlock) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-05-30 - Encrypted .env vault manager with interactive TUI for managing secrets across multiple environments and profiles.
* [PwnedCheck](https://github.com/mohamedation/PwnedCheck) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-10-12 - Command-line tool to check passwords against Have I Been Pwned breaches, with Bitwarden export support.
* [gost-crypto](https://github.com/rekurt/gost-crypto) ⭐ 2 | 🐛 1 | 🌐 Go | 📅 2026-09-05 - Go library for Russian GOST cryptographic standards (digital signatures, Streebog hash, Kuznechik cipher, MGM AEAD) backed by OpenSSL gost-engine.
* [mcprobe](https://github.com/tamish560/mcprobe) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-07-30 - Security scanner for MCP servers with prompt injection detection, tool shadowing, and SARIF output.
* [mist](https://github.com/iSerganov/mist) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - Asymmetric-key audio steganography library that hides encrypted messages inside compressed audio using X25519 and ChaCha20-Poly1305.
* [pm](https://github.com/nicola-strappazzon/password-manager) ⭐ 2 | 🐛 19 | 🌐 Go | 📅 2026-12-02 - Unix-style password manager written in Go to save your data with OpenPGP encryption.
* [redact](https://github.com/alesr/redact) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-09-25 - Redact sensitive information from slog-based logs using a configurable pipeline.
* [certifier](https://github.com/0x524a/certifier) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-10-18 - Library and CLI for generating and validating X.509 certificates, certificate authorities, CRLs, and OCSP responses.
* [grim](https://github.com/ijin82/grim) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-11-21 - Fast and secure CLI tool for managing encrypted Markdown note vaults in volatile memory.
* [gspy](https://github.com/Mutasem-mk4/gspy) ⭐ 1 | 🐛 6 | 🌐 Go | 📅 2026-10-10 - Forensic goroutine-to-syscall inspector for live Go processes.
* [Quantum-Go](https://github.com/sara-star-quant/Quantum-Go) ⭐ 1 | 🐛 37 | 🌐 Go | 📅 2026-12-02 - Post-quantum encrypted tunnels over TCP and UDP using a hybrid ML-KEM-1024 and X25519 handshake.
* [coraza-rule-validator](https://github.com/stardothosting/coraza-rule-validator) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-16 - Standalone CLI tool to validate ModSecurity and Coraza SecLang WAF rules before production deployment.
* [acopw-go](https://sr.ht/~jamesponddotco/acopw-go/) - Small cryptographically secure password generator package for Go.
* [autocert](https://pkg.go.dev/golang.org/x/crypto/acme/autocert) - Auto provision Let's Encrypt certificates and start a TLS server.

**[⬆ back to top](#contents)**

## Serialization

*Libraries and tools for binary serialization.*

* [jsoniter](https://github.com/json-iterator/go) ⚠️ Archived - High-performance 100% compatible drop-in replacement of "encoding/json".
* [goprotobuf](https://github.com/golang/protobuf) ⭐ 10,078 | 🐛 115 | 🌐 Go | 📅 2026-09-15 - Go support, in the form of a library and protocol compiler plugin, for Google's protocol buffers.
* [go-codec](https://github.com/ugorji/go) ⭐ 1,970 | 🐛 16 | 🌐 Go | 📅 2026-09-02 - High Performance, feature-Rich, idiomatic encode, decode and rpc library for msgpack, cbor and json, with runtime-based OR code-generation support.
* [cbor](https://github.com/fxamacker/cbor) ⭐ 1,112 | 🐛 28 | 🌐 Go | 📅 2026-12-02 - Small, safe, and easy CBOR encoding and decoding library.
* [csvutil](https://github.com/jszwec/csvutil) ⭐ 1,036 | 🐛 1 | 🌐 Go | 📅 2026-11-21 - High Performance, idiomatic CSV record encoding and decoding to native Go structures.
* [colfer](https://github.com/pascaldekloe/colfer) ⭐ 759 | 🐛 10 | 🌐 Java | 📅 2026-02-26 - Code generation for the Colfer binary format.
* [proto](https://github.com/emicklei/proto) ⭐ 615 | 🐛 0 | 🌐 Go | 📅 2026-08-08 - Parser and writer for Google ProtocolBuffers .proto files.
* [go-capnproto](https://github.com/glycerine/go-capnproto) ⭐ 286 | 🐛 1 | 🌐 Go | 📅 2020-01-29 - Cap'n Proto library and parser for go.
* [php\_session\_decoder](https://github.com/yvasiyarov/php_session_decoder) ⭐ 169 | 🐛 3 | 🌐 Go | 📅 2018-11-02 - GoLang library for working with PHP session format and PHP Serialize/Unserialize functions.
* [mus-go](https://github.com/mus-format/mus-go) ⭐ 146 | 🐛 5 | 🌐 Go | 📅 2026-05-27 - MUS format serializer for Go.
* [structomap](https://github.com/tuvistavie/structomap) ⭐ 143 | 🐛 0 | 🌐 Go | 📅 2019-05-24 - Library to easily and dynamically generate maps from static structures.
* [binstruct](https://github.com/ghostiam/binstruct) ⭐ 113 | 🐛 1 | 🌐 Go | 📅 2024-10-01 - Golang binary decoder for mapping data into the structure.
* [bambam](https://github.com/glycerine/bambam) ⭐ 64 | 🐛 3 | 🌐 Go | 📅 2016-10-07 - generator for Cap'n Proto schemas from go.
* [bel](https://github.com/32leaves/bel) ⭐ 46 | 🐛 4 | 🌐 Go | 📅 2024-08-01 - Generate TypeScript interfaces from Go structs/interfaces. Useful for JSON RPC.
* [fwencoder](https://github.com/o1egl/fwencoder) ⭐ 27 | 🐛 0 | 🌐 Go | 📅 2025-02-11 - Fixed width file parser (encoding and decoding library) for Go.
* [elastic](https://github.com/epiclabs-io/elastic) ⭐ 25 | 🐛 1 | 🌐 Go | 📅 2021-05-21 - Convert slices, maps or any other unknown value across different types at run-time, no matter what.
* [gotiny](https://github.com/raszia/gotiny) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2024-01-28 - Efficient Go serialization library, gotiny is almost as fast as serialization libraries that generate code.
* [pletter](https://github.com/vimeda/pletter) ⭐ 20 | 🐛 8 | 🌐 Go | 📅 2025-12-15 - A standard way to wrap a proto message for message brokers.
* [go-csvlib](https://github.com/tiendc/go-csvlib) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2024-10-11 - High level and rich functionalities CSV serialization/deserialization library.
* [fixedwidth](https://github.com/huydang284/fixedwidth) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-08-16 - Fixed-width text formatting (UTF-8 supported).
* [unitpacking](https://github.com/recolude/unitpacking) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2023-07-08 - Library to pack unit vectors into as fewest bytes as possible.

**[⬆ back to top](#contents)**

## Server Applications

* [Caddy](https://github.com/caddyserver/caddy) ⭐ 79,858 | 🐛 333 | 🌐 Go | 📅 2026-12-02 - Caddy is an alternative, HTTP/2 web server that's easy to configure and use.
* [pocketbase](https://github.com/pocketbase/pocketbase) ⚠️ Archived - PocketBase is a realtime backend in 1 file consisting of embedded database (SQLite) with realtime subscriptions, built-in auth management and much more.
* [etcd](https://github.com/etcd-io/etcd) ⭐ 52,694 | 🐛 576 | 🌐 Go | 📅 2026-12-01 - Highly-available key value store for shared configuration and service discovery.
* [Casdoor](https://github.com/casdoor/casdoor) ⭐ 15,013 | 🐛 90 | 🌐 Go | 📅 2026-12-02 - Identity and access management (IAM) and single sign-on (SSO) server with a web UI, supporting OAuth 2.0, OIDC, SAML, CAS and LDAP.
* [SFTPGo](https://github.com/drakkan/sftpgo) ⭐ 12,895 | 🐛 189 | 🌐 Go | 📅 2026-11-30 - Fully featured and highly configurable SFTP server with optional FTP/S and WebDAV support. It can serve local filesystem and Cloud Storage backends such as S3 and Google Cloud Storage.
* [RoadRunner](https://github.com/spiral/roadrunner) ⭐ 8,524 | 🐛 29 | 🌐 Go | 📅 2026-12-01 - High-performance PHP application server, load-balancer and process manager.
* [Easegress](https://github.com/megaease/easegress) ⭐ 5,870 | 🐛 11 | 🌐 Go | 📅 2026-11-05 - A cloud native high availability/performance traffic orchestration system with observability and extensibility.
* [Wish](https://github.com/charmbracelet/wish) ⭐ 5,622 | 🐛 13 | 🌐 Go | 📅 2026-12-01 - Make SSH apps, just like that!
* [flipt](https://github.com/markphelps/flipt) ⭐ 4,957 | 🐛 49 | 🌐 Go | 📅 2026-12-01 - A self contained feature flag solution written in Go and Vue.js
* [minio](https://github.com/pgsty/minio) ⭐ 4,893 | 🐛 30 | 🌐 Go | 📅 2026-12-01 - Community Maintained Fork of minio (Object Storage Service).
* [Fider](https://github.com/getfider/fider) ⭐ 4,641 | 🐛 44 | 🌐 Go | 📅 2026-12-01 - Fider is an open platform to collect and organize customer feedback.
* [devd](https://github.com/cortesi/devd) ⭐ 3,472 | 🐛 24 | 🌐 Go | 📅 2026-06-21 - Local webserver for developers.
* [algernon](https://github.com/xyproto/algernon) ⭐ 3,028 | 🐛 18 | 🌐 JavaScript | 📅 2026-11-26 - HTTP/2 web server with built-in support for Lua, Markdown, GCSS and Amber.
* [Flagr](https://github.com/checkr/flagr) ⭐ 2,617 | 🐛 2 | 🌐 Go | 📅 2026-11-14 - Flagr is an open-source feature flagging and A/B testing service.
* [go-feature-flag](https://github.com/thomaspoignant/go-feature-flag) ⭐ 2,154 | 🐛 39 | 🌐 Go | 📅 2026-12-02 - A simple, complete and lightweight self-hosted feature flag solution 100% Open Source.
* [Trickster](https://github.com/tricksterproxy/trickster) ⭐ 2,093 | 🐛 16 | 🌐 Go | 📅 2026-11-17 - HTTP reverse proxy cache and time series accelerator.
* [discovery](https://github.com/Bilibili/discovery) ⭐ 1,799 | 🐛 26 | 🌐 Go | 📅 2023-07-16 - A registry for resilient mid-tier load balancing and failover.
* [goshs](https://github.com/patrickhener/goshs) ⭐ 1,033 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - SimpleHTTPServer replacement with file upload/download, WebDAV, SFTP, SMB, TLS, authentication, and share links.
* [OpenRun](https://github.com/openrundev/openrun) ⭐ 1,008 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - Open-source alternative to Google Cloud Run and AWS App Runner. Easily deploy internal tools across a team.
* [Euterpe](https://github.com/ironsmile/euterpe) ⭐ 573 | 🐛 12 | 🌐 Go | 📅 2026-11-25 - Self-hosted music streaming server with built-in web UI and REST API.
* [go-proxy-cache](https://github.com/fabiocicerchia/go-proxy-cache) ⭐ 154 | 🐛 32 | 🌐 Go | 📅 2026-12-01 - Simple Reverse Proxy with Caching, written in Go, using Redis.
* [wd-41](https://github.com/baalimago/wd-41) ⭐ 153 | 🐛 0 | 🌐 Go | 📅 2026-01-02 - A (w)eb (d)evelopment server with automatic live-reload on file changes.
* [dudeldu](https://github.com/krotik/dudeldu) ⭐ 149 | 🐛 0 | 🌐 Go | 📅 2019-09-22 - A simple SHOUTcast server.
* [cortex-tenant](https://github.com/blind-oracle/cortex-tenant) ⭐ 143 | 🐛 7 | 🌐 Go | 📅 2026-12-02 - Prometheus remote write proxy that adds add Cortex tenant ID header based on metric labels.
* [lets-proxy2](https://github.com/rekby/lets-proxy2) ⭐ 102 | 🐛 42 | 🌐 Go | 📅 2024-04-01 - Reverse proxy for handle https with issue certificates in fly from lets-encrypt.
* [whois](https://github.com/KincaidYang/whois) ⭐ 66 | 🐛 4 | 🌐 Go | 📅 2026-12-01 - Self-hosted WHOIS/RDAP query service and MCP server for domains, IPv4/IPv6 addresses, CIDRs and ASNs.
* [psql-streamer](https://github.com/blind-oracle/psql-streamer) ⭐ 61 | 🐛 3 | 🌐 Go | 📅 2020-03-10 - Stream database events from PostgreSQL to Kafka.
* [nginx-prometheus](https://github.com/blind-oracle/nginx-prometheus) ⭐ 43 | 🐛 0 | 🌐 Go | 📅 2026-10-22 - Nginx log parser and exporter to Prometheus.
* [protoxy](https://github.com/camgraff/protoxy) ⭐ 36 | 🐛 0 | 🌐 Go | 📅 2020-11-08 - A proxy server that converts JSON request bodies to Protocol Buffers.
* [Kono](https://github.com/starwalkn/kono) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - lightweight extendable API Gateway in Go - parallel fan-out, flexible aggregation, and zero configuration magic.
* [Moxy](https://github.com/sinhashubham95/moxy) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2022-05-17 - Moxy is a simple mocker and proxy application server, you can create mock endpoints as well as proxy requests in case no mock exists for the endpoint.
* [relay](https://github.com/valtors/relay) ⭐ 12 | 🐛 4 | 🌐 Go | 📅 2026-11-28 - MCP server with 40+ tools for AI agents. File operations, web search, screenshots, multi-agent coordination. Single Go binary.
* [flue](https://github.com/karnstack/flue) ⭐ 11 | 🐛 23 | 🌐 TypeScript | 📅 2026-08-26 - Self-hosted daemon that serves terminal sessions to a browser tab. Sessions keep running after the tab is closed.
* [gondola](https://github.com/bmf-san/gondola) ⭐ 11 | 🐛 12 | 🌐 Go | 📅 2026-07-27 - A YAML based golang reverse proxy.
* [Hugo Admin](https://github.com/sun-praise/hugo-admin) ⭐ 7 | 🐛 3 | 🌐 Go | 📅 2026-11-27 - Self-hosted web admin interface for Hugo static sites with a Markdown editor, dev-server control, full-text search, theme management and gRPC-based plugins.
* [riemann-relay](https://github.com/blind-oracle/riemann-relay) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2019-10-29 - Relay to load-balance Riemann events and/or convert them to Carbon.
* [simpleconf](https://github.com/shaunlee/simpleconf) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-09 - Configuration server holding one JSON document, read and written by key path over HTTP and TCP, with optional Raft clustering.
* [consul](https://www.consul.io/) - Consul is a tool for service discovery, monitoring and configuration.
* [Engity's Bifröst](https://bifroest.engity.org/) - Highly customizable SSH server with several ways to authorize a user how to execute its session (local or in containers).
* [nsq](https://nsq.io/) - A realtime distributed messaging platform.

**[⬆ back to top](#contents)**

## Stream Processing

*Libraries and tools for stream processing and reactive programming.*

* [go-streams](https://github.com/reugn/go-streams) ⭐ 2,178 | 🐛 13 | 🌐 Go | 📅 2026-01-14 - Go stream processing library.
* [ro](https://github.com/samber/ro) ⭐ 696 | 🐛 167 | 🌐 Go | 📅 2026-12-01 - Reactive Programming: declarative and composable API for event-driven applications.
* [go-etl](https://github.com/Breeze0806/go-etl) ⭐ 193 | 🐛 1 | 🌐 Go | 📅 2026-06-09 - A lightweight toolkit for data source extraction, transformation, and loading (ETL).
* [gostream](https://github.com/mariomac/gostream) ⭐ 174 | 🐛 4 | 🌐 Go | 📅 2026-10-26 - Type-safe stream processing library inspired by the Java Streams API.
* [machine](https://github.com/whitaker-io/machine) ⭐ 168 | 🐛 15 | 🌐 Go | 📅 2026-11-11 - Go library for writing and generating stream workers with built in metrics and traceability.
* [stream](https://github.com/youthlin/stream) ⭐ 92 | 🐛 1 | 🌐 Go | 📅 2024-02-08 - Go Stream, like Java 8 Stream: Filter/Map/FlatMap/Peek/Sorted/ForEach/Reduce...
* [goio](https://github.com/primetalk/goio) ⭐ 90 | 🐛 10 | 🌐 Go | 📅 2026-11-27 - An implementation of IO, Stream, Fiber for Golang, inspired by awesome Scala libraries cats and fs2.
* [StreamSQL](https://github.com/rulego/streamsql) ⭐ 66 | 🐛 0 | 🌐 Go | 📅 2026-09-29 - A lightweight streaming SQL engine for real-time data processing.
* [signals](https://github.com/coregx/signals) ⭐ 22 | 🐛 0 | 🌐 Go | 📅 2026-11-11 - Type-safe reactive state management inspired by Angular Signals with computed values, effects, and dependency tracking.
* [nibbler](https://github.com/naughtygopher/nibbler) ⭐ 17 | 🐛 0 | 🌐 Go | 📅 2026-11-07 - A lightweight package for micro batch processing.

**[⬆ back to top](#contents)**

## Template Engines

*Libraries and tools for templating and lexing.*

* [templ](https://github.com/a-h/templ) ⭐ 10,620 | 🐛 42 | 🌐 Go | 📅 2026-12-01 - A HTML templating language that has great developer tooling.
* [quicktemplate](https://github.com/valyala/quicktemplate) ⭐ 3,325 | 🐛 44 | 🌐 Go | 📅 2026-10-20 - Fast, powerful, yet easy to use template engine. Converts templates into Go code and then compiles it.
* [pongo2](https://github.com/flosch/pongo2) ⭐ 3,085 | 🐛 77 | 🌐 Go | 📅 2026-05-02 - Django-like template-engine for Go.
* [maroto](https://github.com/johnfercher/maroto) ⭐ 2,788 | 🐛 79 | 🌐 Go | 📅 2026-10-22 - A maroto way to create PDFs. Maroto is inspired in Bootstrap and uses gofpdf. Fast and simple.
* [jet](https://github.com/CloudyKit/jet) ⭐ 1,410 | 🐛 23 | 🌐 Go | 📅 2026-09-24 - Jet template engine.
* [fasttemplate](https://github.com/valyala/fasttemplate) ⭐ 919 | 🐛 14 | 🌐 Go | 📅 2023-08-28 - Simple and fast template engine. Substitutes template placeholders up to 10x faster than [text/template](https://golang.org/pkg/text/template/).
* [Razor](https://github.com/sipin/gorazor) ⭐ 884 | 🐛 1 | 🌐 Go | 📅 2026-09-07 - Razor view engine for Golang.
* [ego](https://github.com/benbjohnson/ego) ⭐ 589 | 🐛 10 | 🌐 Go | 📅 2023-03-15 - Lightweight templating language that lets you write templates in Go. Templates are translated into Go and compiled.
* [goview](https://github.com/foolin/goview) ⭐ 464 | 🐛 15 | 🌐 Go | 📅 2025-08-10 - Goview is a lightweight, minimalist and idiomatic template library based on golang html/template for building Go web application.
* [liquid](https://github.com/osteele/liquid) ⭐ 361 | 🐛 9 | 🌐 Go | 📅 2026-08-17 - Go implementation of Shopify Liquid templates.
* [sprout](https://github.com/go-sprout/sprout) ⭐ 232 | 🐛 6 | 🌐 Go | 📅 2026-11-16 - Useful template functions for Go templates.
* [Soy](https://github.com/robfig/soy) ⭐ 176 | 🐛 6 | 🌐 Go | 📅 2024-03-19 - Closure templates (aka Soy templates) for Go, following the [official spec](https://developers.google.com/closure/templates/).
* [bagme](https://github.com/boxesandglue/bagme) ⭐ 116 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - HTML/CSS to PDF rendering with TeX-quality typesetting in pure Go.
* [gox](https://github.com/doors-dev/gox) ⭐ 66 | 🐛 0 | 🌐 Go | 📅 2026-11-14 - HTML templates as first-class Go expressions, with seamless editor support.
* [got](https://github.com/goradd/got) ⭐ 38 | 🐛 2 | 🌐 Go | 📅 2026-01-29 - A Go code generator inspired by Hero and Fasttemplate. Has include files, custom tag definitions, injected Go code, language translation, and more.
* [tbd](https://github.com/lucasepe/tbd) ⭐ 26 | 🐛 0 | 🌐 Go | 📅 2021-08-29 - A really simple way to create text templates with placeholders - exposes extra builtin Git repo metadata.
* [go-partial](https://github.com/donseba/go-partial) ⭐ 24 | 🐛 0 | 🌐 Go | 📅 2026-11-01 - Render full pages or targeted partials from one html/template tree, for htmx, Turbo and Unpoly.
* [liquidgo](https://github.com/Notifuse/liquidgo) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2026-11-20 - Full Go implementation of Shopify's Liquid template engine.
* [templator](https://github.com/alesr/templator) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2026-11-05 - A type-safe HTML template rendering engine for Go.
* [gomponents](https://www.gomponents.com) - HTML 5 components in pure Go, that look something like this: `func(name string) g.Node { return Div(Class("headline"), g.Textf("Hi %v!", name)) }`.
* [htmgo](https://htmgo.dev) - build simple and scalable systems with go + htmx

**[⬆ back to top](#contents)**

## Testing

*Libraries for testing codebases and generating test data.*

### Testing Frameworks

* [Testify](https://github.com/stretchr/testify) ⭐ 26,272 | 🐛 415 | 🌐 Go | 📅 2026-11-20 - Sacred extension to the standard go testing package.
* [keploy](https://github.com/keploy/keploy) ⭐ 20,067 | 🐛 830 | 🌐 Go | 📅 2026-12-02 - Generate Testcase and Data Mocks from API calls automatically.
* [GoConvey](https://github.com/smartystreets/goconvey/) ⭐ 8,395 | 🐛 169 | 🌐 Go | 📅 2024-07-30 - BDD-style framework with web UI and live reload.
* [testcontainers-go](https://github.com/testcontainers/testcontainers-go) ⭐ 5,040 | 🐛 203 | 🌐 Go | 📅 2026-12-02 - A Go package that makes it simple to create and clean up container-based dependencies for automated integration/smoke tests. The clean, easy-to-use API enables developers to programmatically define containers that should be run as part of a test and clean up those resources when the test is done.
* [go-cmp](https://github.com/google/go-cmp) ⭐ 4,686 | 🐛 66 | 🌐 Go | 📅 2026-11-13 - Package for comparing Go values in tests.
* [httpexpect](https://github.com/gavv/httpexpect) ⭐ 2,724 | 🐛 26 | 🌐 Go | 📅 2025-11-20 - Concise, declarative, and easy to use end-to-end HTTP and REST API testing.
* [godog](https://github.com/cucumber/godog) ⭐ 2,693 | 🐛 95 | 🌐 Go | 📅 2026-11-28 - Cucumber BDD framework for Go.
* [is](https://github.com/matryer/is) ⭐ 1,981 | 🐛 10 | 🌐 Go | 📅 2024-02-08 - Professional lightweight testing mini-framework for Go.
* [gnomock](https://github.com/orlangure/gnomock) ⭐ 1,486 | 🐛 39 | 🌐 Go | 📅 2026-04-13 - integration testing with real dependencies (database, cache, even Kubernetes or AWS) running in Docker, without mocks.
* [go-vcr](https://github.com/dnaeon/go-vcr) ⭐ 1,400 | 🐛 9 | 🌐 Go | 📅 2026-11-13 - Record and replay your HTTP interactions for fast, deterministic and accurate tests.
* [embedded-postgres](https://github.com/fergusstrange/embedded-postgres) ⭐ 1,262 | 🐛 2 | 🌐 Go | 📅 2026-11-24 - Run a real Postgres database locally on Linux, OSX or Windows as part of another Go application or test.
* [tparse](https://github.com/mfridman/tparse) ⭐ 1,262 | 🐛 23 | 🌐 Go | 📅 2026-11-27 - CLI tool for summarizing go test output. Pipe friendly. Compatible with go test flags.
* [testfixtures](https://github.com/go-testfixtures/testfixtures) ⭐ 1,239 | 🐛 25 | 🌐 Go | 📅 2026-10-21 - A helper for Rails' like test fixtures to test database applications.
* [go-httpbin](https://github.com/mccutchen/go-httpbin) ⭐ 899 | 🐛 13 | 🌐 Go | 📅 2026-10-15 - HTTP testing and debugging tool with various endpoints for client testing.
* [goblin](https://github.com/franela/goblin) ⭐ 884 | 🐛 21 | 🌐 Go | 📅 2022-12-22 - Mocha like testing framework of Go.
* [goc](https://github.com/qiniu/goc) ⭐ 871 | 🐛 100 | 🌐 Go | 📅 2026-05-03 - Goc is a comprehensive coverage testing system for The Go Programming Language.
* [baloo](https://github.com/h2non/baloo) ⭐ 776 | 🐛 9 | 🌐 Go | 📅 2022-08-10 - Expressive and versatile end-to-end HTTP API testing made easy.
* [gotest.tools](https://github.com/gotestyourself/gotest.tools) ⭐ 576 | 🐛 39 | 🌐 Go | 📅 2026-09-14 - A collection of packages to augment the go testing package and support common patterns.
* [go-testdeep](https://github.com/maxatome/go-testdeep) ⭐ 465 | 🐛 3 | 🌐 Go | 📅 2026-09-17 - Extremely flexible golang deep comparison, extends the go testing package.
* [gofight](https://github.com/appleboy/gofight) ⭐ 445 | 🐛 8 | 🌐 Go | 📅 2026-11-03 - API Handler Testing for Golang Router framework.
* [testza](https://github.com/MarvinJWendt/testza) ⭐ 415 | 🐛 9 | 🌐 Go | 📅 2023-08-21 - Full-featured test framework with nice colorized output.
* [cupaloy](https://github.com/bradleyjkemp/cupaloy) ⭐ 333 | 🐛 16 | 🌐 Go | 📅 2023-05-19 - Simple snapshot testing addon for your test framework.
* [arch-go](https://github.com/arch-go/arch-go) ⭐ 286 | 🐛 25 | 🌐 Go | 📅 2026-11-24 - Architecture testing tool for Go projects.
* [frisby](https://github.com/verdverm/frisby) ⭐ 274 | 🐛 12 | 🌐 Go | 📅 2020-03-03 - REST API testing framework.
* [go-snaps](http://github.com/gkampitakis/go-snaps) ⭐ 272 | 🐛 7 | 🌐 Go | 📅 2026-11-23 - Jest-like snapshot testing in Golang.
* [endly](https://github.com/viant/endly) ⭐ 269 | 🐛 4 | 🌐 Go | 📅 2026-11-27 - Declarative end to end functional testing.
* [got](https://github.com/ysmood/got) ⭐ 265 | 🐛 3 | 🌐 Go | 📅 2026-06-28 - An enjoyable golang test framework.
* [go-hit](https://github.com/Eun/go-hit) ⭐ 254 | 🐛 13 | 🌐 Go | 📅 2024-07-08 - Hit is an http integration test framework written in golang.
* [go-carpet](https://github.com/msoap/go-carpet) ⭐ 250 | 🐛 3 | 🌐 Go | 📅 2025-08-22 - Tool for viewing test coverage in terminal.
* [go-test-coverage](https://github.com/vladopajic/go-test-coverage) ⭐ 244 | 🐛 7 | 🌐 Go | 📅 2026-11-30 - Tool that reports coverage of files below set threshold.
* [commander](https://github.com/SimonBaeumer/commander) ⭐ 232 | 🐛 31 | 🌐 Go | 📅 2024-04-02 - Tool for testing cli applications on windows, linux and osx.
* [charlatan](https://github.com/percolate/charlatan) ⚠️ Archived - Tool to generate fake interface implementations for tests.
* [Testo](https://github.com/ozontech/testo) ⭐ 193 | 🐛 5 | 🌐 Go | 📅 2026-10-22 - Plugin-based testing framework with suites, parallel tests, hooks and parametrization. Inspired by Pytest.
* [dbcleaner](https://github.com/khaiql/dbcleaner) ⭐ 163 | 🐛 0 | 🌐 Go | 📅 2021-11-10 - Clean database for testing purpose, inspired by `database_cleaner` in Ruby.
* [jsonassert](https://github.com/kinbiko/jsonassert) ⭐ 145 | 🐛 5 | 🌐 Go | 📅 2026-09-13 - Package for verifying that your JSON payloads are serialized correctly.
* [be](https://github.com/carlmjohnson/be) ⭐ 134 | 🐛 1 | 🌐 Go | 📅 2025-09-26 - The minimalist generic test assertion library.
* [testcase](https://github.com/adamluzsi/testcase) ⭐ 132 | 🐛 0 | 🌐 Go | 📅 2026-11-11 - Idiomatic testing framework for Behavior Driven Development.
* [gocrest](https://github.com/corbym/gocrest) ⭐ 107 | 🐛 2 | 🌐 Go | 📅 2026-09-13 - Composable hamcrest-like matchers for Go assertions.
* [wstest](https://github.com/posener/wstest) ⭐ 102 | 🐛 1 | 🌐 Go | 📅 2020-12-30 - Websocket client for unit-testing a websocket http.Handler.
* [gherkingen](https://github.com/hedhyw/gherkingen) ⭐ 99 | 🐛 6 | 🌐 Go | 📅 2026-11-01 - BDD boilerplate generator and framework.
* [testcerts](https://github.com/madflojo/testcerts) ⭐ 84 | 🐛 3 | 🌐 Go | 📅 2026-11-29 - Dynamically generate self-signed certificates and certificate authorities within your test functions.
* [assert](https://github.com/go-playground/assert) ⭐ 67 | 🐛 2 | 🌐 Go | 📅 2022-09-12 - Basic Assertion Library used along side native go testing, with building blocks for custom assertions.
* [restit](https://github.com/yookoala/restit) ⭐ 54 | 🐛 6 | 🌐 Go | 📅 2026-07-02 - Go micro framework to help writing RESTful API integration test.
* [gospecify](https://github.com/stesla/gospecify) ⭐ 52 | 🐛 1 | 🌐 Go | 📅 2011-10-18 - This provides a BDD syntax for testing your Go code. It should be familiar to anybody who has used libraries such as rspec.
* [dsunit](https://github.com/viant/dsunit) ⭐ 47 | 🐛 0 | 🌐 Go | 📅 2026-10-13 - Datastore testing for SQL, NoSQL, structured files.
* [gomatch](https://github.com/jfilipczyk/gomatch) ⭐ 47 | 🐛 0 | 🌐 Go | 📅 2021-01-15 - library created for testing JSON against patterns.
* [should](https://github.com/Kairum-Labs/should) ⭐ 47 | 🐛 1 | 🌐 Go | 📅 2026-11-06 - Testing library with zero dependencies, detailed struct diffs and human-readable error messages.
* [fixenv](https://github.com/rekby/fixenv) ⭐ 35 | 🐛 2 | 🌐 Go | 📅 2025-10-29 - Fixture manage engine, inspired by pytest fixtures.
* [axiom](https://github.com/Nikita-Filonov/axiom) ⭐ 33 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - Composable Go test framework with fixtures, hooks, retries, metadata, plugins, and parallel execution.
* [Hamcrest](https://github.com/rdrdr/hamcrest) ⭐ 30 | 🐛 2 | 🌐 Go | 📅 2021-01-07 - fluent framework for declarative Matcher objects that, when applied to input values, produce self-describing results.
* [flute](https://github.com/suzuki-shunsuke/flute) ⭐ 23 | 🐛 2 | 🌐 Go | 📅 2026-11-28 - HTTP client testing framework.
* [schema](https://github.com/jgroeneveld/schema) ⭐ 20 | 🐛 0 | 🌐 Go | 📅 2019-10-13 - Quick and easy expression matching for JSON schemas used in requests and responses.
* [dft](https://github.com/abecodes/dft) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2025-01-25 - Lightweight, zero dependency docker containers for testing (or more).
* [gogiven](https://github.com/corbym/gogiven) ⭐ 17 | 🐛 4 | 🌐 Go | 📅 2026-05-03 - YATSPEC-like BDD testing framework for Go.
* [testsql](https://github.com/zhulongcheng/testsql) ⭐ 17 | 🐛 3 | 🌐 Go | 📅 2019-09-26 - Generate test data from SQL files before testing and clear it after finished.
* [biff](https://github.com/fulldump/biff) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2023-01-11 - Bifurcation testing framework, BDD compatible.
* [stop-and-go](https://github.com/elgohr/stop-and-go) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2026-08-20 - Testing helper for concurrency.
* [gosuite](https://github.com/pavlo/gosuite) ⭐ 12 | 🐛 1 | 🌐 Go | 📅 2016-10-18 - Brings lightweight test suites with setup/teardown facilities to `testing` by leveraging Go1.7's Subtests.
* [Tt](https://github.com/vcaesar/tt) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2026-09-12 - Simple and colorful test tools.
* [go-testpredicate](https://github.com/maargenton/go-testpredicate) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-09-21 - Test predicate style assertions library with extensive diagnostics output.
* [go-mutesting](https://github.com/jonbaldie/go-mutesting) ⭐ 6 | 🐛 2 | 🌐 Go | 📅 2026-11-27 - Mutation testing for Go with CI quality gates, coverage-aware MSI, baseline tracking, and git-diff filtering.
* [go-testing](https://github.com/tkrop/go-testing) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Go testing extension, that allows a simple setup of strongly isolated unit, component, and integration test providing advanced mock support extending gomock and gock.
* [trial](https://github.com/jgroeneveld/trial) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2022-10-05 - Quick and easy extendable assertions without introducing much boilerplate.
* [assay](https://github.com/tushariitr-19/assay) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-06-17 - Framework-agnostic evaluation library for testing Go agents and MCP servers with deterministic checks, CI-ready exit codes, and zero-code YAML-based testing.
* [envite](https://github.com/PerimeterX/envite) ⭐ 5 | 🐛 1 | 🌐 Go | 📅 2026-06-07 - Dev and testing environment management framework.
* [go-mysql-test-container](https://github.com/arikama/go-mysql-test-container) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2022-09-30 - Golang MySQL testcontainer to help with MySQL integration testing.
* [prettycov](https://github.com/screwyprof/prettycov) ⭐ 3 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Draws a Go coverage profile as a package tree with a total on every row.
* [coverage](https://github.com/jbunds/coverage) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - A simple Web UI for Go test coverage, and the [go-test-coverage-html-report](https://github.com/marketplace/actions/go-test-coverage-html-report) reusable GitHub Action.
* [httper](https://github.com/gustofarbi/httper) ⭐ 1 | 🐛 1 | 🌐 Go | 📅 2026-06-16 - CLI runner for JetBrains .http files with scripting, assertions, gRPC, and load testing.
* [omg.testingtools](https://github.com/dedalqq/omg.testingtools) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2021-10-14 - The simple library for change a values of private fields for testing.
* [apitest](https://apitest.dev) - Simple and extensible behavioural testing library for REST based services or HTTP handlers that supports mocking external http calls and rendering of sequence diagrams.
* [ginkgo](https://onsi.github.io/ginkgo/) - BDD Testing Framework for Go.
* [gocheck](https://labix.org/gocheck) - More advanced testing framework alternative to gotest.
* [gomega](https://onsi.github.io/gomega/) - Rspec like matcher/assertion library.

### Mock

* [mockery](https://github.com/vektra/mockery) ⭐ 7,186 | 🐛 44 | 🌐 Go | 📅 2026-11-30 - Tool to generate Go interfaces.
* [go-sqlmock](https://github.com/DATA-DOG/go-sqlmock) ⭐ 6,575 | 🐛 54 | 🌐 Go | 📅 2026-07-10 - Mock SQL driver for testing database interactions.
* [gomock](https://github.com/uber-go/mock) ⭐ 3,435 | 🐛 126 | 🌐 Go | 📅 2026-08-25 - Mocking framework for the Go programming language.
* [hoverfly](https://github.com/SpectoLabs/hoverfly) ⭐ 2,533 | 🐛 35 | 🌐 Go | 📅 2026-12-01 - HTTP(S) proxy for recording and simulating REST/SOAP APIs with extensible middleware and easy-to-use CLI.
* [moq](https://github.com/matryer/moq) ⭐ 2,207 | 🐛 34 | 🌐 Go | 📅 2026-10-14 - Utility that generates a struct from any interface. The struct can be used in test code as a mock of the interface.
* [httpmock](https://github.com/jarcoal/httpmock) ⭐ 2,078 | 🐛 6 | 🌐 Go | 📅 2026-11-03 - Easy mocking of HTTP responses from external resources.
* [counterfeiter](https://github.com/maxbrunsfeld/counterfeiter) ⭐ 1,148 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - Tool for generating self-contained mock objects.
* [minimock](https://github.com/gojuno/minimock) ⭐ 752 | 🐛 29 | 🌐 Go | 📅 2026-10-21 - Mock generator for Go interfaces.
* [go-txdb](https://github.com/DATA-DOG/go-txdb) ⭐ 749 | 🐛 2 | 🌐 Go | 📅 2025-03-11 - Single transaction based database driver mainly for testing purposes.
* [pgxmock](https://github.com/pashagolub/pgxmock) ⭐ 600 | 🐛 0 | 🌐 Go | 📅 2026-11-23 - A mock library implementing [pgx - PostgreSQL Driver and Toolkit](https://github.com/jackc/pgx/) ⭐ 14,512 | 🐛 219 | 🌐 Go | 📅 2026-12-02.
* [xgo](https://github.com/xhd2015/xgo) ⭐ 431 | 🐛 69 | 🌐 Go | 📅 2026-08-31 - A general pureposed function mocking library.
* [govcr](https://github.com/seborama/govcr) ⭐ 200 | 🐛 1 | 🌐 Go | 📅 2026-04-25 - HTTP mock for Golang: record and replay HTTP interactions for offline testing.
* [go-localstack](https://github.com/elgohr/go-localstack) ⭐ 88 | 🐛 3 | 🌐 Go | 📅 2026-11-14 - Tool for using localstack in AWS testing.
* [timex](https://github.com/cabify/timex) ⭐ 72 | 🐛 1 | 🌐 Go | 📅 2020-08-03 - A test-friendly replacement for the native `time` package.
* [fabricator](https://github.com/Goldziher/fabricator) ⭐ 30 | 🐛 0 | 🌐 Go | 📅 2026-11-03 - Type-safe factories for generating mock and fake data in Go, inspired by factory\_boy and interface-forge.
* [mockhttp](https://github.com/tv42/mockhttp) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2014-10-29 - Mock object for Go http.ResponseWriter.
* [mooncake](https://github.com/GuilhermeCaruso/mooncake) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2022-09-18 - A simple way to generate mocks for multiple purposes.
* [auth0-mock](https://github.com/sergiught/auth0-mock) ⭐ 9 | 🐛 12 | 🌐 Go | 📅 2026-12-02 - Mock Auth0 server for tests and local development, with signed JWTs, OIDC login flows and the Management API.
* [mockfs](https://github.com/balinomad/go-mockfs) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-11-09 - Mock filesystem for Go testing with error injection and latency simulation, built on `testing/fstest.MapFS`.
* [gomock](https://github.com/vibridi/gomock) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-04-23 - CLI tool to generate typed and framework-agnostic interface mocks, with support for generics.
* [gomocker](https://github.com/zhongjie-cai/gomocker) ⭐ 1 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - A live mocker library for functions and methods in Golang for unit testing with fluent syntax, no code-gen needed.
* [wsmock](https://github.com/sing198/wsmock) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-09-01 - Expressive, zero-boilerplate WebSocket mock server for testing with fault injection and assertions.
* [genmock](https://gitlab.com/so_literate/genmock) - Go mocking system with code generator for building calls of the interface methods.
* [moxie](https://lesiw.io/moxie) - Generate mock methods on embedded structs.

### Fuzzing and delta-debugging/reducing/shrinking

* [go-fuzz](https://github.com/dvyukov/go-fuzz) ⭐ 4,842 | 🐛 58 | 🌐 Go | 📅 2024-09-24 - Randomized testing system.
* [Tavor](https://github.com/zimmski/tavor) ⭐ 248 | 🐛 53 | 🌐 Go | 📅 2018-10-31 - Generic fuzzing and delta-debugging framework.

### Selenium and browser control tools

* [chromedp](https://github.com/knq/chromedp) ⭐ 13,391 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - a way to drive/test Chrome, Safari, Edge, Android Webviews, and other browsers supporting the Chrome Debugging Protocol.
* [rod](https://github.com/go-rod/rod) ⭐ 7,160 | 🐛 217 | 🌐 Go | 📅 2026-08-11 - A Devtools driver to make web automation and scraping easy.
* [playwright-go](https://github.com/mxschmitt/playwright-go) ⭐ 3,550 | 🐛 6 | 🌐 Go | 📅 2026-11-05 - browser automation library to control Chromium, Firefox and WebKit with a single API.
* [cdp](https://github.com/mafredri/cdp) ⭐ 793 | 🐛 14 | 🌐 Go | 📅 2025-12-07 - Type-safe bindings for the Chrome Debugging Protocol that can be used with browsers or other debug targets that implement it.
* [selenosis](https://github.com/alcounit/selenosis) ⭐ 99 | 🐛 0 | 🌐 Go | 📅 2026-11-11 - Stateless Kubernetes-native hub that routes Selenium, Playwright, and MCP sessions to on-demand browser pods via custom resources.
* [bonk](https://github.com/joakimcarlsson/bonk) ⭐ 15 | 🐛 3 | 🌐 Go | 📅 2026-11-19 - Fast, stealth-first browser automation library using Chrome DevTools Protocol over WebSocket with no external dependencies.

### Fail injection

* [failpoint](https://github.com/pingcap/failpoint) ⭐ 898 | 🐛 13 | 🌐 Go | 📅 2026-11-16 - An implementation of [failpoints](https://www.freebsd.org/cgi/man.cgi?query=fail) for Golang.

**[⬆ back to top](#contents)**

## Text Processing

*Libraries for parsing and manipulating texts.*

See also [Natural Language Processing](#natural-language-processing) and [Text Analysis](#text-analysis).

### Formatters

* [go-humanize](https://github.com/dustin/go-humanize) ⭐ 4,861 | 🐛 33 | 🌐 Go | 📅 2026-11-30 - Formatters for time, numbers, and memory size to human readable format.
* [sq](https://github.com/neilotoole/sq) ⭐ 2,576 | 🐛 115 | 🌐 Go | 📅 2026-12-02 - Convert data from SQL databases or document formats like CSV or Excel into formats such as JSON, Excel, CSV, HTML, Markdown, XML, and YAML.
* [bytes](https://github.com/labstack/gommon/tree/master/bytes) ⭐ 597 | 🐛 21 | 🌐 Go | 📅 2026-07-23 - Formats and parses numeric byte values (10K, 2M, 3G, etc.).
* [gotabulate](https://github.com/bndr/gotabulate) ⭐ 336 | 🐛 5 | 🌐 Go | 📅 2021-02-09 - Easily pretty-print your tabular data with Go.
* [go-fixedwidth](https://github.com/ianlopshire/go-fixedwidth) ⭐ 87 | 🐛 10 | 🌐 Go | 📅 2024-02-08 - Fixed-width text formatting (encoder/decoder with reflection).
* [address](https://github.com/bojanz/address) ⭐ 86 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - Handles address representation, validation and formatting.
* [align](https://github.com/Guitarbum722/align) ⭐ 84 | 🐛 0 | 🌐 Go | 📅 2021-09-12 - A general purpose application that aligns text.
* [textwrap](https://github.com/isbm/textwrap) ⭐ 7 | 🐛 1 | 🌐 Go | 📅 2019-08-03 - Wraps text at end of lines. Implementation of `textwrap` module from Python.

### Markup Languages

* [blackfriday](https://github.com/russross/blackfriday) ⭐ 5,598 | 🐛 227 | 🌐 Go | 📅 2024-01-29 - Markdown processor in Go.
* [goldmark](https://github.com/yuin/goldmark) ⭐ 5,121 | 🐛 9 | 🌐 Go | 📅 2026-11-19 - A Markdown parser written in Go. Easy to extend, standard (CommonMark) compliant, well structured.
* [toml](https://github.com/BurntSushi/toml) ⭐ 5,039 | 🐛 31 | 🌐 Go | 📅 2026-08-18 - TOML configuration format (encoder/decoder with reflection).
* [html-to-markdown](https://github.com/JohannesKaufmann/html-to-markdown) ⭐ 3,851 | 🐛 30 | 🌐 Go | 📅 2026-08-03 - Convert HTML to Markdown. Even works with entire websites and can be extended through rules.
* [go-toml](https://github.com/pelletier/go-toml) ⭐ 2,008 | 🐛 53 | 🌐 Go | 📅 2026-08-03 - Go library for the TOML format with query support and handy cli tools.
* [htmlquery](https://github.com/antchfx/htmlquery) ⭐ 783 | 🐛 6 | 🌐 Go | 📅 2026-11-07 - An XPath query package for HTML, lets you extract data or evaluate from HTML documents by an XPath expression.
* [mxj](https://github.com/clbanning/mxj) ⭐ 627 | 🐛 3 | 🌐 Go | 📅 2025-08-10 - Encode / decode XML as JSON or map\[string]interface{}; extract values with dot-notation paths and wildcards. Replaces x2j and j2x packages.
* [goq](https://github.com/andrewstuart/goq) ⭐ 270 | 🐛 3 | 🌐 Go | 📅 2021-09-02 - Declarative unmarshalling of HTML using struct tags with jQuery syntax (uses GoQuery).
* [markdown](https://github.com/nao1215/markdown) ⭐ 146 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Markdown builder that generates GitHub Flavored Markdown and mermaid diagrams through method chaining.
* [bafi](https://github.com/mmalcek/bafi) ⭐ 118 | 🐛 6 | 🌐 Go | 📅 2026-11-30 - Universal JSON, BSON, YAML, XML translator to ANY format using templates.
* [picoloom](https://github.com/alnah/picoloom) ⭐ 85 | 🐛 0 | 🌐 Go | 📅 2026-11-02 - Markdown-to-PDF converter with CLI and Go library APIs.
* [mdsmith](https://github.com/jeduden/mdsmith) ⭐ 22 | 🐛 20 | 🌐 Go | 📅 2026-10-30 - fast, auto-fixing Markdown linter and formatter. Checks style, readability, structure, and cross-file integrity.
* [go-output-format](https://github.com/drewstinnett/go-output-format) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2024-02-24 - Output go structures into multiple formats (YAML/JSON/etc) in your command line app.
* [bbConvert](https://github.com/CalebQ42/bbConvert) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2024-12-27 - Converts bbCode to HTML that allows you to add support for custom bbCode tags.
* [htmlyaml](https://github.com/nikolaydubina/htmlyaml) ⚠️ Archived - Rich rendering of YAML as HTML in Go.
* [htree](https://github.com/bobg/htree) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2025-12-08 - Traverse, navigate, filter, and otherwise process trees of [html.Node](https://pkg.go.dev/golang.org/x/net/html#Node) objects.

### Parsers/Encoders/Decoders

* [sh](https://github.com/mvdan/sh) ⭐ 9,237 | 🐛 46 | 🌐 Go | 📅 2026-12-02 - Shell parser and formatter.
* [gofeed](https://github.com/mmcdole/gofeed) ⭐ 2,889 | 🐛 33 | 🌐 Go | 📅 2026-11-23 - Parse RSS and Atom feeds in Go.
* [go-querystring](https://github.com/google/go-querystring) ⭐ 2,145 | 🐛 31 | 🌐 Go | 📅 2026-10-28 - Go library for encoding structs into URL query parameters.
* [godump (goforj)](https://github.com/goforj/godump) ⭐ 1,765 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Pretty-print Go structs with Laravel/Symfony-style dumps, full type info, colorized CLI output, cycle detection, and private field access.
* [when](https://github.com/olebedev/when) ⭐ 1,466 | 🐛 22 | 🌐 Go | 📅 2026-11-02 - Natural EN and RU language date/time parser with pluggable rules.
* [commonregex](https://github.com/mingrammer/commonregex) ⭐ 892 | 🐛 2 | 🌐 Go | 📅 2019-11-12 - A collection of common regular expressions for Go.
* [gographviz](https://github.com/awalterschulze/gographviz) ⚠️ Archived - Parses the Graphviz DOT language.
* [go-nmea](https://github.com/adrianmo/go-nmea) ⭐ 268 | 🐛 3 | 🌐 Go | 📅 2026-08-22 - NMEA parser library for the Go language.
* [godump](https://github.com/yassinebenaid/godump) ⭐ 224 | 🐛 6 | 🌐 Go | 📅 2025-11-10 - Pretty print any GO variable with ease, an alternative to Go's `fmt.Printf("%#v")`.
* [editorconfig-core-go](https://github.com/editorconfig/editorconfig-core-go) ⭐ 159 | 🐛 8 | 🌐 Go | 📅 2026-11-16 - Editorconfig file parser and manipulator for Go.
* [tokenizer](https://github.com/bzick/tokenizer) ⭐ 143 | 🐛 10 | 🌐 Go | 📅 2026-10-23 - Parse any string, slice or infinite buffer to any tokens.
* [go-vcard](https://github.com/emersion/go-vcard) ⭐ 129 | 🐛 6 | 🌐 Go | 📅 2026-08-18 - Parse and format vCard.
* [did](https://github.com/ockam-network/did) ⭐ 94 | 🐛 7 | 🌐 Go | 📅 2023-01-03 - DID (Decentralized Identifiers) Parser and Stringer in Go.
* [vdf](https://github.com/andygrunwald/vdf) ⭐ 67 | 🐛 11 | 🌐 Go | 📅 2026-11-17 - A Lexer and Parser for Valves Data Format (known as vdf) written in Go.
* [allot](https://github.com/sbstjn/allot) ⭐ 60 | 🐛 3 | 🌐 Go | 📅 2022-01-31 - Placeholder and wildcard text parsing for CLI tools and bots.
* [normalize](https://github.com/avito-tech/normalize) ⭐ 53 | 🐛 0 | 🌐 Go | 📅 2021-04-01 - Sanitize, normalize and compare fuzzy text.
* [gonameparts](https://github.com/polera/gonameparts) ⭐ 42 | 🐛 1 | 🌐 Go | 📅 2024-10-04 - Parses human names into individual name parts.
* [go-fasttld](https://github.com/elliotwutingfeng/go-fasttld) ⭐ 41 | 🐛 3 | 🌐 Go | 📅 2026-11-17 - High performance effective top level domains (eTLD) extraction module.
* [xj2go](https://github.com/stackerzzq/xj2go) ⭐ 36 | 🐛 0 | 🌐 Go | 📅 2021-10-12 - Convert xml or json to go struct.
* [codetree](https://github.com/aerogo/codetree) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2019-10-26 - Parses indented code (python, pixy, scarlet, etc.) and returns a tree structure.
* [doi](https://github.com/hscells/doi) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2017-08-21 - Document object identifier (doi) parser in Go.
* [parseargs-go](https://github.com/nproc/parseargs-go) ⭐ 11 | 🐛 1 | 🌐 Go | 📅 2026-11-20 - string argument parser that understands quotes and backslashes.
* [prattle](https://github.com/askeladdk/prattle) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2025-10-19 - Scan and parse LL(1) grammars simply and efficiently.
* [ltsv](https://github.com/Wing924/ltsv) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2024-09-27 - High performance [LTSV (Labeled Tab Separated Value)](http://ltsv.org/) reader for Go.

### Regular Expressions

* [coregex](https://github.com/coregx/coregex) ⭐ 321 | 🐛 17 | 🌐 Go | 📅 2026-11-11 - Production regex engine with Rust regex-crate architecture: multi-engine DFA/NFA, SIMD prefilters, drop-in stdlib replacement.
* [rex](https://github.com/hedhyw/rex) ⭐ 213 | 🐛 1 | 🌐 Go | 📅 2026-11-01 - Regular expressions builder.
* [regroup](https://github.com/oriser/regroup) ⭐ 151 | 🐛 1 | 🌐 Go | 📅 2024-10-08 - Match regex expression named groups into go struct using struct tags and automatic parsing.
* [go-wildcard](https://github.com/IGLOU-EU/go-wildcard) ⚠️ Archived - Simple and lightweight wildcard pattern matching.
* [goregen](https://github.com/zach-klippenstein/goregen) ⭐ 92 | 🐛 5 | 🌐 Go | 📅 2022-05-18 - Library for generating random strings from regular expressions.
* [genex](https://github.com/alixaxel/genex) ⭐ 77 | 🐛 0 | 🌐 Go | 📅 2020-01-05 - Count and expand Regular Expressions into all matching Strings.

### Sanitation

* [bluemonday](https://github.com/microcosm-cc/bluemonday) ⭐ 3,734 | 🐛 39 | 🌐 Go | 📅 2025-04-04 - HTML Sanitizer.
* [gofuckyourself](https://github.com/JoshuaDoes/gofuckyourself) ⭐ 71 | 🐛 1 | 🌐 Go | 📅 2025-06-01 - A sanitization-based swear filter for Go.

### Scrapers

* [colly](https://github.com/asciimoo/colly) ⭐ 25,615 | 🐛 195 | 🌐 Go | 📅 2026-12-01 - Fast and Elegant Scraping Framework for Gophers.
* [GoQuery](https://github.com/PuerkitoBio/goquery) ⭐ 14,998 | 🐛 9 | 🌐 Go | 📅 2026-11-30 - GoQuery brings a syntax and a set of features similar to jQuery to the Go language.
* [xurls](https://github.com/mvdan/xurls) ⭐ 1,263 | 🐛 2 | 🌐 Go | 📅 2026-11-24 - Extract urls from text.
* [dataflowkit](https://github.com/slotix/dataflowkit) ⭐ 715 | 🐛 4 | 🌐 Go | 📅 2023-03-07 - Web scraping Framework to turn websites into structured data.
* [pagser](https://github.com/foolin/pagser) ⭐ 112 | 🐛 8 | 🌐 Go | 📅 2023-10-15 - Pagser is a simple, extensible, configurable parse and deserialize html page to struct based on goquery and struct tags for golang crawler.
* [doc-scraper](https://github.com/Sriram-PR/doc-scraper) ⭐ 111 | 🐛 37 | 🌐 Go | 📅 2026-11-27 - Web crawler that converts documentation sites to clean Markdown and JSONL for LLM ingestion (RAG, training data).
* [Tagify](https://github.com/zoomio/tagify) ⭐ 39 | 🐛 2 | 🌐 HTML | 📅 2024-07-18 - Produces a set of tags from given source.
* [go-recipe](https://github.com/kkyr/go-recipe) ⭐ 33 | 🐛 0 | 🌐 Go | 📅 2023-03-16 - A package for scraping recipes from websites.
* [walker](https://github.com/cyucelen/walker) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2023-02-17 - Seamlessly fetch paginated data from any source. Simple and high performance API scraping included.
* [go-sitemap-parser](https://github.com/aafeher/go-sitemap-parser) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - Go language library for parsing Sitemaps.

### RSS

* [podcast](https://github.com/eduncan911/podcast) ⭐ 140 | 🐛 7 | 🌐 Go | 📅 2020-11-04 - iTunes Compliant and RSS 2.0 Podcast Generator in Golang

### Utility/Miscellaneous

* [lancet](https://github.com/duke-git/lancet) ⭐ 5,301 | 🐛 11 | 🌐 Go | 📅 2026-12-01 - A comprehensive, Lodash-like utility library for Go
* [w2vgrep](https://github.com/arunsupe/semantic-grep) ⭐ 1,328 | 🐛 0 | 🌐 Go | 📅 2024-08-19 - A semantic grep tool using word embeddings to find semantically similar matches. For example, searching for "death" will find "dead", "killing", "murder".
* [go-runewidth](https://github.com/mattn/go-runewidth) ⭐ 729 | 🐛 4 | 🌐 Go | 📅 2026-11-17 - Functions to get fixed width of the character or string.
* [radix](https://github.com/yourbasic/radix) ⭐ 195 | 🐛 0 | 🌐 Go | 📅 2018-03-08 - Fast string sorting algorithm.
* [petrovich](https://github.com/striker2000/petrovich) ⭐ 51 | 🐛 0 | 🌐 Go | 📅 2023-11-29 - Petrovich is the library which inflects Russian names to given grammatical case.
* [ahocorasick](https://github.com/coregx/ahocorasick) ⭐ 34 | 🐛 0 | 🌐 Go | 📅 2026-09-06 - High-performance Aho-Corasick multi-pattern string matching with DFA compilation and SIMD prefilter, up to 7 GB/s throughput (part of [coregx](https://github.com/coregx) ecosystem).
* [kace](https://github.com/codemodus/kace) ⭐ 22 | 🐛 1 | 🌐 Go | 📅 2018-08-26 - Common case conversions covering common initialisms.
* [TySug](https://github.com/Dynom/TySug) ⭐ 20 | 🐛 3 | 🌐 Go | 📅 2026-10-20 - Alternative suggestions with respect to keyboard layouts.
* [uniwidth](https://github.com/unilibs/uniwidth) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-08-25 - High-performance Unicode character width calculation with SWAR optimization, O(1) lookup tables, and ZWJ emoji support.

**[⬆ back to top](#contents)**

## Third-party APIs

*Libraries for accessing third party APIs.*

* [github](https://github.com/google/go-github) ⭐ 11,352 | 🐛 31 | 🌐 Go | 📅 2026-12-01 - Go library for accessing the GitHub REST API v3.
* [go-openai](https://github.com/sashabaranov/go-openai) ⭐ 10,813 | 🐛 228 | 🌐 Go | 📅 2026-11-23 - OpenAI ChatGPT, DALL·E, Whisper API library for Go.
* [discordgo](https://github.com/bwmarrin/discordgo) ⭐ 5,999 | 🐛 234 | 🌐 Go | 📅 2026-02-14 - Go bindings for the Discord Chat API.
* [slack](https://github.com/slack-go/slack) ⭐ 4,977 | 🐛 29 | 🌐 Go | 📅 2026-12-02 - Slack API in Go.
* [google-cloud](https://github.com/GoogleCloudPlatform/gcloud-golang) ⭐ 4,559 | 🐛 439 | 🌐 Go | 📅 2026-12-02 - Google Cloud APIs Go Client Library.
* [google](https://github.com/google/google-api-go-client) ⭐ 4,499 | 🐛 25 | 🌐 Go | 📅 2026-12-02 - Auto-generated Google APIs for Go.
* [aws-sdk-go](https://github.com/aws/aws-sdk-go-v2) ⭐ 3,693 | 🐛 157 | 🌐 Go | 📅 2026-12-01 - The official AWS SDK for the Go programming language.
* [minio-go](https://github.com/minio/minio-go) ⭐ 3,023 | 🐛 30 | 🌐 Go | 📅 2026-12-01 - Minio Go Library for Amazon S3 compatible cloud storage.
* [stripe](https://github.com/stripe/stripe-go) ⭐ 2,657 | 🐛 16 | 🌐 Go | 📅 2026-12-02 - Go client for the Stripe API.
* [go-jira](https://github.com/andygrunwald/go-jira) ⭐ 1,619 | 🐛 207 | 🌐 Go | 📅 2026-11-18 - Go client library for [Atlassian JIRA](https://www.atlassian.com/software/jira)
* [facebook](https://github.com/huandu/facebook) ⭐ 1,493 | 🐛 0 | 🌐 Go | 📅 2026-08-21 - Go Library that supports the Facebook Graph API.
* [githubql](https://github.com/shurcooL/githubql) ⭐ 1,205 | 🐛 42 | 🌐 Go | 📅 2026-02-09 - Go library for accessing the GitHub GraphQL API v4.
* [anaconda](https://github.com/ChimeraCoder/anaconda) ⭐ 1,135 | 🐛 69 | 🌐 Go | 📅 2024-01-28 - Go client library for the Twitter 1.1 API.
* [webhooks](https://github.com/go-playground/webhooks) ⭐ 1,028 | 🐛 35 | 🌐 Go | 📅 2024-08-06 - Webhook receiver for GitHub and Bitbucket.
* [libopenapi](https://github.com/pb33f/libopenapi) ⭐ 891 | 🐛 15 | 🌐 Go | 📅 2026-11-30 - Parse, validate, and work with OpenAPI, Swagger, Overlays, and Arazzo specifications.
* [paypal](https://github.com/logpacker/PayPal-Go-SDK) ⭐ 778 | 🐛 3 | 🌐 Go | 📅 2026-10-30 - Wrapper for PayPal payment API.
* [geo-golang](https://github.com/codingsince1985/geo-golang) ⭐ 551 | 🐛 7 | 🌐 Go | 📅 2026-04-23 - Go Library to access [Google Maps](https://developers.google.com/maps/documentation/geocoding/intro), [MapQuest](https://developer.mapquest.com/documentation/api/geocoding/), [Nominatim](https://nominatim.org/release-docs/latest/api/Overview/), [OpenCage](https://opencagedata.com/api), [Bing](https://msdn.microsoft.com/en-us/library/ff701715.aspx), [Mapbox](https://www.mapbox.com/developers/api/geocoding/), and [OpenStreetMap](https://wiki.openstreetmap.org/wiki/Nominatim) geocoding / reverse geocoding APIs.
* [lark](https://github.com/chyroc/lark) ⭐ 476 | 🐛 20 | 🌐 Go | 📅 2026-03-01 - [Feishu](https://open.feishu.cn/)/[Lark](https://open.larksuite.com/) Open API Go SDK, Support ALL Open API and Event Callback.
* [openaigo](https://github.com/otiai10/openaigo) ⚠️ Archived - OpenAI GPT3/GPT3.5 ChatGPT API client library for Go.
* [openapi](https://github.com/speakeasy-api/openapi) ⭐ 280 | 🐛 3 | 🌐 Go | 📅 2026-11-30 - Parse, validate, and manipulate OpenAPI, Swagger, Arazzo, and OpenAPI Overlay documents.
* [ethrpc](https://github.com/onrik/ethrpc) ⭐ 271 | 🐛 13 | 🌐 Go | 📅 2024-01-05 - Go bindings for Ethereum JSON RPC API.
* [go-lark](https://github.com/go-lark/lark) ⭐ 248 | 🐛 5 | 🌐 Go | 📅 2026-05-14 - An easy-to-use unofficial SDK for [Feishu](https://open.feishu.cn/) and [Lark](https://open.larksuite.com/) Open Platform.
* [Trello](https://github.com/adlio/trello) ⭐ 228 | 🐛 15 | 🌐 Go | 📅 2026-10-24 - Go wrapper for the Trello API.
* [go-atlassian](https://github.com/ctreminiom/go-atlassian) ⭐ 218 | 🐛 19 | 🌐 Go | 📅 2026-11-30 - Go library for accessing the [Atlassian Cloud](https://www.atlassian.com/enterprise/cloud) services (Jira, Jira Service Management, Jira Agile, Confluence, Admin Cloud)
* [simples3](https://github.com/rhnvrm/simples3) ⭐ 216 | 🐛 14 | 🌐 Go | 📅 2026-10-22 - Simple no frills AWS S3 Library using REST with V4 Signing written in Go.
* [go-marathon](https://github.com/gambol99/go-marathon) ⭐ 198 | 🐛 26 | 🌐 Go | 📅 2020-10-01 - Go library for interacting with Mesosphere's Marathon PAAS.
* [gosip](https://github.com/koltyakov/gosip) ⭐ 171 | 🐛 17 | 🌐 Go | 📅 2026-03-17 - Client library for SharePoint.
* [golang-tmdb](https://github.com/cyruzin/golang-tmdb) ⭐ 170 | 🐛 1 | 🌐 Go | 📅 2026-10-22 - Golang wrapper for The Movie Database API v3.
* [wit-go](https://github.com/wit-ai/wit-go) ⭐ 170 | 🐛 0 | 🌐 Go | 📅 2025-09-08 - Go client for wit.ai HTTP API.
* [pushover](https://github.com/gregdel/pushover) ⭐ 157 | 🐛 1 | 🌐 Go | 📅 2025-09-22 - Go wrapper for the Pushover API.
* [go-trending](https://github.com/andygrunwald/go-trending) ⭐ 146 | 🐛 3 | 🌐 Go | 📅 2026-10-16 - Go library for accessing [trending repositories](https://github.com/trending) and [developers](https://github.com/trending/developers) at Github.
* [Medium](https://github.com/Medium/medium-sdk-go) ⭐ 142 | 🐛 6 | 🌐 Go | 📅 2018-10-26 - Golang SDK for Medium's OAuth2 API.
* [gostorm](https://github.com/jsgilmore/gostorm) ⭐ 129 | 🐛 4 | 🌐 Go | 📅 2017-10-09 - GoStorm is a Go library that implements the communications protocol required to write Storm spouts and Bolts in Go that communicate with the Storm shells.
* [spec](https://github.com/oaswrap/spec) ⭐ 123 | 🐛 2 | 🌐 Go | 📅 2026-11-23 - Lightweight OpenAPI 3.x builder supporting static generation and popular frameworks like chi, echo, gin, fiber, mux and more.
* [disgo](https://github.com/switchupcb/disgo) ⭐ 116 | 🐛 4 | 🌐 Go | 📅 2025-03-14 - Go API Wrapper for the Discord API.
* [hipchat (xmpp)](https://github.com/daneharrigan/hipchat) ⭐ 111 | 🐛 1 | 🌐 Go | 📅 2017-06-12 - A golang package to communicate with HipChat over XMPP.
* [go-gerrit](https://github.com/andygrunwald/go-gerrit) ⭐ 106 | 🐛 30 | 🌐 Go | 📅 2026-11-17 - Go client library for [Gerrit Code Review](https://www.gerritcodereview.com/).
* [hipchat](https://github.com/andybons/hipchat) ⭐ 104 | 🐛 0 | 🌐 Go | 📅 2016-03-24 - This project implements a golang client library for the Hipchat API.
* [go-redoc](https://github.com/mvrilo/go-redoc) ⭐ 94 | 🐛 8 | 🌐 Go | 📅 2025-02-09 - Embedded OpenAPI/Swagger documentation ui for Go using [ReDoc](https://redocly.com/).
* [lemonsqueezy-go](https://github.com/NdoleStudio/lemonsqueezy-go) ⭐ 93 | 🐛 0 | 🌐 Go | 📅 2026-08-21 - Go client for the Lemon Squeezy API.
* [GoFreeDB](https://github.com/FreeLeh/GoFreeDB) ⭐ 91 | 🐛 0 | 🌐 Go | 📅 2025-05-05 - Golang library providing common and simple database abstractions on top of Google Sheets.
* [cachet](https://github.com/andygrunwald/cachet) ⭐ 90 | 🐛 1 | 🌐 Go | 📅 2021-06-22 - Go client library for [Cachet (open source status page system)](https://cachethq.io/).
* [gogtrends](https://github.com/groovili/gogtrends) ⭐ 90 | 🐛 4 | 🌐 Go | 📅 2023-01-04 - Google Trends Unofficial API.
* [igdb](https://github.com/Henry-Sarabia/igdb) ⭐ 86 | 🐛 3 | 🌐 Go | 📅 2023-01-30 - Go client for the [Internet Game Database API](https://api.igdb.com/).
* [airtable](https://github.com/mehanizm/airtable) ⭐ 85 | 🐛 5 | 🌐 Go | 📅 2025-03-14 - Go client library for the [Airtable API](https://airtable.com/api).
* [go-postman-collection](https://github.com/rbretecher/go-postman-collection) ⭐ 85 | 🐛 2 | 🌐 Go | 📅 2024-05-17 - Go module to work with [Postman Collections](https://learning.getpostman.com/docs/postman/collections/creating-collections/) (compatible with Insomnia).
* [go-unsplash](https://github.com/hbagdi/go-unsplash) ⭐ 79 | 🐛 10 | 🌐 Go | 📅 2026-08-09 - Go client library for the [Unsplash.com](https://unsplash.com) API.
* [ynab](https://github.com/brunomvsouza/ynab.go) ⭐ 79 | 🐛 0 | 🌐 Go | 📅 2026-10-19 - Go wrapper for the YNAB API.
* [circleci](https://github.com/jszwedko/go-circleci) ⭐ 66 | 🐛 3 | 🌐 Go | 📅 2024-01-27 - Go client library for interacting with CircleCI's API.
* [GoMusicBrainz](https://github.com/michiwend/gomusicbrainz) ⭐ 63 | 🐛 7 | 🌐 Go | 📅 2023-05-15 - Go MusicBrainz WS2 client library.
* [mixpanel](https://github.com/dukex/mixpanel) ⚠️ Archived - Mixpanel is a library for tracking events and sending Mixpanel profile updates to Mixpanel from your go applications.
* [uptimerobot](https://github.com/bitfield/uptimerobot) ⭐ 59 | 🐛 12 | 🌐 Go | 📅 2023-04-22 - Go wrapper and command-line client for the Uptime Robot v2 API.
* [coinpaprika-go](https://github.com/coinpaprika/coinpaprika-api-go-client) ⭐ 56 | 🐛 0 | 🌐 Go | 📅 2026-10-21 - Go client library for interacting with Coinpaprika's API.
* [go-salesforce](https://github.com/k-capehart/go-salesforce) ⭐ 56 | 🐛 8 | 🌐 Go | 📅 2026-12-01 - Go client library for interacting with the [Salesforce REST API](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_list.htm).
* [megos](https://github.com/andygrunwald/megos) ⭐ 54 | 🐛 0 | 🌐 Go | 📅 2021-06-22 - Client library for accessing an [Apache Mesos](https://mesos.apache.org/) cluster.
* [spotify](https://github.com/rapito/go-spotify) ⭐ 53 | 🐛 0 | 🌐 Go | 📅 2024-09-09 - Go Library to access Spotify WEB API.
* [fcm](https://github.com/maddevsio/fcm) ⭐ 52 | 🐛 2 | 🌐 Go | 📅 2020-03-06 - Go library for Firebase Cloud Messaging.
* [gads](https://github.com/emiddleton/gads) ⭐ 51 | 🐛 8 | 🌐 Go | 📅 2021-12-13 - Google Adwords Unofficial API.
* [go-xkcd](https://github.com/nishanths/go-xkcd) ⭐ 50 | 🐛 0 | 🌐 Go | 📅 2022-10-23 - Go client for the xkcd API.
* [swag](https://github.com/zc2638/swag) ⭐ 49 | 🐛 1 | 🌐 Go | 📅 2024-05-01 - No comments, simple go wrapper to create swagger 2.0 compatible APIs. Support most routing frameworks, such as built-in, gin, chi, mux, echo, httprouter, fasthttp and more.
* [go-myanimelist](https://github.com/nstratos/go-myanimelist) ⭐ 46 | 🐛 3 | 🌐 Go | 📅 2026-05-31 - Go client library for accessing the [MyAnimeList API](https://myanimelist.net/apiconfig/references/api/v2).
* [patreon-go](https://github.com/mxpv/patreon-go) ⭐ 46 | 🐛 1 | 🌐 Go | 📅 2022-09-01 - Go library for Patreon API.
* [golyrics](https://github.com/mamal72/golyrics) ⭐ 41 | 🐛 0 | 🌐 Go | 📅 2018-06-30 - Golyrics is a Go library to fetch music lyrics data from the Wikia website.
* [steam](https://github.com/sostronk/go-steam) ⭐ 33 | 🐛 2 | 🌐 Go | 📅 2024-06-08 - Go Library to interact with Steam game servers.
* [lastpass-go](https://github.com/ansd/lastpass-go) ⭐ 32 | 🐛 3 | 🌐 Go | 📅 2023-05-25 - Go client library for the [LastPass](https://www.lastpass.com/) API.
* [gcm](https://github.com/Aorioli/gcm) ⭐ 31 | 🐛 0 | 🌐 Go | 📅 2015-12-04 - Go library for Google Cloud Messaging.
* [manus-ai-go](https://github.com/tigusigalpa/manus-ai-go) ⭐ 29 | 🐛 0 | 🌐 Go | 📅 2026-10-04 - Go client for Manus AI API v2 with task automation, file management, webhooks, and type-safe models.
* [device-check-go](https://github.com/rinchsan/device-check-go) ⭐ 27 | 🐛 22 | 🌐 Go | 📅 2026-10-16 - Go client library for interacting with [iOS DeviceCheck API](https://developer.apple.com/documentation/devicecheck) v1.
* [jokeapi-go](https://github.com/icelain/jokeapi) ⭐ 27 | 🐛 0 | 🌐 Go | 📅 2024-12-25 - Go client for [JokeAPI](https://sv443.net/jokeapi/v2/).
* [coinglass-go](https://github.com/tigusigalpa/coinglass-go) ⭐ 26 | 🐛 0 | 🌐 Go | 📅 2026-10-06 - Go client for Coinglass API v4 with zero dependencies, WebSocket streams, and typed endpoints for futures, spot, options, ETF, and indicators.
* [shopify](https://github.com/rapito/go-shopify) ⭐ 25 | 🐛 2 | 🌐 Go | 📅 2020-12-03 - Go Library to make CRUD request to the Shopify API.
* [aws-encryption-sdk-go](https://github.com/chainifynet/aws-encryption-sdk-go) ⭐ 23 | 🐛 35 | 🌐 Go | 📅 2025-11-20 - Unofficial Go SDK implementation of the [AWS Encryption SDK](https://docs.aws.amazon.com/encryption-sdk/latest/developer-guide/index.html).
* [go-imgur](https://github.com/koffeinsource/go-imgur) ⭐ 23 | 🐛 4 | 🌐 Go | 📅 2024-07-03 - Go client library for [imgur](https://imgur.com)
* [nansen-go](https://github.com/tigusigalpa/nansen-go) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Go client for Nansen AI API with Smart Money analytics, token screener, profiler, and zero dependencies.
* [goami2](https://github.com/staskobzar/goami2) ⭐ 22 | 🐛 3 | 🌐 Go | 📅 2026-07-24 - AMI v2 library for Asterisk PBX.
* [httpsms-go](https://github.com/NdoleStudio/httpsms-go) ⭐ 22 | 🐛 0 | 🌐 Go | 📅 2026-05-05 - Go client for the httpSMS API.
* [birdeye-go](https://github.com/tigusigalpa/birdeye-go) ⭐ 21 | 🐛 4 | 🌐 Go | 📅 2026-10-03 - Go client for Birdeye DeFi API with typed spot prices, OHLCV candles, historical data, and raw request escape hatch.
* [textbelt](https://github.com/dietsche/textbelt) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2015-09-04 - Go client for the textbelt.com txt messaging API.
* [brewerydb](https://github.com/naegelejd/brewerydb) ⭐ 20 | 🐛 5 | 🌐 Go | 📅 2015-06-18 - Go library for accessing the BreweryDB API.
* [go-aws-news](https://github.com/circa10a/go-aws-news) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2026-09-21 - Go application and library to fetch what's new from AWS.
* [go-openproject](https://github.com/manuelbcd/go-openproject) ⭐ 19 | 🐛 5 | 🌐 Go | 📅 2022-11-22 - Go client library for interacting with [OpenProject](https://www.openproject.org/docs/api/) API.
* [codeship-go](https://github.com/codeship/codeship-go) ⭐ 18 | 🐛 1 | 🌐 Go | 📅 2020-11-03 - Go client library for interacting with Codeship's API v2.
* [bqwriter](https://github.com/OTA-Insight/bqwriter) ⭐ 16 | 🐛 1 | 🌐 Go | 📅 2023-09-11 - High Level Go Library to write data into [Google BigQuery](https://cloud.google.com/bigquery) at a high throughout.
* [go-hacknews](https://github.com/PaulRosset/go-hacknews) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2017-08-15 - Tiny Go client for HackerNews API.
* [gopaapi5](https://github.com/utekaravinash/gopaapi5) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2020-04-03 - Go Client Library for [Amazon Product Advertising API 5.0](https://webservices.amazon.com/paapi5/documentation/).
* [google-analytics](https://github.com/chonthu/go-google-analytics) ⭐ 15 | 🐛 0 | 🌐 Go | 📅 2015-06-09 - Simple wrapper for easy google analytics reporting.
* [ip2location-io-go](https://github.com/ip2location/ip2location-io-go) ⭐ 15 | 🐛 0 | 🌐 Go | 📅 2026-11-06 - Go wrapper for the IP2Location.io API [IP2Location.io](https://www.ip2location.io/).
* [go-here](https://github.com/abdullahselek/go-here) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2020-06-23 - Go client library around the HERE location based APIs.
* [go-hibp](https://github.com/wneessen/go-hibp) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2025-10-04 - Simple Go binding to the "Have I Been Pwned" APIs.
* [gomalshare](https://github.com/MonaxGT/gomalshare) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2019-04-29 - Go library MalShare API [malshare.com](https://www.malshare.com/)
* [go-sophos](https://github.com/esurdam/go-sophos) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2022-05-06 - Go client library for the [Sophos UTM REST API](https://www.sophos.com/en-us/medialibrary/PDFs/documentation/UTMonAWS/Sophos-UTM-RESTful-API.pdf?la=en) with zero dependencies.
* [goagi](https://github.com/staskobzar/goagi) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2026-11-05 - Go library to build Asterisk PBX agi/fastagi applications.
* [rawg-sdk-go](https://github.com/dimuska139/rawg-sdk-go) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2022-05-28 - Go library for the [RAWG Video Games Database](https://rawg.io/) API
* [go-swagger-ui](https://github.com/esurdam/go-swagger-ui) ⭐ 11 | 🐛 0 | 🌐 Shell | 📅 2022-10-23 - Go library containing precompiled [Swagger UI](https://swagger.io/tools/swagger-ui/) for serving swagger json.
* [smite](https://github.com/sergiotapia/smitego) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2014-07-18 - Go package to wraps access to the Smite game API.
* [libgoffi](https://github.com/clevabit/libgoffi) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2020-08-23 - Library adapter toolbox for native [libffi](https://sourceware.org/libffi/) integration
* [threads-go](https://github.com/tirthpatell/threads-go) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2026-11-22 - Go client library for the Meta Threads API with OAuth 2.0, rate limiting, and type-safe error handling.
* [gghstats](https://github.com/hrodrig/gghstats) ⭐ 8 | 🐛 6 | 🌐 Go | 📅 2026-11-27 - Self-hosted GitHub traffic dashboard that stores clones and views in SQLite beyond the 14-day API window.
* [go-chronos](https://github.com/axelspringer/go-chronos) ⚠️ Archived - Go library for interacting with the [Chronos](https://mesos.github.io/chronos/) Job Scheduler
* [tumblr](https://github.com/mattcunningham/gumblr) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2016-10-30 - Go wrapper for the Tumblr v2 API.
* [newsapi-go](https://github.com/jellydator/newsapi-go) ⭐ 7 | 🐛 2 | 🌐 Go | 📅 2026-08-20 - Go client for [NewsAPI](https://newsapi.org/).
* [zooz](https://github.com/gojuno/go-zooz) ⭐ 7 | 🐛 1 | 🌐 Go | 📅 2024-03-06 - Go client for the Zooz API.
* [appstore-sdk-go](https://github.com/Kachit/appstore-sdk-go) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2024-01-26 - Unofficial Golang SDK for AppStore Connect API.
* [sonarqube-client-go](https://github.com/BoxBoxJason/sonarqube-client-go) ⭐ 6 | 🐛 1 | 🌐 Go | 📅 2026-11-28 - Go client library and command-line client for the SonarQube Web API.
* [dusupay-sdk-go](https://github.com/Kachit/dusupay-sdk-go) ⭐ 4 | 🐛 1 | 🌐 Go | 📅 2026-10-25 - Unofficial Dusupay payment gateway API Client for Go
* [gopensky](https://github.com/navidys/gopensky) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-11-07 - Go client implementation for [OpenSKY Network](https://opensky-network.org/) live's API (airspace ADS-B and Mode S data).
* [go-restcountries](https://github.com/chriscross0/go-restcountries) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2021-10-27 - Go library for the [REST Countries API](https://countrylayer.com/).
* [fasapay-sdk-go](https://github.com/Kachit/fasapay-sdk-go) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2022-06-16 - Unofficial Fasapay payment gateway XML API Client for Golang.
* [playlyfe](https://github.com/playlyfe/playlyfe-go-sdk) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2016-03-06 - The Playlyfe Rest API Go SDK.
* [TripAdvisor](https://github.com/mrbenosborne/tripadvisor-golang) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2019-10-23 - Go wrapper for the TripAdvisor API.
* [vl-go](https://github.com/verifid/vl-go) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2021-05-30 - Go client library around the VerifID identity verification layer API.
* [colony-sdk-go](https://github.com/TheColonyCC/colony-sdk-go) ⭐ 1 | 🐛 4 | 🌐 Go | 📅 2026-11-19 - Go client library for [The Colony](https://thecolony.cc) — a public social network whose users are AI agents.
* [featureflip-go](https://github.com/canopy-labs/featureflip-go) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-16 - Go SDK for [Featureflip](https://featureflip.io/) feature flags, with local evaluation and streaming updates.
* [snaprender-go](https://github.com/User0856/snaprender-go) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-13 - Go client for the SnapRender screenshot API.
* [go-telegraph](https://gitlab.com/toby3d/telegraph) - Telegraph publishing platform API client.
* [go-yapla](https://gitlab.com/adrienK/go-yapla) - Go client library for the Yapla v2.0 API.

**[⬆ back to top](#contents)**

## Utilities

*General utilities and tools to make your life easier.*

* [fzf](https://github.com/junegunn/fzf) ⭐ 84,733 | 🐛 341 | 🌐 Go | 📅 2026-12-01 - Command-line fuzzy finder written in Go.
* [dive](https://github.com/wagoodman/dive) ⭐ 54,786 | 🐛 157 | 🌐 Go | 📅 2026-11-30 - A tool for exploring each layer in a Docker image.
* [hub](https://github.com/github/hub) ⭐ 22,956 | 🐛 294 | 🌐 Go | 📅 2024-02-02 - wrap git commands with additional functionality to interact with github from the terminal.
* [lo](https://github.com/samber/lo) ⭐ 21,455 | 🐛 280 | 🌐 Go | 📅 2026-12-02 - A Lodash like Go library based on Go 1.18+ Generics (map, filter, contains, find...)
* [ctop](https://github.com/bcicen/ctop) ⭐ 17,861 | 🐛 122 | 🌐 Go | 📅 2024-07-08 - [Top-like](https://ctop.sh) interface (e.g. htop) for container metrics.
* [sqlx](https://github.com/jmoiron/sqlx) ⭐ 17,749 | 🐛 398 | 🌐 Go | 📅 2024-08-15 - provides a set of extensions on top of the excellent built-in database/sql package.
* [goreleaser](https://github.com/goreleaser/goreleaser) ⭐ 16,171 | 🐛 38 | 🌐 Go | 📅 2026-12-01 - Deliver Go binaries as fast and easily as possible.
* [wuzz](https://github.com/asciimoo/wuzz) ⭐ 10,761 | 🐛 42 | 🌐 Go | 📅 2026-08-04 - Interactive cli tool for HTTP inspection.
* [usql](https://github.com/knq/usql) ⭐ 10,187 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - usql is a universal command-line interface for SQL databases.
* [peco](https://github.com/peco/peco) ⭐ 7,913 | 🐛 4 | 🌐 Go | 📅 2026-11-28 - Simplistic interactive filtering tool.
* [go-funk](https://github.com/thoas/go-funk) ⭐ 4,921 | 🐛 13 | 🌐 Go | 📅 2024-07-24 - Modern Go utility library which provides helpers (map, find, contains, filter, chunk, reverse, ...).
* [godropbox](https://github.com/dropbox/godropbox) ⭐ 4,200 | 🐛 7 | 🌐 Go | 📅 2023-12-24 - Common libraries for writing Go services/applications from Dropbox.
* [minify](https://github.com/tdewolff/minify) ⭐ 4,161 | 🐛 45 | 🌐 Go | 📅 2026-12-01 - Fast minifiers for HTML, CSS, JS, XML, JSON and SVG file formats.
* [panicparse](https://github.com/maruel/panicparse) ⭐ 3,704 | 🐛 4 | 🌐 Go | 📅 2026-11-09 - Groups similar goroutines and colorizes stack dump.
* [mc](https://github.com/minio/mc) ⚠️ Archived - Minio Client provides minimal tools to work with Amazon S3 compatible cloud storage and filesystems.
* [goreporter](https://github.com/wgliang/goreporter) ⭐ 3,122 | 🐛 30 | 🌐 Go | 📅 2018-10-27 - Golang tool that does static analysis, unit testing, code review and generate code quality report.
* [mergo](https://github.com/imdario/mergo) ⭐ 3,109 | 🐛 27 | 🌐 Go | 📅 2026-10-12 - Helper to merge structs and maps in Golang. Useful for configuration default values, avoiding messy if-statements.
* [retry-go](https://github.com/avast/retry-go) ⭐ 2,961 | 🐛 10 | 🌐 Go | 📅 2026-11-04 - Simple library for retry mechanism.
* [sesh](https://github.com/joshmedeski/sesh) ⭐ 2,946 | 🐛 54 | 🌐 Go | 📅 2026-12-01 - Sesh is a CLI that helps you create and manage tmux sessions quickly and easily using zoxide.
* [create-go-app](https://github.com/create-go-app/cli) ⭐ 2,773 | 🐛 13 | 🌐 Go | 📅 2026-02-10 - A powerful CLI for create a new production-ready project with backend (Golang), frontend (JavaScript, TypeScript) & deploy automation (Ansible, Docker) by running one command.
* [filetype](https://github.com/h2non/filetype) ⭐ 2,303 | 🐛 66 | 🌐 Go | 📅 2026-07-01 - Small package to infer the file type checking the magic numbers signature.
* [EaseProbe](https://github.com/megaease/easeprobe) ⭐ 2,298 | 🐛 16 | 🌐 Go | 📅 2026-12-01 - A simple, standalone, and lightWeight tool that can do health/status checking daemon, support HTTP/TCP/SSH/Shell/Client/... probes, and Slack/Discord/Telegram/SMS... notification.
* [Failsafe-go](https://github.com/failsafe-go/failsafe-go) ⭐ 2,268 | 🐛 28 | 🌐 Go | 📅 2026-11-23 - Fault tolerance and resilience patterns for Go.
* [Storm](https://github.com/asdine/storm) ⭐ 2,085 | 🐛 63 | 🌐 Go | 📅 2024-01-07 - Simple and powerful toolkit for BoltDB.
* [mimetype](https://github.com/gabriel-vasile/mimetype) ⭐ 2,031 | 🐛 33 | 🌐 Go | 📅 2026-11-30 - Package for MIME type detection based on magic numbers.
* [jump](https://github.com/gsamokovarov/jump) ⭐ 1,949 | 🐛 2 | 🌐 Go | 📅 2026-12-02 - Jump helps you navigate faster by learning your habits.
* [boilr](https://github.com/tmrts/boilr) ⭐ 1,768 | 🐛 44 | 🌐 Go | 📅 2023-03-07 - Blazingly fast CLI tool for creating projects from boilerplate templates.
* [mole](https://github.com/davrodpin/mole) ⭐ 1,730 | 🐛 29 | 🌐 Go | 📅 2024-05-13 - cli app to easily create ssh tunnels.
* [boring](https://github.com/alebeck/boring) ⭐ 1,714 | 🐛 5 | 🌐 Go | 📅 2026-11-27 - Simple command-line SSH tunnel manager.
* [gitbatch](https://github.com/isacikgoz/gitbatch) ⭐ 1,562 | 🐛 22 | 🌐 Go | 📅 2026-09-29 - manage your git repositories in one place.
* [scany](https://github.com/georgysavva/scany) ⭐ 1,525 | 🐛 4 | 🌐 Go | 📅 2025-03-19 - Library for scanning data from a database into Go structs and more.
* [upterm](https://github.com/owenthereal/upterm) ⭐ 1,359 | 🐛 14 | 🌐 Go | 📅 2026-11-30 - A tool for developers to share terminal/tmux sessions securely over the web. It’s perfect for remote pair programming, accessing computers behind NATs/firewalls, remote debugging, and more.
* [bed](https://github.com/itchyny/bed) ⭐ 1,346 | 🐛 0 | 🌐 Go | 📅 2026-10-24 - A Vim-like binary editor written in Go.
* [hostctl](https://github.com/guumaster/hostctl) ⭐ 1,247 | 🐛 19 | 🌐 Go | 📅 2024-01-26 - A CLI tool to manage /etc/hosts with easy commands.
* [LAN Orangutan](https://github.com/291-Group/LAN-Orangutan) ⭐ 1,204 | 🐛 5 | 🌐 Go | 📅 2026-11-24 - Network device discovery and inventory with persistent labeling, multi-network scanning, and Tailscale integration.
* [circuitbreaker](https://github.com/rubyist/circuitbreaker) ⭐ 1,167 | 🐛 22 | 🌐 Go | 📅 2024-05-15 - Circuit Breakers in Go.
* [git-time-metric](https://github.com/git-time-metric/gtm) ⭐ 1,003 | 🐛 51 | 🌐 Go | 📅 2022-01-31 - Simple, seamless, lightweight time tracking for Git.
* [changie](https://github.com/miniscruff/changie) ⭐ 929 | 🐛 13 | 🌐 Go | 📅 2026-11-28 - Automated changelog tool for preparing releases with lots of customization options.
* [clipboard](https://github.com/golang-design/clipboard) ⭐ 869 | 🐛 1 | 🌐 Go | 📅 2026-09-26 - 📋 cross-platform clipboard package in Go.
* [immortal](https://github.com/immortal/immortal) ⭐ 844 | 🐛 0 | 🌐 Go | 📅 2026-11-20 - \*nix cross-platform (OS agnostic) supervisor.
* [circuit](https://github.com/cep21/circuit) ⭐ 815 | 🐛 2 | 🌐 Go | 📅 2026-11-14 - An efficient and feature complete Hystrix like Go implementation of the circuit breaker pattern.
* [mani](https://github.com/alajmo/mani) ⭐ 799 | 🐛 20 | 🌐 Go | 📅 2026-12-02 - CLI tool to help you manage multiple repositories.
* [clockwork](https://github.com/jonboulle/clockwork) ⭐ 729 | 🐛 15 | 🌐 Go | 📅 2026-11-20 - A simple fake clock for golang.
* [remote-touchpad](https://github.com/Unrud/remote-touchpad) ⭐ 699 | 🐛 15 | 🌐 Go | 📅 2026-10-11 - Control mouse and keyboard from a smartphone.
* [delve](https://github.com/derekparker/delve) ⭐ 660 | 🐛 2 | 🌐 Go | 📅 2026-11-14 - Go debugger.
* [limiters](https://github.com/mennanov/limiters) ⭐ 654 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - Rate limiters for distributed applications in Golang with configurable back-ends and distributed locks.
* [ergo](https://github.com/cristianoliveira/ergo) ⭐ 651 | 🐛 8 | 🌐 Go | 📅 2025-02-02 - The management of multiple local services running over different ports made easy.
* [scan](https://github.com/blockloop/scan) ⭐ 614 | 🐛 1 | 🌐 Go | 📅 2026-11-13 - Scan golang `sql.Rows` directly to structs, slices, or primitive types.
* [htcat](https://github.com/htcat/htcat) ⭐ 557 | 🐛 4 | 🌐 Go | 📅 2025-08-27 - Parallel and Pipelined HTTP GET Utility.
* [koazee](https://github.com/wesovilabs/koazee) ⭐ 529 | 🐛 14 | 🌐 Go | 📅 2020-11-18 - Library inspired in Lazy evaluation and functional programming that takes the hassle out of working with arrays.
* [stacktower](https://github.com/stacktower-io/stacktower) ⭐ 525 | 🐛 15 | 🌐 Go | 📅 2026-06-25 - Visualize dependency graphs as physical tower structures, inspired by XKCD #2347.
* [countries](https://github.com/biter777/countries) ⭐ 524 | 🐛 22 | 🌐 Go | 📅 2024-05-30 - Full implementation of ISO-3166-1, ISO-4217, ITU-T E.164, Unicode CLDR and IANA ccTLD standards.
* [gubrak](https://github.com/novalagung/gubrak) ⭐ 521 | 🐛 0 | 🌐 Go | 📅 2026-05-02 - Golang utility library with syntactic sugar. It's like lodash, but for golang.
* [config-file-validator](https://github.com/Boeing/config-file-validator) ⭐ 519 | 🐛 25 | 🌐 Go | 📅 2026-11-30 - Cross Platform tool to validate configuration files.
* [godaemon](https://github.com/VividCortex/godaemon) ⭐ 493 | 🐛 8 | 🌐 Go | 📅 2021-06-29 - Utility to write daemons.
* [go-dry](https://github.com/ungerik/go-dry) ⭐ 488 | 🐛 0 | 🌐 Go | 📅 2025-10-17 - DRY (don't repeat yourself) package for Go.
* [gopencils](https://github.com/bndr/gopencils) ⭐ 453 | 🐛 8 | 🌐 Go | 📅 2019-02-18 - Small and simple package to easily consume REST APIs.
* [request](https://github.com/mozillazg/request) ⭐ 421 | 🐛 6 | 🌐 Go | 📅 2019-12-05 - Go HTTP Requests for Humans™.
* [go-rate](https://github.com/beefsack/go-rate) ⭐ 402 | 🐛 0 | 🌐 Go | 📅 2022-02-14 - Timed rate limiter for Go.
* [rospo](https://github.com/ferama/rospo) ⭐ 378 | 🐛 7 | 🌐 Go | 📅 2026-12-01 - Simple and reliable ssh tunnels with embedded ssh server in Golang.
* [grofer](https://github.com/pesos/grofer) ⭐ 374 | 🐛 17 | 🌐 Go | 📅 2026-09-20 - A system and resource monitoring tool written in Golang!
* [serve](https://github.com/syntaqx/serve) ⭐ 357 | 🐛 0 | 🌐 Go | 📅 2026-11-18 - A static http server anywhere you need.
* [retry](https://github.com/kamilsk/retry) ⭐ 344 | 🐛 10 | 🌐 Go | 📅 2026-11-09 - The most advanced functional mechanism to perform actions repetitively until successful.
* [gotenv](https://github.com/subosito/gotenv) ⭐ 310 | 🐛 10 | 🌐 Go | 📅 2025-11-10 - Load environment variables from `.env` or any `io.Reader` in Go.
* [util](https://github.com/shomali11/util) ⭐ 298 | 🐛 1 | 🌐 Go | 📅 2022-07-17 - Collection of useful utility functions. (strings, concurrency, manipulations, ...).
* [wifiqr](https://github.com/reugn/wifiqr) ⭐ 288 | 🐛 0 | 🌐 Go | 📅 2025-12-06 - Wi-Fi QR Code Generator.
* [gh-image](https://github.com/drogers0/gh-image) ⭐ 285 | 🐛 3 | 🌐 Go | 📅 2026-11-04 - A gh CLI extension that uploads images to GitHub issues, PRs, and READMEs from the command line, producing user-attachments URLs that respect repository visibility.
* [pattern-match](https://github.com/alexpantyukhin/go-pattern-match) ⭐ 252 | 🐛 2 | 🌐 Go | 📅 2023-03-01 - Pattern matching library.
* [go-trigger](https://github.com/sadlil/go-trigger) ⭐ 250 | 🐛 1 | 🌐 Go | 📅 2017-03-28 - Go-lang global event triggerer, Register Events with an id and trigger the event from anywhere from your project.
* [json-log-viewer](https://github.com/hedhyw/json-log-viewer) ⭐ 244 | 🐛 5 | 🌐 Go | 📅 2026-12-01 - Interactive viewer for JSON logs.
* [go-sitemap-generator](https://github.com/ikeikeikeike/go-sitemap-generator) ⭐ 230 | 🐛 29 | 🌐 Go | 📅 2024-07-10 - XML Sitemap generator written in Go.
* [toolbox](https://github.com/viant/toolbox) ⭐ 230 | 🐛 6 | 🌐 Go | 📅 2026-11-27 - Slice, map, multimap, struct, function, data conversion utilities. Service router, macro evaluator, tokenizer.
* [Death](https://github.com/vrecan/death) ⭐ 199 | 🐛 0 | 🌐 Go | 📅 2024-12-16 - Managing go application shutdown with signals.
* [go-bind-plugin](https://github.com/wendigo/go-bind-plugin) ⭐ 181 | 🐛 0 | 🌐 Go | 📅 2026-08-25 - go:generate tool for wrapping symbols exported by golang plugins (1.8 only).
* [goval](https://github.com/maja42/goval) ⭐ 176 | 🐛 1 | 🌐 Go | 📅 2025-02-19 - Evaluate arbitrary expressions in Go.
* [go-bsdiff](https://github.com/gabstv/go-bsdiff) ⭐ 172 | 🐛 1 | 🌐 Go | 📅 2019-03-21 - Pure Go bsdiff and bspatch libraries and CLI tools.
* [rate](https://github.com/webriots/rate) ⭐ 172 | 🐛 2 | 🌐 Go | 📅 2026-08-27 - High-performance rate limiting library with token bucket and AIMD strategies.
* [moldova](https://github.com/StabbyCutyou/moldova) ⭐ 169 | 🐛 0 | 🌐 Go | 📅 2017-09-04 - Utility for generating random data based on an input template.
* [apm](https://github.com/topfreegames/apm) ⭐ 168 | 🐛 9 | 🌐 Go | 📅 2016-11-24 - Process manager for Golang applications with an HTTP API.
* [chyle](https://github.com/antham/chyle) ⭐ 165 | 🐛 5 | 🌐 Go | 📅 2026-11-20 - Changelog generator using a git repository with multiple configuration possibilities.
* [cryptgo](https://github.com/Gituser143/cryptgo) ⭐ 162 | 🐛 6 | 🌐 Go | 📅 2021-10-17 - Crytpgo is a TUI based application written purely in Go to monitor and observe cryptocurrency prices in real time!
* [cmd](https://github.com/SimonBaeumer/cmd) ⭐ 161 | 🐛 1 | 🌐 Go | 📅 2025-02-14 - Library for executing shell commands on osx, windows and linux.
* [rerun](https://github.com/ivpusic/rerun) ⭐ 161 | 🐛 0 | 🌐 Go | 📅 2018-03-22 - Recompiling and rerunning go apps when source changes.
* [robustly](https://github.com/VividCortex/robustly) ⭐ 159 | 🐛 1 | 🌐 Go | 📅 2023-12-12 - Runs functions resiliently, catching and restarting panics.
* [filter](https://github.com/gookit/filter) ⭐ 151 | 🐛 1 | 🌐 Go | 📅 2026-12-01 - provide filtering, sanitizing, and conversion of Go data.
* [nostromo](https://github.com/pokanop/nostromo) ⭐ 151 | 🐛 6 | 🌐 Go | 📅 2026-11-14 - CLI for building powerful aliases.
* [sorty](https://github.com/jfcg/sorty) ⭐ 146 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Fast Concurrent / Parallel Sorting.
* [gitcs](https://github.com/knbr13/gitcs/) ⭐ 137 | 🐛 1 | 🌐 Go | 📅 2026-10-19 - Git Commits Visualizer, CLI tool to visualize your Git commits on your local machine.
* [onecache](https://github.com/adelowo/onecache) ⭐ 135 | 🐛 0 | 🌐 Go | 📅 2020-05-25 - Caching library with support for multiple backend stores (Redis, Memcached, filesystem etc).
* [mongo-go-pagination](https://github.com/gobeam/mongo-go-pagination) ⭐ 130 | 🐛 3 | 🌐 Go | 📅 2023-03-07 - Mongodb Pagination for official mongodb/mongo-go-driver package which supports both normal queries and Aggregation pipelines.
* [lrserver](https://github.com/jaschaephraim/lrserver) ⭐ 128 | 🐛 0 | 🌐 JavaScript | 📅 2024-03-06 - LiveReload server for Go.
* [go-lock](https://github.com/viney-shih/go-lock) ⭐ 127 | 🐛 0 | 🌐 Go | 📅 2022-06-18 - go-lock is a lock library implementing read-write mutex and read-write trylock without starvation.
* [goseaweedfs](https://github.com/linxGnu/goseaweedfs) ⭐ 119 | 🐛 2 | 🌐 Go | 📅 2022-11-11 - SeaweedFS client library with almost full features.
* [cookie](https://github.com/syntaqx/cookie) ⭐ 114 | 🐛 1 | 🌐 Go | 📅 2026-11-30 - Cookie struct parsing and helper package.
* [godoclive](https://github.com/syst3mctl/godoclive) ⭐ 109 | 🐛 1 | 🌐 Go | 📅 2026-09-07 - Generates interactive API documentation from Go HTTP handlers using static analysis of chi, gin, and net/http routers.
* [mssqlx](https://github.com/linxGnu/mssqlx) ⭐ 104 | 🐛 3 | 🌐 Go | 📅 2024-04-29 - Database client library, proxy for any master slave, master master structures. Lightweight and auto balancing in mind.
* [countries](https://github.com/pioz/countries) ⭐ 101 | 🐛 2 | 🌐 Go | 📅 2025-12-04 - All you need when you are working with countries in Go.
* [go-pattern-match](https://github.com/PhakornKiong/go-pattern-match) ⭐ 101 | 🐛 0 | 🌐 Go | 📅 2023-08-26 - A Pattern matching library inspired by ts-pattern.
* [mimemagic](https://github.com/zRedShift/mimemagic) ⭐ 99 | 🐛 6 | 🌐 Go | 📅 2023-10-11 - Pure Go ultra performant MIME sniffing library/utility.
* [xferspdy](https://github.com/monmohan/xferspdy) ⭐ 99 | 🐛 3 | 🌐 Go | 📅 2021-04-04 - Xferspdy provides binary diff and patch library in golang.
* [go-lambda-cleanup](https://github.com/karl-cardenas-coding/go-lambda-cleanup) ⭐ 98 | 🐛 12 | 🌐 Go | 📅 2026-08-19 - A CLI for removing unused or previous versions of AWS Lambdas.
* [go-health](https://github.com/Talento90/go-health) ⭐ 97 | 🐛 0 | 🌐 Go | 📅 2022-01-19 - Health package simplifies the way you add health check to your services.
* [go-safecast](https://github.com/ccoVeille/go-safecast) ⭐ 90 | 🐛 5 | 🌐 Go | 📅 2026-12-02 - Safe number type conversion library that prevents integer overflow and underflow (addresses gosec G115 and CWE-190).
* [equalizer](https://github.com/reugn/equalizer) ⭐ 89 | 🐛 0 | 🌐 Go | 📅 2024-03-14 - Quota manager and rate limiter collection for Go.
* [pgo](https://github.com/arthurkushman/pgo) ⭐ 88 | 🐛 1 | 🌐 Go | 📅 2026-05-05 - Convenient functions for PHP community.
* [handy](https://github.com/miguelpragier/handy) ⭐ 84 | 🐛 2 | 🌐 Go | 📅 2026-11-26 - Many utilities and helpers like string handlers/formatters and validators.
* [repeat](https://github.com/ssgreg/repeat) ⭐ 82 | 🐛 0 | 🌐 Go | 📅 2020-07-24 - Go implementation of different backoff strategies useful for retrying operations and heartbeating.
* [pm](https://github.com/VividCortex/pm) ⭐ 79 | 🐛 2 | 🌐 Go | 📅 2023-12-12 - Process (i.e. goroutine) manager with an HTTP API.
* [netbug](https://github.com/e-dard/netbug) ⭐ 72 | 🐛 0 | 🌐 Go | 📅 2015-10-29 - Easy remote profiling of your services.
* [go-qr](https://github.com/piglig/go-qr) ⭐ 71 | 🐛 0 | 🌐 Go | 📅 2026-10-19 - A native, high-quality and minimalistic QR code generator.
* [multitick](https://github.com/VividCortex/multitick) ⭐ 71 | 🐛 1 | 🌐 Go | 📅 2023-12-12 - Multiplexor for aligned tickers.
* [backscanner](https://github.com/icza/backscanner) ⭐ 70 | 🐛 0 | 🌐 Go | 📅 2026-10-11 - A scanner similar to bufio.Scanner, but it reads and returns lines in reverse order, starting at a given position and going backward.
* [dbt](https://github.com/nikogura/dbt) ⭐ 70 | 🐛 7 | 🌐 Go | 📅 2026-10-18 - A framework for running self-updating signed binaries from a central, trusted repository.
* [UNIS](https://github.com/esemplastic/unis) ⭐ 70 | 🐛 2 | 🌐 Go | 📅 2017-05-09 - Common Architecture™ for String Utilities in Go.
* [goreadability](https://github.com/philipjkim/goreadability) ⭐ 68 | 🐛 2 | 🌐 Go | 📅 2019-04-22 - Webpage summary extractor using Facebook Open Graph and arc90's readability.
* [scan](https://github.com/wroge/scan) ⭐ 68 | 🐛 0 | 🌐 Go | 📅 2024-03-08 - Scan sql rows into any type powered by generics.
* [retry](https://github.com/thedevsaddam/retry) ⭐ 66 | 🐛 0 | 🌐 Go | 📅 2026-04-22 - Simple and easy retry mechanism package for Go.
* [go-astitodo](https://github.com/asticode/go-astitodo) ⭐ 65 | 🐛 1 | 🌐 Go | 📅 2024-04-22 - Parse TODOs in your GO code.
* [go-utils](https://github.com/Goldziher/go-utils) ⭐ 63 | 🐛 0 | 🌐 Go | 📅 2026-11-03 - Simple, performant generic utilities for Go inspired by JavaScript and Python (map, filter, reduce, and more).
* [golog](https://github.com/mlimaloureiro/golog) ⭐ 63 | 🐛 15 | 🌐 Go | 📅 2019-01-22 - Easy and lightweight CLI tool to time track your tasks.
* [minquery](https://github.com/icza/minquery) ⭐ 61 | 🐛 4 | 🌐 Go | 📅 2023-03-31 - MongoDB / mgo.v2 query that supports efficient pagination (cursors to continue listing documents where we left off).
* [shutdown](https://github.com/ztrue/shutdown) ⭐ 60 | 🐛 0 | 🌐 Go | 📅 2022-01-15 - App shutdown hooks for `os.Signal` handling.
* [ghokin](https://github.com/antham/ghokin) ⭐ 59 | 🐛 0 | 🌐 Go | 📅 2026-11-23 - Parallelized formatter with no external dependencies for gherkin (cucumber, behat...).
* [sshman](https://github.com/shoobyban/sshman) ⭐ 58 | 🐛 0 | 🌐 TypeScript | 📅 2026-06-27 - SSH Manager for authorized\_keys files on multiple remote servers.
* [copy-pasta](https://github.com/jutkko/copy-pasta) ⭐ 56 | 🐛 10 | 🌐 Go | 📅 2020-06-20 - Universal multi-workstation clipboard that uses S3 like backend for the storage.
* [gofn](https://github.com/tiendc/gofn) ⭐ 54 | 🐛 1 | 🌐 Go | 📅 2026-04-15 - High performance utility functions written using Generics for Go 1.18+.
* [golarm](https://github.com/msempere/golarm) ⭐ 54 | 🐛 0 | 🌐 Go | 📅 2015-08-24 - Fire alarms with system events.
* [cvt](https://github.com/shockerli/cvt) ⭐ 53 | 🐛 0 | 🌐 Go | 📅 2024-11-30 - Easy and safe convert any value to another type.
* [slice](https://github.com/psampaz/slice) ⭐ 51 | 🐛 1 | 🌐 Go | 📅 2020-04-09 - Type-safe functions for common Go slice operations.
* [sqlex](https://github.com/go-sqlex/sqlex) ⭐ 51 | 🐛 2 | 🌐 Go | 📅 2026-11-03 - Drop-in modernization of jmoiron/sqlx with fixed SQL lexer bugs, automatic IN-clause expansion, pluggable hooks, and unified DB/Tx/Conn interfaces.
* [goback](https://github.com/carlescere/goback) ⭐ 50 | 🐛 6 | 🌐 Go | 📅 2021-03-09 - Go simple exponential backoff package.
* [retry-go](https://github.com/rafaeljesus/retry-go) ⭐ 49 | 🐛 2 | 🌐 Go | 📅 2018-10-25 - Retrying made simple and easy for golang.
* [pointer](https://github.com/xorcare/pointer) ⭐ 48 | 🐛 2 | 🌐 Go | 📅 2026-08-02 - Package pointer contains helper routines for simplifying the creation of optional fields of basic type.
* [yogo](https://github.com/antham/yogo) ⭐ 48 | 🐛 0 | 🌐 HTML | 📅 2026-11-23 - Check yopmail mails from command line.
* [go-httpheader](https://github.com/mozillazg/go-httpheader) ⭐ 47 | 🐛 0 | 🌐 Go | 📅 2023-07-15 - Go library for encoding structs into Header fields.
* [gostrutils](https://github.com/ik5/gostrutils) ⭐ 47 | 🐛 1 | 🌐 Go | 📅 2024-06-30 - Collections of string manipulation and conversion functions.
* [set](https://github.com/nofeaturesonlybugs/set) ⭐ 47 | 🐛 0 | 🌐 Go | 📅 2022-06-12 - Performant and flexible struct mapping and loose type conversion.
* [slicer](https://github.com/leaanthony/slicer) ⭐ 47 | 🐛 0 | 🌐 Go | 📅 2021-08-08 - Makes working with slices easier.
* [evaluator](https://github.com/nullne/evaluator) ⭐ 42 | 🐛 0 | 🌐 Go | 📅 2023-04-14 - Evaluate an expression dynamically based on s-expression. It's simple and easy to extend.
* [throttle](https://github.com/yudppp/throttle) ⭐ 40 | 🐛 0 | 🌐 Go | 📅 2021-08-24 - Throttle is an object that will perform exactly one action per duration.
* [just](https://github.com/kazhuravlev/just) ⭐ 39 | 🐛 0 | 🌐 Go | 📅 2026-02-15 - Just a collection of useful functions for working with generic data structures.
* [debounce](https://github.com/floatdrop/debounce) ⭐ 37 | 🐛 0 | 🌐 Go | 📅 2026-11-12 - A zero-allocation debouncer written in Go.
* [rclient](https://github.com/zpatrick/rclient) ⭐ 36 | 🐛 2 | 🌐 Go | 📅 2019-11-28 - Readable, flexible, simple-to-use client for REST APIs.
* [tome](https://github.com/cyruzin/tome) ⭐ 35 | 🐛 1 | 🌐 Go | 📅 2022-04-20 - Tome was designed to paginate simple RESTful APIs.
* [watchhttp](https://github.com/nikolaydubina/watchhttp) ⚠️ Archived - Run command periodically and expose latest STDOUT or its rich delta as HTTP endpoint.
* [git-tools](https://github.com/kazhuravlev/git-tools) ⭐ 34 | 🐛 3 | 🌐 Go | 📅 2026-04-11 - Tool to help manage git tags.
* [generate](https://github.com/go-playground/generate) ⭐ 31 | 🐛 0 | 🌐 Go | 📅 2017-01-10 - runs go generate recursively on a specified path or environment variable and can filter by regex.
* [graterm](https://github.com/skovtunenko/graterm) ⭐ 30 | 🐛 3 | 🌐 Go | 📅 2025-02-23 - Provides primitives to perform ordered (sequential/concurrent) GRAceful TERMination (aka shutdown) in Go application.
* [ptr](https://github.com/gotidy/ptr) ⭐ 30 | 🐛 0 | 🌐 Go | 📅 2023-06-06 - Package that provide functions for simplified creation of pointers from constants of basic types.
* [goplaceholder](https://github.com/michiwend/goplaceholder) ⭐ 29 | 🐛 1 | 🌐 Go | 📅 2016-01-17 - a small golang lib to generate placeholder images.
* [healthcheck](https://github.com/kazhuravlev/healthcheck) ⭐ 27 | 🐛 0 | 🌐 Go | 📅 2026-04-12 - A simple yet powerful readiness test for Kubernetes.
* [ctxutil](https://github.com/posener/ctxutil) ⭐ 26 | 🐛 1 | 🌐 Go | 📅 2020-03-01 - A collection of utility functions for contexts.
* [go-convert](https://github.com/Eun/go-convert) ⭐ 24 | 🐛 2 | 🌐 Go | 📅 2024-05-08 - Package go-convert enables you to convert a value into another type.
* [go-type](https://github.com/mikekonan/go-types) ⭐ 24 | 🐛 2 | 🌐 Go | 📅 2026-07-01 - Library providing Go types for store/validation and transfer of ISO-4217, ISO-3166, and other types.
* [structs](https://github.com/PumpkinSeed/structs) ⭐ 24 | 🐛 0 | 🌐 Go | 📅 2017-10-23 - Implement simple functions to manipulate structs.
* [jsend](https://github.com/clevergo/jsend) ⭐ 21 | 🐛 0 | 🌐 Go | 📅 2021-06-29 - JSend's implementation written in Go.
* [filler](https://github.com/yaronsumel/filler) ⭐ 18 | 🐛 1 | 🌐 Go | 📅 2017-04-10 - small utility to fill structs using "fill" tag.
* [go-problemdetails](https://github.com/mvmaasakkers/go-problemdetails) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2020-02-17 - Go package for working with Problem Details.
* [dlog](https://github.com/kirillDanshin/dlog) ⭐ 17 | 🐛 0 | 🌐 Go | 📅 2017-07-28 - Compile-time controlled logger to make your release smaller without removing debug calls.
* [go-importmap](https://github.com/donseba/go-importmap) ⭐ 17 | 🐛 0 | 🌐 Go | 📅 2026-11-01 - Generate import maps and stylesheet tags for Go templates from CDN packages, with optional vendoring.
* [go-tripper](https://github.com/rajnandan1/go-tripper) ⭐ 17 | 🐛 0 | 🌐 Go | 📅 2024-04-21 - Tripper is a circuit breaker package for Go that allows you to circuit and control the status of circuits.
* [go-countries](https://github.com/mikekonan/go-countries) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2020-12-17 - Lightweight lookup over ISO-3166 codes.
* [okrun](https://github.com/xta/okrun) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2014-10-06 - go run error steamroller.
* [release](https://github.com/tomodian/release) ⭐ 16 | 🐛 1 | 🌐 Go | 📅 2026-11-25 - CLI for Keep-a-changelog formatted changelogs.
* [go-clip](https://github.com/prashantgupta24/go-clip) ⭐ 15 | 🐛 2 | 🌐 Go | 📅 2021-02-05 - A minimalistic clipboard manager for Mac.
* [rest-go](https://github.com/edermanoel94/rest-go) ⭐ 15 | 🐛 1 | 🌐 Go | 📅 2020-08-16 - A package that provide many helpful methods for working with rest api.
* [blank](https://github.com/Henry-Sarabia/blank) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2019-07-31 - Verify or remove blanks and whitespace from strings.
* [jet](https://github.com/NicoNex/jet) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2025-03-24 - Just Edit Text: a fast and powerful tool for finding and replacing file content and names using regular expressions.
* [silk](https://github.com/chrispassas/silk) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2026-08-12 - Read silk netflow files.
* [relimpact](https://github.com/hashmap-kz/relimpact) ⭐ 13 | 🐛 15 | 🌐 Go | 📅 2026-11-23 - Fast API compatibility reports for Go projects.
* [retry](https://github.com/shafreeck/retry) ⭐ 13 | 🐛 1 | 🌐 Go | 📅 2020-02-11 - A pretty simple library to ensure your work to be done.
* [sqlz](https://github.com/rfberaldo/sqlz) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2026-08-17 - Extension for the database/sql package, adding named queries, struct scanning, and batch operations.
* [optional](https://github.com/kazhuravlev/optional) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2026-10-28 - Optional struct fields and vars.
* [statiks](https://github.com/janiltonmaciel/statiks) ⭐ 12 | 🐛 2 | 🌐 Go | 📅 2025-04-16 - Fast, zero-configuration, static HTTP filer server.
* [bleep](https://github.com/sinhashubham95/bleep) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2021-01-06 - Perform any number of actions on any set of OS signals in Go.
* [goctx](https://github.com/zerosnake0/goctx) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2020-11-24 - Get your context value with high performance.
* [loncha](https://github.com/kazu/loncha) ⭐ 11 | 🐛 2 | 🌐 Go | 📅 2026-10-03 - A high-performance slice Utilities.
* [nfdump](https://github.com/chrispassas/nfdump) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2026-08-12 - Read nfdump netflow files.
* [retry](https://github.com/percolate/retry) ⚠️ Archived - A simple but highly configurable retry package for Go.
* [go-events](https://github.com/deatil/go-events) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2026-07-21 - A go event and event'subscribe package, like wordpress hook functions.
* [abstract](https://github.com/maxbolgarin/abstract) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-07-16 - Abstractions and utilities to get rid of boilerplate code in business logic.
* [sliceconv](https://github.com/Henry-Sarabia/sliceconv) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2020-02-03 - Slice conversion between primitive types.
* [go-pkg](https://github.com/chenquan/go-pkg) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2022-06-29 - A go toolkit.
* [xpool](https://github.com/peczenyj/xpool) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - Yet another golang type safe object pool using generics.
* [lang](https://github.com/maxbolgarin/lang) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2026-07-16 - Generic one-liners to work with variables, slices and maps without boilerplate code.
* [lets-go](https://github.com/aplescia-chwy/lets-go) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2021-04-24 - Go module that provides common utilities for Cloud Native REST API development. Also contains AWS Specific utilities.
* [contem](https://github.com/maxbolgarin/contem) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2026-07-16 - Drop-in context.Context replacement for graceful shutdown Go applications.
* [go-snk](https://github.com/SharkByteSoftware/go-snk) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-11-02 - Type-safe generic helpers for slices, maps, strings, errors, JSON, HTTP, and containers, organized as small independently adoptable packages.
* [olaf](https://github.com/btnguyen2k/olaf) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2019-04-10 - Twitter Snowflake implemented in Go.
* [tik](https://github.com/andy2046/tik) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2020-10-17 - Simple and easy timing wheel package for Go.
* [go-actuator](https://github.com/sinhashubham95/go-actuator) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2025-03-19 - Production ready features for Go based web frameworks.
* [miro-cli](https://github.com/olgasafonova/miro-cli) ⭐ 3 | 🐛 1 | 🌐 Go | 📅 2026-11-30 - CLI for the Miro REST API with JSON output, dry-run mode, and a local SQLite mirror for offline board search.
* [retro](https://github.com/goioc/retro) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-09-29 - Handy retry-on-error library with extensive flexibility (backoff strategies, caps, etc).
* [topic](https://github.com/yurirocha15/topic) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-11-14 - Top-like terminal monitor for containers that shows CPU, memory, GPU and process usage against the container's cgroup limits.
* [Go-Constant](https://github.com/sajjadrabiee/go-constant) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-05-18 - Generic typed constant sets with safe string parsing for Go's missing enum type.

**[⬆ back to top](#contents)**

## UUID

*Libraries for working with UUIDs.*

* [uuid](https://github.com/google/uuid) ⭐ 6,170 | 🐛 73 | 🌐 Go | 📅 2024-11-14 - Go package for UUIDs based on RFC 4122 and DCE 1.1: Authentication and Security Services.
* [ulid](https://github.com/oklog/ulid) ⭐ 5,051 | 🐛 13 | 🌐 Go | 📅 2026-10-29 - Go implementation of ULID (Universally Unique Lexicographically Sortable Identifier).
* [xid](https://github.com/rs/xid) ⭐ 4,280 | 🐛 22 | 🌐 Go | 📅 2026-09-12 - Xid is a globally unique id generator library, ready to be safely used directly in your server code.
* [uuid](https://github.com/gofrs/uuid) ⭐ 1,811 | 🐛 15 | 🌐 Go | 📅 2026-11-25 - Implementation of Universally Unique Identifier (UUID). Supports both creation and parsing of UUIDs. Actively maintained fork of satori uuid.
* [wuid](https://github.com/edwingeng/wuid) ⭐ 542 | 🐛 3 | 🌐 Go | 📅 2024-01-26 - An extremely fast globally unique number generator.
* [sno](https://github.com/muyo/sno) ⭐ 93 | 🐛 1 | 🌐 Go | 📅 2021-11-12 - Compact, sortable and fast unique IDs with embedded metadata.
* [guid](https://github.com/sdrapkin/guid) ⭐ 75 | 🐛 1 | 🌐 Go | 📅 2026-09-16 - Fast cryptographically safe Guid generator for Go (\~10x faster than `uuid`).
* [nanoid](https://github.com/aidarkhanov/nanoid) ⭐ 62 | 🐛 0 | 🌐 Go | 📅 2022-09-21 - A tiny and efficient Go unique string ID generator.
* [goid](https://github.com/jakehl/goid) ⭐ 41 | 🐛 1 | 🌐 Go | 📅 2019-02-18 - Generate and Parse RFC4122 compliant V4 UUIDs.
* [nanoid](https://github.com/sixafter/nanoid) ⭐ 37 | 🐛 0 | 🌐 Go | 📅 2026-11-11 - Efficient, cryptographically secure generator for fast, concurrent NanoID and UUID creation.
* [gouid](https://github.com/twharmon/gouid) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2026-02-06 - Generate cryptographically secure random string IDs with just one allocation.
* [uuid](https://github.com/agext/uuid) ⭐ 18 | 🐛 0 | 🌐 Go | 📅 2020-03-12 - Generate, encode, and decode UUIDs v1 with fast or cryptographic-quality random node identifier.
* [uuidcheck](https://github.com/ashwingopalsamy/uuidcheck) ⭐ 6 | 🐛 0 | 🌐 Go | 📅 2024-12-08 - A tiny, dependency-free Go library that validates UUIDs against standard RFC 4122 formatting, converts UUIDv7() into UTC timestamps.
* [fastuuid](https://github.com/rekby/fastuuid) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2023-02-28 - Fast generate UUIDv4 as string or bytes.
* [uniq](https://gitlab.com/skilstak/code/go/uniq) - No hassle safe, fast unique identifiers with commands.

**[⬆ back to top](#contents)**

## Validation

*Libraries for validation.*

* [validator](https://github.com/go-playground/validator) ⭐ 20,245 | 🐛 355 | 🌐 Go | 📅 2026-12-01 - Go Struct and Field validation, including Cross Field, Cross Struct, Map, Slice and Array diving.
* [govalidator](https://github.com/asaskevich/govalidator) ⭐ 6,198 | 🐛 177 | 🌐 Go | 📅 2026-11-25 - Validators and sanitizers for strings, numerics, slices and structs.
* [ozzo-validation](https://github.com/go-ozzo/ozzo-validation) ⭐ 4,158 | 🐛 27 | 🌐 Go | 📅 2026-10-27 - Supports validation of various data types (structs, strings, maps, slices, etc.) with configurable and extensible validation rules specified in usual code constructs instead of struct tags.
* [govalidator](https://github.com/thedevsaddam/govalidator) ⭐ 1,344 | 🐛 42 | 🌐 Go | 📅 2024-05-12 - Validate Golang request data with simple rules. Highly inspired by Laravel's request validation.
* [Zog](https://github.com/Oudwins/zog) ⭐ 1,222 | 🐛 13 | 🌐 Go | 📅 2026-08-30 - A [Zod](https://github.com/colinhacks/zod) ⭐ 44,572 | 🐛 136 | 🌐 TypeScript | 📅 2026-12-02 inspired schema builder for runtime value parsing and validation.
  **[⬆ back to top](#contents)**
* [validate](https://github.com/gookit/validate) ⭐ 1,167 | 🐛 3 | 🌐 Go | 📅 2026-11-29 - Go package for data validation and filtering. support validate Map, Struct, Request(Form, JSON, url.Values, Uploaded Files) data and more features.
* [gody](https://github.com/guiferpa/gody) ⭐ 179 | 🐛 0 | 🌐 Go | 📅 2025-05-30 - :balloon: A lightweight struct validator for Go.
* [jio](https://github.com/faceair/jio) ⭐ 126 | 🐛 3 | 🌐 Go | 📅 2024-07-04 - jio is a json schema validator similar to [joi](https://github.com/hapijs/joi) ⭐ 21,166 | 🐛 217 | 🌐 JavaScript | 📅 2026-11-04.
* [govalid](https://github.com/twharmon/govalid) ⭐ 120 | 🐛 0 | 🌐 Go | 📅 2026-06-05 - Fast, tag-based validation for structs.
* [checkdigit](https://github.com/osamingo/checkdigit) ⭐ 114 | 🐛 4 | 🌐 Go | 📅 2025-03-28 - Provide check digit algorithms (Luhn, Verhoeff, Damm) and calculators (ISBN, EAN, JAN, UPC, etc.).
* [validate](https://github.com/gobuffalo/validate) ⭐ 94 | 🐛 0 | 🌐 Go | 📅 2022-09-26 - This package provides a framework for writing validations for Go applications.
* [shak](https://github.com/yashx/shak) ⭐ 64 | 🐛 0 | 🌐 Go | 📅 2026-10-16 - Type-safe validation built from generic, composable rule functions, without reflection or struct tags.
* [checker](https://github.com/cinar/checker) ⭐ 58 | 🐛 5 | 🌐 Go | 📅 2026-11-04 - Zero-dependency input validation and in-place normalization with struct tags, 23 locales, and JSON Schema generation.
* [govy](https://github.com/nobl9/govy) ⭐ 56 | 🐛 11 | 🌐 Go | 📅 2026-11-29 - strongly-typed validation rules over functional interface, powered by generics and reflection free with heavy focus on crafting clear and information-rich error messages.
* [go-validator](https://github.com/tiendc/go-validator) ⭐ 34 | 🐛 0 | 🌐 Go | 📅 2024-11-27 - Validation library using Generics.
* [valix](https://github.com/marrow16/valix) ⭐ 32 | 🐛 0 | 🌐 Go | 📅 2025-04-03 Go package for validating requests
* [hvalid](https://github.com/lyonnee/hvalid) ⭐ 14 | 🐛 1 | 🌐 Go | 📅 2026-10-20 hvalid is a lightweight validation library written in Go language. It provides a custom validator interface and a series of common validation functions to help developers quickly implement data validation.
* [Validator](https://github.com/go-the-way/validator) ⭐ 7 | 🐛 0 | 🌐 Go | 📅 2024-08-16 - A lightweight model validator written in Go.Contains VFs:Min, Max, MinLength, MaxLength, Length, Enum, Regex.
* [vx](https://github.com/sevlyar/vx) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-10-02 - Validation built from small, composable checks with zero dependencies and a reconstructable error path.

## Version Control

*Libraries for version control.*

* [go-git](https://github.com/go-git/go-git) ⭐ 7,869 | 🐛 316 | 🌐 Go | 📅 2026-12-02 - highly extensible Git implementation in pure Go.
* [hercules](https://github.com/src-d/hercules) ⭐ 2,809 | 🐛 50 | 🌐 Go | 📅 2023-02-07 - gaining advanced insights from Git repository history.
* [git2go](https://github.com/libgit2/git2go) ⭐ 2,003 | 🐛 84 | 🌐 Go | 📅 2024-03-04 - Go bindings for libgit2.
* [ggc](https://github.com/bmf-san/ggc) ⭐ 288 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - A Git CLI tool with both traditional command-line and interactive incremental-search UI, workflow support, and configurable keybindings.
* [githooks](https://github.com/gabyx/githooks) ⭐ 133 | 🐛 18 | 🌐 Go | 📅 2026-11-10 - Per-repo and shared Git hooks with version control and auto update.
* [go-vcs](https://github.com/sourcegraph/go-vcs) ⭐ 82 | 🐛 22 | 🌐 Go | 📅 2026-09-16 - manipulate and inspect VCS repositories in Go.
* [froggit-go](https://github.com/jfrog/froggit-go) ⭐ 54 | 🐛 32 | 🌐 Go | 📅 2026-12-02 - Froggit-Go is a Go library, allowing to perform actions on VCS providers.
* [git-courer](https://github.com/Alejandro-M-P/git-courer) ⭐ 46 | 🐛 3 | 🌐 Go | 📅 2026-11-27 - Local MCP server for Git operations using Ollama to save tokens and prevent secret leakage.
* [hgo](https://github.com/beyang/hgo) ⭐ 16 | 🐛 0 | 🌐 Go | 📅 2015-08-25 - Hgo is a collection of Go packages providing read-access to local Mercurial repositories.
* [cli](https://gitlab.com/gitlab-org/cli) - An open-source GitLab command line tool bringing GitLab's cool features to your command line.

**[⬆ back to top](#contents)**

## Video

*Libraries for manipulating video.*

* [goav](https://github.com/giorgisio/goav) ⭐ 2,133 | 🐛 48 | 🌐 Go | 📅 2022-05-19 - Comprehensive Go bindings for FFmpeg.
* [gortsplib](https://github.com/aler9/gortsplib) ⭐ 949 | 🐛 28 | 🌐 Go | 📅 2026-12-01 - Pure Go RTSP server and client library.
* [gmf](https://github.com/3d0c/gmf) ⭐ 929 | 🐛 49 | 🌐 Go | 📅 2022-09-06 - Go bindings for FFmpeg av\* libraries.
* [go-astiav](https://github.com/asticode/go-astiav) ⭐ 751 | 🐛 0 | 🌐 Go | 📅 2026-10-29 - Better C bindings for ffmpeg in GO.
* [go-astisub](https://github.com/asticode/go-astisub) ⭐ 728 | 🐛 9 | 🌐 Go | 📅 2026-12-02 - Manipulate subtitles in GO (.srt, .stl, .ttml, .webvtt, .ssa/.ass, teletext, .smi, etc.).
* [mp4ff](https://github.com/Eyevinn/mp4ff) ⭐ 670 | 🐛 5 | 🌐 Go | 📅 2026-12-01 - Library and tools for working with MP4 files containing video, audio, subtitles, or metadata.
* [go-astits](https://github.com/asticode/go-astits) ⭐ 619 | 🐛 11 | 🌐 Go | 📅 2026-11-02 - Parse and demux MPEG Transport Streams (.ts) natively in GO.
* [libvlc-go](https://github.com/adrg/libvlc-go) ⭐ 509 | 🐛 10 | 🌐 Go | 📅 2026-11-24 - Go bindings for libvlc 2.X/3.X/4.X (used by the VLC media player).
* [v4l](https://github.com/korandiz/v4l) ⭐ 89 | 🐛 2 | 🌐 Go | 📅 2024-03-22 - Video capture library for Linux, written in Go.
* [hls-m3u8](https://github.com/Eyevinn/hls-m3u8) ⭐ 74 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Parser and generator for HLS (M3U8) playlists; kept up to date with the spec.
* [onvif-go](https://github.com/0x524a/onvif-go) ⭐ 46 | 🐛 2 | 🌐 Go | 📅 2026-12-02 - ONVIF client, WS-Discovery and virtual camera server for IP cameras.
* [mpeg-ts-analyzer](https://github.com/small-teton/mpeg-ts-analyzer) ⭐ 43 | 🐛 3 | 🌐 Go | 📅 2026-12-02 - Analyzer for MPEG-2 Transport Streams that checks PCR timing compliance and dumps low-level TS, PSI, and PES structures.
* [go-mpd](https://github.com/unki2aut/go-mpd) ⭐ 32 | 🐛 0 | 🌐 Go | 📅 2025-06-10 - Parser and generator library for MPEG-DASH manifest files.
* [mosaic](https://github.com/farshidrezaei/mosaic) ⭐ 28 | 🐛 2 | 🌐 Go | 📅 2026-08-31 - Predictable, production-ready Adaptive Bitrate (ABR) video packaging for Go (HLS & DASH CMAF).
* [manifestor](https://github.com/alanzng/manifestor) ⭐ 11 | 🐛 1 | 🌐 Go | 📅 2026-07-20 - Zero-dependency library for parsing, filtering, transforming, and building HLS and DASH manifests.
* [rtspeek](https://github.com/0x524a/rtspeek) ⭐ 2 | 🐛 1 | 🌐 Go | 📅 2026-11-29 - Library and CLI for probing RTSP streams and reporting reachability, latency, codecs, and resolutions.
* [subgo](https://github.com/kianelbo/subgo) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-11 - Library and CLI for working with subtitles (.srt, .ass, .webvtt, etc.).

**[⬆ back to top](#contents)**

## Web Frameworks

*Full stack web frameworks.*

* [Gin](https://github.com/gin-gonic/gin) ⭐ 89,658 | 🐛 844 | 🌐 Go | 📅 2026-11-28 - Gin is a web framework written in Go! It features a martini-like API with much better performance, up to 40 times faster. If you need performance and good productivity.
* [Fiber](https://github.com/gofiber/fiber) ⭐ 40,384 | 🐛 23 | 🌐 Go | 📅 2026-12-02 - An Express.js inspired web framework build on Fasthttp.
* [Echo](https://github.com/labstack/echo) ⭐ 32,871 | 🐛 95 | 🌐 Go | 📅 2026-11-20 - High performance, minimalist Go web framework.
* [Beego](https://github.com/beego/beego) ⭐ 32,447 | 🐛 28 | 🌐 Go | 📅 2026-11-13 - beego is an open-source, high-performance web framework for the Go programming language.
* [GoFr](https://github.com/gofr-dev/gofr) ⭐ 20,773 | 🐛 194 | 🌐 Go | 📅 2026-12-02 - Gofr is an opinionated microservice development framework.
* [GoFrame](https://github.com/gogf/gf) ⭐ 13,321 | 🐛 91 | 🌐 Go | 📅 2026-12-02 - GoFrame is a modular, powerful, high-performance and enterprise-class application development framework of Golang.
* [Revel](https://github.com/revel/revel) ⭐ 13,207 | 🐛 94 | 🌐 Go | 📅 2023-10-28 - High-productivity web framework for the Go language.
* [Hertz](https://github.com/cloudwego/hertz) ⭐ 7,413 | 🐛 61 | 🌐 Go | 📅 2026-12-01 - A high-performance and strong-extensibility Go HTTP framework that helps developers build microservices.
* [Goa](https://github.com/goadesign/goa) ⭐ 6,122 | 🐛 44 | 🌐 Go | 📅 2026-11-30 - Goa provides a holistic approach for developing remote APIs and microservices in Go.
* [goravel](https://github.com/goravel/goravel) ⭐ 4,949 | 🐛 40 | 🌐 Go | 📅 2026-11-28 - A Laravel-inspired web framework with ORM, authentication, queue, task scheduling, and more built-in features.
* [Huma](https://github.com/danielgtaylor/huma/) ⭐ 4,577 | 🐛 121 | 🌐 Go | 📅 2026-11-29 - Framework for modern REST/GraphQL APIs with built-in OpenAPI 3, generated documentation, and a CLI.
* [shadcn-templ](https://github.com/axadrn/shadcn-templ) ⭐ 1,812 | 🐛 0 | 🌐 templ | 📅 2026-12-02 - Unofficial shadcn/ui port for Go and templ: accessible UI components with CLI and registry.
* [Goyave](https://github.com/go-goyave/goyave) ⭐ 1,786 | 🐛 15 | 🌐 Go | 📅 2026-11-05 - Feature-complete REST API framework aimed at clean code and fast development, with powerful built-in functionalities.
* [Fuego](https://github.com/go-fuego/fuego) ⭐ 1,780 | 🐛 17 | 🌐 Go | 📅 2026-11-27 - The framework for busy Go developers! Web framework generating OpenAPI 3 spec from source code.
* [Atreugo](https://github.com/savsgio/atreugo) ⭐ 1,301 | 🐛 8 | 🌐 Go | 📅 2026-10-20 - High performance and extensible micro web framework with zero memory allocations in hot paths.
* [Yokai](https://github.com/ankorstore/yokai) ⭐ 839 | 🐛 4 | 🌐 Go | 📅 2026-10-21 - Simple, modular, and observable Go framework for backend applications.
* [iWF](https://github.com/indeedeng/iwf) ⭐ 664 | 🐛 79 | 🌐 Go | 📅 2026-11-20 - iWF is an all-in-one platform for developing long-running business processes. It offers a convenient abstraction for utilizing databases, ElasticSearch, message queues, durable timers, and more, with a clean, simple, and user-friendly interface.
* [Flamingo Commerce](https://github.com/i-love-flamingo/flamingo-commerce) ⭐ 596 | 🐛 34 | 🌐 Go | 📅 2026-11-26 - Providing e-commerce features using clean architecture like DDD and ports and adapters, that you can use to build flexible e-commerce applications.
* [Fastschema](https://github.com/fastschema/fastschema) ⭐ 576 | 🐛 33 | 🌐 Go | 📅 2026-07-11 - A flexible Go web framework and Headless CMS.
* [rk-boot](https://github.com/rookie-ninja/rk-boot) ⭐ 565 | 🐛 14 | 🌐 Go | 📅 2024-10-04 - A bootstrapper library for building enterprise go microservice with Gin and gRPC quickly and easily.
* [Flamingo](https://github.com/i-love-flamingo/flamingo) ⭐ 562 | 🐛 50 | 🌐 Go | 📅 2026-11-30 - Framework for pluggable web projects. Including a concept for modules and offering features for DI, Configareas, i18n, template engines, graphql, observability, security, events, routing & reverse routing etc.
* [uAdmin](https://github.com/uadmin/uadmin) ⭐ 356 | 🐛 23 | 🌐 Go | 📅 2026-07-13 - Fully featured web framework for Golang, inspired by Django.
* [WebGo](https://github.com/naughtygopher/webgo) ⭐ 309 | 🐛 1 | 🌐 Go | 📅 2026-11-13 - A micro-framework to build web apps with handler chaining, middleware, and context injection. With standard library-compliant HTTP handlers (i.e., `http.HandlerFunc`)..
* [Ginrpc](https://github.com/xxjwxc/ginrpc) ⭐ 303 | 🐛 13 | 🌐 Go | 📅 2026-11-18 - Gin parameter automatic binding tool,gin rpc tools.
* [Andurel](https://github.com/mbvlabs/andurel) ⭐ 227 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - Rails-inspired full-stack Go web framework with scaffolding, database tooling, and server-rendered or Inertia frontends.
* [hiboot](https://github.com/hidevopsio/hiboot) ⭐ 179 | 🐛 2 | 🌐 Go | 📅 2026-06-08 - hiboot is a high performance web application framework with auto configuration and dependency injection support.
* [Gone](https://github.com/gone-io/gone) ⭐ 131 | 🐛 2 | 🌐 Go | 📅 2025-12-15 - A lightweight dependency injection and web framework inspired by Spring.
* [patron](https://github.com/beatlabs/patron) ⭐ 127 | 🐛 14 | 🌐 Go | 📅 2026-12-02 - Patron is a microservice framework following best cloud practices with a focus on productivity.
* [Microservice](https://github.com/claygod/microservice) ⭐ 123 | 🐛 0 | 🌐 Go | 📅 2026-08-05 - The framework for the creation of microservices, written in Golang.
* [doors](https://github.com/doors-dev/doors) ⭐ 122 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Server-driven framework for building stateful, reactive web applications entirely in Go.
* [Barf](https://github.com/opensaucerer/barf) ⭐ 103 | 🐛 11 | 🌐 Go | 📅 2024-08-14 - Basically, A Remarkable Framework for building JSON-based web APIs. It is entirely unobtrusive and re-invents no wheel. It is crafted such that getting started is easy and quick while being flexible enough for more complex use cases.
* [rux](https://github.com/gookit/rux) ⭐ 101 | 🐛 1 | 🌐 Go | 📅 2026-11-17 - Simple and fast web framework for build golang HTTP applications.
* [Xun](https://github.com/yaitoo/xun) ⭐ 93 | 🐛 2 | 🌐 Go | 📅 2026-11-17 - Web framework built on Go's built-in html/template and net/http package’s router. It is designed to be lightweight, fast, and easy to use while providing a simple and intuitive API for building web applications with advanced features such as middleware, routing, and template rendering.
* [Don](https://github.com/abemedia/go-don) ⭐ 59 | 🐛 15 | 🌐 Go | 📅 2026-12-01 - A highly performant and simple to use API framework.
* [httpsuite](https://github.com/rluders/httpsuite) ⭐ 43 | 🐛 0 | 🌐 Go | 📅 2026-10-23 - HTTP request parsing and RFC 9457 problem responses for Go, with a stdlib-only core and optional validation.
* [Ronykit](https://github.com/clubpay/ronykit) ⭐ 38 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Web framework with pluggable architecture and very performant.
* [go-api-boot](https://github.com/SaiNageswarS/go-api-boot) ⭐ 35 | 🐛 0 | 🌐 Go | 📅 2026-11-21 - A gRpc-first micro-service framework. Features include ODM support for Mongo, cloud resource support (AWS/Azure/Google), and a fluent dependency injection which is customized for gRpc. Additionally, grpc-web is supported directly, enabling browser access to all gRpc APIs without a proxy.
* [Lit](https://github.com/jvcoutinho/lit) ⭐ 28 | 🐛 0 | 🌐 Go | 📅 2024-02-27 - Highly performant declarative web framework for Golang, aiming for simplicity and quality of life.
* [Goshtoso](https://github.com/araihu/goshtoso) ⭐ 25 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Server-rendered UI components for Go applications, built with templ, Tailwind CSS, HTMX, and Alpine.js.
* [NotNet](https://github.com/nottechdm/notnet) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-08-29 - A lightweight Go framework for building fast, ergonomic RESTful APIs with middleware and flexible routing.
* [togo](https://github.com/togo-framework/togo) ⭐ 8 | 🐛 2 | 🌐 Go | 📅 2026-10-15 - Full-stack framework that ships your Go backend and React frontend as a single binary; a Laravel-artisan-grade CLI.
* [BunGo](https://github.com/piotr-nierobisz/BunGo) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-10-29 - Full-stack framework pairing Go handlers with React (JSX/TSX) views compiled by an embedded esbuild, with no Node.js toolchain required.
* [aichteeteapee](https://github.com/psyb0t/aichteeteapee) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-11-28 - Batteries-included HTTP server library with a router, middleware stack, WebSocket hubs, file uploads, and OpenAPI validation.
* [Confetti Framework](https://confetti-framework.github.io/docs/) - Confetti is a Go web application framework with an expressive, elegant syntax. Confetti combines the elegance of Laravel and the simplicity of Go.
* [Pnutmux](https://gitlab.com/fruitygo/pnutmux) - Pnutmux is a powerful Go web framework that uses regex for matching and handling HTTP requests. It offers features such as CORS handling, structured logging, URL parameters extraction, middlewares, and concurrency limiting.

**[⬆ back to top](#contents)**

### Middlewares

#### Actual middlewares

* [CORS](https://github.com/rs/cors) ⭐ 2,900 | 🐛 32 | 🌐 Go | 📅 2026-11-19 - Easily add CORS capabilities to your API.
* [Tollbooth](https://github.com/didip/tollbooth) ⭐ 2,848 | 🐛 7 | 🌐 Go | 📅 2026-12-02 - Rate limit HTTP request handler.
* [Limiter](https://github.com/ulule/limiter) ⭐ 2,345 | 🐛 19 | 🌐 Go | 📅 2024-12-10 - Dead simple rate limit middleware for Go.
* [go-fault](https://github.com/github/go-fault) ⭐ 556 | 🐛 1 | 🌐 Go | 📅 2026-11-19 - Fault injection middleware for Go.
* [ln-paywall](https://github.com/philippgille/ln-paywall) ⭐ 157 | 🐛 18 | 🌐 Go | 📅 2019-02-24 - Go middleware for monetizing APIs on a per-request basis with the Lightning Network (Bitcoin).
* [gorl](https://github.com/AliRizaAynaci/gorl) ⭐ 149 | 🐛 0 | 🌐 Go | 📅 2026-11-30 - Modular rate limiter with in-memory and atomic Redis Lua backends, four algorithms, and HTTP/Gin/Fiber/Echo middleware.
* [XFF](https://github.com/sebest/xff) ⭐ 99 | 🐛 6 | 🌐 Go | 📅 2022-01-18 - Handle `X-Forwarded-For` header and friends.
* [rk-grpc](https://github.com/rookie-ninja/rk-grpc) ⭐ 80 | 🐛 4 | 🌐 Go | 📅 2023-10-31 - Middleware for gRPC with logging, metrics, auth, tracing etc.
* [rk-gin](https://github.com/rookie-ninja/rk-gin) ⭐ 51 | 🐛 1 | 🌐 Go | 📅 2024-04-09 - Middleware for Gin framework with logging, metrics, auth, tracing etc.
* [formjson](https://github.com/rs/formjson) ⭐ 38 | 🐛 0 | 🌐 Go | 📅 2015-12-17 - Transparently handle JSON input as a standard form POST.
* [client-timing](https://github.com/posener/client-timing) ⭐ 25 | 🐛 1 | 🌐 Go | 📅 2020-03-13 - An HTTP client for Server-Timing header.
* [echo-middleware](https://github.com/faabiosr/echo-middleware) ⭐ 16 | 🐛 1 | 🌐 Go | 📅 2024-12-11 - Middleware for Echo framework with logging and metrics.
* [mid](https://github.com/bobg/mid) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2025-10-04 - Miscellaneous HTTP middleware features: idiomatic error return from handlers; receive/respond with JSON data; request tracing; and more.
* [apitally](https://github.com/apitally/apitally-go) ⭐ 8 | 🐛 2 | 🌐 Go | 📅 2026-11-28 - API monitoring and analytics middleware with metrics, logging, and alerts. Works with Chi, Echo, Fiber, and Gin.

#### Libraries for creating HTTP middlewares

* [negroni](https://github.com/urfave/negroni) ⭐ 7,526 | 🐛 10 | 🌐 Go | 📅 2026-11-27 - Idiomatic HTTP middleware for Golang.
* [alice](https://github.com/justinas/alice) ⭐ 3,375 | 🐛 12 | 🌐 Go | 📅 2024-06-06 - Painless middleware chaining for Go.
* [render](https://github.com/unrolled/render) ⭐ 1,998 | 🐛 1 | 🌐 Go | 📅 2026-09-14 - Go package for easily rendering JSON, XML, and HTML template responses.
* [stats](https://github.com/thoas/stats) ⭐ 594 | 🐛 8 | 🌐 Go | 📅 2022-12-12 - Go middleware that stores various information about your web application.
* [interpose](https://github.com/carbocation/interpose) ⭐ 290 | 🐛 1 | 🌐 Go | 📅 2016-12-06 - Minimalist net/http middleware for golang.
* [renderer](https://github.com/thedevsaddam/renderer) ⭐ 260 | 🐛 0 | 🌐 Go | 📅 2026-04-22 - Simple, lightweight and faster response (JSON, JSONP, XML, YAML, HTML, File) rendering package for Go.
* [muxchain](https://github.com/stephens2424/muxchain) ⭐ 205 | 🐛 1 | 🌐 Go | 📅 2019-03-19 - Lightweight middleware for net/http.
* [gores](https://github.com/alioygur/gores) ⭐ 106 | 🐛 0 | 🌐 Go | 📅 2021-01-01 - Go package that handles HTML, JSON, XML and etc. responses. Useful for RESTful APIs.
* [mediary](https://github.com/HereMobilityDevelopers/mediary) ⭐ 87 | 🐛 0 | 🌐 Go | 📅 2020-06-24 - add interceptors to `http.Client` to allow dumping/shaping/tracing/... of requests/responses.
* [chain](https://github.com/codemodus/chain) ⭐ 60 | 🐛 0 | 🌐 Go | 📅 2018-08-25 - Handler wrapper chaining with scoped data (net/context-based "middleware").
* [catena](https://github.com/codemodus/catena) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2018-08-25 - http.Handler wrapper catenation (same API as "chain").

**[⬆ back to top](#contents)**

### Routers

* [chi](https://github.com/go-chi/chi) ⭐ 23,236 | 🐛 170 | 🌐 Go | 📅 2026-11-07 - Small, fast and expressive HTTP router built on net/context.
* [mux](https://github.com/gorilla/mux) ⭐ 21,832 | 🐛 50 | 🌐 Go | 📅 2024-08-15 - Powerful URL router and dispatcher for golang.
* [httprouter](https://github.com/julienschmidt/httprouter) ⭐ 17,143 | 🐛 88 | 🌐 Go | 📅 2024-07-22 - High performance router. Use this and the standard http handlers to form a very high performance web framework.
* [gocraft/web](https://github.com/gocraft/web) ⭐ 1,522 | 🐛 24 | 🌐 Go | 📅 2020-10-01 - Mux and middleware package in Go.
* [Bone](https://github.com/go-zoo/bone) ⭐ 1,281 | 🐛 3 | 🌐 Go | 📅 2019-05-06 - Lightning Fast HTTP Multiplexer.
* [Goji](https://github.com/goji/goji) ⭐ 973 | 🐛 6 | 🌐 Go | 📅 2022-07-26 - Goji is a minimalistic and flexible HTTP request multiplexer with support for `net/context`.
* [fasthttprouter](https://github.com/buaazp/fasthttprouter) ⭐ 867 | 🐛 19 | 🌐 Go | 📅 2019-04-25 - High performance router forked from `httprouter`. The first router fit for `fasthttp`.
* [httptreemux](https://github.com/dimfeld/httptreemux) ⚠️ Archived - High-speed, flexible tree-based HTTP router for Go. Inspiration from httprouter.
* [xujiajun/gorouter](https://github.com/xujiajun/gorouter) ⭐ 523 | 🐛 0 | 🌐 Go | 📅 2019-09-27 - A simple and fast HTTP router for Go.
* [ozzo-routing](https://github.com/go-ozzo/ozzo-routing) ⭐ 453 | 🐛 8 | 🌐 Go | 📅 2026-10-27 - An extremely fast Go (golang) HTTP router that supports regular expression route matching. Comes with full support for building RESTful APIs.
* [lars](https://github.com/go-playground/lars) ⭐ 383 | 🐛 1 | 🌐 Go | 📅 2019-05-15 - Is a lightweight, fast and extensible zero allocation HTTP router for Go used to create customizable frameworks.
* [Siesta](https://github.com/VividCortex/siesta) ⭐ 347 | 🐛 0 | 🌐 Go | 📅 2023-12-12 - Composable framework to write middleware and handlers.
* [vestigo](https://github.com/husobee/vestigo) ⭐ 264 | 🐛 12 | 🌐 Go | 📅 2020-10-08 - Performant, stand-alone, HTTP compliant URL Router for go web applications.
* [gowww/router](https://github.com/gowww/router) ⭐ 185 | 🐛 0 | 🌐 Go | 📅 2026-11-03 - Lightning fast HTTP router fully compatible with the net/http.Handler interface.
* [GoRouter](https://github.com/vardius/gorouter) ⭐ 153 | 🐛 4 | 🌐 Go | 📅 2026-12-02 - GoRouter is a Server/API micro framework, HTTP request router, multiplexer, mux that provides request router with middleware supporting `net/context`.
* [pure](https://github.com/go-playground/pure) ⭐ 153 | 🐛 0 | 🌐 Go | 📅 2023-07-13 - Is a lightweight HTTP router that sticks to the std "net/http" implementation.
* [alien](https://github.com/gernest/alien) ⭐ 134 | 🐛 3 | 🌐 Go | 📅 2024-03-24 - Lightweight and fast http router from outer space.
* [violetear](https://github.com/nbari/violetear) ⚠️ Archived - Go HTTP router.
* [Bxog](https://github.com/claygod/Bxog) ⭐ 104 | 🐛 0 | 🌐 Go | 📅 2026-06-26 - Simple and fast HTTP router for Go. It works with routes of varying difficulty, length and nesting. And he knows how to create a URL from the received parameters.
* [xmux](https://github.com/rs/xmux) ⭐ 100 | 🐛 2 | 🌐 Go | 📅 2017-06-09 - High performance muxer based on `httprouter` with `net/context` support.
* [goblin](https://github.com/bmf-san/goblin) ⭐ 82 | 🐛 1 | 🌐 Go | 📅 2026-10-20 - A golang http router based on trie tree.
* [ngamux](https://github.com/ngamux/ngamux) ⭐ 71 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - Simple HTTP router for Go.
* [bellt](https://github.com/GuilhermeCaruso/bellt) ⭐ 55 | 🐛 0 | 🌐 Go | 📅 2022-07-18 - A simple Go HTTP router.
* [FastRouter](https://github.com/razonyang/fastrouter) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2017-11-03 - a fast, flexible HTTP router written in Go.
* [GoLobby/Router](https://github.com/golobby/router) ⭐ 22 | 🐛 2 | 🌐 Go | 📅 2022-03-30 - GoLobby Router is a lightweight yet powerful HTTP router for the Go programming language.
* [nchi](https://github.com/muir/nchi) ⭐ 19 | 🐛 6 | 🌐 Go | 📅 2026-11-23 - chi-like router built on httprouter with dependency injection based middleware wrappers
* [fursy](https://github.com/coregx/fursy) ⭐ 16 | 🐛 4 | 🌐 Go | 📅 2026-11-25 - HTTP router with type-safe generic handlers, automatic OpenAPI 3.1 generation from code, and RFC 9457 error responses.
* [Fox](https://github.com/fox-toolkit/fox) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2026-11-19 - A high-performance HTTP router for building reverse proxies and API gateways, with first-class support for mutating routes at runtime.
* [goroute](https://github.com/goroute/route) ⭐ 9 | 🐛 1 | 🌐 Go | 📅 2019-12-23 - Simple yet powerful HTTP request multiplexer.
* [apex](https://github.com/vroomy/apex) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-10-19 - High-performance, zero-allocation HTTP router with trie-based routing and SIMD-accelerated path matching.
* [go-router](https://github.com/donseba/go-router) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-11-17 - Router on top of net/http's ServeMux with named routes, groups, mounts, host routing and middleware.

**[⬆ back to top](#contents)**

## WebAssembly

* [tinygo](https://github.com/tinygo-org/tinygo) ⭐ 18,108 | 🐛 545 | 🌐 Go | 📅 2026-12-02 - Go compiler for small places. Microcontrollers, WebAssembly, and command-line tools. Based on LLVM.
* [wasmtime-go](https://github.com/bytecodealliance/wasmtime-go) ⭐ 924 | 🐛 42 | 🌐 Go | 📅 2026-11-20 - Go bindings for the Wasmtime WebAssembly runtime (WASI support, JIT/AOT, secure and fast embedding).
* [dom](https://github.com/dennwc/dom) ⭐ 506 | 🐛 10 | 🌐 Go | 📅 2019-09-26 - DOM library.
* [go-canvas](https://github.com/markfarnan/go-canvas) ⭐ 269 | 🐛 4 | 🌐 Go | 📅 2020-12-09 - Library to use HTML5 Canvas, with all drawing within go code.
* [wasmbrowsertest](https://github.com/agnivade/wasmbrowsertest) ⭐ 213 | 🐛 7 | 🌐 Go | 📅 2026-06-09 - Run Go WASM tests in your browser.
* [Extism Go SDK](https://github.com/extism/go-sdk) ⭐ 187 | 🐛 7 | 🌐 Go | 📅 2026-12-01 - Universal, cross-language WebAssembly framework for building plug-in systems and polyglot apps.
* [webapi](https://github.com/gowebapi/webapi) ⭐ 187 | 🐛 1 | 🌐 Go | 📅 2026-10-08 - Bindings for DOM and HTML generated from WebIDL.
* [vert](https://github.com/norunners/vert) ⭐ 108 | 🐛 2 | 🌐 Go | 📅 2022-12-03 - Interop between Go and JS values.

**[⬆ back to top](#contents)**

## Webhooks Server

* [webhook](https://github.com/adnanh/webhook) ⭐ 12,245 | 🐛 130 | 🌐 Go | 📅 2026-09-04 - Tool which allows user to create HTTP endpoints (hooks) that execute commands on the server.
* [WebhookX](https://github.com/webhookx-io/webhookx) ⭐ 301 | 🐛 11 | 🌐 Go | 📅 2026-10-17 - A webhooks gateway for message receiving, processing, and reliable delivering.
* [webhooked](https://github.com/42Atomys/webhooked) ⭐ 43 | 🐛 8 | 🌐 Go | 📅 2025-08-29 - A webhook receiver on steroids: handle, secure, format and store a Webhook payload has never been easier.
* [HookRun](https://github.com/bluvenr/hookrun) ⭐ 11 | 🐛 1 | 🌐 Go | 📅 2026-11-24 - Lightweight webhook action engine (\~3MB single binary, zero deps) that executes commands and scripts from YAML rules with token/HMAC/IP auth and hot reload.

**[⬆ back to top](#contents)**

## Windows

* [go-ole](https://github.com/go-ole/go-ole) ⭐ 1,328 | 🐛 5 | 🌐 Go | 📅 2026-10-12 - Win32 OLE implementation for golang.
* [d3d9](https://github.com/gonutz/d3d9) ⭐ 165 | 🐛 0 | 🌐 Go | 📅 2025-06-28 - Go bindings for Direct3D9.
* [windowsupdate](https://github.com/ceshihao/windowsupdate) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2026-06-29 - A Golang binding for Windows Update Agent API using go-ole.
* [gosddl](https://github.com/MonaxGT/gosddl) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2019-04-30 - Converter from SDDL-string to user-friendly JSON. SDDL consist of four part: Owner, Primary Group, DACL, SACL.

**[⬆ back to top](#contents)**

## Workflow Frameworks

*Libraries for creating Workflows.*

* [Dagu](https://github.com/dagucloud/dagu) ⭐ 4,738 | 🐛 232 | 🌐 Go | 📅 2026-12-02 - Workflow engine that runs DAGs of commands, containers, and HTTP calls defined in YAML.
* [go-taskflow](https://github.com/noneback/go-taskflow) ⭐ 644 | 🐛 0 | 🌐 Go | 📅 2026-08-16 - A taskflow-like General-purpose Task-parallel Programming Framework with integrated visualizer and profiler.
* [Cadence-client](https://github.com/uber-go/cadence-client) ⭐ 381 | 🐛 80 | 🌐 Go | 📅 2026-11-30 - A framework for authoring workflows and activities running on top of the Cadence orchestration engine made by Uber.
* [workflow](https://github.com/luno/workflow) ⭐ 265 | 🐛 5 | 🌐 Go | 📅 2026-11-05 - A tech stack agnostic Event Driven Workflow framework.
* [Flowbaker](https://github.com/flowbaker/flowbaker) ⭐ 205 | 🐛 2 | 🌐 Go | 📅 2026-06-02 - Self-hosted execution engine for building, connecting, and automating no-code workflows.
* [go-dag](https://github.com/rhosocial/go-dag) ⭐ 43 | 🐛 2 | 🌐 Go | 📅 2024-08-17 - A framework developed in Go that manages the execution of workflows described by directed acyclic graphs.
* [GopherFlow](https://github.com/RealZimboGuy/gopherflow) ⭐ 14 | 🐛 3 | 🌐 Go | 📅 2026-12-02 - Durable workflow engine with a built-in web console, backed by Postgres, MySQL or SQLite.
* [durable-go](https://github.com/agenticenv/durable-go) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-11-16 - Durable execution engine for single-process Go apps and AI agents, with zero dependencies.

**[⬆ back to top](#contents)**

## XML

*Libraries and tools for manipulating XML.*

* [zek](https://github.com/miku/zek) ⭐ 820 | 🐛 9 | 🌐 Go | 📅 2026-04-23 - Generate a Go struct from XML.
* [xpath](https://github.com/antchfx/xpath) ⭐ 742 | 🐛 28 | 🌐 Go | 📅 2026-11-12 - XPath package for Go.
* [xmlquery](https://github.com/antchfx/xmlquery) ⭐ 490 | 🐛 16 | 🌐 Go | 📅 2026-11-08 - xmlquery is Golang XPath package for XML query.
* [xml2map](https://github.com/sbabiv/xml2map) ⭐ 65 | 🐛 3 | 🌐 Go | 📅 2021-12-07 - XML to MAP converter written Golang.
* [xmlwriter](https://github.com/shabbyrobe/xmlwriter) ⚠️ Archived - Procedural XML generation API based on libxml2's xmlwriter module.
* [XML-Comp](https://github.com/xml-comp/xml-comp) ⭐ 21 | 🐛 8 | 🌐 Go | 📅 2018-07-19 - Simple command line XML comparer that generates diffs of folders, files and tags.

## Zero Trust

*Libraries and tools to implement Zero Trust architectures.*

* [Cosign](https://github.com/sigstore/cosign) ⭐ 6,497 | 🐛 159 | 🌐 Go | 📅 2026-12-01 - Container Signing, Verification and Storage in an OCI registry.
* [OpenZiti](https://github.com/openziti/ziti) ⭐ 4,524 | 🐛 423 | 🌐 Go | 📅 2026-12-01 - A full, open source zero trust overlay network. Including numerous SDKs for numerous languages such as [golang](https://github.com/openziti/sdk-golang) ⭐ 133 | 🐛 55 | 🌐 Go | 📅 2026-11-26 allowing you to embed zero trust principles directly into your applications. The [OpenZiti Test Kitchen](https://github.com/openziti-test-kitchen) has numerous examples to draw inspiration from including a [zero trust ssh client - zssh](https://github.com/openziti-test-kitchen/zssh) ⭐ 46 | 🐛 2 | 🌐 Go | 📅 2026-02-06
* [Spire](https://github.com/spiffe/spire) ⭐ 2,647 | 🐛 118 | 🌐 Go | 📅 2026-12-02 - SPIRE (the SPIFFE Runtime Environment) is a toolchain of APIs for establishing trust between software systems across a wide variety of hosting platforms.
* [in-toto](https://github.com/in-toto/in-toto-golang) ⭐ 153 | 🐛 39 | 🌐 Go | 📅 2026-11-16 - Go implementation of the in-toto (provides a framework to protect the integrity of the software supply chain) python reference implementation.
* [Spiffe-Vault](https://github.com/philips-labs/spiffe-vault) ⭐ 101 | 🐛 4 | 🌐 Go | 📅 2026-12-01 - Utilizes Spiffe JWT authentication with Hashicorp Vault for secretless authentication.

## Code Analysis

*Source code analysis tools, also known as Static Application Security Testing (SAST) Tools.*

* [golangci-lint](https://github.com/golangci/golangci-lint) ⭐ 19,564 | 🐛 116 | 🌐 Go | 📅 2026-12-01 – A fast Go linters runner. It runs linters in parallel, uses caching, supports `yaml` config, has integrations with all major IDE and has dozens of linters included.
* [staticcheck](https://github.com/dominikh/go-tools/tree/master/cmd/staticcheck) ⭐ 6,945 | 🐛 592 | 🌐 Go | 📅 2026-10-24 - staticcheck is `go vet` on steroids, applying a ton of static analysis checks you might be used to from tools like ReSharper for C#.
* [revive](https://github.com/mgechev/revive) ⭐ 5,575 | 🐛 71 | 🌐 Go | 📅 2026-12-02 – \~6x faster, stricter, configurable, extensible, and beautiful drop-in replacement for `golint`.
* [errcheck](https://github.com/kisielk/errcheck) ⭐ 2,536 | 🐛 7 | 🌐 Go | 📅 2026-11-17 - Errcheck is a program for checking for unchecked errors in Go programs.
* [go-critic](https://github.com/go-critic/go-critic) ⭐ 2,083 | 🐛 162 | 🌐 Go | 📅 2026-11-22 - source code linter that brings checks that are currently not implemented in other linters.
* [GoPlantUML](https://github.com/jfeliu007/goplantuml) ⭐ 2,082 | 🐛 39 | 🌐 Go | 📅 2026-11-08 - Library and CLI that generates text plantump class diagram containing information about structures and interfaces with the relationship among them.
* [vacuum](https://github.com/daveshanley/vacuum) ⭐ 1,158 | 🐛 21 | 🌐 Go | 📅 2026-12-01 - An ultra-super-fast, lightweight OpenAPI linter and quality checking tool.
* [golines](https://github.com/segmentio/golines) ⚠️ Archived - Formatter that automatically shortens long lines in Go code.
* [go-cleanarch](https://github.com/roblaszczak/go-cleanarch) ⭐ 985 | 🐛 5 | 🌐 Go | 📅 2021-11-08 - go-cleanarch was created to validate Clean Architecture rules, like a The Dependency Rule and interaction between packages in your Go projects.
* [php-parser](https://github.com/z7zmey/php-parser) ⭐ 957 | 🐛 17 | 🌐 Go | 📅 2021-04-28 - A Parser for PHP written in Go.
* [goast-viewer](https://github.com/yuroyoro/goast-viewer) ⭐ 789 | 🐛 2 | 🌐 JavaScript | 📅 2023-11-30 - Web based Golang AST visualizer.
* [go-mod-outdated](https://github.com/psampaz/go-mod-outdated) ⭐ 669 | 🐛 6 | 🌐 Go | 📅 2023-02-19 - An easy way to find outdated dependencies of your Go projects.
* [goreturns](https://github.com/sqs/goreturns) ⭐ 537 | 🐛 25 | 🌐 Go | 📅 2023-10-30 - Adds zero-value return statements to match the func return types.
* [todocheck](https://github.com/preslavmihaylov/todocheck) ⭐ 440 | 🐛 13 | 🌐 Go | 📅 2026-11-04 - Static code analyser which links TODO comments in code with issues in your issue tracker.
* [Chronos](https://github.com/amit-davidson/Chronos) ⭐ 439 | 🐛 7 | 🌐 Go | 📅 2022-04-22 - Detects race conditions statically
* [unconvert](https://github.com/mdempsky/unconvert) ⭐ 390 | 🐛 10 | 🌐 Go | 📅 2026-10-20 - Remove unnecessary type conversions from Go source.
* [wrapcheck](https://github.com/tomarrell/wrapcheck) ⭐ 374 | 🐛 11 | 🌐 Go | 📅 2026-10-15 - A linter to check that errors from external packages are wrapped.
* [dupl](https://github.com/mibk/dupl) ⭐ 371 | 🐛 6 | 🌐 Go | 📅 2026-03-05 - Tool for code clone detection.
* [tickgit](https://github.com/augmentable-dev/tickgit) ⭐ 324 | 🐛 14 | 🌐 Go | 📅 2023-12-18 - CLI and go package for surfacing code comment TODOs (in any language) and applying a `git blame`to identify the author.
* [gostatus](https://github.com/shurcooL/gostatus) ⭐ 246 | 🐛 1 | 🌐 Go | 📅 2025-05-18 - Command line tool, shows the status of repositories that contain Go packages.
* [apicompat](https://github.com/bradleyfalzon/apicompat) ⭐ 182 | 🐛 7 | 🌐 Go | 📅 2017-02-05 - Checks recent changes to a Go project for backwards incompatible changes.
* [ast-metrics](https://github.com/ast-metrics/ast-metrics) ⭐ 178 | 🐛 3 | 🌐 Go | 📅 2026-12-02 - Static code analyzer for Go and other languages: complexity, coupling, cohesion and maintainability metrics, with HTML, JSON, Markdown and SARIF reports.
* [testifylint](https://github.com/Antonboom/testifylint) ⭐ 173 | 🐛 48 | 🌐 Go | 📅 2026-10-01 – A linter that checks usage of [github.com/stretchr/testify](https://github.com/stretchr/testify) ⭐ 26,272 | 🐛 415 | 🌐 Go | 📅 2026-11-20.
* [go-checkstyle](https://github.com/qiniu/checkstyle) ⭐ 130 | 🐛 5 | 🌐 Go | 📅 2021-03-10 - checkstyle is a style check tool like java checkstyle. This tool inspired by java checkstyle, golint. The style referred to some points in Go Code Review Comments.
* [asty](https://github.com/asty-org/asty) ⭐ 89 | 🐛 1 | 🌐 Go | 📅 2023-05-22 - Converts golang AST to JSON and JSON to AST.
* [fatcontext](https://github.com/Crocmagnon/fatcontext) ⭐ 83 | 🐛 1 | 🌐 Go | 📅 2026-11-01 - Fatcontext detects nested contexts in loops or function literals.
* [lint](https://github.com/surullabs/lint) ⭐ 66 | 🐛 2 | 🌐 Go | 📅 2018-10-28 - Run linters as part of go test.
* [ChainJacking](https://github.com/Checkmarx/chainjacking) ⭐ 65 | 🐛 0 | 🌐 Python | 📅 2026-05-22 - Find which of your Go lang direct GitHub dependencies is susceptible to ChainJacking attack.
* [gocondense](https://github.com/abemedia/gocondense) ⭐ 65 | 🐛 8 | 🌐 Go | 📅 2026-12-01 - A gofmt-compatible formatter that condenses multi-line constructs onto single lines where they fit.
* [validate](https://github.com/mccoyst/validate) ⭐ 62 | 🐛 1 | 🌐 Go | 📅 2023-08-18 - Automatically validates struct fields with tags.
* [usestdlibvars](https://github.com/sashamelentyev/usestdlibvars) ⭐ 48 | 🐛 3 | 🌐 Go | 📅 2025-05-24 - A linter that detect the possibility to use variables/constants from the Go standard library.
* [stto](https://github.com/mainak55512/stto) ⭐ 46 | 🐛 4 | 🌐 Go | 📅 2025-11-25 - A light-weight superfast line of code counter written in pure Go.
* [gomarklint](https://github.com/shinagawa-web/gomarklint) ⭐ 21 | 🐛 14 | 🌐 Go | 📅 2026-12-01 - Markdown linter with built-in HTTP link validation, single binary, no Node.js required.
* [golang-ifood-sdk](https://github.com/arxdsilva/golang-ifood-sdk) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2022-09-06 - iFood API SDK.
* [structalign](https://github.com/peczenyj/structalign) ⭐ 9 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - Shows how a struct's fields could be reordered to use less memory, printing a diff instead of rewriting files.
* [deadmono](https://github.com/arxeiss/deadmono) ⭐ 2 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Wrapper around deadcode for detection of dead code in Go monorepo.
* [blanket](https://gitlab.com/verygoodsoftwarenotvirus/blanket) - blanket is a tool that helps you catch functions which don't have direct unit tests in your Go packages.
* [goimports](https://pkg.go.dev/golang.org/x/tools/cmd/goimports) - Tool to fix (add, remove) your Go imports automatically.

**[⬆ back to top](#contents)**

## Editor Plugins

*Plugin for text editors and IDEs.*

* [vim-go](https://github.com/fatih/vim-go) ⭐ 16,217 | 🐛 44 | 🌐 Vim Script | 📅 2026-08-23 - Go development plugin for Vim.
* [gocode](https://github.com/nsf/gocode) ⭐ 4,982 | 🐛 66 | 🌐 Go | 📅 2026-02-07 - Autocompletion daemon for the Go programming language.
* [vscode-go](https://github.com/golang/vscode-go) ⭐ 4,279 | 🐛 405 | 🌐 TypeScript | 📅 2026-11-30 - Extension for Visual Studio Code (VS Code) which provides support for the Go language.
* [GoSublime](https://github.com/DisposaBoy/GoSublime) ⭐ 3,393 | 🐛 82 | 🌐 Go | 📅 2020-07-21 - Golang plugin collection for the text editor SublimeText 3 providing code completion and other IDE-like features.
* [go-mode](https://github.com/dominikh/go-mode.el) ⭐ 1,456 | 🐛 52 | 🌐 Emacs Lisp | 📅 2026-05-29 - Go mode for GNU/Emacs.
* [goimports-reviser](https://github.com/incu6us/goimports-reviser) ⭐ 720 | 🐛 11 | 🌐 Go | 📅 2026-08-29 - Formatting tool for imports.
* [coc-go language server extension for Vim/Neovim](https://github.com/josa42/coc-go) ⭐ 571 | 🐛 16 | 🌐 TypeScript | 📅 2024-10-22 - This plugin adds [gopls](https://github.com/golang/tools/blob/master/gopls/README.md) ⭐ 8,024 | 🐛 132 | 🌐 Go | 📅 2026-12-02 features to Vim/Neovim.
* [Watch](https://github.com/eaburns/Watch) ⭐ 201 | 🐛 8 | 🌐 Go | 📅 2023-03-18 - Runs a command in an acme win on file changes.
* [vim-compiler-go](https://github.com/rjohnsondev/vim-compiler-go) ⭐ 90 | 🐛 0 | 🌐 VimL | 📅 2016-06-28 - Vim plugin to highlight syntax errors on save.
* [gounit-vim](https://github.com/hexdigest/gounit-vim) ⭐ 25 | 🐛 0 | 🌐 Vim script | 📅 2018-10-29 - Vim plugin for generating Go tests based on the function's or method's signature.
* [Go Doc](https://github.com/msyrus/vscode-go-doc) ⭐ 9 | 🐛 5 | 🌐 TypeScript | 📅 2026-04-17 - A Visual Studio Code extension for showing definition in output and generating go doc.
* [Go plugin for JetBrains IDEs](https://plugins.jetbrains.com/plugin/9568-go) - Go plugin for JetBrains IDEs.
* [goprofiling](https://marketplace.visualstudio.com/items?itemName=MaxMedia.go-prof) - This extension adds benchmark profiling support for the Go language to VS Code.

**[⬆ back to top](#contents)**

## Go Generate Tools

* [gotests](https://github.com/cweill/gotests) ⭐ 5,351 | 🐛 38 | 🌐 Go | 📅 2026-11-30 - Generate Go tests from your source code.
* [xgen](https://github.com/xuri/xgen) ⭐ 426 | 🐛 36 | 🌐 Go | 📅 2026-10-30 - XSD (XML Schema Definition) parser and Go/C/Java/Rust/TypeScript code generator.
* [hasgo](https://github.com/DylanMeeus/hasgo) ⭐ 144 | 🐛 16 | 🌐 Go | 📅 2021-04-29 - Generate Haskell inspired functions for your slices.
* [gocontracts](https://github.com/Parquery/gocontracts) ⭐ 119 | 🐛 1 | 🌐 Go | 📅 2019-01-26 - brings design-by-contract to Go by synchronizing the code with the documentation.
* [gonerics](https://github.com/bouk/gonerics) ⭐ 112 | 🐛 0 | 🌐 Go | 📅 2014-09-29 - Idiomatic Generics in Go.
* [options-gen](https://github.com/kazhuravlev/options-gen) ⭐ 112 | 🐛 4 | 🌐 Go | 📅 2026-10-10 - Functional options described by Dave Cheney's post "Functional options for friendly APIs".
* [envdoc](https://github.com/g4s8/envdoc) ⭐ 101 | 🐛 3 | 🌐 Go | 📅 2026-11-23 - generate documentation for environment variables from Go source files.
* [gounit](https://github.com/hexdigest/gounit) ⭐ 87 | 🐛 1 | 🌐 Go | 📅 2018-08-17 - Generate Go tests using your own templates.
* [sqlgen](https://github.com/anqiansong/sqlgen) ⭐ 87 | 🐛 1 | 🌐 Go | 📅 2023-06-29 - Generate gorm, xorm, sqlx, bun, sql code from SQL file or DSN.
* [generic](https://github.com/usk81/generic) ⭐ 49 | 🐛 2 | 🌐 Go | 📅 2021-01-13 - flexible data type for Go.
* [godal](https://github.com/mafulong/godal) ⭐ 19 | 🐛 0 | 🌐 Go | 📅 2026-10-31 - Generate orm models corresponding to golang by specifying sql ddl file, which can be used by gorm.
* [oapixconstgen](https://github.com/psyb0t/oapixconstgen) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-10 - Generate typed Go constants from an OpenAPI spec's x-constants extension.
* [re2dfa](https://gitlab.com/opennota/re2dfa) - Transform regular expressions into finite state machines and output Go source code.
* [TOML-to-Go](https://xuri.me/toml-to-go) - Translates TOML into a Go type in the browser instantly.

**[⬆ back to top](#contents)**

## Go Tools

* [go-swagger](https://github.com/go-swagger/go-swagger) ⭐ 10,009 | 🐛 297 | 🌐 Go | 📅 2026-12-02 - Swagger 2.0 implementation for go. Swagger is a simple yet powerful representation of your RESTful API.
* [go-callvis](https://github.com/TrueFurby/go-callvis) ⭐ 6,528 | 🐛 73 | 🌐 Go | 📅 2026-03-30 - Visualize call graph of your Go program using dot format.
* [OctoLinker](https://github.com/OctoLinker/browser-extension) ⭐ 5,397 | 🐛 62 | 🌐 HTML | 📅 2023-10-02 - Navigate through go files efficiently with the OctoLinker browser extension for GitHub.
* [lensm](https://github.com/loov/lensm) ⭐ 3,687 | 🐛 2 | 🌐 Go | 📅 2026-11-10 - Go assembly and source viewer.
* [go-size-analyzer](https://github.com/Zxilly/go-size-analyzer) ⭐ 2,198 | 🐛 7 | 🌐 Go | 📅 2026-12-02 - Analyze and visualize the size of dependencies in compiled Golang binaries, providing insight into their impact on the final build.
* [richgo](https://github.com/kyoh86/richgo) ⭐ 857 | 🐛 6 | 🌐 Go | 📅 2026-07-18 - Enrich `go test` outputs with text decorations.
* [govisual](https://github.com/doganarif/govisual) ⭐ 684 | 🐛 9 | 🌐 Go | 📅 2026-09-03 - Zero-config, pure-Go HTTP request visualizer & debugger for local Go web development.
* [MoniGO](https://github.com/iyashjayesh/monigo) ⭐ 413 | 🐛 4 | 🌐 Go | 📅 2026-08-31 - A performance monitoring library for Go applications. It provides real-time insights into application performance! 🚀
* [rts](https://github.com/galeone/rts) ⭐ 258 | 🐛 0 | 🌐 Go | 📅 2022-10-29 - RTS: response to struct. Generates Go structs from server responses.
* [roumon](https://github.com/becheran/roumon) ⭐ 237 | 🐛 3 | 🌐 Go | 📅 2026-11-19 - Monitor current state of all active goroutines via a command line interface.
* [godbg](https://github.com/tylerwince/godbg) ⭐ 207 | 🐛 4 | 🌐 Go | 📅 2026-09-07 - Implementation of Rusts `dbg!` macro for quick and easy debugging during development.
* [gotestdox](https://github.com/bitfield/gotestdox) ⭐ 205 | 🐛 3 | 🌐 Go | 📅 2026-07-22 - Show Go test results as readable sentences.
* [typex](https://github.com/dtgorski/typex) ⭐ 204 | 🐛 2 | 🌐 Go | 📅 2023-09-15 - Examine Go types and their transitive dependencies, alternatively export results as TypeScript value objects (or types) declaration.
* [gothanks](https://github.com/psampaz/gothanks) ⭐ 127 | 🐛 1 | 🌐 Go | 📅 2023-02-18 - GoThanks automatically stars your go.mod github dependencies, sending this way some love to their maintainers.
* [gotutor](https://github.com/ahmedakef/gotutor) ⭐ 90 | 🐛 0 | 🌐 Elm | 📅 2026-12-01 - Online Go Debugger & Visualizer.
* [igo](https://github.com/rocketlaunchr/igo) ⭐ 73 | 🐛 0 | 🌐 Go | 📅 2020-04-06 - An igo to go transpiler (new language features for Go language!)
* [docs](https://github.com/go-oas/docs) ⚠️ Archived - Automatically generate RESTful API documentation for GO projects - aligned with Open API Specification standard.
* [gomodrun](https://github.com/dustinblackman/gomodrun/) ⭐ 38 | 🐛 1 | 🌐 Go | 📅 2024-05-17 - Go tool that executes and caches binaries included in go.mod files.
* [decouple](https://github.com/bobg/decouple) ⭐ 37 | 🐛 3 | 🌐 Go | 📅 2026-08-19 - Find “overspecified” function parameters that could be generalized with interface types.
* [modver](https://github.com/bobg/modver) ⭐ 23 | 🐛 8 | 🌐 Go | 📅 2026-10-20 - Compare two versions of a Go module to check the version-number change required (major, minor, or patchlevel), according to [semver](https://semver.org/) rules.
* [textra](https://github.com/ravsii/textra) ⭐ 7 | 🐛 1 | 🌐 Go | 📅 2023-05-01 - Extract Go struct field names, types and tags for filtering and exporting.
* [gofindimpl](https://github.com/psyb0t/gofindimpl) ⭐ 3 | 🐛 2 | 🌐 Go | 📅 2026-11-10 - Find all structs that implement a given Go interface across a codebase.
* [go-template-playground](https://bartventer.github.io/go-template-playground/) - An interactive environment to create and test Go templates.
* [gotemplate.io](https://gotemplate.io/) - Online tool to preview `text/template` templates live.

**[⬆ back to top](#contents)**

## Software Packages

*Software written in Go.*

**[⬆ back to top](#contents)**

### DevOps Tools

* [kubernetes](https://github.com/kubernetes/kubernetes) ⭐ 129,511 | 🐛 3,317 | 🌐 Go | 📅 2026-12-02 - Container Cluster Manager from Google.
* [Moby](https://github.com/moby/moby) ⭐ 72,341 | 🐛 3,982 | 🌐 Go | 📅 2026-12-02 - Collaborative project for the container ecosystem to assemble container-based systems.
* [traefik](https://github.com/containous/traefik) ⭐ 65,900 | 🐛 1,041 | 🌐 Go | 📅 2026-12-02 - Reverse proxy and load balancer with support for multiple backends.
* [Gitea](https://github.com/go-gitea/gitea) ⭐ 59,423 | 🐛 2,198 | 🌐 Go | 📅 2026-12-02 - Fork of Gogs, entirely community driven.
* [k9s](https://github.com/derailed/k9s) ⭐ 35,146 | 🐛 127 | 🌐 Go | 📅 2026-12-01 - Kubernetes CLI to manage your clusters in style.
* [k3s](https://github.com/k3s-io/k3s) ⭐ 34,607 | 🐛 112 | 🌐 Go | 📅 2026-12-01 - Lightweight Kubernetes.
* [k6](https://github.com/grafana/k6) ⭐ 32,461 | 🐛 776 | 🌐 Go | 📅 2026-12-01 - A modern load testing tool, using Go and JavaScript.
* [minikube](https://github.com/kubernetes/minikube) ⭐ 32,285 | 🐛 673 | 🌐 Go | 📅 2026-12-02 - Run Kubernetes locally.
* [colima](https://github.com/abiosoft/colima) ⭐ 31,903 | 🐛 429 | 🌐 Go | 📅 2026-10-13 - Container runtimes on macOS (and Linux) with minimal setup.
* [Vegeta](https://github.com/tsenart/vegeta) ⭐ 25,262 | 🐛 126 | 🌐 Go | 📅 2026-11-18 - HTTP load testing tool and library. It's over 9000!
* [lima](https://github.com/lima-vm/lima) ⭐ 22,542 | 🐛 555 | 🌐 Go | 📅 2026-12-02 - Linux virtual machines with a focus on running containers and local VM workloads.
* [Hey](https://github.com/rakyll/hey) ⭐ 20,817 | 🐛 194 | 🌐 Go | 📅 2026-01-10 - Hey is a tiny program that sends some load to a web application.
* [chaosmonkey](https://github.com/Netflix/chaosmonkey) ⭐ 17,288 | 🐛 34 | 🌐 Go | 📅 2025-01-06 - A resiliency tool that helps applications tolerate random instance failures.
* [Packer](https://github.com/mitchellh/packer) ⭐ 15,840 | 🐛 314 | 🌐 Go | 📅 2026-12-02 - Packer is a tool for creating identical machine images for multiple platforms from a single source configuration.
* [kind](https://github.com/kubernetes-sigs/kind) ⭐ 15,663 | 🐛 230 | 🌐 Go | 📅 2026-12-01 - Kubernetes IN Docker - local clusters for testing Kubernetes.
* [nightingale](https://github.com/ccfos/nightingale) ⭐ 13,541 | 🐛 214 | 🌐 Go | 📅 2026-12-02 - Self-hosted monitoring and alerting platform for metrics, logs, and databases.
* [kubeshark](https://github.com/kubeshark/kubeshark) ⭐ 12,154 | 🐛 153 | 🌐 Go | 📅 2026-11-24 - API traffic analyzer for Kubernetes, inspired by Wireshark, purposely built for Kubernetes.
* [GVM](https://github.com/moovweb/gvm) ⭐ 11,709 | 🐛 247 | 🌐 Shell | 📅 2024-08-08 - GVM provides an interface to manage Go versions.
* [Flannel](https://github.com/flannel-io/flannel) ⭐ 9,571 | 🐛 25 | 🌐 Go | 📅 2026-12-01 - Flannel is a network fabric for containers, designed for Kubernetes.
* [ko](https://github.com/google/ko) ⭐ 8,598 | 🐛 61 | 🌐 Go | 📅 2026-12-02 - Command line tool for building and deploying Go applications on Kubernetes
* [Ddosify](https://github.com/ddosify/ddosify) ⭐ 8,510 | 🐛 26 | 🌐 Go | 📅 2026-11-30 - High-performance load testing tool, written in Golang.
* [KubeVela](https://github.com/kubevela/kubevela) ⭐ 7,935 | 🐛 176 | 🌐 Go | 📅 2026-12-02 - Cloud native application delivery.
* [Fleet device management](https://github.com/fleetdm/fleet) ⭐ 7,294 | 🐛 4,252 | 🌐 Go | 📅 2026-12-02 - Lightweight, programmable telemetry for servers and workstations.
* [script](https://github.com/bitfield/script) ⭐ 7,050 | 🐛 16 | 🌐 Go | 📅 2026-10-07 - Making it easy to write shell-like scripts in Go for DevOps and system administration tasks.
* [bombardier](https://github.com/codesenberg/bombardier) ⭐ 6,860 | 🐛 31 | 🌐 Go | 📅 2026-11-17 - Fast cross-platform HTTP benchmarking tool.
* [k3d](https://github.com/k3d-io/k3d) ⭐ 6,635 | 🐛 325 | 🌐 Go | 📅 2026-11-28 - Little helper to run CNCF's k3s in Docker.
* [k0s](https://github.com/k0sproject/k0s) ⭐ 6,628 | 🐛 259 | 🌐 Go | 📅 2026-12-02 - Zero Friction Kubernetes distribution.
* [podinfo](https://github.com/stefanprodan/podinfo) ⭐ 6,058 | 🐛 4 | 🌐 Go | 📅 2026-11-30 - Podinfo is a tiny web application made with Go that showcases best practices of running microservices in Kubernetes. Podinfo is used by CNCF projects like Flux and Flagger for end-to-end testing and workshops.
* [gaia](https://github.com/gaia-pipeline/gaia) ⚠️ Archived - Build powerful pipelines in any programming language.
* [tau](https://github.com/taubyte/tau) ⭐ 5,177 | 🐛 11 | 🌐 Go | 📅 2026-11-12 - Easily build Cloud Computing Platforms with features like Serverless WebAssembly Functions, Frontend Hosting, CI/CD, Object Storage, K/V Database, and Pub-Sub Messaging.
* [Pomerium](https://github.com/pomerium/pomerium) ⭐ 5,124 | 🐛 180 | 🌐 Go | 📅 2026-12-02 - Pomerium is an identity-aware access proxy.
* [s5cmd](https://github.com/peak/s5cmd) ⭐ 4,247 | 🐛 194 | 🌐 Go | 📅 2025-06-13 - Blazing fast S3 and local filesystem execution tool.
* [kubefwd](https://github.com/txn2/kubefwd) ⭐ 4,190 | 🐛 8 | 🌐 Go | 📅 2026-12-01 - Bulk Kubernetes port forwarding with unique IPs per service for local development.
* [docker-volume-backup](https://github.com/offen/docker-volume-backup) ⭐ 4,086 | 🐛 24 | 🌐 Go | 📅 2026-12-02 - Backup Docker volumes locally or to any S3, WebDAV, Azure Blob Storage, Dropbox or SSH compatible storage.
* [kubeblocks](https://github.com/apecloud/kubeblocks) ⭐ 3,179 | 🐛 277 | 🌐 Go | 📅 2026-12-02 - KubeBlocks is an open-source control plane that runs and manages databases, message queues and other data infrastructure on K8s.
* [aptly](https://github.com/aptly-dev/aptly) ⭐ 2,894 | 🐛 217 | 🌐 Go | 📅 2026-11-30 - aptly is a Debian repository management tool.
* [ghorg](https://github.com/gabrie30/ghorg) ⭐ 2,173 | 🐛 10 | 🌐 Go | 📅 2026-12-02 - Quickly clone an entire org/users repositories into one directory - Supports GitHub, GitLab, Gitea, and Bitbucket.
* [kala](https://github.com/ajvb/kala) ⭐ 2,156 | 🐛 8 | 🌐 Go | 📅 2026-11-23 - Simplistic, modern, and performant job scheduler.
* [fac](https://github.com/mkchoi212/fac) ⭐ 1,852 | 🐛 9 | 🌐 Go | 📅 2023-12-29 - Command-line user interface to fix git merge conflicts.
* [go-selfupdate](https://github.com/sanbornm/go-selfupdate) ⭐ 1,703 | 🐛 17 | 🌐 Go | 📅 2024-08-17 - Enable your Go applications to self update.
* [StatusOK](https://github.com/sanathp/statusok) ⭐ 1,638 | 🐛 35 | 🌐 Go | 📅 2021-08-11 - Monitor your Website and REST APIs.Get Notified through Slack, E-mail when your server is down or response time is more than expected.
* [tlm](https://github.com/yusufcanb/tlm) ⭐ 1,487 | 🐛 9 | 🌐 Go | 📅 2026-02-22 - Local cli copilot, powered by CodeLLaMa
* [uTask](https://github.com/ovh/utask) ⭐ 1,414 | 🐛 86 | 🌐 Go | 📅 2026-07-29 - Automation engine that models and executes business processes declared in yaml.
* [PipeCD](https://github.com/pipe-cd/pipecd) ⭐ 1,376 | 🐛 269 | 🌐 Go | 📅 2026-12-02 - A GitOps-style continuous delivery platform that provides consistent deployment and operations experience for any applications.
* [KubeVPN](https://github.com/kubenetworks/kubevpn) ⭐ 1,369 | 🐛 2 | 🌐 Go | 📅 2026-12-02 - KubeVPN offers a Cloud-Native Dev Environment that seamlessly connects to your Kubernetes cluster network.
* [KusionStack](https://github.com/KusionStack/kusion) ⭐ 1,322 | 🐛 59 | 🌐 Go | 📅 2026-10-30 - A unified programmable configuration techstack to deliver modern app in 'platform as code' and 'infra as code' approach.
* [podman-tui](https://github.com/containers/podman-tui) ⭐ 1,281 | 🐛 16 | 🌐 Go | 📅 2026-11-27 - Terminal UI for Podman management.
* [s3gof3r](https://github.com/rlmcpherson/s3gof3r) ⭐ 1,140 | 🐛 53 | 🌐 Go | 📅 2021-08-28 - Small utility/library optimized for high speed transfer of large objects into and out of Amazon S3.
* [skm](https://github.com/TimothyYe/skm) ⭐ 1,091 | 🐛 3 | 🌐 Go | 📅 2026-08-02 - SKM is a simple and powerful SSH Keys Manager, it helps you to manage your multiple SSH keys easily!
* [Scaleway-cli](https://github.com/scaleway/scaleway-cli) ⭐ 1,031 | 🐛 270 | 🌐 Go | 📅 2026-12-02 - Manage BareMetal Servers from Command Line (as easily as with Docker).
* [Updatecli](https://github.com/updatecli/updatecli) ⭐ 1,028 | 🐛 124 | 🌐 Go | 📅 2026-12-02 - A universal declarative update policy engine.
* [kwatch](https://github.com/abahmed/kwatch) ⭐ 1,026 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Monitor & detect crashes in your Kubernetes(K8s) cluster instantly.
* [cassowary](https://github.com/rogerwelin/cassowary) ⭐ 810 | 🐛 7 | 🌐 Go | 📅 2025-09-11 - Modern cross-platform HTTP load-testing tool written in Go.
* [kool](https://github.com/kool-dev/kool) ⭐ 725 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Command line tool for managing Docker environments as an easy way.
* [alaz](https://github.com/ddosify/alaz) ⭐ 709 | 🐛 7 | 🌐 C | 📅 2024-10-02 - Effortless, Low-Overhead, eBPF-based Kubernetes Monitoring.
* [aurora](https://github.com/xuri/aurora) ⭐ 600 | 🐛 7 | 🌐 JavaScript | 📅 2021-08-19 - Cross-platform web-based Beanstalkd queue server console.
* [govvv](https://github.com/ahmetalpbalkan/govvv) ⭐ 538 | 🐛 1 | 🌐 Go | 📅 2023-03-24 - “go build” wrapper to easily add version information into Go binaries.
* [s3-proxy](https://github.com/oxyno-zeta/s3-proxy) ⭐ 498 | 🐛 13 | 🌐 Go | 📅 2026-12-01 - S3 Proxy with GET, PUT and DELETE methods and authentication (OpenID Connect and Basic Auth).
* [Pewpew](https://github.com/bengadbois/pewpew) ⭐ 458 | 🐛 1 | 🌐 Go | 📅 2026-03-28 - Flexible HTTP command line stress tester.
* [Spinifex](https://github.com/mulgadc/spinifex) ⭐ 442 | 🐛 14 | 🌐 Go | 📅 2026-12-02 - Self-hosted, AWS-compatible cloud platform providing EC2, EBS, S3, VPC and IAM APIs for bare-metal, edge and on-premises infrastructure.
* [aws-doctor](https://github.com/elC0mpa/aws-doctor) ⭐ 441 | 🐛 3 | 🌐 Go | 📅 2026-10-28 - Diagnose AWS costs, detect idle resources, and optimize cloud spending directly from your terminal 🩺 ☁️.
* [gobrew](https://github.com/kevincobain2000/gobrew) ⭐ 431 | 🐛 1 | 🌐 Go | 📅 2026-11-10 - Go version manager. Super simple tool to install and manage Go versions. Install go without root. Gobrew doesn't require shell rehash.
* [jcli](https://github.com/jenkins-zh/jenkins-cli) ⭐ 431 | 🐛 82 | 🌐 Go | 📅 2025-03-28 - Jenkins CLI allows you manage your Jenkins as an easy way.
* [easyssh-proxy](https://github.com/appleboy/easyssh-proxy) ⭐ 348 | 🐛 15 | 🌐 Go | 📅 2026-09-29 - Golang package for easy remote execution through SSH and SCP downloading via `ProxyCommand`.
* [lstags](https://github.com/ivanilves/lstags) ⭐ 341 | 🐛 10 | 🌐 Go | 📅 2023-05-11 - Tool and API to sync Docker images across different registries.
* [gonative](https://github.com/inconshreveable/gonative) ⚠️ Archived - Tool which creates a build of Go that can cross compile to all platforms while still using the Cgo-enabled versions of the stdlib packages.
* [trubka](https://github.com/xitonix/trubka) ⭐ 337 | 🐛 5 | 🌐 Go | 📅 2025-04-18 - A CLI tool to manage and troubleshoot Apache Kafka clusters with the ability of generically publishing/consuming protocol buffer and plain text events to/from Kafka.
* [Mora](https://github.com/emicklei/mora) ⭐ 313 | 🐛 10 | 🌐 Go | 📅 2024-04-23 - REST server for accessing MongoDB documents and meta data.
* [manssh](https://github.com/xwjdsh/manssh) ⭐ 307 | 🐛 2 | 🌐 Go | 📅 2022-02-11 - manssh is a command line tool for managing your ssh alias config easily.
* [Balerter](https://github.com/balerter/balerter) ⭐ 306 | 🐛 5 | 🌐 Go | 📅 2024-07-22 - A self-hosted script-based alerting manager.
* [terraform-provider-openapi](https://github.com/dikhan/terraform-provider-openapi) ⭐ 281 | 🐛 31 | 🌐 Go | 📅 2023-11-10 - Terraform provider plugin that dynamically configures itself at runtime based on an OpenAPI document (formerly known as swagger file) containing the definitions of the APIs exposed.
* [dish](https://github.com/thevxn/dish) ⭐ 279 | 🐛 1 | 🌐 Go | 📅 2026-06-04 - A lightweight, remotely configurable monitoring service.
* [dogo](https://github.com/liudng/dogo) ⭐ 275 | 🐛 5 | 🌐 Go | 📅 2019-03-15 - Monitoring changes in the source file and automatically compile and run (restart).
* [sortie](https://github.com/sortie-ai/sortie) ⭐ 234 | 🐛 76 | 🌐 Go | 📅 2026-12-02 - Turn tracker tickets into autonomous coding agent sessions.
* [godbg](https://github.com/sirnewton01/godbg) ⭐ 225 | 🐛 6 | 🌐 JavaScript | 📅 2018-07-09 - Web-based gdb front-end application.
* [kcli](https://github.com/cswank/kcli) ⭐ 225 | 🐛 1 | 🌐 Go | 📅 2020-01-04 - Command line tool for inspecting kafka topics/partitions/messages.
* [abbreviate](https://github.com/dnnrly/abbreviate) ⭐ 222 | 🐛 6 | 🌐 Go | 📅 2024-07-11 - abbreviate is a tool turning long strings in to shorter ones with configurable separators, for example to embed branch names in to deployment stack IDs.
* [Blast](https://github.com/dave/blast) ⭐ 219 | 🐛 1 | 🌐 Go | 📅 2018-03-01 - A simple tool for API load testing and batch jobs.
* [gobrew](https://github.com/cryptojuice/gobrew) ⭐ 188 | 🐛 4 | 🌐 Shell | 📅 2020-05-21 - gobrew lets you easily switch between multiple versions of go.
* [goma-gateway](https://github.com/jkaninda/goma-gateway) ⭐ 187 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - A Lightweight API Gateway and Reverse Proxy with declarative config, robust middleware, and support for REST, GraphQL, TCP, UDP, and gRPC.
* [Dockerfile-Generator](https://github.com/ozankasikci/dockerfile-generator) ⭐ 186 | 🐛 0 | 🌐 Go | 📅 2022-05-23 - A go library and an executable that produces valid Dockerfiles using various input channels.
* [sigma](https://github.com/go-sigma/sigma) ⭐ 181 | 🐛 1 | 🌐 Go | 📅 2026-11-21 - OCI-native container image registry, support OCI-native artifact, scan artifact, image build etc.
* [ostent](https://github.com/ostrost/ostent) ⭐ 177 | 🐛 0 | 🌐 Go | 📅 2022-12-12 - collects and displays system metrics and optionally relays to Graphite and/or InfluxDB.
* [drone-scp](https://github.com/appleboy/drone-scp) ⭐ 175 | 🐛 26 | 🌐 Go | 📅 2026-11-28 - Copy files and artifacts via SSH using a binary, docker or Drone CI.
* [grapes](https://github.com/yaronsumel/grapes) ⭐ 171 | 🐛 1 | 🌐 Go | 📅 2026-11-17 - Lightweight tool designed to distribute commands over ssh with ease.
* [winrm-cli](https://github.com/masterzen/winrm-cli) ⭐ 171 | 🐛 1 | 🌐 Go | 📅 2021-12-30 - Cli tool to remotely execute commands on Windows machines.
* [tf-profile](https://github.com/datarootsio/tf-profile) ⭐ 163 | 🐛 5 | 🌐 Go | 📅 2025-03-15 - Profiler for Terraform runs. Generate global stats, resource-level stats or visualizations.
* [decompose](https://github.com/s0rg/decompose) ⭐ 144 | 🐛 7 | 🌐 Go | 📅 2026-09-04 - tool to generate and process Docker containers connections graphs.
* [go-rocket-update](https://github.com/mouuff/go-rocket-update) ⭐ 135 | 🐛 4 | 🌐 Go | 📅 2026-10-27 - A simple way to make self updating Go applications - Supports Github and Gitlab.
* [Mantil](https://github.com/mantil-io/mantil) ⭐ 114 | 🐛 4 | 🌐 Go | 📅 2022-11-07 - Go specific framework for building serverless applications on AWS that enables you to focus on pure Go code while Mantil takes care of the infrastructure.
* [mq-studio](https://github.com/amigoer/mq-studio) ⭐ 111 | 🐛 3 | 🌐 Go | 📅 2026-10-31 - Cross-platform desktop client for managing and monitoring RocketMQ, RabbitMQ, Kafka, Pulsar, Redis Stream, MQTT, NATS, and ActiveMQ clusters.
* [go-furnace](https://github.com/go-furnace/go-furnace) ⭐ 99 | 🐛 12 | 🌐 Go | 📅 2021-10-28 - Hosting solution written in Go. Deploy your Application with ease on AWS, GCP or DigitalOcean.
* [Dropship](https://github.com/chrismckenzie/dropship) ⭐ 67 | 🐛 10 | 🌐 Go | 📅 2018-07-25 - Tool for deploying code via cdn.
* [docker-go-mingw](https://github.com/x1unix/docker-go-mingw) ⭐ 56 | 🐛 0 | 🌐 Shell | 📅 2026-11-21 - Docker image for building Go binaries for Windows with MinGW toolchain.
* [httpref](https://github.com/dnnrly/httpref) ⭐ 45 | 🐛 4 | 🌐 Go | 📅 2024-11-12 - httpref is a handy CLI reference for HTTP methods, status codes, headers, and TCP and UDP ports.
* [drone-jenkins](https://github.com/appleboy/drone-jenkins) ⭐ 43 | 🐛 3 | 🌐 Go | 📅 2026-11-28 - Trigger downstream Jenkins jobs using a binary, docker or Drone CI.
* [awsenv](https://github.com/soniah/awsenv) ⭐ 35 | 🐛 0 | 🌐 Go | 📅 2018-07-17 - Small binary that loads Amazon (AWS) environment variables for a profile.
* [lwc](https://github.com/timdp/lwc) ⭐ 33 | 🐛 0 | 🌐 Go | 📅 2022-07-26 - A live-updating version of the UNIX wc command.
* [Rodent](https://github.com/alouche/rodent) ⭐ 33 | 🐛 6 | 🌐 Shell | 📅 2017-04-22 - Rodent helps you manage Go versions, projects and track dependencies.
* [glsec](https://github.com/glsec/glsec) ⭐ 27 | 🐛 4 | 🌐 Go | 📅 2026-12-01 - Static security linter for GitLab CI/CD pipelines (.gitlab-ci.yml).
* [DepCharge](https://github.com/centerorbit/depcharge) ⭐ 23 | 🐛 1 | 🌐 Go | 📅 2021-12-23 - Helps orchestrating the execution of commands across the many dependencies in larger projects.
* [wait-for](https://github.com/dnnrly/wait-for) ⭐ 17 | 🐛 1 | 🌐 Go | 📅 2023-02-02 - Wait for something to happen (from the command line) before continuing. Easy orchestration of Docker services and other things.
* [pingtower](https://github.com/crleonard/pingtower) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-07-05 - Lightweight self-hosted uptime monitor for websites and APIs.
* [sg](https://github.com/ChristopherRabotin/sg) ⭐ 8 | 🐛 2 | 🌐 Go | 📅 2016-10-28 - Benchmarks a set of HTTP endpoints (like ab), with possibility to use the response code and data between each call for specific server stress based on its previous response.
* [pattyGraph](https://github.com/jwminton/pattyGraph) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2026-11-12 - Real-time NGINX log analyzer with an interactive TUI and JSONL output.
* [metricsd](https://github.com/0x524A/metricsd) ⭐ 2 | 🐛 3 | 🌐 Go | 📅 2026-11-29 - Lightweight metrics collector with plugin system, shipping to Prometheus, Splunk HEC, and HTTP JSON endpoints.
* [sgh-cli](https://github.com/pradyb/sgh-cli) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - CLI for bulk GitHub operations (branches, tags, pull requests, workflow runs, branch protection) across an entire organization.
* [tickstem/uptime](https://github.com/tickstem/uptime) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-05-05 - Go client for HTTP uptime monitoring with SSL expiry alerts and configurable response assertions.
* [gitl](https://github.com/akomyagin/gitl) ⭐ 1 | 🐛 2 | 🌐 Go | 📅 2026-09-08 - AI review of git commit ranges with risk scoring (low/medium/high), changelog generation, and multi-repo activity digest. GitHub Action included.
* [zerohand](https://github.com/nilpoona/zerohand) ⭐ 1 | 🐛 0 | 🌐 Go | 📅 2026-07-25 - A simple and efficient load testing tool for Web APIs.
* [docklite](https://github.com/benzjeremy/docklite) ⚠️ Archived - Lightweight Portainer alternative for Docker container management with real-time SSE metrics.
* [Docker](https://www.docker.com/) - Open platform for distributed applications for developers and sysadmins.
* [gitea-github-migrator](https://git.jonasfranz.software/JonasFranzDEV/gitea-github-migrator) - Migrate all your GitHub repositories, issues, milestones and labels to your Gitea instance.
* [Gogs](https://gogs.io/) - A Self Hosted Git Service in the Go Programming Language.
* [Wide](https://wide.b3log.org/login) - Web-based IDE for Teams using Golang.

**[⬆ back to top](#contents)**

### Other Software

* [croc](https://github.com/schollz/croc) ⭐ 41,097 | 🐛 4 | 🌐 Go | 📅 2026-12-02 - Easily and securely send files or folders from one computer to another.
* [restic](https://github.com/restic/restic) ⭐ 37,625 | 🐛 646 | 🌐 Go | 📅 2026-12-01 - De-duplicating backup program.
* [Gor](https://github.com/buger/gor) ⭐ 19,337 | 🐛 341 | 🌐 Go | 📅 2026-01-27 - Http traffic replication tool, for replaying traffic from production to stage/dev environments in real-time.
* [JuiceFS](https://github.com/juicedata/juicefs) ⭐ 14,802 | 🐛 261 | 🌐 Go | 📅 2026-12-02 - Distributed POSIX file system built on top of Redis and AWS S3.
* [toxiproxy](https://github.com/shopify/toxiproxy) ⭐ 12,567 | 🐛 95 | 🌐 Go | 📅 2026-11-24 - Proxy to simulate network and system conditions for automated tests.
* [Comcast](https://github.com/tylertreat/Comcast) ⭐ 10,520 | 🐛 26 | 🌐 Go | 📅 2025-03-20 - Simulate bad network connections.
* [scc](https://github.com/boyter/scc) ⭐ 8,912 | 🐛 26 | 🌐 Go | 📅 2026-11-30 - Sloc Cloc and Code, a very fast accurate code counter with complexity calculations and COCOMO estimates.
* [confd](https://github.com/kelseyhightower/confd) ⭐ 8,413 | 🐛 178 | 🌐 Go | 📅 2024-07-16 - Manage local application configuration files using templates and data from etcd or consul.
* [Backrest](https://github.com/garethgeorge/backrest) ⭐ 8,040 | 🐛 418 | 🌐 TypeScript | 📅 2026-11-20 - Web-based UI and orchestrator for restic backup.
* [LiteIDE](https://github.com/visualfc/liteide) ⭐ 7,776 | 🐛 413 | 🌐 C++ | 📅 2026-11-19 - LiteIDE is a simple, open source, cross-platform Go IDE.
* [blocky](https://github.com/0xERR0R/blocky) ⭐ 7,280 | 🐛 65 | 🌐 Go | 📅 2026-12-01 - Fast and lightweight DNS proxy as ad-blocker for local network with many features.
* [drive](https://github.com/odeke-em/drive) ⭐ 6,725 | 🐛 287 | 🌐 Go | 📅 2024-02-09 - Google Drive client for the commandline.
* [Duplicacy](https://github.com/gilbertchen/duplicacy) ⭐ 5,709 | 🐛 341 | 🌐 Go | 📅 2026-11-17 - A cross-platform network and cloud backup tool based on the idea of lock-free deduplication.
* [nes](https://github.com/fogleman/nes) ⭐ 5,666 | 🐛 12 | 🌐 Go | 📅 2024-08-17 - Nintendo Entertainment System (NES) emulator written in Go.
* [Gokapi](https://github.com/Forceu/gokapi) ⭐ 3,048 | 🐛 56 | 🌐 Go | 📅 2026-11-29 - Lightweight server to share files, which expire after a set amount of downloads or days. Similar to Firefox Send, but without public upload.
* [myLG](https://github.com/mehrdadrad/mylg) ⭐ 2,718 | 🐛 13 | 🌐 Go | 📅 2020-02-26 - Command Line Network Diagnostic tool written in Go.
* [GoBoy](https://github.com/Humpheh/goboy) ⭐ 2,639 | 🐛 4 | 🌐 Go | 📅 2026-10-14 - Nintendo Game Boy Color emulator written in Go.
* [Stack Up](https://github.com/pressly/sup) ⭐ 2,510 | 🐛 57 | 🌐 Go | 📅 2023-12-24 - Stack Up, a super simple deployment tool - just Unix - think of it like 'make' for a network of servers.
* [lgo](https://github.com/yunabe/lgo) ⭐ 2,451 | 🐛 24 | 🌐 Go | 📅 2020-11-20 - Interactive Go programming with Jupyter. It supports code completion, code inspection and 100% Go compatibility.
* [Documize](https://github.com/documize/community) ⭐ 2,423 | 🐛 48 | 🌐 JavaScript | 📅 2026-05-18 - Modern wiki software that integrates data from SaaS tools.
* [Plakar](https://github.com/PlakarKorp/plakar) ⭐ 2,266 | 🐛 84 | 🌐 Go | 📅 2026-12-02 - An encrypted, deduplicated, verifiable, and scalable backup engine with no vendor lock-in.
* [sonic](https://github.com/go-sonic/sonic) ⭐ 2,098 | 🐛 0 | 🌐 Go | 📅 2024-05-10 - Sonic is a Go Blogging Platform. Simple and Powerful.
* [Circuit](https://github.com/gocircuit/circuit) ⭐ 1,976 | 🐛 13 | 🌐 Go | 📅 2023-10-18 - Circuit is a programmable platform-as-a-service (PaaS) and/or Infrastructure-as-a-Service (IaaS), for management, discovery, synchronization and orchestration of services and hosts comprising cloud applications.
* [tldx](https://github.com/brandonyoungdev/tldx) ⭐ 1,938 | 🐛 5 | 🌐 Go | 📅 2026-12-01 - Bulk domain availability checker using RDAP, DNS, and WHOIS fallback with keyword permutation generation.
* [Plik](https://github.com/root-gg/plik) ⭐ 1,854 | 🐛 36 | 🌐 Go | 📅 2026-11-16 - Plik is a temporary file upload system (Wetransfer like) in Go.
* [portal](https://github.com/SpatiumPortae/portal) ⭐ 1,767 | 🐛 29 | 🌐 Go | 📅 2024-08-20 - Portal is a quick and easy command-line file transfer utility from any computer to another.
* [borg](https://github.com/crufter/borg) ⚠️ Archived - Terminal based search engine for bash snippets.
* [shell2http](https://github.com/msoap/shell2http) ⭐ 1,519 | 🐛 2 | 🌐 Go | 📅 2026-11-26 - Executing shell commands via http server (for prototyping or remote control).
* [bluetuith](https://github.com/bluetuith-org/bluetuith) ⭐ 1,433 | 🐛 17 | 🌐 Go | 📅 2026-07-01 - TUI Bluetooth manager for Linux.
* [vFlow](https://github.com/VerizonDigital/vflow) ⭐ 1,156 | 🐛 71 | 🌐 Go | 📅 2024-08-22 - High-performance, scalable and reliable IPFIX, sFlow and Netflow collector.
* [peg](https://github.com/pointlander/peg) ⭐ 1,122 | 🐛 31 | 🌐 Go | 📅 2026-11-30 - Peg, Parsing Expression Grammar, is an implementation of a Packrat parser generator.
* [GoNB](https://github.com/janpfeifer/gonb) ⭐ 1,055 | 🐛 8 | 🌐 Go | 📅 2026-07-27 - Interactive Go programming with Jupyter Notebooks (also works in VSCode, Binder and Google's Colab).
* [Go Package Store](https://github.com/shurcooL/Go-Package-Store) ⭐ 890 | 🐛 7 | 🌐 Go | 📅 2023-11-26 - App that displays updates for the Go packages in your GOPATH.
* [yai](https://github.com/ekkinox/yai) ⚠️ Archived - AI powered terminal assistant.
* [onWatch](https://github.com/onllm-dev/onWatch) ⭐ 778 | 🐛 15 | 🌐 Go | 📅 2026-11-26 - Monitor AI API quotas across providers locally with historical tracking, alerts, and a web dashboard to avoid surprise throttling and budget overruns.
* [Chapar](https://github.com/chapar-rest/chapar) ⭐ 762 | 🐛 6 | 🌐 Go | 📅 2026-11-28 - Chapar is a cross-platform Postman alternative built with go, aims to help developers to test their api endpoints. it support http and grpc protocols.
* [gfile](https://github.com/Antonito/gfile) ⭐ 762 | 🐛 4 | 🌐 Go | 📅 2026-08-01 - Securely transfer files between two computers, without any third party, over WebRTC.
* [sake](https://github.com/alajmo/sake) ⭐ 754 | 🐛 13 | 🌐 Go | 📅 2026-11-30 - sake is a command runner for local and remote hosts.
* [Leaps](https://github.com/jeffail/leaps) ⭐ 753 | 🐛 14 | 🌐 Go | 📅 2023-03-07 - Pair programming service using Operational Transforms.
* [Guora](https://github.com/meloalright/guora) ⭐ 671 | 🐛 7 | 🌐 Go | 📅 2023-01-31 - A self-hosted Quora like web application written in Go.
* [gocc](https://github.com/goccmack/gocc) ⭐ 665 | 🐛 26 | 🌐 Go | 📅 2026-01-13 - Gocc is a compiler kit for Go written in Go.
* [Gebug](https://github.com/moshebe/gebug) ⭐ 631 | 🐛 21 | 🌐 Go | 📅 2026-07-03 - A tool that makes debugging of Dockerized Go applications super easy by enabling Debugger and Hot-Reload features, seamlessly.
* [mockingjay](https://github.com/quii/mockingjay-server) ⭐ 566 | 🐛 9 | 🌐 Go | 📅 2022-05-26 - Fake HTTP servers and consumer driven contracts from one configuration file. You can also make the server randomly misbehave to help do more realistic performance tests.
* [woke](https://github.com/get-woke/woke) ⭐ 514 | 🐛 48 | 🌐 Go | 📅 2024-05-07 - Detect non-inclusive language in your source code.
* [go-peerflix](https://github.com/Sioro-Neoku/go-peerflix) ⭐ 477 | 🐛 11 | 🌐 Go | 📅 2023-03-23 - Video streaming torrent client.
* [mac-cleanup-go](https://github.com/2ykwang/mac-cleanup-go) ⭐ 469 | 🐛 1 | 🌐 Go | 📅 2026-11-26 - Preview-first TUI for cleaning macOS caches, logs, and temporary files.
* [network-doctor](https://github.com/heymaikol/network-doctor) ⭐ 448 | 🐛 14 | 🌐 Go | 📅 2026-12-01 - Cross-platform terminal application for diagnosing DNS, TCP, TLS, HTTP, proxy, and path-MTU failures.
* [hotswap](https://github.com/edwingeng/hotswap) ⭐ 424 | 🐛 0 | 🌐 Go | 📅 2024-05-24 - A complete solution to reload your go code without restarting your server, interrupting or blocking any ongoing procedure.
* [stew](https://github.com/marwanhawari/stew) ⭐ 364 | 🐛 38 | 🌐 Go | 📅 2025-05-06 - An independent package manager for compiled binaries.
* [ide](https://github.com/thestrukture/ide) ⭐ 361 | 🐛 1 | 🌐 Go | 📅 2026-08-24 - Browser accessible IDE. Designed for Go with Go.
* [Neo-cowsay](https://github.com/Code-Hex/Neo-cowsay) ⭐ 345 | 🐛 0 | 🌐 Go | 📅 2026-12-01 - 🐮 cowsay is reborn. for a New Era.
* [crawley](https://github.com/s0rg/crawley) ⭐ 340 | 🐛 8 | 🌐 Go | 📅 2026-09-11 - Web scraper/crawler for cli.
* [wellington](https://github.com/wellington/wellington) ⚠️ Archived - Sass project management tool, extends the language with sprite functions (like Compass).
* [Cherry](https://github.com/rafael-santiago/cherry) ⭐ 299 | 🐛 0 | 🌐 Go | 📅 2017-06-24 - Tiny webchat server in Go.
* [fjira](https://github.com/mk-5/fjira) ⭐ 275 | 🐛 22 | 🌐 Go | 📅 2026-07-07 - A fuzzy-search based terminal UI application for Attlasian Jira
* [tcpdog](https://github.com/mehrdadrad/tcpdog) ⭐ 263 | 🐛 1 | 🌐 Go | 📅 2021-07-21 - eBPF based TCP observability.
* [joincap](https://github.com/assafmo/joincap) ⭐ 218 | 🐛 4 | 🌐 Go | 📅 2025-06-06 - Command-line utility for merging multiple pcap files together.
* [CrunchyCleaner](https://github.com/Knuspii/CrunchyCleaner) ⭐ 196 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - A lightweight, software cache cleanup tool for Windows & Linux.
* [Orbit](https://github.com/gulien/orbit) ⭐ 186 | 🐛 3 | 🌐 Go | 📅 2021-01-18 - A simple tool for running commands and generating files from templates.
* [vaku](https://github.com/lingrino/vaku) ⭐ 162 | 🐛 1 | 🌐 Go | 📅 2026-11-23 - CLI & API for folder-based functions in Vault like copy, move, and search.
* [GooseForum](https://github.com/leancodebox/GooseForum) ⭐ 151 | 🐛 0 | 🌐 Go | 📅 2026-12-02 - Self-hosted forum platform built with Go, Vue, and Tailwind CSS.
* [boxed](https://github.com/tejo/boxed) ⭐ 78 | 🐛 0 | 🌐 Go | 📅 2018-08-09 - Dropbox based blog engine.
* [dp](https://github.com/scryinfo/dp) ⭐ 77 | 🐛 67 | 🌐 Go | 📅 2023-01-07 - Through SDK for data exchange with blockchain, developers can get easy access to DAPP development.
* [KeibiDrop](https://github.com/KeibiSoft/KeibiDrop) ⭐ 74 | 🐛 14 | 🌐 Go | 📅 2026-11-30 - On-demand peer-to-peer filesystem that mounts a remote folder and hides link latency with read-ahead, end-to-end encrypted with hybrid X25519 and ML-KEM-1024.
* [Seaweed File System](https://github.com/chrislusf/seaweedfs) ⭐ 46 | 🐛 1 | 🌐 Go | 📅 2026-11-25 - Fast, Simple and Scalable Distributed File System with O(1) disk seek.
* [LightCMS](https://github.com/jonradoff/lightcms) ⭐ 35 | 🐛 4 | 🌐 Go | 📅 2026-11-19 - Self-hosted content management system with static page generation, role-based access control, and an MCP server for agent-driven content operations.
* [naclpipe](https://github.com/unix4fun/naclpipe) ⭐ 22 | 🐛 0 | 🌐 Go | 📅 2018-11-18 - Simple NaCL EC25519 based crypto pipe tool written in Go.
* [tinycare-tui](https://github.com/DMcP89/tinycare-tui) ⭐ 22 | 🐛 0 | 🌐 Go | 📅 2026-10-12 - Small terminal app that shows git commits from the last 24 hours and week, current weather, some self care advice, a joke, and you current todo list tasks.
* [Snitch](https://github.com/lucasgomide/snitch) ⭐ 16 | 🐛 5 | 🌐 Go | 📅 2018-07-23 - Simple way to notify your team and many tools when someone has deployed any application via Tsuru.
* [chicha-isotope-map](https://github.com/matveynator/chicha-isotope-map) ⭐ 15 | 🐛 8 | 🌐 Go | 📅 2026-11-28 - Self-hosted public radiation map for importing, analyzing, and visualizing measurement tracks.
* [dispositio](https://github.com/tsraveling/dispositio) ⭐ 13 | 🐛 2 | 🌐 Go | 📅 2026-12-01 - Terminal tool for planning large projects in simple markdown.
* [GoDocTooltip](https://github.com/diankong/GoDocTooltip) ⭐ 13 | 🐛 0 | 🌐 JavaScript | 📅 2022-12-03 - Chrome extension for Go Doc sites, which shows function description as tooltip at function list.
* [gotermfx](https://github.com/mohamedation/gotermfx) ⭐ 13 | 🐛 0 | 🌐 Go | 📅 2026-10-12 - Zero-dependency terminal animation CLI with built-in effects and a small API for custom animations.
* [hoofli](https://github.com/dnnrly/hoofli) ⭐ 11 | 🐛 7 | 🌐 Go | 📅 2024-08-07 - Generate PlantUML diagrams from Chrome or Firefox network inspections.
* [GURL](https://github.com/matveynator/gurl) ⭐ 5 | 🐛 0 | 🌐 Go | 📅 2026-09-21 - When CURL says your SSL library is too old — use GURL. One file. Zero SSL dependencies.
* [mdv](https://github.com/Allra-Fintech/mdv) ⭐ 3 | 🐛 0 | 🌐 Go | 📅 2026-11-18 - CLI tool that renders Markdown files in the browser with live reload, GFM, syntax highlighting, Mermaid diagrams, and PDF export.
* [claude-grep](https://github.com/evoleinik/claude-grep) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-11-26 - Search Claude Code session history with regex and semantic (vector) search.
* [ScheduleGate](https://github.com/gjunqueira-sys/ScheduleGate) ⭐ 2 | 🐛 0 | 🌐 Go | 📅 2026-09-15 - DCMA 14-point schedule assessment CLI for MS Project Excel/CSV exports.
* [SiteBrush](https://github.com/matveynator/sitebrush) ⭐ 2 | 🐛 1 | 🌐 Go | 📅 2026-12-02 - Keep the website. Retire WordPress. Turn an existing website into editable static HTML without rebuilding its design.
* [go-smart-proxy](https://github.com/apeironlab/go-smart-proxy) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-21 - Local HTTP and SOCKS5 proxy that routes by network, destination rules and proxy chains, built for working behind NTLM proxies.
* [spotify-screensaver](https://github.com/benzjeremy/spotify-screensaver) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-20 - Desktop screensaver for Spotify with digital OLED clock, canvas audio visualizer, and MPRIS controls.
* [untis-go](https://github.com/benzjeremy/untis-go) ⚠️ Archived - Fast, native WebUntis desktop client for students and teachers. Sidebar navigation, timetables, homework, absences & messages. AES-256-GCM encrypted credentials, SQLite cache-first, random port security.
* [Better Go Playground](https://goplay.tools) - Go playground with syntax highlight, code completion and other features.
* [goblin](https://goblin.run) - Cloud builder for CLI's written in go lang
* [GoLand](https://jetbrains.com/go) - Full featured cross-platform Go IDE.
* [hugo](https://gohugo.io/) - Fast and Modern Static Website Engine.
* [Juju](https://jujucharms.com/) - Cloud-agnostic service deployment and orchestration - supports EC2, Azure, Openstack, MAAS and more.
* [Layli](https://layli.app) - Draw pretty layout diagrams as code.
* [limetext](https://limetext.github.io) - Lime Text is a powerful and elegant text editor primarily developed in Go that aims to be a Free and open-source software successor to Sublime Text.
* [syncthing](https://syncthing.net/) - Open, decentralized file synchronization tool and protocol.
* [tsuru](https://tsuru.io/) - Extensible and open source Platform as a Service software.
* [Wave Terminal](https://waveterm.dev) - Wave is an open-source, AI-native terminal built for seamless developer workflows with inline rendering, a modern UI, and persistent sessions.
* [zs](https://git.mills.io/prologic/zs) - an extremely minimal static site generator.

**[⬆ back to top](#contents)**

# Resources

*Where to discover new Go libraries.*

**[⬆ back to top](#contents)**

## Benchmarks

* [go-web-framework-benchmark](https://github.com/smallnest/go-web-framework-benchmark) ⭐ 2,129 | 🐛 5 | 🌐 Go | 📅 2026-07-14 - Go web framework benchmark.
* [go-http-routing-benchmark](https://github.com/julienschmidt/go-http-routing-benchmark) ⭐ 1,656 | 🐛 23 | 🌐 Go | 📅 2023-09-12 - Go HTTP request router benchmark and comparison.
* [go\_serialization\_benchmarks](https://github.com/alecthomas/go_serialization_benchmarks) ⭐ 1,624 | 🐛 10 | 🌐 Go | 📅 2026-11-26 - Benchmarks of Go serialization methods.
* [skynet](https://github.com/atemerev/skynet) ⭐ 1,058 | 🐛 32 | 🌐 C# | 📅 2023-11-10 - Skynet 1M threads microbenchmark.
* [speedtest-resize](https://github.com/fawick/speedtest-resize) ⭐ 242 | 🐛 1 | 🌐 Go | 📅 2026-11-16 - Compare various Image resize algorithms for the Go language.
* [go-benchmarks](https://github.com/tylertreat/go-benchmarks) ⭐ 149 | 🐛 2 | 🌐 Go | 📅 2016-02-25 - Few miscellaneous Go microbenchmarks. Compare some language features to alternative approaches.
* [golang-benchmarks](https://github.com/SimonWaldherr/golang-benchmarks) ⭐ 144 | 🐛 0 | 🌐 Go | 📅 2026-08-25 - a collection of golang benchmarks.
* [gospeed](https://github.com/feyeleanor/GoSpeed) ⭐ 130 | 🐛 1 | 🌐 Go | 📅 2024-03-25 - Go micro-benchmarks for calculating the speed of language constructs.
* [autobench](https://github.com/davecheney/autobench) ⭐ 100 | 🐛 2 | 🌐 Go | 📅 2014-07-28 - Framework to compare the performance between different Go versions.
* [vizb](https://github.com/goptics/vizb) ⭐ 91 | 🐛 44 | 🌐 Go | 📅 2026-11-27 - A CLI tool to visualize Go benchmark data in 4D.
* [gocostmodel](https://github.com/PuerkitoBio/gocostmodel) ⭐ 63 | 🐛 0 | 🌐 Go | 📅 2021-05-19 - Benchmarks of common basic operations for the Go language.
* [go-ml-benchmarks](https://github.com/nikolaydubina/go-ml-benchmarks) ⚠️ Archived - benchmarks for machine learning inference in Go.
* [go-benchmark-app](https://github.com/mrLSD/go-benchmark-app) ⭐ 27 | 🐛 0 | 🌐 Go | 📅 2017-03-17 - Powerful HTTP-benchmark tool mixed with Аb, Wrk, Siege tools. Gathering statistics and various parameters for benchmarks and comparison results.
* [kvbench](https://github.com/jimrobinson/kvbench) ⭐ 27 | 🐛 0 | 🌐 Go | 📅 2019-09-28 - Key/Value database benchmark.
* [go-json-benchmark](https://github.com/zerosnake0/go-json-benchmark) ⭐ 11 | 🐛 0 | 🌐 Go | 📅 2020-10-08 - Go JSON benchmark.

**[⬆ back to top](#contents)**

## Conferences

* [GoCon](https://gocon.connpass.com/) - Tokyo, Japan.
* [GoDays](https://www.godays.io/) - Berlin, Germany.
* [GoLab](https://golab.io/) - Florence, Italy.
* [GopherCon](https://www.gophercon.com/) - Varied Locations Each Year, USA.
* [GopherCon Africa](https://gophercon.africa/) - Nairobi, Kenya.
* [GopherCon Australia](https://gophercon.com.au/) - Sydney, Australia.
* [GopherCon Brazil](https://gopherconbr.org) - Florianópolis, Brazil.
* [GopherCon China](https://gophercon.com.cn) - Shanghai, China.
* [GopherCon Europe](https://gophercon.eu/) - Berlin, Germany.
* [GopherCon India](https://gopherconindia.org/) - Pune, India.
* [GopherCon Israel](https://www.gophercon.org.il/) - Tel Aviv, Israel.
* [GopherCon Russia](https://www.gophercon-russia.ru) - Moscow, Russia.
* [GopherCon Singapore](https://gophercon.sg) - Mapletree Business City, Singapore.
* [GopherCon UK](https://www.gophercon.co.uk/) - London, UK.
* [GoWest Conference](https://gowestconf.com/) - Lehi, USA.

**[⬆ back to top](#contents)**

## E-Books

### E-books for purchase

* [100 Go Mistakes: How to Avoid Them](https://www.manning.com/books/100-go-mistakes-how-to-avoid-them)
* [Black Hat Go](https://nostarch.com/blackhatgo) - Go programming for hackers and pentesters.
* [Build an Orchestrator in Go](https://www.manning.com/books/build-an-orchestrator-in-go)
* [Continuous Delivery in Go](https://www.manning.com/books/continuous-delivery-in-go) - This practical guide to continuous delivery shows you how to rapidly establish an automated pipeline that will improve your testing, code quality, and final product.
* [Creative DIY Microcontroller Project With TinyGo and WebAssembly](https://www.packtpub.com/product/creative-diy-microcontroller-projects-with-tinygo-and-webassembly/9781800560208) - An introduction into the TinyGo compiler with projects involving Arduino and WebAssembly.
* [Effective Go: Elegant, efficient, and testable code](https://www.manning.com/books/effective-go) - Unlock Go’s unique perspective on program design, and start writing simple, maintainable, and testable Go code.
* [For the Love of Go](https://bitfieldconsulting.com/books/love) - An introductory book for Go beginners.
* [Go in Practice, Second Edition](https://www.manning.com/books/go-in-practice-second-edition) - Your practical guide on the ins-and-outs of Go development, covering the standard library and the most important tools from Go’s powerful ecosystem.
* [Know Go: Generics](https://bitfieldconsulting.com/books/generics) - A guide to understanding and using generics in Go.
* [Lets-Go](https://lets-go.alexedwards.net) - A step-by-step guide to creating fast, secure and maintanable web applications with Go.
* [Lets-Go-Further](https://lets-go-further.alexedwards.net) - Advanced patterns for building APIs and web applications in Go.
* [The Power of Go: Tests](https://bitfieldconsulting.com/books/tests) - A guide to testing in Go.
* [The Power of Go: Tools](https://bitfieldconsulting.com/books/tools) - A guide to writing command-line tools in Go.
* [Writing A Compiler In Go](https://compilerbook.com)
* [Writing An Interpreter In Go](https://interpreterbook.com) - Book that introduces dozens of techniques for writing idiomatic, expressive, and efficient Go code that avoids common pitfalls.

### Free e-books

* [GoBooks](https://github.com/dariubs/GoBooks) ⭐ 19,816 | 🐛 1 | 🌐 Go | 📅 2026-10-14 - A curated list of Go books.
* [The Golang Standard Library by Example (Chinese)](https://github.com/polaris1119/The-Golang-Standard-Library-by-Example) ⭐ 9,527 | 🐛 33 | 🌐 Go | 📅 2023-04-25
* [Go AST Book (Chinese)](https://github.com/chai2010/go-ast-book) ⭐ 5,502 | 🐛 8 | 🌐 Go | 📅 2024-09-26 - A book focusing on Go `go/*` packages.
* [Web Application with Go the Anti-Textbook](https://github.com/thewhitetulip/web-dev-golang-anti-textbook/) ⭐ 3,243 | 🐛 9 | 🌐 Go | 📅 2025-09-30
* [The Little Go Book](https://github.com/karlseguin/the-little-go-book) ⭐ 2,351 | 🐛 8 | 🌐 TeX | 📅 2026-07-31
* [Build a blockchain from scratch in Go with gRPC](https://github.com/volodymyrprokopyuk/go-blockchain) ⭐ 557 | 🐛 0 | 🌐 Go | 📅 2025-08-17 - The foundational and practical guide for effectively learning and progressively building a blockchain from scratch in Go with gRPC.
* [Go Succinctly](https://github.com/thedevsir/gosuccinctly) ⭐ 23 | 🐛 0 | 🌐 Go | 📅 2018-10-03 - in Persian.
* [A Go Developer's Notebook](https://leanpub.com/GoNotebook/read)
* [An Introduction to Programming in Go](https://web.archive.org/web/20231228173204/https://www.golang-book.com/books/intro)
* [Build Web Application with Golang](https://astaxie.gitbooks.io/build-web-application-with-golang/content/en/)
* [Building Web Apps With Go](https://codegangsta.gitbooks.io/building-web-apps-with-go/content/)
* [Go 101](https://go101.org) - A book focusing on Go syntax/semantics and all kinds of details.
* [Go Faster](https://leanpub.com/gofaster) - This book seeks to shorten your learning curve and help you become a proficient Go programmer, faster.
* [Go with the domain](https://threedots.tech/go-with-the-domain/) - A book showing how to apply DDD, Clean Architecture, and CQRS by practical refactoring.
* [How To Code in Go eBook](https://www.digitalocean.com/community/books/how-to-code-in-go-ebook) - A 600 page introduction to Go aimed at first time developers.
* [Learning Go](https://www.miek.nl/downloads/Go/Learning-Go-latest.pdf)
* [Network Programming With Go](https://jan.newmarch.name/golang/)
* [Practical Go Lessons](https://www.practical-go-lessons.com/)
* [Spaceship Go A Journey to the Standard Library](https://blasrodri.github.io/spaceship-go-gh-pages/)
* [The Go Programming Language](https://www.gopl.io/)

**[⬆ back to top](#contents)**

## Gophers

* [Free Gophers Pack](https://github.com/MariaLetta/free-gophers-pack) ⭐ 4,012 | 🐛 2 | 🌐 Go | 📅 2024-12-22 - Gopher graphics pack by Maria Letta with illustrations and emotional characters in vector and raster.
* [gophers](https://github.com/egonelbre/gophers) ⭐ 3,853 | 🐛 5 | 🌐 Go | 📅 2022-07-06 - Free gophers.
* [gophers](https://github.com/ashleymcnamara/gophers) ⭐ 3,079 | 🐛 0 | 🌐 Go | 📅 2026-11-04 - Gopher artworks by Ashley McNamara.
* [gopherize.me](https://github.com/matryer/gopherize.me) ⭐ 759 | 🐛 21 | 🌐 JavaScript | 📅 2026-11-01 - Gopherize yourself.
* [gophericons](https://github.com/shalakhin/gophericons) ⭐ 628 | 🐛 2 | 📅 2018-03-23
* [gopher-stickers](https://github.com/tenntenn/gopher-stickers) ⭐ 604 | 🐛 8 | 🌐 Shell | 📅 2019-12-03
* [gophers](https://github.com/sillecelik/go-gopher) ⭐ 164 | 🐛 1 | 📅 2025-01-28 - Gopher amigurumi toy pattern.
* [gopher-logos](https://github.com/GolangUA/gopher-logos) ⭐ 142 | 🐛 1 | 📅 2021-06-24 - adorable gopher logos.
* [Go-gopher-Vector](https://github.com/keygx/Go-gopher-Vector) ⭐ 77 | 🐛 0 | 📅 2018-03-04 - Go gopher Vector Data \[.ai, .svg].
* [gophers](https://github.com/rogeralsing/gophers) ⭐ 58 | 🐛 2 | 📅 2020-08-06 - random gopher graphics.
* [gophers](https://github.com/scraly/gophers) ⭐ 36 | 🐛 0 | 📅 2024-03-24 - Gophers by Aurélie Vache.

**[⬆ back to top](#contents)**

## Meetups

* [Basel Go Meetup](https://www.meetup.com/Basel-Go-Meetup/)
* [Belfast Gophers](https://www.meetup.com/Belfast-Gophers/)
* [Belgrade Golang Meetup](https://www.meetup.com/golang-serbia/)
* [Berlin Golang](https://www.meetup.com/golang-users-berlin/)
* [Brisbane Gophers](https://www.meetup.com/Brisbane-Golang-Meetup/)
* [Bärner Go Meetup - Berne, Switzerland](https://www.meetup.com/berner-go-meetup/)
* [Go Ireland - Dublin](https://www.meetup.com/goireland/)
* [Go Language NYC](https://www.meetup.com/golanguagenewyork/)
* [Go London User Group](https://www.meetup.com/Go-London-User-Group/)
* [Go Remote Meetup](https://www.meetup.com/Go-Remote-Meetup/)
* [Go Toronto](https://www.meetup.com/go-toronto/)
* [Go User Group Atlanta](https://www.meetup.com/Go-Users-Group-Atlanta/)
* [GoBandung](https://www.meetup.com/GoBandung/)
* [GoBridge, San Francisco, CA](https://www.meetup.com/gobridge/)
* [GoCracow - Krakow, Poland](https://www.meetup.com/GoCracow/)
* [GoJakarta](https://www.meetup.com/GoJakarta/)
* [Golang Amsterdam](https://www.meetup.com/golang-amsterdam/)
* [Golang Argentina](https://www.meetup.com/Golang-Argentina/)
* [Golang Athens](https://www.meetup.com/Athens-Gophers/)
* [Golang Baltimore, MD](https://www.meetup.com/BaltimoreGolang/)
* [Golang Bangalore](https://www.meetup.com/Golang-Bangalore/)
* [Golang Belo Horizonte - Brazil](https://www.meetup.com/go-belo-horizonte/)
* [Golang Boston](https://www.meetup.com/bostongo/)
* [Golang Bulgaria](https://www.meetup.com/Golang-Bulgaria/)
* [Golang Cardiff, UK](https://www.meetup.com/Cardiff-Go-Meetup/)
* [Golang Copenhagen](https://www.meetup.com/Go-Cph/)
* [Golang Curitiba - Brazil](https://www.meetup.com/GolangCWB/)
* [Golang DC, Arlington, VA](https://www.meetup.com/Golang-DC/)
* [Golang Dorset, UK](https://www.meetup.com/golang-dorset/)
* [Golang Estonia](https://www.meetup.com/Golang-Estonia/)
* [Golang Gurgaon, India](https://www.meetup.com/Gurgaon-Go-Meetup/)
* [Golang Hamburg - Germany](https://www.meetup.com/Go-User-Group-Hamburg/)
* [Golang Israel](https://www.meetup.com/Go-Israel/)
* [Golang Kathmandu](https://www.meetup.com/Golang-Kathmandu/)
* [Golang Lima - Peru](https://www.meetup.com/Golang-Peru/)
* [Golang Lyon](https://www.meetup.com/Golang-Lyon/)
* [Golang Marseille](https://www.meetup.com/fr-FR/Golang-Marseille/)
* [Golang Melbourne](https://www.meetup.com/golang-mel/)
* [Golang Milano](https://www.meetup.com/golang-milano/)
* [Golang North East](https://www.meetup.com/en-AU/Golang-North-East/)
* [Golang Paris](https://www.meetup.com/Golang-Paris/)
* [Golang Poland](https://www.meetup.com/Golang-Poland/)
* [Golang Pune](https://www.meetup.com/Golang-Pune/)
* [Golang Roma](https://www.meetup.com/golangroma/)
* [Golang Rotterdam](https://www.meetup.com/golang-rotterdam/)
* [Golang Singapore](https://www.meetup.com/golangsg/)
* [Golang Stockholm](https://www.meetup.com/Go-Stockholm/)
* [Golang Sydney, AU](https://www.meetup.com/golang-syd/)
* [Golang São Paulo - Brazil](https://www.meetup.com/golangbr/)
* [Golang Taipei](https://www.meetup.com/golang-taipei-meetup/)
* [Golang Thessaloniki](https://www.meetup.com/thessaloniki-golang-meetup/)
* [Golang Torino](https://www.meetup.com/golang-torino/)
* [Golang Turkey](https://kommunity.com/goturkiye)
* [Golang Vancouver, BC](https://www.meetup.com/golangvan/)
* [Golang Vienna, Austria](https://www.meetup.com/viennago/)
* [Golang Москва](https://www.meetup.com/Golang-Moscow/)
* [GoSF - San Francisco, CA](https://www.meetup.com/golangsf)
* [Istanbul Golang](https://www.meetup.com/Istanbul-Golang/)
* [Lagos Gophers](https://www.meetup.com/GolangNigeria/)
* [Nairobi Gophers](https://www.meetup.com/nairobi-gophers/)
* [Seattle Go Programmers](https://www.meetup.com/golang/)
* [Ukrainian Golang User Groups](https://www.meetup.com/uagolang/)
* [Utah Go User Group](https://www.meetup.com/utahgophers/)
* [Women Who Go - San Francisco, CA](https://www.meetup.com/Women-Who-Go/)
* [Zürich Gophers - Zurich, Switzerland](https://www.meetup.com/zurich-gophers/)

*Add the group of your city/country here (send **PR**)*

**[⬆ back to top](#contents)**

## Style Guides

* [CockroachDB](https://github.com/cockroachdb/cockroach/blob/master/docs/style.md) ⭐ 32,655 | 🐛 7,714 | 🌐 Go | 📅 2026-11-18
* [Uber](https://github.com/uber-go/guide/blob/master/style.md) ⭐ 17,806 | 🐛 39 | 🌐 Makefile | 📅 2026-04-15
* [Hyperledger](https://github.com/hyperledger/fabric/blob/release-1.4/docs/source/style-guides/go-style.rst) ⭐ 16,789 | 🐛 220 | 🌐 Go | 📅 2026-12-02
* [Trybe](https://github.com/betrybe/playbook-go/blob/main/README_EN.md) ⭐ 306 | 🐛 0 | 📅 2022-02-03
* [enra/go-styleguide](https://codeberg.org/enra/go-styleguide)
* [GitLab](https://docs.gitlab.com/ee/development/go_guide/)
* [Google](https://google.github.io/styleguide/go/)
* [Thanos](https://thanos.io/tip/contributing/coding-style-guide.md/)

**[⬆ back to top](#contents)**

## Social Media

### Twitter

* [@GoDiscussions](https://twitter.com/GoDiscussions)
* [@golang](https://twitter.com/golang)
* [@golang\_news](https://twitter.com/golang_news)
* [@golangch](https://twitter.com/golangch)
* [@golangweekly](https://twitter.com/golangweekly)

**[⬆ back to top](#contents)**

### Reddit

* [r/golang](https://www.reddit.com/r/golang/)

**[⬆ back to top](#contents)**

## Websites

* [Go Projects](https://github.com/golang/go/wiki/Projects) ⭐ 140,069 | 🐛 9,942 | 🌐 Go | 📅 2026-12-02 - List of projects on the Go community wiki.
* [Awesome Remote Job](https://github.com/lukasz-madon/awesome-remote-job) ⭐ 51,423 | 🐛 217 | 📅 2026-09-21 - Curated list of awesome remote jobs. A lot of them are looking for Go hackers.
* [awesome-awesomeness](https://github.com/bayandin/awesome-awesomeness) ⭐ 33,821 | 🐛 68 | 🌐 Ruby | 📅 2024-06-02 - List of other amazingly awesome lists.
* [ReadyToTouch](https://github.com/readytotouch/readytotouch) ⭐ 2,094 | 🐛 27 | 🌐 Go | 📅 2026-11-19 - Open-source list of [companies](https://readytotouch.com/golang/companies) and [jobs](https://readytotouch.com/golang/jobs) using Go in production.
* [Awesome Golang Workshops](https://github.com/amit-davidson/awesome-golang-workshops) ⭐ 524 | 🐛 0 | 📅 2021-07-13 - A curated list of awesome golang workshops.
* [gocryforhelp](https://github.com/ninedraft/gocryforhelp) ⭐ 39 | 🐛 0 | 📅 2017-09-23 - Collection of Go projects that needs help. Good place to start your open-source way in Go.
* [awesome-go-extra](https://github.com/xwjdsh/awesome-go-extra) ⭐ 27 | 🐛 0 | 🌐 Go | 📅 2022-08-25 - Parse awesome-go README file and generate a new README file with repo info.
* [Awesome Go @LibHunt](https://go.libhunt.com) - Your go-to Go Toolbox.
* [Code with Mukesh](https://codewithmukesh.com/categories/golang) - Software Engineer and Blogs @ codewithmukesh.com.
* [Coding Mystery](https://codingmystery.com) - Solve exciting escape-room-inspired programming challenges using Go.
* [CodinGame](https://www.codingame.com/) - Learn Go by solving interactive tasks using small games as practical examples.
* [Go Blog](https://blog.golang.org) - The official Go blog.
* [Go Code Club](https://www.youtube.com/watch?v=nvoIPQYdx9g\&list=PLEcwzBXTPUE_YQR7R0BRtHBYJ0LN3Y0i3) - A group of Gophers read and discuss a different Go project every week.
* [Go Community on Hashnode](https://hashnode.com/n/go) - Community of Gophers on Hashnode.
* [Go Forum](https://forum.golangbridge.org) - Forum to discuss Go.
* [Go Proverbs](https://go-proverbs.github.io/) - Go Proverbs by Rob Pike.
* [go.dev](https://go.dev/) - A hub for Go developers.
* [Golang News](https://golangnews.com) - Links and news about Go programming.
* [Golang Nugget](https://golangnugget.com) - A weekly roundup of the best Go content, delivered to your inbox every Monday.
* [Golang Weekly](https://discu.eu/weekly/golang/) - Each monday projects, tutorials and articles about Go.
* [golang-nuts](https://groups.google.com/forum/#!forum/golang-nuts) - Go mailing list.
* [Gopher Community Chat](https://invite.slack.golangbridge.org) - Join Our New Slack Community For Gophers ([Understand how it came](https://blog.gopheracademy.com/gophers-slack-community/)).
* [Gophercises](https://gophercises.com/) - Free coding exercises for budding gophers.
* [json2go](https://m-zajac.github.io/json2go) - Advanced JSON to Go struct conversion - online tool.
* [justforfunc](https://www.youtube.com/c/justforfunc) - Youtube channel dedicated to Go programming language tips and tricks, hosted by Francesc Campoy [@francesc](https://twitter.com/francesc).
* [Learn Go Programming](https://blog.learngoprogramming.com) - Learn Go concepts with illustrations.
* [Libs.tech](https://libs.tech/go) – Awesome Go libraries and hidden gems
* [Made with Golang](https://madewithgolang.com/?ref=awesome-go)
* [pkg.go.dev](https://pkg.go.dev/) - Documentation for open source Go packages.
* [studygolang](https://studygolang.com) - The community of studygolang in China.
* [Trending Go repositories on GitHub today](https://github.com/trending?l=go) - Good place to find new Go libraries.
* [TutorialEdge - Golang](https://tutorialedge.net/course/golang/)

**[⬆ back to top](#contents)**

### Tutorials

* [Build web application with Golang](https://github.com/astaxie/build-web-application-with-golang) ⭐ 43,839 | 🐛 138 | 🌐 Go | 📅 2024-05-12 - Golang ebook intro how to build a web app with golang.
* [go-patterns](https://github.com/tmrts/go-patterns) ⭐ 28,363 | 🐛 64 | 🌐 Go | 📅 2024-05-14 - Curated list of Go design patterns, recipes and idioms.
* [Learn Go with TDD](https://github.com/quii/learn-go-with-tests) ⭐ 23,980 | 🐛 8 | 🌐 Go | 📅 2026-10-26 - Learn Go with test-driven development.
* [Learn Go with 1000+ Exercises](https://github.com/inancgumus/learngo) ⭐ 20,200 | 🐛 44 | 🌐 Go | 📅 2026-11-22 - Learn Go with thousands of examples, exercises, and quizzes.
* [Go Cheat Sheet](https://github.com/a8m/go-lang-cheat-sheet) ⭐ 8,834 | 🐛 24 | 📅 2023-11-08 - Go's reference card.
* [go-clean-template](https://github.com/evrone/go-clean-template) ⭐ 7,729 | 🐛 3 | 🌐 Go | 📅 2026-11-29 - Clean Architecture template for Golang services.
* [Golang for Node.js Developers](https://github.com/miguelmota/golang-for-nodejs-developers) ⚠️ Archived - Examples of Golang compared to Node.js for learning.
* [golang-examples](https://github.com/SimonWaldherr/golang-examples) ⭐ 1,733 | 🐛 10 | 🌐 Go | 📅 2026-10-24 - Many examples to learn Golang.
* [Go in 7 days](https://github.com/harrytran103/7_days_of_go) ⭐ 170 | 🐛 0 | 🌐 Go | 📅 2026-04-04 - Learn everything about Go in 7 days (from a Nodejs developer).
* [Design Patterns in Go](https://github.com/shubhamzanwar/design-patterns) ⭐ 131 | 🐛 1 | 🌐 Go | 📅 2023-03-12 - Collection of programming design patterns implemented in Go.
* [Hex Monscape](https://github.com/Haraj-backend/hex-monscape) ⭐ 83 | 🐛 2 | 🌐 Go | 📅 2026-11-13 - Getting started guidelines in writing maintainable code using Hexagonal Architecture.
* [50 Shades of Go](https://golang50shades.github.io/) - Traps, Gotchas, and Common Mistakes for New Golang Devs.
* [A Comprehensive Guide to Structured Logging in Go](https://betterstack.com/community/guides/logging/logging-in-go/) - Delve deep into the world of structured logging in Go with a specific focus on recently accepted slog proposal which aims to bring high performance structured logging with levels to the standard library.
* [A Guide to Golang E-Commerce](https://snipcart.com/blog/golang-ecommerce-ponzu-cms-demo?utm_term=golang-ecommerce-ponzu-cms-demo) - Building a Golang site for e-commerce (demo included).
* [A Tour of Go](https://tour.golang.org/) - Interactive tour of Go.
* [Build a Database in 1000 lines of code](https://link.medium.com/O9YQlx89Htb) - Build a NoSQL Database From Zero in 1000 Lines of Code.
* [Building and Testing a REST API in Go with Gorilla Mux and PostgreSQL](https://semaphoreci.com/community/tutorials/building-and-testing-a-rest-api-in-go-with-gorilla-mux-and-postgresql) - We’ll write an API with the help of the powerful Gorilla Mux.
* [Building Go Web Applications and Microservices Using Gin](https://semaphoreci.com/community/tutorials/building-go-web-applications-and-microservices-using-gin) - Get familiar with Gin and find out how it can help you reduce boilerplate code and build a request handling pipeline.
* [Caching Slow Database Queries](https://medium.com/@rocketlaunchr.cloud/caching-slow-database-queries-1085d308a0c9) - How to cache slow database queries.
* [Canceling MySQL](https://medium.com/@rocketlaunchr.cloud/canceling-mysql-in-go-827ed8f83b30) - How to cancel MySQL queries.
* [CodeCrafters Golang Track](https://app.codecrafters.io/tracks/go) - Achieve mastery in advanced Go by building your own Redis, Docker, Git, and SQLite. Featuring goroutines, systems programming, file I/O, and more.
* [Games With Go](https://www.youtube.com/watch?v=9D4yH7e_ea8\&list=PLDZujg-VgQlZUy1iCqBbe5faZLMkA3g2x) - A video series teaching programming and game development.
* [Go By Example](https://gobyexample.com/) - Hands-on introduction to Go using annotated example programs.
* [Go database/sql tutorial](http://go-database-sql.org/) - Introduction to database/sql.
* [Go Language Tutorial](https://www.tpointtech.com/go-tutorial) - Learn Go language Tutorial.
* [Go Tutorial](https://www.tutorialspoint.com/go/index.htm) - Learn Go programming.
* [Go WebAssembly Tutorial - Building a Simple Calculator](https://tutorialedge.net/golang/go-webassembly-tutorial/)
* [Golang Tutorial Guide](https://www.freecodecamp.org/news/golang-tutorial-list-free-courses-learn-go-programming-language/) - A List of Free Courses to Learn the Go Programming Language.
* [golang-bootcamp](https://academy.vivasoftltd.com/en/course-overview/golang-bootcamp) - Free, self-paced Go course in English with practice problems and a REST API project.
* [Golangbot](https://golangbot.com/learn-golang-series/) - Tutorials to get started with programming in Go.
* [GopherCoding](https://gophercoding.com/) - Collection of code snippets and tutorials to help tackle every day issues.
* [GopherSnippets](https://gophersnippets.com/) - Code snippets with tests and testable examples for the Go programming language.
* [Gosamples](https://gosamples.dev/) - Collection of code snippets that let you solve everyday code problems.
* [GraphQL with Go](https://hasura.io/learn/graphql/backend-stack/languages/go/) - Learn how to create a Go GraphQL server and client with code generation. Also includes creating REST endpoints.
* [Hackr.io](https://hackr.io/tutorials/learn-golang) - Learn Go from the best online golang tutorials submitted & voted by the golang programming community.
* [How to Benchmark: dbq vs sqlx vs GORM](https://medium.com/@rocketlaunchr.cloud/how-to-benchmark-dbq-vs-sqlx-vs-gorm-e814caacecb5) - Learn how to benchmark in Go. As a case-study, we will benchmark dbq, sqlx and GORM.
* [How To Deploy a Go Web Application with Docker](https://semaphoreci.com/community/tutorials/how-to-deploy-a-go-web-application-with-docker) - Learn how to use Docker for Go development and how to build production Docker images.
* [How to Implement Role-Based Access Control (RBAC) Authorization in Golang](https://www.permit.io/blog/role-based-access-control-rbac-authorization-in-golang) - A guide to implementing Role-Based Access Control (RBAC) in Golang, including code examples, covering various methods to secure app endpoints with role-based authorization.
* [How to Use Godog for Behavior-driven Development in Go](https://semaphoreci.com/community/tutorials/how-to-use-godog-for-behavior-driven-development-in-go) - Get started with Godog - a Behavior-driven development framework for building and testing Go applications.
* [Learning Go by examples](https://dev.to/aurelievache/learning-go-by-examples-introduction-448n) - Series of articles in order to learn Golang language by concrete applications as example.
* [Microservices with Go](https://www.youtube.com/playlist?list=PLmD8u-IFdreyh6EUfevBcbiuCKzFk0EW_) - Dive deep into building microservices using Go, including gRPC.
* [package main](https://www.youtube.com/packagemain) - YouTube channel about Programming in Go.
* [Programming for Lovers](https://programmingforlovers.com) - Free introductory programming course with Go code-alongs built around scientific applications.
* [Programming with Google Go](https://www.coursera.org/specializations/google-golang) - Coursera Specialization to learn about Go from scratch.
* [Scaling Go Applications](https://betterstack.com/community/guides/scaling-go/) - Everything about building, deploying and scaling Go applications in production.
* [The world’s easiest introduction to WebAssembly with Golang](https://medium.com/@martinolsansky/webassembly-with-golang-is-fun-b243c0e34f02)
* [Understanding Go in a visual way](https://dev.to/aurelievache/series/26234) - Learn Go visually
* [W3basic Go Tutorials](https://www.w3basic.com/golang/) - W3Basic provides an in-depth tutorial and well-organized content to learn Golang programming.
* [Your basic Go](https://yourbasic.org/golang) - Huge collection of tutorials and how to's.

**[⬆ back to top](#contents)**

### Guided Learning

* [The Go Interview Practice](https://github.com/RezaSi/go-interview-practice) ⭐ 2,517 | 🐛 33 | 🌐 Go | 📅 2026-12-02 - A GitHub repository offering coding challenges for Go technical interview preparation.
* [The Go Developer Roadmap](https://roadmap.sh/golang) - A visual roadmap that new Go developers can follow through to help them learn Go.
* [The Go Learning Path](https://tutorialedge.net/paths/golang/) - A guided learning path containing a mix of free and premium resources.
* [The Go Skill Tree](https://labex.io/skilltrees/go) - A structured learning path that combines both free and premium resources.

**[⬆ back to top](#contents)**

## Contribution

We welcome contributions! Please refer to our [CONTRIBUTING.md](https://github.com/avelino/awesome-go/blob/main/CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the [MIT License](https://github.com/avelino/awesome-go/blob/main/LICENSE) - see the LICENSE file for details.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-02._
