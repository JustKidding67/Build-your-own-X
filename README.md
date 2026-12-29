<p align="center">
  <img src="assets/banner.png" alt="Build your own X: learn it by building it, from scratch" width="100%">
</p>

# 🛠️ Build-your-own-X

> 🚀 A curated list of free, hands-on tutorials for recreating your favorite technologies from scratch: 🗄️ databases, ⚙️ compilers, 💻 operating systems, 🤖 AI models, and more. Pick a category, pick a language, and learn by building.

<p align="center">
  <a href="https://justkidding67.github.io/Build-your-own-X/"><strong>🌐 Visit the Build-your-own-X landing page</strong></a>
</p>

## 🧭 Contents

- [✅ What qualifies](#-what-qualifies)
- [📝 Entry format](#-entry-format)
- [🎓 Tutorials](#tutorials)
- [🤝 Contributing](#contributing)
- [💛 Acknowledgments](#acknowledgments)
- [📄 License](#license)

## ✅ What qualifies

Every entry must be:

- 🆓 **Free**: readable or watchable without payment. A free account is acceptable and must be flagged.
- 🔨 **Hands-on**: the learner builds a working version of the technology by following along.
- 🧱 **From scratch**: the tutorial recreates the core of the technology rather than just using it.
- 🗣️ **Single-language**: one main programming language per entry.

🚫 Paywalled-only courses, theory-only articles, and link-only listings of tools are not accepted.

## 📝 Entry format

Each tutorial is one line:

```markdown
- [Original Title](URL) — **Language** · Format · Level · Length · Updated · Access
```

- 🔗 **Title**: the original title, linked to the tutorial URL.
- 💬 **Language**: the main programming language (maximum one).
- 📦 **Format**: Article, Video, Repo, Book, Course, or Interactive.
- 📶 **Level**: Beginner, Intermediate, or Advanced.
- 📏 **Length**: approximate size, such as 500 lines or 3 hours. `—` if unknown.
- 📅 **Updated**: year published or last updated. `—` if unknown.
- 🔑 **Access**: Free, or Free (account) if sign-up is required.

Submissions also include the author or source (optional) and the date the link was last verified.


## Tutorials

### 🗂️ Tutorial index

- **[Programming Languages &amp; Tooling](#programming-languages--tooling)**: [Programming Language](#build-your-own-programming-language) · [Compiler](#build-your-own-compiler) · [Interpreter](#build-your-own-interpreter) · [Garbage Collector](#build-your-own-garbage-collector) · [Debugger](#build-your-own-debugger) · [Assembler / Linker](#build-your-own-assembler--linker) · [Parser](#build-your-own-parser) · [WebAssembly](#build-your-own-webassembly)
- **[Infrastructure](#infrastructure)**: [DNS Server](#build-your-own-dns-server) · [Load Balancer](#build-your-own-load-balancer) · [Reverse Proxy](#build-your-own-reverse-proxy) · [Message Queue / Broker](#build-your-own-message-queue--broker) · [Cache / Key-Value Store](#build-your-own-cache--key-value-store) · [CDN](#build-your-own-cdn) · [VPN](#build-your-own-vpn) · [Container Orchestrator](#build-your-own-container-orchestrator) · [Docker](#build-your-own-docker) · [Distributed Systems](#build-your-own-distributed-systems) · [Network Stack](#build-your-own-network-stack) · [Web Server](#build-your-own-web-server)
- **[Developer Tools](#developer-tools)**: [Git](#build-your-own-git) · [Package Manager](#build-your-own-package-manager) · [Build System](#build-your-own-build-system) · [CI System](#build-your-own-ci-system) · [Module Bundler](#build-your-own-module-bundler) · [Static Site Generator](#build-your-own-static-site-generator) · [Testing Framework](#build-your-own-testing-framework) · [Linter / Formatter](#build-your-own-linter--formatter) · [Language Server](#build-your-own-language-server) · [Command-Line Tool](#build-your-own-command-line-tool) · [Shell](#build-your-own-shell) · [Text Editor](#build-your-own-text-editor) · [Bot](#build-your-own-bot) · [BitTorrent Client](#build-your-own-bittorrent-client)
- **[Web](#web)**: [Web Framework](#build-your-own-web-framework) · [HTTP Client](#build-your-own-http-client) · [WebSocket Server](#build-your-own-websocket-server) · [ORM](#build-your-own-orm) · [Promise / Async Runtime](#build-your-own-promise--async-runtime) · [Front-end Framework / Library](#build-your-own-front-end-framework--library) · [Template Engine](#build-your-own-template-engine) · [Web Browser](#build-your-own-web-browser) · [Search Engine](#build-your-own-search-engine) · [Chat App](#build-your-own-chat-app)
- **[Data &amp; Systems](#data--systems)**: [Database](#build-your-own-database) · [Data Structure](#build-your-own-data-structure) · [File System](#build-your-own-file-system) · [Compression](#build-your-own-compression) · [Cryptography](#build-your-own-cryptography) · [Serialization](#build-your-own-serialization) · [Regex Engine](#build-your-own-regex-engine) · [Memory Allocator](#build-your-own-memory-allocator) · [Operating System](#build-your-own-operating-system) · [Processor](#build-your-own-processor) · [Emulator / Virtual Machine](#build-your-own-emulator--virtual-machine) · [Terminal Emulator](#build-your-own-terminal-emulator) · [Window Manager](#build-your-own-window-manager) · [Blockchain / Cryptocurrency](#build-your-own-blockchain--cryptocurrency) · [Spreadsheet](#build-your-own-spreadsheet)
- **[AI &amp; Machine Learning](#ai--machine-learning)**: [Large Language Model (LLM)](#build-your-own-large-language-model-llm) · [RAG](#build-your-own-rag) · [AI Agent](#build-your-own-ai-agent) · [Diffusion Model](#build-your-own-diffusion-model) · [Neural Network](#build-your-own-neural-network) · [Recommender System](#build-your-own-recommender-system) · [Visual Recognition System](#build-your-own-visual-recognition-system)
- **[Graphics, Games &amp; Media](#graphics-games--media)**: [3D Renderer](#build-your-own-3d-renderer) · [Ray Tracer](#build-your-own-ray-tracer) · [Rasterizer](#build-your-own-rasterizer) · [Game](#build-your-own-game) · [Game Engine](#build-your-own-game-engine) · [Physics Engine](#build-your-own-physics-engine) · [Voxel Engine](#build-your-own-voxel-engine) · [Augmented Reality](#build-your-own-augmented-reality) · [Video Player / Codec](#build-your-own-video-player--codec)
- **[Other](#other)**: [Uncategorized](#build-your-own-uncategorized)

### Programming Languages &amp; Tooling

#### Build your own `Programming Language`

- [Crafting Interpreters: A Bytecode Virtual Machine](http://craftinginterpreters.com/a-bytecode-virtual-machine.html) — **C** · Book · Intermediate · — · — · Free
- [mal - Make a Lisp](https://github.com/kanaka/mal#mal---make-a-lisp) — **Any** · Repo · — · — · — · Free
- [Build Your Own Lisp: Learn C and build your own programming language in 1000 lines of code](http://www.buildyourownlisp.com/) — **C** · Book · — · — · — · Free
- [C interpreter that interprets itself.](https://github.com/lotabout/write-a-C-interpreter) — **C** · Repo · — · — · — · Free
- [How I wrote my own "proper" programming language in OCaml and C++](https://mukulrathi.com/create-your-own-programming-language/intro-to-compiler/) — **C++** · Article · — · — · — · Free
- [Write You a Haskell](https://web.archive.org/web/2020/https://dev.stephendiehl.com/fun/) — **Haskell** · Article · — · — · — · Free
- [Write Yourself a Scheme in 48 Hours](https://en.wikibooks.org/wiki/Write_Yourself_a_Scheme_in_48_Hours) — **Haskell** · Book · — · — · — · Free
- [Write You A Scheme](https://www.wespiser.com/writings/wyas/home.html) — **Haskell** · Article · — · — · — · Free
- [Crafting Interpreters: A Tree-Walk Interpreter](http://craftinginterpreters.com/a-tree-walk-interpreter.html) — **Java** · Book · — · — · — · Free
- [The Super Tiny Interpreter](https://github.com/keyz/the-super-tiny-interpreter) — **JavaScript** · Repo · — · — · — · Free
- [Little Lisp interpreter](https://maryrosecook.com/blog/post/little-lisp-interpreter) — **JavaScript** · Article · — · — · — · Free
- [How to implement a programming language in JavaScript](http://lisperator.net/pltut/) — **JavaScript** · Article · — · — · — · Free
- [Let's go write a Lisp](https://idiocy.org/lets-go-write-a-lisp/part-1.html) — **JavaScript** · Article · — · — · — · Free
- [Writing a Lisp, the series](https://bernsteinbear.com/blog/lisp/) — **OCaml** · Article · — · — · — · Free
- [A Python Interpreter Written in Python](http://aosabook.org/en/500L/a-python-interpreter-written-in-python.html) — **Python** · Book · — · — · — · Free
- [lisp.py: Make your own Lisp interpreter](http://khamidou.com/compilers/lisp.py/) — **Python** · Article · — · — · — · Free
- [How to Write a Lisp Interpreter in Python](http://norvig.com/lispy.html) — **Python** · Article · — · — · — · Free
- [Let's Build A Simple Interpreter](https://ruslanspivak.com/lsbasi-part1/) — **Python** · Article · — · — · — · Free
- [Make Your Own Simple Interpreted Programming Language](https://www.youtube.com/watch?v=dj9CBS3ikGA&list=PLZQftyCk7_SdoVexSmwy_tBgs7P0b97yD&index=1) — **Python** · Video · — · — · — · Free
- [Beautiful Racket: How to make your own programming languages with Racket](https://beautifulracket.com/) — **Racket** · Article · — · — · — · Free
- [Building a LISP from scratch with Swift](https://www.uraimo.com/2017/02/05/building-a-lisp-from-scratch-with-swift/) — **Swift** · Article · — · — · — · Free
- [A Compiler From Scratch](https://www.destroyallsoftware.com/screencasts/catalog/a-compiler-from-scratch) — **Ruby** · Article · — · — · — · Free

#### Build your own `Compiler`

- [tiny-c: Build Your Own C Compiler in 1500 Lines](#) — **C** · Article · Intermediate · 1,500 lines · 2026 · Free
- [Build a Compiler From Scratch in C++](#) — **C++** · Article · Intermediate · 10 chapters · — · Free
- [A C &amp; x86 version of the "Let's Build a Compiler" by Jack Crenshaw](https://github.com/lotabout/Let-s-build-a-compiler) — **C** · Repo · — · — · — · Free
- [A journey explaining how to build a compiler from scratch](https://github.com/DoctorWkt/acwj) — **C** · Repo · — · — · — · Free
- [Compiling a Lisp (Lisp compiler to x86-64 machine code)](https://bernsteinbear.com/blog/compiling-a-lisp-0/) — **C** · Article · — · — · — · Free
- [Writing Your Own Toy Compiler Using Flex](https://gnuu.org/2009/09/18/writing-your-own-toy-compiler/) — **C++** · Article · — · — · — · Free
- [How to Create a Compiler](https://www.youtube.com/watch?v=eF9qWbuQLuw) — **C++** · Video · — · — · — · Free
- [Kaleidoscope: Implementing a Language with LLVM](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/index.html) — **C++** · Article · — · — · — · Free
- [Demystifying compilers by writing your own](https://www.youtube.com/watch?v=zMJYoYwOCd4) — **Elixir** · Video · — · — · — · Free
- [The Super Tiny Compiler](https://github.com/hazbo/the-super-tiny-compiler) — **Go** · Repo · — · — · — · Free
- [Let's Build a Compiler](https://g-ford.github.io/cradle/) — **Haskell** · Article · — · — · — · Free
- [Creating JVM Language](http://jakubdziworski.github.io/categories.html#Enkel-ref) — **Java** · Article · — · — · — · Free
- [The Super Tiny Compiler](https://github.com/jamiebuilds/the-super-tiny-compiler) — **JavaScript** · Repo · — · — · — · Free
- [Writing a C Compiler](https://norasandler.com/2017/11/29/Write-a-Compiler.html) — **OCaml** · Article · — · — · — · Free
- [Let's Build a Compiler](https://compilers.iecc.com/crenshaw/) — **Pascal** · Article · — · — · — · Free
- [From Source Code To Machine Code: Build Your Own Compiler From Scratch](https://build-your-own.org/compiler/) — **Python** · Course · — · — · — · Free
- [Markdown compiler from scratch in Ruby](https://blog.beezwax.net/2017/07/07/writing-a-markdown-compiler/) — **Ruby** · Article · — · — · — · Free
- [Build your own WebAssembly Compiler](https://blog.scottlogic.com/2019/05/17/webassembly-compiler.html) — **TypeScript** · Article · — · — · — · Free

#### Build your own `Interpreter`

No entries yet. Submit one!

#### Build your own `Garbage Collector`

- [Baby's First Garbage Collector](http://journal.stuffwithstuff.com/2013/12/08/babys-first-garbage-collector/) — **C** · Article · — · — · — · Free
- [Writing a Simple Garbage Collector in C](http://maplant.com/gc.html) — **C** · Article · — · — · — · Free

#### Build your own `Debugger`

- [Writing a Linux Debugger](https://blog.tartanllama.xyz/writing-a-linux-debugger-setup/) — **C++** · Article · — · — · — · Free

#### Build your own `Assembler / Linker`

- [Jonesforth](https://github.com/nornagon/jonesforth/blob/master/jonesforth.S) — **Assembly** · Repo · — · — · — · Free

#### Build your own `Parser`

- [Understanding Parser Combinators](https://fsharpforfunandprofit.com/posts/understanding-parser-combinators/) — **F#** · Article · — · — · — · Free
- [Lexical Scanning in Go](https://www.youtube.com/watch?v=HxaD_trXwRE) — **Go** · Video · — · — · — · Free
- [Learning Parser Combinators With Rust](https://bodil.lol/parser-combinators/) — **Rust** · Article · — · — · — · Free

#### Build your own `WebAssembly`

No entries yet. Submit one!

### Infrastructure

#### Build your own `DNS Server`

- [Build a DNS Server in Node.js](https://engineerhead.github.io/dns-server/) — **JavaScript** · Article · — · — · — · Free
- [Building a DNS server in Rust](https://github.com/EmilHernvall/dnsguide/blob/master/README.md) — **Rust** · Repo · — · — · — · Free

#### Build your own `Load Balancer`

- [Let's Create a Simple Load Balancer](https://kasvith.me/posts/lets-create-a-simple-lb-go/) — **Go** · Article · — · — · — · Free

#### Build your own `Reverse Proxy`

No entries yet. Submit one!

#### Build your own `Message Queue / Broker`

- [Sol - An MQTT broker from scratch](https://codepr.github.io/posts/sol-mqtt-broker) — **C** · Article · — · — · — · Free

#### Build your own `Cache / Key-Value Store`

- [Build Your Own Cache](https://github.com/kezhenxu94/cache-lite) — **Kotlin** · Repo · — · — · — · Free

#### Build your own `CDN`

- [Building a CDN from Scratch to Learn about CDN](https://github.com/leandromoreira/cdn-up-and-running) — **Lua** · Repo · — · — · — · Free

#### Build your own `VPN`

- [Build your own VPN/Virtual Switch](https://github.com/peiyuanix/build-your-own-zerotier) — **C** · Repo · — · — · — · Free

#### Build your own `Container Orchestrator`

No entries yet. Submit one!

#### Build your own `Docker`

- [Docker implemented in around 100 lines of bash (Bocker)](https://github.com/p8952/bocker) — **Shell** · Repo · Intermediate · 100 lines · — · Free
- [Linux containers in 500 lines of code](https://blog.lizzie.io/linux-containers-in-500-loc.html) — **C** · Article · — · — · — · Free
- [Build Your Own Container Using Less than 100 Lines of Go](https://www.infoq.com/articles/build-a-container-golang) — **Go** · Article · — · — · — · Free
- [Building a container from scratch in Go](https://www.youtube.com/watch?v=8fi7uSYlOdc) — **Go** · Video · — · — · — · Free
- [A workshop on Linux containers: Rebuild Docker from Scratch](https://github.com/Fewbytes/rubber-docker) — **Python** · Repo · — · — · — · Free
- [A proof-of-concept imitation of Docker, written in 100% Python](https://github.com/tonybaloney/mocker) — **Python** · Repo · — · — · — · Free

#### Build your own `Distributed Systems`

- [Building Your Own Kafka-like System From Scratch: A Step-by-Step Guide](https://github.com/buildthingsuseful/build-your-own-kafka) — **Java** · Repo · — · — · — · Free

#### Build your own `Network Stack`

- [Let's code a TCP/IP stack](https://web.archive.org/web/2020/http://www.saminiir.com/lets-code-tcp-ip-stack-1-ethernet-arp/) — **C** · Article · Advanced · Multi-part series · — · Free
- [Beej's Guide to Network Programming](http://beej.us/guide/bgnet/) — **C** · Article · — · — · — · Free
- [How to build a network stack in Ruby](https://medium.com/geckoboard-under-the-hood/how-to-build-a-network-stack-in-ruby-f73aeb1b661b) — **Ruby** · Article · — · — · — · Free

#### Build your own `Web Server`

- [Build Your Own Web Server From Scratch In JavaScript](https://build-your-own.org/webserver/) — **JavaScript** · Course · — · — · — · Free
- [Let's code a web server from scratch with NodeJS Streams](https://www.codementor.io/@ziad-saab/let-s-code-a-web-server-from-scratch-with-nodejs-streams-h4uc9utji) — **JavaScript** · Article · — · — · — · Free
- [lets-build-express](https://github.com/antsmartian/lets-build-express) — **JavaScript** · Repo · — · — · — · Free
- [Writing a Web Server from Scratch](https://web.archive.org/web/2017/https://www.codeproject.com/Articles/859108/Writing-a-Web-Server-from-Scratch) — **C#** · Article · — · — · — · Free
- [Writing a webserver in pure PHP](http://station.clancats.com/writing-a-webserver-in-pure-php/) — **PHP** · Article · — · — · — · Free
- [A Simple Web Server](http://aosabook.org/en/500L/a-simple-web-server.html) — **Python** · Book · — · — · — · Free
- [Let's Build A Web Server.](https://ruslanspivak.com/lsbaws-part1/) — **Python** · Article · — · — · — · Free
- [Web application from scratch](https://defn.io/2018/02/25/web-app-from-scratch-01/) — **Python** · Article · — · — · — · Free
- [Building a basic HTTP Server from scratch in Python](https://web.archive.org/web/2020/http://joaoventura.net/blog/2017/python-webserver/) — **Python** · Article · — · — · — · Free
- [Implementing a RESTful Web API with Python & Flask](http://blog.luisrei.com/articles/flaskrest.html) — **Python** · Article · — · — · — · Free
- [build-your-own-x-vibe-coding: BYOX-style tutorials adapted for vibe coding](https://github.com/inFaaa/build-your-own-x-vibe-coding) — **(any)** · Repo · — · — · — · Free
- [How to Build an Android Reddit App](https://www.youtube.com/playlist?list=PLgCYzUzKIBE9HUJU-upNvl3TRVAo9W47y) — **Java** · Video · — · — · — · Free

### Developer Tools

#### Build your own `Git`

- [Write yourself a Git!](https://wyag.thb.lt/) — **Python** · Article · Intermediate · — · — · Free
- [ugit: Learn Git Internals by Building Git Yourself](https://www.leshenko.net/p/ugit/) — **Python** · Article · Intermediate · — · — · Free
- [Reimplementing "git clone" in Haskell from the bottom up](http://stefan.saasen.me/articles/git-clone-in-haskell-from-the-bottom-up/) — **Haskell** · Article · — · — · — · Free
- [Gitlet](http://gitlet.maryrosecook.com/docs/gitlet.html) — **JavaScript** · Article · — · — · — · Free
- [Build GIT - Learn GIT](https://kushagra.dev/blog/build-git-learn-git/) — **JavaScript** · Article · — · — · — · Free
- [Build And Learn Git With PHP](https://omar-ahmed-elshiekh.github.io/git-php-doc-website/) — **PHP** · Article · — · — · — · Free
- [Just enough of a Git client to create a repo, commit, and push itself to GitHub](https://benhoyt.com/writings/pygit/) — **Python** · Article · — · — · — · Free
- [Rebuilding Git in Ruby](https://robots.thoughtbot.com/rebuilding-git-in-ruby) — **Ruby** · Article · — · — · — · Free
- [Build your own Git plugin with python](https://web.archive.org/web/2023/https://joshburns-xyz.vercel.app/posts/build-your-own-git-plugin) — **Python** · Article · — · — · — · Free

#### Build your own `Package Manager`

- [Tiny Package Manager: Learn how npm or Yarn works](https://github.com/g-plane/tiny-package-manager) — **TypeScript** · Repo · — · — · — · Free

#### Build your own `Build System`

- [Writing a Build system](https://xmonader.github.io/nimdays/day11_buildsystem.html) — **Nim** · Article · — · — · — · Free

#### Build your own `CI System`

- [Continuous Integration System](http://aosabook.org/en/500L/a-continuous-integration-system.html) — **Python** · Book · — · — · — · Free

#### Build your own `Module Bundler`

- [Build Your Own Module Bundler - Minipack](https://github.com/ronami/minipack) — **JavaScript** · Repo · — · — · — · Free

#### Build your own `Static Site Generator`

- [Build a static site generator in 40 lines with Node.js](https://www.webdevdrops.com/en/build-static-site-generator-nodejs-8969ebe34b22/) — **JavaScript** · Article · — · — · — · Free

#### Build your own `Testing Framework`

- [Writing a MiniTest Framework](https://xmonader.github.io/nimdays/day08_minitest.html) — **Nim** · Article · — · — · — · Free

#### Build your own `Linter / Formatter`

No entries yet. Submit one!

#### Build your own `Language Server`

No entries yet. Submit one!

#### Build your own `Command-Line Tool`

- [Visualize your local git contributions with Go](https://flaviocopes.com/go-git-contributions/) — **Go** · Article · — · — · — · Free
- [Build a command line app with Go: lolcat](https://flaviocopes.com/go-tutorial-lolcat/) — **Go** · Article · — · — · — · Free
- [Building a cli command with Go: cowsay](https://flaviocopes.com/go-tutorial-cowsay/) — **Go** · Article · — · — · — · Free
- [Go CLI tutorial: fortune clone](https://flaviocopes.com/go-tutorial-fortune/) — **Go** · Article · — · — · — · Free
- [Writing a stow alternative to manage dotfiles](https://xmonader.github.io/nimdays/day06_nistow.html) — **Nim** · Article · — · — · — · Free
- [Create a CLI tool in Javascript](https://citw.dev/tutorial/create-your-own-cli-tool) — **JavaScript** · Article · — · — · — · Free
- [Command line apps in Rust](https://rust-cli.github.io/book/index.html) — **Rust** · Book · — · — · — · Free
- [Writing a Command Line Tool in Rust](https://mattgathu.dev/2017/08/29/writing-cli-app-rust.html) — **Rust** · Article · — · — · — · Free
- [Build Your Own CLI App in Zig from Scratch](https://rebuild-x.github.io/docs/#/./zig/terminal/cli) — **Zig** · Article · — · — · — · Free
- [How to create a real-world Node CLI app with Node](https://medium.freecodecamp.org/how-to-create-a-real-world-node-cli-app-with-node-391b727bbed3) — **JavaScript** · Article · — · — · — · Free

#### Build your own `Shell`

- [Tutorial - Write a Shell in C](https://brennan.io/2015/01/16/write-a-shell-in-c/) — **C** · Article · — · — · — · Free
- [Let's build a shell!](https://github.com/kamalmarhubi/shell-workshop) — **C** · Repo · — · — · — · Free
- [Writing a UNIX Shell](https://indradhanush.github.io/blog/writing-a-unix-shell-part-1/) — **C** · Article · — · — · — · Free
- [Build Your Own Shell](https://github.com/tokenrove/build-your-own-shell) — **C** · Repo · — · — · — · Free
- [Write a shell in C](https://danishpraka.sh/posts/write-a-shell/) — **C** · Article · — · — · — · Free
- [Building a Cross-Platform Shell in C++](https://medium.com/@wasif.bscs24seecs/building-a-cross-platform-shell-in-c-what-fork-does-that-spawnvp-cant-02913b59d9c7) — **C++** · Article · — · — · — · Free
- [Writing a simple shell in Go](https://web.archive.org/web/2020/https://sj14.gitlab.io/post/2018-07-01-go-unix-shell/) — **Go** · Article · — · — · — · Free
- [Build Your Own Shell using Rust](https://www.joshmcguigan.com/blog/build-your-own-shell-rust/) — **Rust** · Article · — · — · — · Free

#### Build your own `Text Editor`

- [Build Your Own Text Editor](https://viewsourcecode.org/snaptoken/kilo/) — **C** · Article · — · — · — · Free
- [Designing a Simple Text Editor](http://www.fltk.org/doc-1.1/editor.html) — **C++** · Article · — · — · — · Free
- [Python Tutorial: Make Your Own Text Editor](https://www.youtube.com/watch?v=xqDonHEYPgA) — **Python** · Video · — · — · — · Free
- [Create a Simple Python Text Editor!](http://www.instructables.com/id/Create-a-Simple-Python-Text-Editor/) — **Python** · Article · — · — · — · Free (account)
- [Build a Collaborative Text Editor Using Rails](https://blog.aha.io/text-editor/) — **Ruby** · Article · — · — · — · Free
- [Hecto: Build your own text editor in Rust](https://philippflenker.com/hecto/) — **Rust** · Article · — · — · — · Free

#### Build your own `Bot`

- [Roll your own IRC bot](https://wiki.haskell.org/Roll_your_own_IRC_bot) — **Haskell** · Article · — · — · — · Free
- [Creating a Simple Facebook Messenger AI Bot with API.ai in Node.js](https://web.archive.org/web/2020/https://tutorials.botsfloor.com/creating-a-simple-facebook-messenger-ai-bot-with-api-ai-in-node-js-50ae2fa5c80d) — **JavaScript** · Article · — · — · — · Free
- [How to make a responsive telegram bot](https://www.sohamkamani.com/blog/2016/09/21/making-a-telegram-bot/) — **JavaScript** · Article · — · — · — · Free
- [Create a Discord bot](https://discordjs.guide/) — **JavaScript** · Course · — · — · — · Free
- [gifbot - Building a GitHub App](https://blog.scottlogic.com/2017/05/22/gifbot-github-integration.html) — **JavaScript** · Article · — · — · — · Free
- [Building A Simple AI Chatbot With Web Speech API And Node.js](https://www.smashingmagazine.com/2017/08/ai-chatbot-web-speech-api-node-js/) — **JavaScript** · Article · — · — · — · Free
- [How to Build Your First Slack Bot with Python](https://www.fullstackpython.com/blog/build-first-slack-bot-python.html) — **Python** · Article · — · — · — · Free
- [How to build a Slack Bot with Python using Slack Events API &amp; Django under 20 minute](https://medium.com/freehunch/how-to-build-a-slack-bot-with-python-using-slack-events-api-django-under-20-minute-code-included-269c3a9bf64e) — **Python** · Article · — · — · — · Free
- [Build a Reddit Bot](https://pythonforengineers.com/blog/build-a-reddit-bot-part-1/) — **Python** · Article · — · — · — · Free
- [How To Make A Reddit Bot](https://www.youtube.com/watch?v=krTUf7BpTc0) — **Python** · Video · — · — · — · Free
- [How To Create a Telegram Bot Using Python](https://www.freecodecamp.org/news/how-to-create-a-telegram-bot-using-python/) — **Python** · Article · — · — · — · Free
- [Create a Twitter Bot in Python Using Tweepy](https://medium.freecodecamp.org/creating-a-twitter-bot-in-python-with-tweepy-ac524157a607) — **Python** · Article · — · — · — · Free
- [Build A Cryptocurrency Trading Bot with R](https://towardsdatascience.com/build-a-cryptocurrency-trading-bot-with-r-1445c429e1b1) — **R** · Article · — · — · — · Free
- [A bot for Starcraft in Rust, C or any other language](https://habr.com/en/post/436254/) — **Rust** · Article · — · — · — · Free

#### Build your own `BitTorrent Client`

- [Building a BitTorrent client from the ground up in Go](https://blog.jse.li/posts/torrent/) — **Go** · Article · Intermediate · — · 2020 · Free
- [Building a BitTorrent client from scratch in C#](https://www.seanjoflynn.com/research/bittorrent.html) — **C#** · Article · — · — · — · Free
- [Writing a Bencode Parser](https://xmonader.github.io/nimdays/day02_bencode.html) — **Nim** · Article · — · — · — · Free
- [Write your own bittorrent client](https://allenkim67.github.io/programming/2016/05/04/how-to-make-your-own-bittorrent-client.html) — **JavaScript** · Article · — · — · — · Free
- [A BitTorrent client in Python 3.5](http://markuseliasson.se/article/bittorrent-in-python/) — **Python** · Article · — · — · — · Free

### Web

#### Build your own `Web Framework`

- [Building an HTTP Server From Scratch using TCP](https://medium.com/@devdhanadiya07/building-http-from-scratch-using-tcp-f21fbe46fd5b) — **Go** · Article · — · — · — · Free
- [Write your own MVC from scratch in PHP](https://chaitya62.github.io/2018/04/29/Writing-your-own-MVC-from-Scratch-in-PHP.html) — **PHP** · Article · — · — · — · Free
- [Make your own blog](https://web.archive.org/web/20260829062331/https://ilovephp.jondh.me.uk/en/tutorial/make-your-own-blog) — **PHP** · Article · — · — · — · Free
- [Modern PHP Without a Framework](https://kevinsmith.io/modern-php-without-a-framework) — **PHP** · Article · — · — · — · Free

#### Build your own `HTTP Client`

No entries yet. Submit one!

#### Build your own `WebSocket Server`

- [Building a simple websockets server from scratch in Ruby](http://blog.honeybadger.io/building-a-simple-websockets-server-from-scratch-in-ruby/) — **Ruby** · Article · — · — · — · Free
- [Creating a WebSocket server using only the RFC doc (Part 1): Handshakes](https://medium.com/@ahanshankar/creating-a-websocket-server-using-only-the-rfc-doc-part-1-handshakes-6cbbe16552e5) — **JavaScript** · Article · — · — · — · Free

#### Build your own `ORM`

No entries yet. Submit one!

#### Build your own `Promise / Async Runtime`

- [Learn JavaScript Promises by Building a Promise from Scratch](https://levelup.gitconnected.com/understand-javascript-promises-by-building-a-promise-from-scratch-84c0fd855720) — **JavaScript** · Article · — · — · — · Free
- [Implementing promises from scratch (TDD way)](https://www.mauriciopoppe.com/notes/computer-science/computation/promises/) — **JavaScript** · Article · — · — · — · Free

#### Build your own `Front-end Framework / Library`

- [Build your own React](https://pomb.us/build-your-own-react/) — **JavaScript** · Article · Intermediate · — · 2019 · Free
- [WTF is JSX (Let's Build a JSX Renderer)](https://jasonformat.com/wtf-is-jsx/) — **JavaScript** · Article · — · — · — · Free
- [A DIY guide to build your own React](https://github.com/pomber/didact) — **JavaScript** · Repo · — · — · — · Free
- [Building React From Scratch](https://www.youtube.com/watch?v=_MAD4Oly9yg) — **JavaScript** · Video · — · — · — · Free
- [Gooact: React in 160 lines of JavaScript](https://medium.com/@sweetpalma/gooact-react-in-160-lines-of-javascript-44e0742ad60f) — **JavaScript** · Article · — · — · — · Free
- [Learn how React Reconciler package works by building your own lightweight React DOM](https://hackernoon.com/learn-you-some-custom-react-renderers-aed7164a4199) — **JavaScript** · Article · — · — · — · Free
- [Build Yourself a Redux](https://zapier.com/engineering/how-to-build-redux/) — **JavaScript** · Article · — · — · — · Free
- [Let's Write Redux!](https://www.jamasoftware.com/blog/lets-write-redux/) — **JavaScript** · Article · — · — · — · Free
- [Redux: Implementing Store from Scratch](https://egghead.io/lessons/react-redux-implementing-store-from-scratch) — **JavaScript** · Video · — · — · — · Free (account)
- [Build Your own Simplified AngularJS in 200 Lines of JavaScript](https://blog.mgechev.com/2015/03/09/build-learn-your-own-light-lightweight-angularjs/) — **JavaScript** · Article · — · — · — · Free
- [Make Your Own AngularJS](http://teropa.info/blog/2013/11/03/make-your-own-angular-part-1-scopes-and-digest.html) — **JavaScript** · Article · — · — · — · Free
- [How to write your own Virtual DOM](https://medium.com/@deathmood/how-to-write-your-own-virtual-dom-ee74acc13060) — **JavaScript** · Article · — · — · — · Free
- [Building a frontend framework, from scratch, with components (templating, state, VDOM)](https://mfrachet.github.io/create-frontend-framework/) — **JavaScript** · Article · — · — · — · Free
- [Building a Custom React Renderer](https://youtu.be/CGpMlWVcHok) — **JavaScript** · Video · — · — · — · Free
- [Build your own Svelte](https://www.youtube.com/playlist?list=PLoKaNN3BjQX1OQmFzK9SJnFXEurm1-UxQ) — **JavaScript** · Video · — · — · — · Free
- [chibivue](https://book.chibivue.land/) — **TypeScript** · Book · — · — · — · Free

#### Build your own `Template Engine`

- [JavaScript template engine in just 20 lines](http://krasimirtsonev.com/blog/article/Javascript-template-engine-in-just-20-line) — **JavaScript** · Article · — · — · — · Free
- [Understanding JavaScript Micro-Templating](https://medium.com/wdstack/understanding-javascript-micro-templating-f37a37b3b40e) — **JavaScript** · Article · — · — · — · Free
- [Approach: Building a toy template engine in Python](http://alexmic.net/building-a-template-engine/) — **Python** · Article · — · — · — · Free
- [A Template Engine](http://aosabook.org/en/500L/a-template-engine.html) — **Python** · Book · — · — · — · Free
- [How to write a template engine in less than 30 lines of code](http://bits.citrusbyte.com/how-to-write-a-template-library/) — **Ruby** · Article · — · — · — · Free

#### Build your own `Web Browser`

- [Let's build a browser engine](https://limpet.net/mbrubeck/2014/08/08/toy-layout-engine-1.html) — **Rust** · Article · — · 2014 · — · Free
- [Browser Engineering](https://browser.engineering) — **Python** · Book · — · — · — · Free
- [The Same-Origin Policy](http://aosabook.org/en/500L/the-same-origin-policy.html) — **Alloy** · Book · — · — · — · Free

#### Build your own `Search Engine`

- [Build your own Search Engine from Scratch in Java](https://www.0xkishan.com/blogs/build-your-own-search-engine-from-scratch-in-java/) — **Java** · Article · — · — · — · Free
- [Building a search engine using Redis and redis-py](http://www.dr-josiah.com/2010/07/building-search-engine-using-redis-and.html) — **Python** · Article · — · — · — · Free
- [Building a Vector Space Indexing Engine in Python](https://boyter.org/2010/08/build-vector-space-search-engine-python/) — **Python** · Article · — · — · — · Free
- [Building A Python-Based Search Engine](https://www.youtube.com/watch?v=cY7pE7vX6MU) — **Python** · Video · — · — · — · Free
- [Making text search learn from feedback](https://medium.com/filament-ai/making-text-search-learn-from-feedback-4fe210fd87b0) — **Python** · Article · — · — · — · Free
- [Finding Important Words in Text Using TF-IDF](https://stevenloria.com/tf-idf/) — **Python** · Article · — · — · — · Free
- [Code a Web Search Engine in PHP](https://boyter.org/2013/01/code-for-a-search-engine-in-php-part-1/) — **PHP** · Article · — · — · — · Free
- [How we built the real demo for our fake CSS API client](https://www.algolia.com/blog/engineering/real-demo-fake-css-api-client) — **CSS** · Article · — · — · — · Free

#### Build your own `Chat App`

- [C# Networking: Create a TCP chat server, TCP games, UDP Pong and more](https://16bpp.net/tutorials/csharp-networking) — **C#** · Article · — · — · — · Free
- [Writing Scalable Chat Service from Scratch](https://nbaksalyar.github.io/2015/07/10/writing-chat-in-rust.html) — **Rust** · Article · — · — · — · Free

### Data &amp; Systems

#### Build your own `Database`

- [Let's Build a Simple Database](https://cstack.github.io/db_tutorial/) — **C** · Article · Intermediate · — · — · Free
- [Build a Database in 3000 Lines with 0 Dependencies](#) — **Go** · Article · Intermediate · 3,000 lines · 2025 · Free
- [Build Your Own Redis from Scratch](https://build-your-own.org/redis) — **C++** · Course · — · — · — · Free
- [Build Your Own Database](https://web.archive.org/web/2017/https://www.codeproject.com/Articles/1029838/Build-Your-Own-Database) — **C#** · Article · — · — · — · Free
- [An Archaeology-Inspired Database](http://aosabook.org/en/500L/an-archaeology-inspired-database.html) — **Clojure** · Book · — · — · — · Free
- [Build Your Own Database from Scratch: From B+Tree To SQL in 3000 Lines](https://build-your-own.org/database/) — **Go** · Course · — · — · — · Free
- [Code a database in 45 steps: a series of test-driven small coding puzzles](https://trialofcode.org/database/) — **Go** · Course · — · — · — · Free
- [Build Your Own Redis from Scratch](https://www.build-redis-from-scratch.dev/en/introduction) — **Go** · Course · — · — · — · Free
- [Dagoba: an in-memory graph database](http://aosabook.org/en/500L/dagoba-an-in-memory-graph-database.html) — **JavaScript** · Book · — · — · — · Free
- [DBDB: Dog Bed Database](http://aosabook.org/en/500L/dbdb-dog-bed-database.html) — **Python** · Book · — · — · — · Free
- [Write your own miniature Redis with Python](http://charlesleifer.com/blog/building-a-simple-redis-server-with-python/) — **Python** · Article · — · — · — · Free
- [Build your own fast, persistent KV store in Ruby](https://dineshgowda.com/posts/build-your-own-persistent-kv-store/) — **Ruby** · Article · — · — · — · Free
- [Mini-LSM: Build a Database Storage Engine in Rust](https://skyzh.github.io/mini-lsm/) — **Rust** · Article · — · — · — · Free
- [Build your own Redis client and server](https://tokio.rs/tokio/tutorial/setup) — **Rust** · Article · — · — · — · Free
- [Vector Database from Scratch](https://skyzh.github.io/vector-db-from-scratch/) — **Rust** · Article · — · — · — · Free
- [A Practical Guide to Building a Cost-Based Query Planner](https://github.com/tuannh982/query-planner-guide) — **Scala** · Repo · — · — · — · Free
- [Why you should build your own NoSQL Database](https://medium.com/@marceloboeira/why-you-should-build-your-own-nosql-database-9bbba42039f5) — **Crystal** · Article · — · — · — · Free

#### Build your own `Data Structure`

- [Learn how to write a hash table in C](https://github.com/jamesroutley/write-a-hash-table) — **C** · Repo · — · — · — · Free
- [Building a spell-checker](https://bernhardwenzel.com/articles/clojure-spellchecker/) — **Clojure** · Article · — · — · — · Free

#### Build your own `File System`

No entries yet. Submit one!

#### Build your own `Compression`

No entries yet. Submit one!

#### Build your own `Cryptography`

No entries yet. Submit one!

#### Build your own `Serialization`

- [Writing a DMIDecode Parser](https://xmonader.github.io/nimdays/day01_dmidecode.html) — **Nim** · Article · — · — · — · Free
- [Writing an INI Parser](https://xmonader.github.io/nimdays/day05_iniparser.html) — **Nim** · Article · — · — · — · Free
- [JSON Decoding Algorithm](https://github.com/cheery/json-algorithm) — **Python** · Repo · — · — · — · Free

#### Build your own `Regex Engine`

- [A Regular Expression Matcher](https://www.cs.princeton.edu/courses/archive/spr09/cos333/beautiful.html) — **C** · Article · — · — · — · Free
- [Regular Expression Matching Can Be Simple And Fast](https://swtch.com/~rsc/regexp/regexp1.html) — **C** · Article · — · — · — · Free
- [How to build a regex engine from scratch](https://rhaeguard.github.io/posts/regex) — **Go** · Article · — · — · — · Free
- [Build a Regex Engine in Less than 40 Lines of Code](https://nickdrane.com/build-your-own-regex/) — **JavaScript** · Article · — · — · — · Free
- [How to implement regular expressions in functional javascript using derivatives](http://dpk.io/dregs/toydregs) — **JavaScript** · Article · — · — · — · Free
- [Implementing a Regular Expression Engine](https://deniskyashif.com/2019/02/17/implementing-a-regular-expression-engine/) — **JavaScript** · Article · — · — · — · Free
- [How Regexes Work](https://perl.plover.com/Regex/article.html) — **Perl** · Article · — · — · — · Free
- [Build Your Own Regular Expression Engines: Backtracking, NFA, DFA](https://build-your-own.org/b2a/r0_intro) — **Python** · Course · — · — · — · Free
- [No Magic: Regular Expressions](https://rcoh.svbtle.com/no-magic-regular-expressions) — **Scala** · Article · — · — · — · Free

#### Build your own `Memory Allocator`

- [Malloc tutorial](https://danluu.com/malloc-tutorial/) — **C** · Article · Intermediate · — · — · Free
- [Malloc is not magic -- Implementing your own memory allocator](https://medium.com/p/e0354e914402) — **C** · Article · — · — · — · Free

#### Build your own `Operating System`

- [Writing an OS in Rust](https://os.phil-opp.com/) — **Rust** · Article · Intermediate · Multi-part series · — · Free
- [The little book about OS development](https://littleosbook.github.io/) — **C** · Book · Intermediate · — · 2015 · Free
- [Build an Operating System from Scratch on ARM64](#) — **C** · Article · Intermediate · 13 chapters · — · Free
- [Operating System in 1,000 Lines](https://operating-system-in-1000-lines.vercel.app/en/) — **C** · Article · — · 1,000 lines · — · Free
- [Writing a Tiny x86 Bootloader](http://joebergeron.io/posts/post_two.html) — **Assembly** · Article · — · — · — · Free
- [Baking Pi – Operating Systems Development](http://www.cl.cam.ac.uk/projects/raspberrypi/tutorials/os/index.html) — **Assembly** · Article · — · — · — · Free
- [Simple Bootloader for Linux](https://medium.com/@7amza.dridi/part-1-simple-bootloader-for-linux-6fec2ba20346) — **Assembly** · Article · — · — · — · Free
- [Building a software and hardware stack for a simple computer from scratch](https://www.youtube.com/watch?v=ZjwvMcP3Nf0&list=PLU94OURih-CiP4WxKSMt3UcwMSDM3aTtX) — **C** · Video · — · — · — · Free
- [Operating Systems: From 0 to 1](https://tuhdo.github.io/os01/) — **C** · Book · — · — · — · Free
- [Roll your own toy UNIX-clone OS](https://web.archive.org/web/2020/https://jamesmolloy.co.uk/tutorial_html/) — **C** · Article · — · — · — · Free
- [Kernel 101 – Let's write a Kernel](https://arjunsreedharan.org/post/82710718100/kernel-101-lets-write-a-kernel) — **C** · Article · — · — · — · Free
- [Kernel 201 – Let's write a Kernel with keyboard and screen support](https://arjunsreedharan.org/post/99370248137/kernel-201-lets-write-a-kernel-with-keyboard) — **C** · Article · — · — · — · Free
- [Build a minimal multi-tasking kernel for ARM from scratch](https://github.com/jserv/mini-arm-os) — **C** · Repo · — · — · — · Free
- [How to create an OS from scratch](https://github.com/cfenollosa/os-tutorial) — **C** · Repo · — · — · — · Free
- [Hack the virtual memory](https://blog.holbertonschool.com/hack-the-virtual-memory-c-strings-proc/) — **C** · Article · — · — · — · Free
- [Learning operating system development using Linux kernel and Raspberry Pi](https://github.com/s-matyukevich/raspberry-pi-os) — **C** · Repo · — · — · — · Free
- [Operating systems development for Dummies](https://medium.com/@lduck11007/operating-systems-development-for-dummies-3d4d786e8ac) — **C** · Article · — · — · — · Free
- [Write your own Operating System](https://www.youtube.com/playlist?list=PLHh55M_Kq4OApWScZyPl5HhgsTJS9MZ6M) — **C++** · Video · — · — · — · Free
- [Writing a Bootloader](http://3zanders.co.uk/2017/10/13/writing-a-bootloader/) — **C++** · Article · — · — · — · Free
- [RISC-V Rust Operating System Tutorial](https://osblog.stephenmarz.com/) — **Rust** · Article · — · — · — · Free
- [Linux from scratch](https://linuxfromscratch.org/lfs) — **Any** · Book · — · — · — · Free
- [Write a System Call](https://brennan.io/2016/11/14/kernel-dev-ep3/) — **C** · Article · — · — · — · Free

#### Build your own `Processor`

- [From Blinker to RISC-V](https://github.com/BrunoLevy/learn-fpga/tree/master/FemtoRV/TUTORIALS/FROM_BLINKER_TO_RISCV) — **Verilog** · Repo · — · — · — · Free

#### Build your own `Emulator / Virtual Machine`

- [Write your Own Virtual Machine](https://justinmeiners.github.io/lc3-vm/) — **C** · Article · Beginner · — · — · Free
- [Home-grown bytecode interpreters](https://medium.com/bumble-tech/home-grown-bytecode-interpreters-51e12d59b25c) — **C** · Article · — · — · — · Free
- [Virtual machine in C](http://web.archive.org/web/20200121100942/https://blog.felixangell.com/virtual-machine-in-c/) — **C** · Article · — · — · — · Free
- [Writing a Game Boy emulator, Cinoop](https://cturt.github.io/cinoop.html) — **C** · Article · — · — · — · Free
- [How to write an emulator (CHIP-8 interpreter)](https://multigesture.net/articles/how-to-write-an-emulator-chip-8-interpreter/) — **C++** · Article · — · — · — · Free
- [Emulation tutorial (CHIP-8 interpreter)](https://web.archive.org/web/2020/http://www.codeslinger.co.uk/pages/projects/chip8.html) — **C++** · Article · — · — · — · Free
- [Emulation tutorial (GameBoy emulator)](https://web.archive.org/web/2020/http://www.codeslinger.co.uk/pages/projects/gameboy.html) — **C++** · Article · — · — · — · Free
- [Emulation tutorial (Master System emulator)](https://web.archive.org/web/2020/http://www.codeslinger.co.uk/pages/projects/mastersystem/memory.html) — **C++** · Article · — · — · — · Free
- [NES Emulator From Scratch](https://www.youtube.com/playlist?list=PLrOv9FMX8xJHqMvSGB_9G9nZZ_4IgteYf) — **C++** · Video · — · — · — · Free
- [CHIP-8 in Common Lisp](http://stevelosh.com/blog/2016/12/chip8-cpu/) — **Common Lisp** · Article · — · — · — · Free
- [GameBoy Emulation in JavaScript](http://imrannazar.com/GameBoy-Emulation-in-JavaScript) — **JavaScript** · Article · — · — · — · Free
- [Emulation Basics: Write your own Chip 8 Emulator/Interpreter](http://omokute.blogspot.com.br/2012/06/emulation-basics-write-your-own-chip-8.html) — **Python** · Article · — · — · — · Free
- [0dmg: Learning Rust by building a partial Game Boy emulator](https://jeremybanks.github.io/0dmg/) — **Rust** · Article · — · — · — · Free

#### Build your own `Terminal Emulator`

- [The very basics of a terminal emulator](https://www.uninformativ.de/blog/postings/2018-02-24/0/POSTING-en.html) — **C** · Article · — · — · — · Free
- [Build A Simple Terminal Emulator In 100 Lines of Golang](https://ishuah.com/2021/03/10/build-a-terminal-emulator-in-100-lines-of-go/) — **Go** · Article · — · — · — · Free

#### Build your own `Window Manager`

- [How X Window Managers work and how to write one](https://jichu4n.com/posts/how-x-window-managers-work-and-how-to-write-one-part-i/) — **C++** · Article · — · — · — · Free

#### Build your own `Blockchain / Cryptocurrency`

- [Building Blockchain in Go](https://jeiwan.net/posts/building-blockchain-in-go-part-1/) — **Go** · Article · Intermediate · Multi-part series · 2017 · Free
- [Functional Blockchain](https://beta.observablehq.com/@galletti94/functional-blockchain) — **ATS** · Article · — · — · — · Free
- [Write your own blockchain and PoW algorithm using Crystal](https://medium.com/@bradford_hamilton/write-your-own-blockchain-and-pow-algorithm-using-crystal-d53d5d9d0c52) — **Crystal** · Article · — · — · — · Free
- [Code your own blockchain in less than 200 lines of Go](https://medium.com/@mycoralhealth/code-your-own-blockchain-in-less-than-200-lines-of-go-e296282bcffc) — **Go** · Article · — · — · — · Free
- [Creating Your First Blockchain with Java](https://medium.com/programmers-blockchain/create-simple-blockchain-java-tutorial-from-scratch-6eeed3cb03fa) — **Java** · Article · — · — · — · Free
- [A cryptocurrency implementation in less than 1500 lines of code](https://github.com/conradoqg/naivecoin) — **JavaScript** · Repo · — · — · — · Free
- [Build your own Blockchain in JavaScript](https://github.com/nambrot/blockchain-in-js) — **JavaScript** · Repo · — · — · — · Free
- [Learn &amp; Build a JavaScript Blockchain](https://medium.com/digital-alchemy-holdings/learn-build-a-javascript-blockchain-part-1-ca61c285821e) — **JavaScript** · Article · — · — · — · Free
- [Creating a blockchain with JavaScript](https://github.com/Savjee/SavjeeCoin) — **JavaScript** · Repo · — · — · — · Free
- [How To Launch Your Own Production-Ready Cryptocurrency](https://hackernoon.com/how-to-launch-your-own-production-ready-cryptocurrency-ab97cb773371) — **JavaScript** · Article · — · — · — · Free
- [Writing a Blockchain in Node.js](https://www.smashingmagazine.com/2020/02/cryptocurrency-blockchain-node-js/) — **JavaScript** · Article · — · — · — · Free
- [Let's implement a cryptocurrency in Kotlin](https://medium.com/@vasilyf/lets-implement-a-cryptocurrency-in-kotlin-part-1-blockchain-8704069f8580) — **Kotlin** · Article · — · — · — · Free
- [Learn Blockchains by Building One](https://hackernoon.com/learn-blockchains-by-building-one-117428612f46) — **Python** · Article · — · — · — · Free
- [Build your own blockchain: a Python tutorial](http://ecomunsing.com/build-your-own-blockchain) — **Python** · Article · — · — · — · Free
- [A Practical Introduction to Blockchain with Python](http://adilmoujahid.com/posts/2018/03/intro-blockchain-bitcoin-python/) — **Python** · Article · — · — · — · Free
- [Let's Build the Tiniest Blockchain](https://medium.com/crypto-currently/lets-build-the-tiniest-blockchain-e70965a248b) — **Python** · Article · — · — · — · Free
- [Programming Blockchains Step-by-Step (Manuscripts Book Edition)](https://github.com/openblockchains/programming-blockchains) — **Ruby** · Repo · — · — · — · Free
- [How to build a simple actor-based blockchain](https://medium.freecodecamp.org/how-to-build-a-simple-actor-based-blockchain-aac1e996c177) — **Scala** · Article · — · — · — · Free
- [Naivecoin: a tutorial for building a cryptocurrency](https://lhartikk.github.io/) — **TypeScript** · Article · — · — · — · Free
- [NaivecoinStake: a tutorial for building a cryptocurrency with the Proof of Stake consensus](https://naivecoinstake.learn.uno/) — **TypeScript** · Article · — · — · — · Free
- [Building A Blockchain in Rust &amp; Substrate](https://hackernoon.com/building-a-blockchain-in-rust-and-substrate-a-step-by-step-guide-for-developers-kc223ybp) — **Rust** · Article · — · — · — · Free

#### Build your own `Spreadsheet`

No entries yet. Submit one!

### AI &amp; Machine Learning

#### Build your own `Large Language Model (LLM)`

- [Build a Large Language Model (From Scratch)](https://github.com/rasbt/LLMs-from-scratch) — **Python** · Repo · Intermediate · — · — · Free
- [Build an LLM from Scratch: The Loss Curve](#) — **Python** · Course · Intermediate · 21 chapters · — · Free
- [Build a Small Language Model From Scratch](#) — **Python** · Course · Intermediate · 11 lessons · — · Free
- [A Reasoning Model (LLM with inference-time scaling, GRPO and distillation)](https://github.com/rasbt/reasoning-from-scratch) — **Python** · Repo · — · — · — · Free
- [An LLM Evaluation Harness (test cases, runner, rule-based and LLM judges)](https://machinelearningmastery.com/building-a-custom-llm-evaluation-harness-in-python-from-scratch/) — **Python** · Article · — · — · — · Free

#### Build your own `RAG`

- [RAG for Document Search](https://github.com/langchain-ai/rag-from-scratch) — **Python** · Repo · — · — · — · Free

#### Build your own `AI Agent`

- [Building a Coding Agent From Scratch](https://github.com/decodingai-magazine/building-a-coding-agent-from-scratch-course) — **Python** · Repo · — · — · — · Free

#### Build your own `Diffusion Model`

- [Diffusion Models for Image Generation](https://huggingface.co/learn/diffusion-course/en/unit1/3) — **Python** · Course · — · — · — · Free
- [Building a simple Generative Adversarial Network (GAN) using Tensorflow](https://blog.paperspace.com/implementing-gans-in-tensorflow/) — **Python** · Article · — · — · — · Free

#### Build your own `Neural Network`

- [Machine Learning for Beginners: An Introduction to Neural Networks](#) — **Python** · Article · Beginner · — · — · Free
- [Deep learning on MNIST](#) — **Python** · Article · Beginner · 1 hour · — · Free
- [Neural Networks Explained: What They Are and How to Build One in Python](#) — **Python** · Article · Beginner · 1 hour · 2026 · Free
- [Sparse Autoencoders (toy models of superposition, then train your own SAE)](https://learn.arena.education/chapter1_transformer_interp/34_superposition/) — **Python** · Course · — · — · — · Free
- [Neural Network OCR](https://web.archive.org/web/2012/http://www.codeproject.com/Articles/11285/Neural-Network-OCR) — **C#** · Article · — · — · — · Free
- [Building Neural Networks in F#: Part 1](https://medium.com/data-science/building-neural-networks-in-f-part-1-a2832ae972e6) — **F#** · Article · — · — · — · Free
- [Building Neural Networks in F#: Part 2](https://medium.com/data-science/building-neural-networks-in-f-part-2-training-evaluation-5e3a68889da6) — **F#** · Article · — · — · — · Free
- [Build a multilayer perceptron with Golang](https://made2591.github.io/posts/neuralnetwork) — **Go** · Article · — · — · — · Free
- [How to build a simple artificial neural network with Go](https://sausheong.github.io/posts/how-to-build-a-simple-artificial-neural-network-with-go/) — **Go** · Article · — · — · — · Free
- [Building a Neural Net from Scratch in Go](https://datadan.io/blog/neural-net-with-go) — **Go** · Article · — · — · — · Free
- [Practical Dependent Types in Haskell: Type-Safe Neural Networks (Part 1)](https://blog.jle.im/entry/practical-dependent-types-in-haskell-1.html) — **Haskell** · Article · — · — · — · Free
- [Neural Networks - The Nature of Code](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aCibgK1PTWWu9by6XFdCfh) — **JavaScript** · Video · — · — · — · Free
- [Neural networks from scratch for JavaScript linguists (Part 1 – The Perceptron)](https://hackernoon.com/neural-networks-from-scratch-for-javascript-linguists-part1-the-perceptron-632a4d1fbad2) — **JavaScript** · Article · — · — · — · Free
- [A Neural Network in 11 lines of Python](https://iamtrask.github.io/2015/07/12/basic-python-network/) — **Python** · Article · — · — · — · Free
- [Build Deep Learning From Scratch (reimplement PyTorch internals across 34 stages)](https://github.com/roiamiel1/Build-Deep-Learning-From-Scratch) — **Python** · Repo · — · — · — · Free
- [Implement a Neural Network from Scratch](https://victorzhou.com/blog/intro-to-neural-networks/) — **Python** · Article · — · — · — · Free
- [Optical Character Recognition (OCR)](http://aosabook.org/en/500L/optical-character-recognition-ocr.html) — **Python** · Book · — · — · — · Free
- [Traffic signs classification with a convolutional network](https://navoshta.com/traffic-signs-classification/) — **Python** · Article · — · — · — · Free
- [Generate Music using LSTM Neural Network in Keras](https://towardsdatascience.com/how-to-generate-music-using-a-lstm-neural-network-in-keras-68786834d4c5) — **Python** · Article · — · — · — · Free
- [An Introduction to Convolutional Neural Networks](https://victorzhou.com/blog/intro-to-cnns-part-1/) — **Python** · Article · — · — · — · Free
- [Neural Networks: Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) — **Python** · Video · — · — · — · Free
- [Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/) — **Python** · Book · — · — · — · Free
- [SlowTorch: Implementation of PyTorch from the ground up in 100% pure Python](https://github.com/xames3/slowtorch) — **Python** · Repo · — · — · — · Free
- [Deep Learning from First Principles](https://ai.palashkantikundu.in) — **Rust** · Article · — · — · — · Free

#### Build your own `Recommender System`

- [Recommender Systems in Python: Beginner Tutorial](https://www.datacamp.com/community/tutorials/recommender-systems-python) — **Python** · Article · — · — · — · Free (account)
- [A Simple Content-Based Recommendation Engine in Python](http://blog.untrod.com/2016/06/simple-similar-products-recommendation-engine-in-python.html) — **Python** · Article · — · — · — · Free

#### Build your own `Visual Recognition System`

- [Developing a License Plate Recognition System with Machine Learning in Python](https://medium.com/devcenter/developing-a-license-plate-recognition-system-with-machine-learning-in-python-787833569ccd) — **Python** · Article · — · — · — · Free
- [Building a Facial Recognition Pipeline with Deep Learning in Tensorflow](https://hackernoon.com/building-a-facial-recognition-pipeline-with-deep-learning-in-tensorflow-66e7645015b8) — **Python** · Article · — · — · — · Free
- [How to Build a Kick-Ass Mobile Document Scanner in Just 5 Minutes](https://www.pyimagesearch.com/2014/09/01/build-kick-ass-mobile-document-scanner-just-5-minutes/) — **Python** · Article · — · — · — · Free

### Graphics, Games &amp; Media

#### Build your own `3D Renderer`

- [Computer Graphics from Scratch](https://www.gabrielgambetta.com/computer-graphics-from-scratch/00-introduction.html) — **JavaScript** · Book · Beginner · — · — · Free
- [Tiny renderer, or how OpenGL works: software rendering in 500 lines of code](https://github.com/ssloy/tinyrenderer/wiki) — **C++** · Article · Intermediate · 500 lines · 2025 · Free
- [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html) — **C++** · Book · Intermediate · 1 weekend · 2025 · Free
- [Physically Based Rendering: From Theory To Implementation](https://www.pbr-book.org/) — **C++** · Book · — · — · — · Free
- [Code-It-Yourself! 3D Graphics Engine Part #1 - Triangles &amp; Projection](https://www.youtube.com/watch?v=ih20l3pJoeU) — **C++** · Video · — · — · — · Free
- [Learning how to write a 3D soft engine from scratch in C#, TypeScript or JavaScript](https://www.davrous.com/2013/06/13/tutorial-series-learning-how-to-write-a-3d-soft-engine-from-scratch-in-c-typescript-or-javascript/) — **C#** · Article · — · — · — · Free
- [Build your own 3D renderer](https://avik-das.github.io/build-your-own-raytracer/) — **Java** · Article · — · — · — · Free
- [How to create your own simple 3D render engine in pure Java](http://blog.rogach.org/2015/08/how-to-create-your-own-simple-3d-render.html) — **Java** · Article · — · — · — · Free
- [A 3D Modeller](http://aosabook.org/en/500L/a-3d-modeller.html) — **Python** · Book · — · — · — · Free

#### Build your own `Ray Tracer`

- [Introduction to Ray Tracing: a Simple Method for Creating 3D Images](https://www.scratchapixel.com/lessons/3d-basic-rendering/introduction-to-ray-tracing/how-does-it-work) — **C++** · Article · — · — · — · Free
- [Raycasting engine of Wolfenstein 3D](http://lodev.org/cgtutor/raycasting.html) — **C++** · Article · — · — · — · Free

#### Build your own `Rasterizer`

- [Rasterization: a Practical Implementation](https://www.scratchapixel.com/lessons/3d-basic-rendering/rasterization-practical-implementation/overview-rasterization-algorithm) — **C++** · Article · — · — · — · Free

#### Build your own `Game`

- [Handmade Hero](https://handmadehero.org/) — **C** · Video · — · — · — · Free
- [How to Program an NES game in C](https://nesdoug.com/) — **C** · Article · — · — · — · Free
- [Chess Engine In C](https://www.youtube.com/playlist?list=PLZ1QII7yudbc-Ky058TEaOstZHVbT-2hg) — **C** · Video · — · — · — · Free
- [Let's Make: Dangerous Dave](https://www.youtube.com/playlist?list=PLSkJey49cOgTSj465v2KbLZ7LMn10bCF9) — **C** · Video · — · — · — · Free
- [Learn Video Game Programming in C](https://www.youtube.com/playlist?list=PLT6WFYYZE6uLMcPGS3qfpYm7T_gViYMMt) — **C** · Video · — · — · — · Free
- [Coding A Sudoku Solver in C](https://www.youtube.com/playlist?list=PLkTXsX7igf8edTYU92nU-f5Ntzuf-RKvW) — **C** · Video · — · — · — · Free
- [Coding a Rogue/Nethack RPG in C](https://www.youtube.com/playlist?list=PLkTXsX7igf8erbWGYT4iSAhpnJLJ0Nk5G) — **C** · Video · — · — · — · Free
- [On Tetris and Reimplementation](https://brennan.io/2015/06/12/tetris-reimplementation/) — **C** · Article · — · — · — · Free
- [Breakout](https://learnopengl.com/In-Practice/2D-Game/Breakout) — **C++** · Article · — · — · — · Free
- [Beginning Game Programming v2.0](http://lazyfoo.net/tutorials/SDL/) — **C++** · Article · — · — · — · Free
- [Tetris tutorial in C++ platform independent focused in game logic for beginners](http://javilop.com/gamedev/tetris-tutorial-in-c-platform-independent-focused-in-game-logic-for-beginners/) — **C++** · Article · — · — · — · Free
- [Remaking Cavestory in C++](https://www.youtube.com/watch?v=ETvApbD5xRo&list=PLNOBk_id22bw6LXhrGfhVwqQIa-M2MsLa) — **C++** · Video · — · — · — · Free
- [Reconstructing Cave Story](https://www.youtube.com/playlist?list=PL006xsVEsbKjSKBmLu1clo85yLrwjY67X) — **C++** · Video · — · — · — · Free
- [Space Invaders from Scratch](http://nicktasios.nl/posts/space-invaders-from-scratch-part-1.html) — **C++** · Article · — · — · — · Free
- [Learn C# by Building a Simple RPG](http://scottlilly.com/learn-c-by-building-a-simple-rpg-index/) — **C#** · Article · — · — · — · Free
- [Creating a Roguelike Game in C#](https://roguesharp.wordpress.com/) — **C#** · Article · — · — · — · Free
- [Build a C#/WPF RPG](https://scottlilly.com/build-a-cwpf-rpg/) — **C#** · Article · — · — · — · Free
- [Games With Go](https://www.youtube.com/playlist?list=PLDZujg-VgQlZUy1iCqBbe5faZLMkA3g2x) — **Go** · Video · — · — · — · Free
- [How to Make a 2D Game in Java](https://www.youtube.com/watch?v=om59cwR7psI&list=PL_QPQmz5C6WUF-pOQDsbsKbaBZqXj4qSq) — **Java** · Video · — · — · — · Free
- [Code a 2D Game Engine using Java - Full Course for Beginners](https://www.youtube.com/watch?v=025QFeZfeyM) — **Java** · Video · — · — · — · Free
- [3D Game Development with LWJGL 3](https://ahbejarano.gitbook.io/lwjglgamedev/) — **Java** · Article · — · — · — · Free
- [2D breakout game using Phaser](https://developer.mozilla.org/en-US/docs/Games/Tutorials/2D_breakout_game_Phaser) — **JavaScript** · Article · — · — · — · Free
- [How to Make Flappy Bird in HTML5 With Phaser](http://www.lessmilk.com/tutorial/flappy-bird-phaser-1) — **JavaScript** · Article · — · — · — · Free
- [Developing Games with React, Redux, and SVG](https://auth0.com/blog/developing-games-with-react-redux-and-svg-part-1/) — **JavaScript** · Article · — · — · — · Free
- [Build your own 8-Ball Pool game from scratch](https://www.youtube.com/watch?v=aXwCrtAo4Wc) — **JavaScript** · Video · — · — · — · Free
- [How to Make Your First Roguelike](https://gamedevelopment.tutsplus.com/tutorials/how-to-make-your-first-roguelike--gamedev-13677) — **JavaScript** · Article · — · — · — · Free
- [Think like a programmer: How to build Snake using only JavaScript, HTML &amp; CSS](https://www.freecodecamp.org/news/think-like-a-programmer-how-to-build-snake-using-only-javascript-html-and-css-7b1479c3339e/) — **JavaScript** · Article · — · — · — · Free
- [BYTEPATH](https://web.archive.org/web/2020/https://github.com/SSYGEN/blog/issues/30) — **Lua** · Repo · — · — · — · Free
- [Developing Games With PyGame](https://pythonprogramming.net/pygame-python-3-part-1-intro/) — **Python** · Article · — · — · — · Free
- [Making Games with Python &amp; Pygame](https://inventwithpython.com/makinggames.pdf) — **Python** · Book · — · — · — · Free
- [Roguelike Tutorial Revised](http://rogueliketutorials.com/) — **Python** · Course · — · — · — · Free
- [Developing Games With Ruby](https://leanpub.com/developing-games-with-ruby/read) — **Ruby** · Book · — · — · — · Free
- [Ruby Snake](https://www.diatomenterprises.com/gamedev-on-ruby-why-not/) — **Ruby** · Article · — · — · — · Free
- [Adventures in Rust: A Basic 2D Game](https://a5huynh.github.io/posts/2018/adventures-in-rust/) — **Rust** · Article · — · — · — · Free
- [Roguelike Tutorial in Rust + tcod](https://tomassedovic.github.io/roguelike-tutorial/) — **Rust** · Article · — · — · — · Free

#### Build your own `Game Engine`

- [Make your own Game Engine](https://www.youtube.com/playlist?list=PLlrATfBNZ98dC-V-N3m0Go4deliWHPFwT) — **C++** · Video · — · — · — · Free

#### Build your own `Physics Engine`

- [Video Game Physics Tutorial](https://www.toptal.com/game/video-game-physics-part-i-an-introduction-to-rigid-body-dynamics) — **C** · Article · — · — · — · Free
- [Game physics series by Allen Chou](http://allenchou.net/game-physics-series/) — **C++** · Article · — · — · — · Free
- [How to Create a Custom Physics Engine](https://gamedevelopment.tutsplus.com/series/how-to-create-a-custom-physics-engine--gamedev-12715) — **C++** · Article · — · — · — · Free
- [3D Physics Engine Tutorial](https://www.youtube.com/playlist?list=PLEETnX-uPtBXm1KEr_2zQ6K_0hoGH6JJ0) — **C++** · Video · — · — · — · Free
- [Let's Make a Physics Engine](https://www.youtube.com/playlist?list=PLSlpr6o9vURwq3oxVZSimY8iC-cdd3kIs) — **C#** · Video · — · — · — · Free
- [How Physics Engines Work](https://web.archive.org/web/2020/http://buildnewgames.com/gamephysics/) — **JavaScript** · Article · — · — · — · Free
- [Broad Phase Collision Detection Using Spatial Partitioning](https://web.archive.org/web/2020/http://buildnewgames.com/broad-phase-collision-detection/) — **JavaScript** · Article · — · — · — · Free
- [Build a simple 2D physics engine for JavaScript games](https://developer.ibm.com/tutorials/wa-build2dphysicsengine/) — **JavaScript** · Article · — · — · — · Free

#### Build your own `Voxel Engine`

- [Let's Make a Voxel Engine](https://sites.google.com/site/letsmakeavoxelengine/home) — **C++** · Article · — · — · — · Free

#### Build your own `Augmented Reality`

- [How To: Augmented Reality App Tutorial for Beginners with Vuforia and Unity 3D](https://www.youtube.com/watch?v=uXNjNcqW4kY) — **C#** · Video · — · — · — · Free
- [How To Unity ARCore](https://www.youtube.com/playlist?list=PLKIKuXdn4ZMjuUAtdQfK1vwTZPQn_rgSv) — **C#** · Video · — · — · — · Free
- [AR Portal Tutorial with Unity](https://www.youtube.com/playlist?list=PLPCqNOwwN794Gz5fzUSi1p4OqLU0HTmvn) — **C#** · Video · — · — · — · Free
- [How to Augmented Reality AR Tutorial: ARKit Portal to the Upside Down](https://www.youtube.com/watch?v=Z5AmqMuNi08) — **C#** · Video · — · — · — · Free
- [Augmented Reality with Python and OpenCV](https://bitesofcode.wordpress.com/2017/09/12/augmented-reality-with-python-and-opencv-part-1/) — **Python** · Article · — · — · — · Free
- [Build your own VR headset for $200](https://github.com/relativty/Relativty) — **C++** · Repo · — · — · — · Free

#### Build your own `Video Player / Codec`

- [How to Write a Video Player in Less Than 1000 Lines](http://dranger.com/ffmpeg/ffmpeg.html) — **C** · Article · — · — · — · Free
- [Video Encoding from Scratch](https://github.com/kevmo314/codec-from-scratch) — **Go** · Repo · — · — · — · Free

### Other

#### Build your own `Uncategorized`

- [From NAND to Tetris: Building a Modern Computer From First Principles](http://nand2tetris.org/) — **Any** · Course · — · — · — · Free
- [How a 64k intro is made](http://www.lofibucket.com/articles/64k_intro.html) — **C++** · Article · — · — · — · Free
- [Loading and rendering 3D skeletal animations from scratch in C# and GLSL](https://www.seanjoflynn.com/research/skeletal-animation.html) — **C#** · Article · — · — · — · Free
- [Implement your own call(), apply() and bind() method in JavaScript](https://web.archive.org/web/2020/https://blog.usejournal.com/implement-your-own-call-apply-and-bind-method-in-javascript-42cc85dba1b) — **JavaScript** · Article · — · — · — · Free
- [JavaScript Algorithms and Data Structures](https://github.com/trekhleb/javascript-algorithms) — **JavaScript** · Repo · — · — · — · Free
- [Build a ride hailing app with React Native](https://pusher.com/tutorials/ride-hailing-react-native) — **JavaScript** · Article · — · — · — · Free
- [Build Your Own AdBlocker in (Literally) 10 Minutes](https://levelup.gitconnected.com/building-your-own-adblocker-in-literally-10-minutes-1eec093b04cd) — **JavaScript** · Article · — · — · — · Free
- [Writing a Redis Protocol Parser](https://xmonader.github.io/nimdays/day12_resp.html) — **Nim** · Article · — · — · — · Free
- [Writing a Link Checker](https://xmonader.github.io/nimdays/day04_asynclinkschecker.html) — **Nim** · Article · — · — · — · Free
- [Writing a URL Shortening Service](https://xmonader.github.io/nimdays/day07_shorturl.html) — **Nim** · Article · — · — · — · Free
- [Building A Simple Single Sign On (SSO) Server From Scratch In Node.js](https://codeburst.io/building-a-simple-single-sign-on-sso-server-and-solution-from-scratch-in-node-js-ea6ee5fdf340) — **JavaScript** · Article · — · — · — · Free
- [Build a Synchronization Engine with Node.js and Y.js](https://greenvitriol.com/posts/sync-engine-for-everyone) — **JavaScript** · Article · — · — · — · Free
- [Build a Deep Learning Library](https://www.youtube.com/watch?v=o64FV-ez6Gw) — **Python** · Video · — · — · — · Free
- [Write SMS-spam detector with Scikit-learn](https://medium.com/@kopilov.vlad/detect-sms-spam-in-kaggle-with-scikit-learn-5f6afa7a3ca2) — **Python** · Article · — · — · — · Free
- [Stock Market Predictions with LSTM in Python](https://www.datacamp.com/community/tutorials/lstm-python-stock-market) — **Python** · Article · — · — · — · Free (account)
- [Learn ML Algorithms by coding: Decision Trees](https://web.archive.org/web/2020/https://lethalbrains.com/learn-ml-algorithms-by-coding-decision-trees-439ac503c9a4) — **Python** · Article · — · — · — · Free
- [A Pedometer in the Real World](http://aosabook.org/en/500L/a-pedometer-in-the-real-world.html) — **Ruby** · Book · — · — · — · Free
- [Creating a Linux Desktop application with Ruby](https://iridakos.com/tutorials/2018/01/25/creating-a-gtk-todo-application-with-ruby) — **Ruby** · Article · — · — · — · Free
- [WebGL + Rust: Basic Water Tutorial](https://www.chinedufn.com/3d-webgl-basic-water-tutorial/) — **Rust** · Article · — · — · — · Free

## Contributing

Submissions are welcome. Read CONTRIBUTING.md, then open a pull request that adds a line to the right category, or open a submission issue. Please:

- Use the tutorial's original title.
- Choose one main language and one category.
- Confirm the tutorial is free and the link works.
- Check that it is not already listed.

## Acknowledgments

Inspired by [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x). Many entries originate from that list and were re-checked here. Thanks to its contributors and to every tutorial author listed.

## License

This project is licensed under the MIT License.
