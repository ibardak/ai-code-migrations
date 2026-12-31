# AI code migrations and rewrites: public cases

This is a list of public cases where LLM pipelines or coding agents migrated or rewrote a real codebase. Each case comes with its primary source and the type of evidence behind it.

## How to read it

- Most numbers are self-reported, with no outside check.
- Several companies sell the tool they used (see `vendor_interest` in the CSV).
- Speed-ups compare with the team's own estimate of the manual effort, not with a measured control.
- Tests passing is not the same as production behaviour matching.
- Automation rates count different things (files, tests, pull requests, character edits), so do not rank them against each other.
- Uber is a negative case: the AI approach was dropped. Datadog's work was AI-assisted, not run by agents.
- Sizes are in each source's own unit. A date is the date of publication.

Stories that a tool seller tells about its customers or itself are kept apart in [vendor-stories.csv](vendor-stories.csv).

## Cases

| Date | Organisation | From and to | Size | Time | Cost | Outcome | Evidence | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2024-05-22 | Slack | Enzyme tests to React Testing Library | more than 15,000 test cases | not final (migration still running) | not stated | Partly done at publication; developers finished every file | engineering blog self-report | [link](https://slack.engineering/balancing-old-tricks-with-new-feats-ai-powered-conversion-from-enzyme-to-react-testing-library-at-slack/) |
| 2024-08-01 | Amazon | Java 8 or 11 to Java 17 | "tens of thousands" of production applications | under 6 months | not stated (reported $260M a year infrastructure saving, not project cost) | Shipped to production | vendor about its own tool | [link](https://aws.amazon.com/blogs/devops/amazon-q-developer-just-reached-a-260-million-dollar-milestone/) |
| 2025-01-12 | Google (Core) | JUnit3 to JUnit4; Joda-Time to java.time | 5,359 files, more than 149,000 lines (JUnit) | 3 months (JUnit) | not stated | JUnit changes committed; Joda-Time migration ongoing | preprint (no peer review stated), self-report | [link](https://arxiv.org/abs/2501.06972) |
| 2025-02-20 | Zalando | in-house UI component library to another in-house UI component library | 15 B2B apps, about 10 component groups | 30 to 200 seconds per file | under $40 per repository | Partly: complex cases, tests and missing features needed manual work; number of apps shipped not stated | engineering blog self-report | [link](https://engineering.zalando.com/posts/2025/02/llm-migration-ui-component-libraries.html) |
| 2025-03-13 | Airbnb | Enzyme tests to React Testing Library | about 3,500 test files | 6 weeks | not stated | Shipped; migration finished | engineering blog self-report | [link](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/) |
| 2025-04-13 | Google (Ads) | 32-bit IDs to 64-bit IDs | 39 IDs, 595 code changes, 93,574 character edits | over 12 months, 3 developers | not stated | Shipped; 2 of 39 IDs needed slow manual rollouts | peer-reviewed paper (FSE 2025), self-report | [link](https://arxiv.org/abs/2504.09691) |
| 2025-07-10 | Salesforce | xUnit tests to Jest | 57,000 unit tests | 9 months | not stated | Shipped; two-month run of both frameworks | vendor about its own tool | [link](https://engineering.salesforce.com/need-for-ai-speed-how-agentforce-migrated-57000-tests-from-xunit-to-jest-8x-faster/) |
| 2025-11-06 | Spotify | Java value types, older Scio, Backstage frontend and config; data pipelines to Java records, newer Scio, new Backstage frontend; migrated pipelines | more than 1,500 merged pull requests; about 50 migrations (posts from November 2025 to June 2026) | about 3 days for one recent Java migration (size not stated) | not stated | Merged pull requests; Scio dataset migrations abandoned for the agent | vendor about its own tool | [link](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1) |
| 2025-12-01 | Salesforce (Own Archive) | Apex managed package to Java in Salesforce Core | 275 Apex classes, 3,537 files | 4 months | not stated | Shipped as a native product | engineering blog self-report | [link](https://engineering.salesforce.com/how-ai-driven-refactoring-cut-a-2-year-legacy-code-migration-to-4-months/) |
| 2025-12-15 | Simon Willison | JustHTML in Python to JavaScript | 9,000 lines of JavaScript, 43 commits | about 4 hours | $29.41 at API prices (paid by a $20 a month plan) | Done; passes 9,200 html5lib-tests; repository private at time of post | maintainer blog | [link](https://simonwillison.net/2025/Dec/15/porting-justhtml/) |
| 2026-01-14 | Cursor | Solid to React | +266K / -193K edits to its own codebase | more than 3 weeks | not stated | Not merged at time of post ("still needs careful review") | vendor about its own tool | [link](https://cursor.com/blog/scaling-agents) |
| 2026-01-25 | Christopher Chedeau (Pokemon Showdown engine) | TypeScript to Rust | about 100,000 lines of Rust, 5,000 commits | 4 weeks | not stated | Done (hobby project); 80 of 2.4 million seeds (0.003%) still diverge | maintainer blog | [link](https://blog.vjeux.com/2026/analysis/porting-100k-lines-from-typescript-to-rust-using-claude-code-in-a-month.html) |
| 2026-02-23 | Ladybird | LibJS front end in C++ to Rust | about 25,000 lines of Rust | about 2 weeks | not stated | Shipped, on by default; 0 regressions in test262 and Ladybird tests | maintainer blog | [link](https://ladybird.org/posts/adopting-rust/) |
| 2026-03-28 | Google | TensorFlow models to JAX | 2 production models measured; 38 models in the test set | about 2 to 5 hours per production model | not stated | Partly; paper notes models not yet deployed | vendor about its own tool | [link](https://arxiv.org/abs/2603.27296) |
| 2026-04-06 | Block | Base Web to Fluent UI | 11,000 tracked files; more than 80 targets | late 2024 to after February 2026 | not stated | Shipped; a few targets reverted and redone by hand | engineering blog self-report | [link](https://engineering.block.xyz/blog/from-base-web-to-fluent-ui-without-a-flag-day) |
| 2026-04-07 | Uber | JUnit 4 to JUnit 5 | more than 75,000 test classes, more than 1.25 million lines | 4 months | not stated | Shipped with OpenRewrite; the AI approach was "unsuccessful" | engineering blog self-report | [link](https://www.uber.com/blog/junit-migration/) |
| 2026-04-13 | PagerDuty (Rundeck) | Grails 6, Spring Boot 2.7, Java 11 to Grails 7, Spring Boot 3.x, Java 17 (javax to jakarta) | more than 400 files (jakarta); 5,100 tests | 9 days | $200 in AI tools | Shipped in Rundeck 6.0.0 (29 June 2026) | engineering blog self-report | [link](https://www.pagerduty.com/eng/how-ai-tools-accelerated-six-month-framework-migration-to-nine-days/) |
| 2026-04-15 | Atlassian | styled-components to Compiled CSS-in-JS | 262 components, 189 files | 3 days | not stated | Pull requests generated; visual tests found 3 differences; merge status of all not stated | vendor about its own tool | [link](https://www.atlassian.com/blog/development/rovo-dev-frontend-platform-engineering) |
| 2026-06-10 | mbacarella (OCaml community) | OCaml runtime in C to Rust | about 40,000 lines; 71 C files | about 7 days | "normal person token budget" | Not merged (upstream AI policy); passes the upstream compiler test suite | maintainer blog | [link](https://discuss.ocaml.org/t/a-line-by-line-translation-of-the-ocaml-runtime-from-c-to-rust/18247) |
| 2026-06-23 | Datadog | FoundationDB to PostgreSQL and DuckDB | not stated | about 3 months | not stated | Shipped "without incident" | engineering blog self-report | [link](https://www.datadoghq.com/blog/engineering/ai-assisted-storage-migration/) |
| 2026-07 | Wix | recurring fleet migrations (platform) to recurring fleet migrations (platform) | about 50 migrations and 6,000 repositories a year | 60% of migrations fully merged within 2 weeks | not stated | Running | engineering blog self-report | [link](https://www.wix.engineering/post/how-wix-saved-650-developer-days-in-one-quarter-by-automating-code-migrations) |
| 2026-07-08 | Bun | Zig to Rust | 535,496 lines of Zig; about 780,000 lines of Rust | 11 days | about $165,000 at API prices | Shipped in Bun v1.4.0 (20 August 2026); 19 known regressions fixed | maintainer blog | [link](https://bun.com/blog/bun-in-rust) |
| 2026-07-22 | Brex | Micronaut 3 to Micronaut 4 (Kotlin) | 180 microservices | 1 month, 1 engineer | about 90% lower cost per service | Ongoing; a few pull requests caused subtle runtime bugs in production | engineering blog self-report | [link](https://www.brex.com/journal/agent-automations-for-big-migrations) |
| 2026-08-07 | Asana | Enzyme tests to React Testing Library | not stated | 2 calendar weeks | about $11K model usage and $1K infrastructure | Shipped; Enzyme removed entirely | engineering blog self-report | [link](https://asana.com/inside-asana/migrating-off-enzyme-2-weeks) |
| 2026-09-10 | Shopify | Shop app in React Native to Swift and Kotlin | not stated | 12 weeks, 6 core engineers | not stated | Shipped to app stores | engineering blog self-report | [link](https://shopify.engineering/shop-app-migration) |
| 2026-09-16 | GitHub | Copilot runtime in TypeScript to Rust | about 430,000 lines of TypeScript (author estimate); 832,378 lines of Rust plus 468,689 lines of tests | about 14.5 weeks, mainly 1 developer | about $120,000 (136.3 billion tokens) | Shipped; dozens of port regressions found and fixed | vendor about its own tool | [link](https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/) |
| 2026-11-25 | Anthropic | Messages API core path in Python to Rust | not stated | first version about 1 week; April to September 2026 | not stated | Shipped (public traffic September 2026) | vendor about its own tool | [link](https://www.anthropic.com/engineering/migrating-api-to-rust) |

## Benchmarks

The benchmarks measure different things. Do not put their rates on one ranked chart.

| Benchmark | Date | Venue | Vendor affiliated | Task | Size | Headline result | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RustRepoTrans | 2024-11 | arXiv | no: university authors | Function-level translation into Rust with repository context | 375 tasks | DeepSeek-R1 51.5%, 62.1% after one debugging round | [link](https://arxiv.org/abs/2411.13990) |
| RepoTransBench | 2024-12 | arXiv | yes: Huawei Cloud | Repository translation, 13 language pairs | 1,897 samples, 2,394 lines on average | Agent 32.8% (Claude or GPT-4.1); single-shot about 0% | [link](https://arxiv.org/abs/2412.17744) |
| RefactorBench | 2025-03 | arXiv; ICLR 2025 | yes: Microsoft | Multi-file refactoring (not migration) | 100 tasks, 9 repositories | Agents 22% against 87% for a human | [link](https://arxiv.org/abs/2503.07832) |
| CRUST-bench | 2025-04 | arXiv; COLM 2025 | no: university authors | C to safe Rust | 100 repositories, 958 lines on average | One shot 13 to 22%; with 3 repair rounds 32 to 48% (o3 48%) | [link](https://arxiv.org/abs/2504.15254) |
| MigrationBench | 2025-05 | arXiv; KDD 2026 | yes: Amazon | Java 8 to 17 | 5,102 repositories; 300 selected | Claude 4.5 Sonnet 71.67% minimal and 53.33% maximal (pass@1); OpenRewrite 16.33% and 2.00% | [link](https://arxiv.org/abs/2505.09569) |
| FreshBrew | 2025-10 | arXiv; ICSE 2026 | yes: Google and Salesforce among authors | Java 8 to 17 and 21 | 228 repositories | Gemini 2.5 Flash 52.3% (JDK 17), GPT-4.1 47.1%; OpenRewrite 7.0% | [link](https://arxiv.org/abs/2510.04852) |
| TimeMachine-bench | 2026-01 | arXiv; EACL 2026 | not checked | Repair Python repositories broken by dependency updates | 1,145 repositories; 100 verified | Claude Sonnet 4 99.0% (78.0% edit precision); spurious solutions possible where test coverage is low | [link](https://arxiv.org/abs/2601.22597) |
| RepoMod-Bench | 2026-02-26 | arXiv | yes: Modelcode AI | Cross-language modernisation | 21 repositories, 1.6 million lines, 11,616 hidden tests | Claude Code with Opus 4.5 48.2%; from 91.3% under 10K lines to 15.3% above 50K | [link](https://arxiv.org/abs/2602.22518) |
| ScarfBench | 2026-05 | arXiv | yes: IBM | Spring, Jakarta EE and Quarkus, all directions | 102 application variants, about 151K lines of Java, 204 tasks | Best 15.3% test pass (focused layer), 12.2% whole application; 1 of 204 fully equivalent | [link](https://arxiv.org/abs/2605.06754) |
| T2J-Bench | 2026-05 | arXiv | yes: Google | PyTorch to JAX | 63 tasks | Best 0.676 against an oracle score of 0.980 | [link](https://arxiv.org/abs/2605.29054) |
| RepoRescue | 2026-07-01 | arXiv | not checked | Revive repositories broken by newer runtimes | 193 Python and 122 Java repositories | Python 36.8 to 51.8%; Claude Code systems 19.7 to 24.4% once test edits are removed | [link](https://arxiv.org/abs/2607.01213) |
| DepBench | 2026-08 | arXiv | yes: Microsoft | Breaking dependency upgrades | 203 tasks, 5 ecosystems | Copilot CLI with GPT-5.5 solves 100 of 203 (49.3%); 65 solved by none | [link](https://arxiv.org/abs/2608.30300) |
| SWE Refactor Bench | 2026-08-24 | arXiv | not checked | Whole-repository stack migrations | 20 tasks, 867,062 lines; 520 runs with 8 models | 28 of 520 runs (5.4%) pass all; best claude-opus-5 47.0 of 100 at $74.9 per task; 13 of 20 tasks unsolved | [link](https://arxiv.org/abs/2608.23564) |
| XStack | 2026-11-05 | arXiv | not checked | PyTorch on GPU to JAX on TPU | 20 machine learning repositories | Claude Opus 5 75%, GPT-5.6-sol 45%, others at most 40%; judges rejected 56 of 102 grader passes | [link](https://arxiv.org/abs/2611.08472) |

## Contributing

Open an issue or a pull request with a primary source: the organisation's own blog, paper, repository or release notes. Press articles alone are not enough.

## Analysis and data

Analysis and charts: [https://bardak.ai](https://bardak.ai). See [AI code migrations at Airbnb, Google and Amazon](https://bardak.ai/posts/ai-code-migrations-airbnb-google-amazon).

Data: [cases.csv](cases.csv), [benchmarks.csv](benchmarks.csv) (CC BY 4.0). Vendor stories: [vendor-stories.csv](vendor-stories.csv).

Last updated: 31 December 2026
