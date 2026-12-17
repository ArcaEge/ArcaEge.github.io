---
layout: post
title: VGA video playback ASIC
description: Making rocks and sand play Bad Apple over VGA
updated: 2026-12-16
image: posts/vga-playback-asic/vga_gds_compressed.jpg
---
ASICs. How bad could they be?

I've been eyeing them since I found out about [Tiny Tapeout](https://tinytapeout.com/) and [wafer.space](https://wafer.space/), and realised how accessible chip design has become. I've been reading various blogs[^1] about it and when I saw a friend (hi Kai!) was running an [ASIC program](https://asic.hackclub.com) together with [Hack Club](https://hackclub.com) (thanks Hack Club!!) and DeepAI (thanks DeepAI!!) this was way too great of an opportunity to pass up.

Now that's cool but aren't ASICs, like, really frickin expensive? Only kind of. The ASICs are produced on a multi-project wafer (MPW), meaning the wafer is shared by multiple customers. However, that only gets the cost down to ~$8k per ASIC, or $3k if you do a 0.5x0.5 slot tile. We can then split this up further into tiles, where there are many tiles in a chip and one of them gets activated, i.e. powered and connected to the I/O pins, as selected by some input pins. This is handled by the I/O multiplexer, or mux for short. If this sounds familiar, you've also probably heard of Tiny Tapeout! We're using the same system here (even using their own I/O mux and build system) but with a Hack Club-made chip.

<img src="{% link assets/images/posts/vga-playback-asic/die.png %}" alt="tile hierarchy" width="800"/>


As for the manufacturing process, the chip is designed for the Global Foundries 180nm GF180MCU node.

Rest of the writeup is coming soon! for now the repo is [here](https://github.com/ArcaEge/vga-playback-asic)

[^1]:  Julia Desmazes' [blog](https://essenceia.github.io/) is a great one!