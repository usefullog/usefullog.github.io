---
title: "Running local LLM on an 8 GB RTX 3050"
date: 2026-07-24
summary: "I tried Qwen3 and Gemma 3 on a Fedora desktop with 8 GB of VRAM, then tested one model by asking it to write a diary entry."
cover:
    image: /images/seattle_skyline.jpg
    alt: "Seattle skyline"
tags: ["computer","ai"]
---

My Fedora desktop has an Nvidia RTX 3050 with 8 GB of VRAM. I’d used it for gaming and photo editing, so I wanted to see what it could do with a local language model.

## What ran on 8 GB

I used [Ollama](https://ollama.com/) to run Gemma 3 4B and Qwen3 8B. Both felt responsive on my desktop, and Qwen3 used about 5 GB of VRAM.

## The diary experiment

I gave Qwen3 a conversation I’d had with ChatGPT and asked it to turn it into a diary-style post. Here’s a short excerpt from the model’s output.

> At first, I wasn’t sure if the MacBook was actually connecting to the remote server instead of its own local Ollama instance. I had to double-check the environment variable and run a quick `curl` command to confirm the connection. The generated draft caught the detail I’d want to remember: checking which machine was answering. That’s the part I’d keep in a setup note for next time.
