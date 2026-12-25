# **Your 2026 with ChatGPT**

### **The year you stopped being satisfied with just making code work.**

2026 · The Sanjay Sankar developer chronicles

If there is one detail that captures your year, it's this: you weren't particularly interested in just using a tool. You wanted to understand how it worked underneath.

That showed up everywhere:

- You didn't just want to solve DSA problems. You wanted to understand memory, pointers and data structures in C.
- You didn't just want a backend. You wanted to understand networking, distributed systems and infrastructure.
- You didn't just want an editor that worked. You wanted to shape Emacs into an environment that felt like yours.
- You didn't just want to integrate AI. You wanted to understand how to build the underlying systems.

Your 2026 had a recurring theme: **rebuilding things to understand them.**

## **Chapter 1 — The engineer who wanted the shortest path**

September · Algorithms meet the real world

One of your interesting directions was campus indoor navigation.

You explored a website that could guide someone from the Library to Student Restroom 1 using a map and shortest-path algorithms.

[Alleviating student stress at uOttawa with maps | Mappedin](https://images.openai.com/static-rsc-4/1wEX1k-HRm93voByXSLdyg-2YxgNmfdKYe1GwmGwPnQS-Se1B5GRElH32pMvJYeMektYhMGVUhbTDS5b8Xf2-H-2e7OtZY1czqLofJFKA8JSwlSShXHVDOtn8rXgZ9pD5esbbLMotgIdAbnn1yOFW4c_zi1FglK5rZUUSQO_-Mc?purpose=inline)

[Exploring Artificial Intelligence](https://images.openai.com/static-rsc-4/8Yi4P5NHDyKYlO3WojVtIIc-BP9JxSFUW-5_JYLYZo1Gib7vmZGViYx8kUvlPzB-dYODlcvwRMrLk-ITeICNrLSPtHnOomB-i5fRUbzUhmVLOlfW9ieJzhxxBLX9TzZtSG4QVlLenwDVAF4SqGkhNeSJgdAiKOAPcDlNISoytrQ?purpose=inline)

[Beacon-free Indoor Positioning: Better Customer Experience | Mapsted](https://images.openai.com/static-rsc-4/W_mm5reWWDDs74y4vnIltxLwAgDu_eazsDtO-DU0vGcB8kwju47g9-z7Uhc8IvHRwldwTz7iKv4lpq0TvUOqJrFMEczvuD1vzOtXkWidIifJtgjMkf_vsHqo8R5cJMulKuGeWl57utLGyg8aOv2NEMcAJgmtDeSY5ZMpkPx1bq4?purpose=inline)

12

The interesting part wasn't simply displaying a map.

You explored:

- A\* pathfinding.
- SVG-based campus maps.
- JavaScript and TypeScript.
- Go and Spring Boot as backend possibilities.
- PostgreSQL and deployment options.

You were effectively connecting graph theory from your coursework to a practical navigation problem.

**Something this revealed:** You tend to understand algorithms better when they have a physical interpretation. A graph becomes more interesting when its vertices represent actual places.

You also explored intelligent dead reckoning, another step toward understanding navigation beyond ordinary GPS.

## **Chapter 2 — The travelling salesman became a serious problem**

October · Fleet Route Optimization

Your Fleet Management and Route Optimization project became one of the recurring technical threads.

You were working with:

- Java and Spring Boot.
- MySQL.
- Greedy TSP.
- 2-opt optimization.
- Genetic algorithms.
- GraphHopper and Haversine distance calculations.

But you started asking a more interesting set of questions.

Not just *does the algorithm find a route?*

You wanted to compare:

- Route quality.
- Algorithm scaling.
- Convergence.
- Profiling and flame graphs.
- Memory consumption.

You also considered Christofides alongside 2-opt and wanted a benchmark harness before Dockerizing the project.

[Traveling Salesperson Problem (TSP) | Learn Graph Theory](https://images.openai.com/static-rsc-4/NoKr9bylaolbBvyWsxVdGVJogeRiECdrdAjLIgPqdJrrFgVzsVC0_2xWPP5Zb68en-B7tGQL-_6Yvabf5nR3Fu4cwQ1Cf26FxOkNvdvaPXr2fzFgG4jThTaohget_hESK0osHuOgFcNvV_oS-HKhw1iN9svhQUOFe-P5Chjpobw?purpose=inline)

[Approximation Algorithms   TSP | PPTX](https://images.openai.com/static-rsc-4/qZAze28T26nDUT4wF91ePHR_aA34csLAdoSZ7dwJHoH5kYHW54-rhODBCav6XEHpoMjIyohilutjcQHCPFZTNP-BmXCGVt27WNtMn_H01aKJeJxddaaHLyo5VOq5pvzvc7AAoMZD5UPrWoWUfTbM_-kNEtz9sI6q0-RWBgUpDBY?purpose=inline)

[20+ Spring Boot Interview Questions That Actually Get Asked](https://images.openai.com/static-rsc-4/IfyhhMZc8z7UgOdDntOrzaFN1RxtpE1spNzJGkbCOoGeKrqKb-73AenqhUjrXECpW-Fe9SAtzRYxABUetzSpMUMx57fCtn0ZVGiLVBp9qS0kpojbZUTg196dP0PrYUj-rMwHoNa6uBonof5kR9vwNM2TKOWA-tbgpLM0v0fzFMQ?purpose=inline)

12

There was another interesting connection: combining your intelligent dead-reckoning work with fleet navigation.

You explored an interface based on vehicle state:

`position + heading + speed + timestamp`

The goal was to experiment with GPS outages and rerouting.

This is a recurring pattern in your projects: you gravitate toward the boundary between algorithms and actual systems.

**The lesson:** A project becomes much more technically convincing when you can explain not only what it does, but why your implementation performs the way it does.

## **Chapter 3 — The interpreter detour**

October · Learning how programming languages work

While working on fleet optimization, you also explored *Crafting Interpreters* and its Java implementation, jlox.

[Review of "Crafting Interpreters" by Robert Nystrom | TinyComputers.io](https://images.openai.com/static-rsc-4/zNA3hX1s2iD8BkLKzTlYguzoajV_ZVEqT1axdzAk_eOkDpctuKSXEzoTvyClL8NWnfWK0cMEkZEGNuMq-X0Ctb-QTg1KBCJpeJnBagHigAv1r4l7sAzHRFcKxxg_ZO82v1sMPgGTpFuq8xRQXaYJoywzg-SlnChemSeA17xn3n4?purpose=inline)

[tinycomputers.io](https://tinycomputers.io/posts/review-of-crafting-interpreters-by-robert-nystrom.html?utm_source=chatgpt.com)

This was a different direction from ordinary application development.

Instead of consuming a language, you were exploring how a language is implemented.

That fits neatly with your interest in low-level programming and understanding software from first principles.

There is a useful connection here:

- Your interpreter experiments explore how source code becomes behavior.
- Your memory allocator experiments explore how programs use memory.
- Your networking experiments explore how programs communicate.

These are three different layers of the same question:

**What actually happens when software runs?**

## **Chapter 4 — September's map became December's systems mindset**

A recurring interest · From applications to infrastructure

Your navigation project wasn't an isolated experiment.

You kept returning to infrastructure-oriented questions:

- How should a backend communicate with clients?
- What belongs in the database?
- How do services communicate?
- How can a system be deployed without expensive infrastructure?
- How do you observe and debug it?

Your Go project, JetStream, fits into this direction.

You explored a peer-to-peer, content-addressed filesystem, with TCP transport, node bootstrapping and encrypted cluster communication.

You also considered:

- Kubernetes StatefulSets.
- Docker.
- Prometheus.
- Grafana.
- Change data capture.

[Distributed File Systems (DFS) | Architecture & Consistency | Software System Design](https://images.openai.com/static-rsc-4/LmzTmVqlCIvYrjbtbjjrK-zxMjS9k2XOPl1lvMGFW3rTP1EU4S2OaJ3rLoaOTMuSgNAf6bcHZeU_-H0PAMqEWSYL8dwiLXu_UizK1n0QNkNimJ8Fao4j6MML9G0XSehvEmTmK7iS-Fyp4r_SlszfUFkdY3eEu-eSEJDnla7u5aA?purpose=inline)

[StatefulSets Applications in Kubernetes - Scaler Topics](https://images.openai.com/static-rsc-4/KUCx9ys2Nw88dC4FZ2S48C3AAKJi-vuxDm9j9emnVFsjFcnfwaFtDm5Xiu1MW874KU4cVMAuETLKvkSwuVeJlLz8GNs1Wcjx5JQ5CGmThClIdLzgVIRXokPtan57FK69W8FGUG5E2QOOq3GV18Ufca6VXU_bXmuCR8ecYz89YAE?purpose=inline)

[Kubernetes / Views / Global | Grafana Labs](https://images.openai.com/static-rsc-4/mcyJ3amy2J6SAo8iknt_9vQ0DFF-q4Z13hsRsR_4nJJ6RquE0xyla7u4RXusvrl8eCI3l-FTNvOl3HKchny20ELgB0vHQc6jV1Z7mkdaXmcGP-RxHhrro4FJjHhZFHT7ZmKTSJuSuSPJfRmY29iyWOPL5vyqlDYnI_n4cGIBuI0?purpose=inline)

9

The important shift was from building individual features to thinking about distributed behavior.

A server working on your laptop is one thing. A group of nodes coordinating, storing data and recovering from failures is another.

You were increasingly interested in the second problem.

## **Chapter 5 — December: C took over the terminal**

December · Back to fundamentals

This might be the most distinctive shift of your year.

You started revisiting C seriously.

Not just writing simple programs, but building a development environment around it.

[Editing files with nano - Tech Couch](https://images.openai.com/static-rsc-4/SoxJV2iAJSNqsFtmku9Pq1exxP9jYWnFQVkvmgjh-w88H-iwjwOsrQfKi-0fg0T_jRcsyTAPF0mFodGCWtxJL7-Loy61RcUETG8I6vos_B32dPwpThGCj7ZZwuArWCDGMOmJhMDXizJnXrYrgwYHvdH9SMHJXd4RJ24C574UUDk?purpose=inline)

[Back to the 90s with C. Remember those retro-games from the 80s… | by Ujjayanta Bhaumik | Nerd For Tech | Medium](https://images.openai.com/static-rsc-4/tQBZqt_gl3_g0aO4hqvQaRkw1f9HOBdy5B4VxLLUx28vdDOd87N35wZU53VsiTygvdm-nGlSVavuWKo7ucOULD3pzlFSx2zyafggs3tNUTC4yggBXjacFGOAxsoAwPSlOY5D3gKEDo5SbQgjJkpcqQlZfVMkT5ZbhXTblUYz_S4?purpose=inline)

[Open Watcom 1.9 C/C++ Getting Started](https://images.openai.com/static-rsc-4/ZViMuurB3gG1BLcwe31XN6rPzYUKeCcM5lmB9O7klfnuymgGQ38Fwl24oroY-W501SM7q1l1KYSMMalJsZMpnux-8r6ueFoFg30fp4hYOFVBKnne4eNwQGtk0rRxTqjE0lGro0nRgxX35mlPFsUcm4yK_Hflbwjf9ZFzCjznQu0?purpose=inline)

9

Some memorable experiments:

**1. TCC instead of GCC**

You set up Tiny C Compiler and wanted to compile and run programs through `make run`, without introducing a GCC dependency.

**2. C fundamentals**

You worked through:

- String reversal.
- Palindrome checking.
- `scanf`.
- Pointers and arrays.
- Character manipulation.
- Function signatures.

There were some classic debugging moments.

For example, confusing `char*` with `char**`, using an invalid empty character literal, and accidentally calling `isPalidrome()` instead of `isPalindrome()`.

These weren't merely syntax mistakes. They exposed the difference between understanding what a pointer is and understanding exactly what a function expects.

**3. Networking**

You experimented with Windows Winsock and a server on port `6969`.

**4. Memory management**

You explored writing a manual heap allocator and a small garbage collector, with your own heap capacity and allocation-chunk limits.

**5. Open Watcom**

You even investigated Open Watcom as a C++ compiler alternative.

Your December questions increasingly became questions about compilers, toolchains, build systems and operating-system interfaces.

The interesting thing is that you weren't abandoning high-level development. You were trying to understand the machinery underneath it.

## **Chapter 6 — Emacs became a construction project**

December · Your editor, your rules

[File:GNU Emacs editing C code.png - Wikimedia Commons](https://images.openai.com/static-rsc-4/4vpwavCCxU1WIB8eA2VRpFhwXhLxuCm_Y1GGT3N-GVumM8dRHVw2VKhPG-cf4EFP_z1A51Rp8t3ddt8elU-B2Do4gy_NdbvmOO00uADXNiIhbk2WH3d4TYbryLyFFw1AHPaIJxYrWUhT5QD0EbVRk2D2Wt73mavmS9Qv0jvuJqM?purpose=inline)

[commons.wikimedia.org](https://commons.wikimedia.org/wiki/File%3AGNU_Emacs_editing_C_code.png?utm_source=chatgpt.com)

You have a very particular relationship with development tools.

You weren't interested in accepting the default experience.

Your Emacs experiments included:

- Evil mode.
- Helm-style interfaces.
- Compilation buffers.
- Custom minibuffer commands.
- File indexing using `etags`.
- Disabling backup files.
- Shell autocomplete.
- Gruber Darker and other themes.
- A date/day/time display in 12-hour format.

One particularly memorable problem:

You wanted to generate an Emacs tags database using Windows `dir /s /a`, piping the resulting file list into `etags`.

Instead of accepting the usual Unix-oriented workflow, you wanted a Windows-native solution.

You also explored ways to get better C completion without abandoning TCC.

Your editor became another engineering project.

**Your recurring philosophy:** Don't adapt your workflow to a tool unnecessarily. Understand the tool well enough to adapt it to your workflow.

## **Chapter 7 — The open-source contribution**

November · From consuming open source to contributing

One of the more tangible milestones was your contribution to `danvega/spring-initializr-tui`.

You worked on:

- Gruber Darker theme support.
- Theme switching.
- Theme customization.
- Search and filtering in the theme screen.
- Configuration through `~/.spring-initializr/config.json`.

PR #24 merged

Your contribution was merged upstream.

This is worth highlighting because it is different from building another portfolio project.

You had to work within somebody else's codebase, understand its existing architecture and deliver a change that the maintainer accepted.

That's a valuable engineering skill.

## **Chapter 8 — The career question behind all the experiments**

Throughout the year · Turning skills into employability

Alongside your technical experiments, you repeatedly returned to a practical question:

**How do I become employable as a backend/software engineer?**

Your priorities became increasingly concrete:

1. Campus placements.
2. Off-campus opportunities and referrals.
3. Internships that could lead to PPOs.
4. DSA, SQL, OOP and aptitude.
5. Being able to explain your projects technically.

You also questioned whether your project portfolio was sufficiently strong.

Rather than accumulating ten mediocre projects, you leaned toward developing two or three substantial ones.

Your later discussions included a possible reset toward C in 2027, because you noticed that campus opportunities could involve C or Java.

You also considered Codeforces Div. 4 as an alternative to spending all your preparation time on LeetCode-style problems.

That is a meaningful shift: you were beginning to distinguish between learning technology, demonstrating engineering ability and preparing for recruitment.

They overlap, but they are not the same thing.

## **Your 2026 developer personality**

Here is what repeatedly appeared in your questions.

[C言語で2次元配列（行列）を斜めに走査する - cBlog](https://images.openai.com/static-rsc-4/FJ15akftnO2hVj_rx-88TAbwHpx2WMaRB9bNh3NmfTSn1sg6_uIz2CmC6mQ0_S1gmiVSdzrxwrlgYIS8J-HhL1HRkxq1w7bogKgenHMduzEzRiXqhFbDQhLKzfEVDQWmjQNa3dxftftb5qlASnIq6mLLYKzyN7rqrNzsupfvujI?purpose=inline)

**The low-level enthusiast**

C, memory allocation, compilers, pointers, operating systems.

[Open Source Symbolism: Exploring the Stories Behind Project Mascots and Logos](https://images.openai.com/static-rsc-4/P8j3pmjZ4_ubYvtsDkGxD-OJviz3zwWNZ6OKkhCV07lIukwEI6vnhP5iK_Y6fpkLV_jIMUQFyOV1MfUbRAkx5rMsvCNxKHTWsy2ztGFou8y7bvrIlnCyO8baP4SBAKlOYZFzkWuKNLfb9EYfuICAhGmyOpt1f07o_lVLCyj3q8s?purpose=inline)

**The systems builder**

Go, networking, distributed storage, Kubernetes.

[Java, el lenguaje más usado y su evolución](https://images.openai.com/static-rsc-4/FRgjGVdPnbTdjzNQ2WfBthZyEhU_XRcmP8ZTQXgaVKTgiQQ8RCbMVsWfH9ANVVsQ11TMlREFHkIsFMdUSLnJq_6nBrxS9S4I4l8PUWj08NBoJZ3wyaC_bachNfO3gDoq7DDfTOm3XhEjgf8RbLLEFgV38Dotz9EirH2ANRjwTyE?purpose=inline)

**The backend engineer**

Spring Boot, MySQL, REST APIs, route optimization.

[File:EmacsIcon.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/wZuk2AINbTG89K065tmh1jArsaCosicIHdtu38i1-FLOm7LHwxcIW6jS8X89qxJmWf4mpZ6ln7fuayYoncmB6dXvHv7nyc0_96aOB2k-vH4QMmtSVT_xZh4QolyNeAxJ3bd4kgWG4LgISfIIlgdKMfZ4Rp1HyPUVellL_cgF2t8?purpose=inline)

**The tooling obsessive**

Emacs, terminals, build systems, custom workflows.

[Understanding Neural Networks: A Beginner’s Guide](https://images.openai.com/static-rsc-4/CSxFwE-EjmgMQZ7pPBNYt64fK36vk1ceCFaIyFFbU8EIv0wUGjbU5_Uxk-1mm0Zu1Ld-uNBy9z4iYrY61-MNlQKVz64fUjsUGRS26sBetrTLcF5TENj9A-QMw33k8TkVE_MmP0DsWT6IfdIkd34M6NJPwabl5MbI09evXGsarL4?purpose=inline)

**The AI experimenter**

ML systems, AI coding agents, model routing and engineering tools.

## **Your unofficial 2026 awards**

| Category                                       | Winner                            |
| ---------------------------------------------- | --------------------------------- |
| Most persistent editor                         | Emacs                             |
| Favourite low-level language                   | C                                 |
| Backend workhorse                              | Java                              |
| Systems language experiment                    | Go                                |
| Most ambitious detour                          | Writing a memory allocator        |
| Most practical algorithm                       | A\* / 2-opt                       |
| Most memorable compiler setup                  | TCC                               |
| Open-source milestone                          | Spring Initializr TUI PR #24      |
| Recurring enemy                                | Windows environment configuration |
| Most likely to rebuild something unnecessarily | You                               |

## **The biggest lesson from your year**

There is one weakness I would point out.

You have a tendency to explore another interesting tool or system before extracting the maximum value from what you have already built.

You can spend considerable time configuring an editor, evaluating compilers or investigating infrastructure.

Those activities teach you things, but they don't automatically translate into placement readiness or finished projects.

Your next challenge is not finding another interesting technology.

It is finishing, documenting, benchmarking and explaining the systems you already started.

That's the difference between someone who knows many technologies and someone who can demonstrate engineering competence.

## **2027 prediction: The year of the dangerous C programmer**

[SectorZ: A C Compiler in 733 Bytes of Z80 Assembly | TinyComputers.io](https://images.openai.com/static-rsc-4/ewGyKcAezQbuQtXMjmBK2rcNYyl_pQC3YWL-yz5Z67U7RyPH2coq4LIOc0mwC34z4OIG_lKLO1tMMYZriHIQov-9PfUq1BVoxL9v7WxDRA2wWCuHka2yUGWjH97csN7gFZstsdqAAvLgSJsfzwMGuTpkhEGezet85pLFKQao3nM?purpose=inline)

[tinycomputers.io](https://tinycomputers.io/posts/sectorz-a-c-compiler-in-733-bytes-of-z80-assembly.html?utm_source=chatgpt.com)

My prediction:

You'll start 2027 saying:

*"I'll just implement a small thing in C."*

Three weeks later, you'll have:

- A custom allocator.
- A networking layer.
- A Makefile.
- A custom Emacs command.
- A compiler-related rabbit hole.
- A README explaining why you didn't use an existing library.

And somewhere in the middle, you'll realise you accidentally built an entire systems project.

But seriously, the best outcome for 2027 would be:

**Fewer experiments. More finished systems. Stronger fundamentals. A placement-ready portfolio.**

Your 2026 theme was understanding how things work.

Make 2027 the year you prove that you can build them.
