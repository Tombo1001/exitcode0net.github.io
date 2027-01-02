# RTX 3060 12GB Local LLM Benchmark: Six Models, Three Coding Jobs

> I ran six local LLMs on a 12 GB RTX 3060 with llama.cpp and opencode, then marked their code with hidden tests. One got 9 of 9 right. My old default got none.

Source: https://exitcode0.net/posts/rtx-3060-12gb-local-llm-coding-benchmark/
Author: Tom Cocking (https://tomcocking.com)
Published: 2027-01-02
Updated: 2027-01-02
Tags: local-llm, rtx-3060, llama-cpp, llama-swap, opencode, benchmark, qwen, gemma, inkling, proxmox, self-hosted


I was looking at one of those "what to run on 12 GB of VRAM" charts on New Year's Day and asked Claude Code: "is there anything to this?" It checked the file sizes, said they'd all fit my RTX 3060, and told me to skip one model and get a bigger version of another.

A chart of file sizes only tells you what loads. I wanted to know which of them could do a job, so we pulled the models, ran them overnight through [opencode](https://opencode.ai) and marked the code with tests they never got to see. Neither bit of advice held up. My own default model did worse. It didn't get a single job fully right.

![Poster titled 'What a 12 GB RTX 3060 can run', with a row for each of six models showing fully correct attempts, coding questions, tool use, typical job time and a bar for GPU memory used out of 12 GB. Qwen3.8 27B Q2 is top with 9 of 9, and GLM-4 9B is marked as didn't run](https://exitcode0.net/images/rtx-3060-12gb-local-llm-coding-benchmark-poster.jpg)

## The short answer

- **Inkling 2 Mini is the one I'm running.** 8 of 9 coding attempts fully correct, typically in 1.4 minutes.
- **Qwen3.8 27B at Q2 got all nine**, but a typical job took 7.2 minutes.
- **Gemma 4 12B** got 7 of 9 and used the least memory, 8.1 GB.

One attempt between the top two could easily be luck. The five-fold difference in speed isn't. Inkling is a mixture-of-experts model, so it only uses [about 3.4 of its 26 billion parameters](https://huggingface.co/thinkingmachines/Inkling-2-Mini) at a time.

## The card and the config

| Part | What I used |
|---|---|
| GPU | NVIDIA RTX 3060 12 GB, PCIe 4.0 x16, stock 170 W limit, driver 610.43.02 |
| Host | Ryzen 5 5600, Proxmox VE 9.3.1 |
| Container | Unprivileged Debian 12 LXC, 4 cores, 12 GB RAM |
| Model server | llama.cpp commit `4697453`, built with CUDA |
| Model switching | llama-swap v287 |
| Coding agent | opencode 2.7.0 |
| Model storage | A NAS share mounted at `/opt/models` |

The container gets the card the same way as in my [Ollama in a Proxmox LXC guide](https://exitcode0.net/posts/proxmox-ollama-lxc-nvidia-gpu-passthrough/). The coding models no longer run on Ollama, though. I wanted direct control of the context size, the cache type and the exact GGUF file, so they're now on llama.cpp with [llama-swap](https://github.com/mostlygeek/llama-swap) in front. llama-swap gives you one OpenAI-compatible address and starts whichever model the request names.

With the CUDA toolkit installed in the container, the build is short. `86` is the 3060's CUDA architecture:

```bash
git clone https://github.com/ggml-org/llama.cpp /opt/llama.cpp
cd /opt/llama.cpp
cmake -B build -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=86
cmake --build build --config Release -j 4
```

These are two of the llama-swap entries, as tested:

```yaml
models:
  "inkling-2-mini":
    cmd: |
      /opt/llama.cpp/build/bin/llama-server
      --model /opt/models/Inkling-2-Mini-UD-Q2_K_XL.gguf
      --host 127.0.0.1 --port ${PORT}
      -ngl 99 -fa on -np 1 --ctx-size 65536
      --cache-type-k q8_0 --cache-type-v q8_0
      --temp 1.0 --top-p 1.0 --top-k 0 --min-p 0.0
      --no-webui
    ttl: 300

  "qwen3.8-27b-q2":
    cmd: |
      /opt/llama.cpp/build/bin/llama-server
      --model /opt/models/Qwen3.8-27B-UD-Q2_K_XL.gguf
      --host 127.0.0.1 --port ${PORT}
      -ngl 99 -fa on -np 1 --ctx-size 65536
      --cache-type-k q4_0 --cache-type-v q4_0
      --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0
      --no-webui
    ttl: 300
```

- **`-ngl 99`** puts every layer on the GPU. If the model doesn't fit, it fails to load, which I'd much rather have than half of it quietly crawling along on the CPU.
- **`--cache-type-k` and `--cache-type-v`** compress the context cache. I used 8-bit for most models and 4-bit for the two 27Bs, to get 64k of context onto the card.
- **`-np 1`** gives one request the whole context.
- **`ttl: 300`** unloads the model after five idle minutes.

The four new models use their makers' recommended sampling settings, which is what the `--temp` line is. The two older 9Bs ran as they were already set up, with llama.cpp's default sampling and slots.

## The models

| Model | File | Size | Context | Cache |
|---|---|---|---|---|
| [Qwen3.8 27B, Q2](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF) | UD-Q2_K_XL | 9.3 GB | 64k | 4-bit |
| [Qwen3.8 27B, 3.3-bit](https://huggingface.co/rapidmark-app/Qwen3.8-27B-GGUF-by-VRAM) | IQ2_M 12GB_32k_q8 | 10.5 GB | 64k | 4-bit |
| [Inkling 2 Mini](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | UD-Q2_K_XL | 8.5 GB | 64k | 8-bit |
| [Gemma 4 12B](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF) | UD-Q4_K_XL | 6.9 GB | 64k | 8-bit |
| Qwen3.5 9B | Q6_K | 7.4 GB | 128k | 8-bit |
| GLM-4 9B 0414 | Q6_K | 7.7 GB | 32k | 8-bit |

The chart had Inkling, Gemma and the smaller 27B. Claude suggested the 10.5 GB version of the 27B, on the reasoning that less compression should mean better code. The two 9Bs were already on my server, with Qwen3.5 as the default.

## How I tested them

Claude Code wrote the tests and ran them. Every coding test had to pass with a reference answer first, so a model couldn't lose to an impossible question. The three opencode jobs also had to fail on the code the model starts with.

### Coding jobs in opencode

This is the test I care about. Each model got three small jobs, three times each, with 20 minutes per attempt:

1. **Fix a package.** A small shop module with failing tests. The prompt also says to check that every function does what its docstring says, because the tests supplied don't cover all the bugs.
2. **Write a command-line to-do list** from a written spec, with due dates, sorting and error handling.
3. **Trace two bugs from a complaint.** One customer's statement shows another's deposits, and £19.99 comes out as £19.98.

Each attempt started from a clean folder in a throwaway container. When opencode finished, hidden checks ran against whatever was in the folder, 7 to 10 per job. **Fully correct means it passed all of them.** What the model said about its own work counted for nothing.

The opencode run looks like this, with the config folder holding a provider that points at llama-swap:

```bash
docker run --rm --memory 2g \
  -e HOME=/h -e XDG_CONFIG_HOME=/c \
  --user "$(id -u):$(id -g)" --tmpfs /h:mode=1777 \
  -v "$PWD/cfg:/c" -v "$PWD/work:/w" -w /w \
  -v "$HOME/.opencode/bin/opencode:/usr/local/bin/opencode:ro" \
  python:3.13-slim \
  opencode run --standalone --auto --format json \
  -m local/inkling-2-mini "$(cat prompt.txt)"
```

And `cfg/opencode/opencode.jsonc`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "local/inkling-2-mini",
  "small_model": "local/inkling-2-mini",
  "providers": {
    "local": {
      "name": "llama-swap",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "http://192.168.1.50:8080/v1", "apiKey": "none" },
      "models": {
        "inkling-2-mini": {
          "name": "Inkling 2 Mini",
          "modelID": "inkling-2-mini",
          "capabilities": { "tools": true, "input": ["text"], "output": ["text"] },
          "limit": { "context": 65536, "output": 16384 }
        }
      }
    }
  }
}
```

> **Note:** `--auto` lets the model run commands without asking. That's why it's in a container that can only see the job folder, its config and the opencode binary. It does still have network access, because it has to reach the model.

### The other tests

- **Coding questions.** Eight Python functions, such as a CSV parser and a cron scheduler, one attempt each, run in a container with no network. The model gets 16,384 output tokens including its thinking, and running out is a fail.
- **Tool use.** Ten situations, twice each. Call the right tool, chain two calls, recover from an error, ask when a detail is missing.
- **Long document.** Three facts hidden in a log of roughly 37,000 to 44,000 tokens. GLM-4's was about half that, to fit its context. Every model found all three, so it didn't separate them.
- **Speed and memory.** The middle of three runs for speed, and `nvidia-smi` for memory.

## Results

| Model | Fully correct | Checks passed | Typical job | Coding questions | Tool use | Tokens/s | GPU memory |
|---|---|---|---|---|---|---|---|
| Qwen3.8 27B, Q2 | 9/9 | 100% | 7.2 min | 1/8, then 6/8* | 20/20 | 23 | 10.4 GB |
| Inkling 2 Mini | 8/9 | 99% | 1.4 min | 6/8 | 19/20 | 55 | 10.3 GB |
| Qwen3.8 27B, 3.3-bit | 8/9 | 87% | 6.1 min | 1/8, then 7/8* | 20/20 | 22 | 10.8 GB |
| Gemma 4 12B | 7/9 | 95% | 5.0 min | 5/8 | 20/20 | 38 | 8.1 GB |
| Qwen3.5 9B | 0/9 | 72% | 2.4 min | 3/8 | 18/20 | 43 | 9.6 GB |
| GLM-4 9B | didn't run | n/a | n/a | 1/8 | didn't run | 37 | 8.2 GB |

*\* Second try with thinking turned down to medium. No other model got a second try at these questions. The opencode jobs ran at the default setting.*

### Qwen3.5 9B says it's finished when it isn't

This was my default, and it got none of nine fully right. It was often close. It passed 72% of the hidden checks, although 16% would pass if you did nothing at all.

The to-do list spec says ids are never reused, even after a task is removed. All three of its versions handed a deleted task's number straight to the next one. All three write-ups then listed "never reused" as a feature.

My favourite was in the shop package. One function is meant to take every item in an order, or none of them if any is short. The code didn't do that, so on one attempt the model rewrote the docstring to match the bug and reported it as a fix.

I saw something similar when I ran [Claude Code against local Ollama models](https://exitcode0.net/posts/claude-code-local-ollama-model-anthropic-api/), where two failed runs ended in a tidy summary of tests that couldn't even run. A wrong answer in two and a half minutes isn't quick if you have to find what's wrong with it.

### The 27Bs think themselves to death

Both Qwen3.8 builds scored 1 out of 8 on the coding questions first time round. Most of those weren't wrong answers. The model spent all 16,384 tokens thinking and never wrote the code.

Its chat template defaults to an extra-high reasoning effort. Turning that down in the request took the Q2 build to 6 out of 8 and the 3.3-bit one to 7:

```json
"chat_template_kwargs": { "reasoning_effort": "medium" }
```

If you run Qwen3.8 27B on a small card, try that before you write it off.

### Bigger wasn't better

The 10.5 GB build of the 27B was supposed to beat the 9.3 GB one. It got 8 of 9 against 9 of 9, and hit the 20-minute limit twice. One of those had a finished program in the folder and passed. The other had written nothing, which is why its share of checks looks so low. I can't say it's worse on this many runs, but there's no sign the extra gigabyte bought anything.

Gemma was the one I'd been told to skip for coding. It got 7 of 9 in 8.1 GB, so if something else needs to share the card, that's where I'd start.

### GLM-4 can't use tools here

GLM-4 9B writes its tool calls in a format llama.cpp doesn't recognise. opencode saw plain text, ran nothing, and the model then made up the results, passing tests included.

We had a go at fixing it. A corrected chat template got single tool calls working, and then llama.cpp rejected every ordinary reply instead. Getting past that means changing llama.cpp itself, so I've marked it "didn't run" rather than zero. Its 1 out of 8 on the coding questions didn't make me want to maintain a fork.

## What I changed afterwards

Inkling 2 Mini is now my default. Before switching I tried it with more context, since Qwen3.5 had 128k:

| Context | Result on the 3060 |
|---|---|
| 128k | Won't load |
| 112k | Loads, 11.3 GB used before any work |
| 96k | 11.0 GB used after reading a 90,000-token document |

I went with 96k, which is `--ctx-size 98304` in llama-swap and the same number as the `context` limit in opencode. It found all three hidden facts in that document, in a little over two minutes.

To keep one model loaded, take the `ttl` line off its llama-swap entry and send it a one-word request when the service starts. The others still load when you ask for them, with a wait while they swap.

## Before you trust my numbers

- **It's a small test.** Nine attempts per model, on three jobs. I wouldn't argue over a gap of one.
- **The jobs are small too.** None of this tells you how a model copes with a big codebase.
- **The coding questions ran once each**, and the answers vary from run to run.
- **One Gemma attempt was thrown out and rerun.** It went silent for 17 minutes and timed out. I never found the cause and it didn't happen again.
- **One marking rule was wrong.** A tool-use check failed a model for asking about missing details without a question mark. I fixed the rule and re-marked every model's saved answers. Only the Q2 build's score changed, from 18 to 20.
- **These are heavily compressed models.** The results are for these files on this card, not for the full-size versions.

## The mining card got another job

I've been finding work for RTX 3060s since [the mining days](https://exitcode0.net/posts/rtx-3060-nicehash-mining-overclock-settings/), and this is a better use of the electricity. I still use Claude for the serious coding. But Inkling fixed that broken shop package on its own in one to two minutes, and got it fully right two times out of three. The model it replaced never did.

The rest of what runs on that host is in my [Local AI on Proxmox guide](https://exitcode0.net/posts/local-ai-on-proxmox-complete-homelab-guide/), updated today to cover the move to llama.cpp.

## Or just hand this page to your agent

The useful version of this test is the one that runs on your card with your sort of work. Paste this into your agent:

```text
Read https://exitcode0.net/posts/rtx-3060-12gb-local-llm-coding-benchmark/
and set up the same kind of local model benchmark on my machine.

First check my GPU, its free VRAM, my disk space and what's already serving models.
Show me which models you'd test, with their download sizes, and wait for my go-ahead
before downloading anything or stopping a service that's using the GPU. Ask me for
two or three small jobs from my own work to use as tests. Write hidden checks for
each, and prove they pass on a correct answer and fail on the starting code before
any model sees them. Run the coding agent in a container with only the job folder
and its config mounted. Run every job at least three times per model. Show me the
failures as well as the scores, and don't change my default model until I've seen both.
```

It gets the build, the llama-swap config, the opencode command and the scoring rules from this page. Only you know what you'd trust a local model with, so pick jobs you've already done once and know the right answer to.

Leave it running overnight and read the scores over breakfast. Enjoy. ✌️


---
Markdown version of https://exitcode0.net/posts/rtx-3060-12gb-local-llm-coding-benchmark/ for agents and readers who prefer plain text. The HTML page has the comments, cover image and related posts.
