<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img alt="Aryan Singh. AI training, engines and low-level performance." src="assets/header-light.svg" width="100%"></picture>

I train, modify and optimize AI models, mostly on consumer hardware. I like the layers below the API: training loops, inference engines, kernels and memory. I build in **Rust, Go, C++ and Python**.

[![Sponsor](https://img.shields.io/badge/Sponsor-monthly-db61a2?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/aryan0078?frequency=recurring) [![Buy me a coffee](https://img.shields.io/badge/Buy_me_a_coffee-one--time-b7791f?style=for-the-badge&logo=buymeacoffee&logoColor=white)](https://github.com/sponsors/aryan0078?frequency=one-time)

## Open for custom AI work

I'm available for paid projects:

- **Custom LLMs and AI:** adapting an open model to your task, data and hardware
- **Custom training:** building the dataset, fine-tuning with LoRA and testing against the original model
- **Faster, smaller models:** quantization, inference engine changes, and GPU or CPU tuning

**[Start a project](https://github.com/aryan0078/aryan0078/issues/new?title=Project%20inquiry)** with your goal, hardware and timeline. Issues are public, so leave out anything confidential.

## What I work on

| Area | In practice |
|---|---|
| **Custom training** | LoRA fine-tuning for a 35B mixture-of-experts model, from building the training set to testing the adapter against the original |
| **Model modification** | Merging adapters into model files, converting between engine formats and comparing quantizations |
| **Engine optimization** | CPU dot-product kernels, expert routing and GPU/RAM placement. One setup went from about 10 to 37 tokens per second on a 10 GB card |
| **Hardware tuning** | CUDA, ROCm, Vulkan and AVX-VNNI, with model memory split across VRAM, RAM and disk |
| **Rust and Go systems** | A cross-platform camera system in Rust, and Go pipelines handling 50,000+ transactions a day |

I also build real-time, multi-tenant backends with append-only ledgers and exactly-once payments.

## Projects

- **[Qwen4 Coding Lab](https://github.com/aryan0078/qwen4-coding-lab)**: open research on making a 35B model better at coding on consumer GPUs. [Results](https://aryan0078.github.io/qwen4-coding-lab/) · [Try it in Colab](https://colab.research.google.com/github/aryan0078/qwen4-coding-lab/blob/main/notebooks/qwen4_lab.ipynb)
- **[Camlane](https://camlane.live/)**: a home camera system with a Rust core that keeps video on your own devices
- **StoryKit for AI agents**: an [MCP server](https://github.com/aryan0078/storykit-mcp) and [agent skill](https://github.com/aryan0078/storykit-skill) for finding design blocks

## Open source

- **llama.cpp** (open pull requests): [AVX-VNNI kernels for quantized dot products](https://github.com/ggml-org/llama.cpp/pull/28212) and [a tool that traces expert routing](https://github.com/ggml-org/llama.cpp/pull/28544)
- **Merged elsewhere**: [a linker fix in AnyPS5](https://github.com/boykopovar/AnyPS5/pull/3854), plus [channel](https://github.com/spacebarchat/server/pull/86) and [message pin](https://github.com/spacebarchat/server/pull/87) APIs in Spacebar

## Tools

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/tools-dark.svg"><img alt="Python, Rust, Go, C++, C, PyTorch, Linux, Docker, TypeScript, Java, Spring, Node.js, React, PostgreSQL, Redis and RabbitMQ" src="assets/tools-light.svg" width="420"></picture>

## Activity

<picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=aryan0078&theme=github_dark"><img alt="Contributions over the last year" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=aryan0078&theme=github" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=aryan0078&hide_border=true&disable_animations=true&theme=github-dark-blue"><img alt="Contribution streak" src="https://streak-stats.demolab.com?user=aryan0078&hide_border=true&disable_animations=true&theme=default" width="60%"></picture>

<sub>Tool icons from [Skill Icons](https://github.com/tandpfun/skill-icons), MIT license.</sub>
