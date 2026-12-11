# Weights you can edit. Models you can extend.

An interactive talk on **weight-space programming** and **neural implants for LLMs**, given at LLM Dojo, December 2026.

**Open it:** https://drejcpesjak.github.io/weights-you-can-edit/

Step through with ← / → (or space). Click a figure to enlarge it. Click the clock to start a 30-minute timer.

## What is in it

- A deep dive on [LLMs can natively read & write neural network weights](https://rikiyat.github.io/blog/weight-space-programming/) (Takehi, Teoh, Zhang, Khattab)
- A deep dive on [weight-space micromachines](https://papail.io/papers/wsm/) (Papailiopoulos)
- A quick tour of what people built on top of both
- My own experiments:
  - [news-art-pi](https://github.com/DrejcPesjak/news-art-pi): an image model shrunk to run on a Raspberry Pi 2, and a weight edit that reduces fake lettering
  - [llm-implants-blackjack](https://github.com/DrejcPesjak/llm-implants-blackjack): a card-counting implant for Qwen3-4B

## Layout

```
index.html   the whole talk (inline CSS and JS, no build step)
media/       figures, GIFs and videos
implant/     the two interactive blackjack-implant explainers, embedded by the talk
```

It is a static page: open `index.html` locally or serve the folder from anywhere.

## Credits

Figures, animations and videos from other people's posts and blogs belong to their authors; each scene links its source.
