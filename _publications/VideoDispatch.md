---
title: "VideoDispatch: Global Planning and Local Searching for Long Video Understanding"
collection: publications
permalink: /publication/VideoDispatch
excerpt: 'This paper introduces a multi-agent pipeline in which a Root agent plans from a low-resolution glance at a long video and dispatches Subagents to search it locally for supporting frames.'
date: 2026-11-26
venue: 'arXiv'
paperurl: https://arxiv.org/abs/2611.35368
citation:
---

Chenwei Xu, Rahul Ghosh, Han Liu.

[Read the paper](https://arxiv.org/abs/2611.35368)

## Project Overview

Long videos are too long for a vision-language model to read in full at high resolution, so an agent has to decide where to look. VideoDispatch is a multi-agent pipeline for long video understanding with two parts: a Root agent and Subagents.

The Root agent first glances at the whole video through low-resolution frames, writes notes about what it saw, and keeps the frames that support its answer. It then dispatches Subagents, each with a subtask: a natural-language instruction that tells the Subagent what to find. A Subagent uses CLIP embedding similarity to find the frames that best match its instruction, views them, and decides whether to search again, view more frames, or answer. It returns its answer to the Root agent together with the supporting frames. The Root agent then answers the question from its own notes and kept frames together with the Subagents' answers and frames.

## Key Ideas

- Global planning: a cheap, low-resolution glance at the whole video lets the Root agent decide what to look for before spending visual tokens.
- Local searching: each Subagent follows one instruction, searches the video by embedding similarity, and returns evidence frames along with its answer.
- Efficiency: on three long-video benchmarks with the same backbone for all methods, VideoDispatch matches the strongest video agents while using fewer tokens, and at an equal token budget it outperforms uniform frame sampling on LVBench and LongVideoBench long.
