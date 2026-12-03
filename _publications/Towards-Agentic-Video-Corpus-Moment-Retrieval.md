---
title: "Towards Agentic Video Corpus Moment Retrieval"
collection: publications
permalink: /publication/Towards-Agentic-Video-Corpus-Moment-Retrieval
excerpt: 'This paper presents RELAY, a training-free agentic framework for video corpus moment retrieval that shares memory across a batch of queries through a query bank, video notes, and video prompt caching.'
date: 2026-11-23
venue: 'arXiv'
paperurl: https://arxiv.org/abs/2611.29877
citation:
---

Chenwei Xu, Shang Wu, Zhenyu Pan, Jianshu Zhang, Pranav Maneriker, Lie Lu, Fan Du, Manling Li, Han Liu.

[Read the paper](https://arxiv.org/abs/2611.29877)

## Project Overview

Video corpus moment retrieval (VCMR) asks a system to find both the video and the time interval that match a text query, searching a whole corpus of videos. This paper presents RELAY, a training-free framework for VCMR that shares memory across queries. RELAY processes a batch of queries in three stages: search with a query bank, ranking with video notes, and localization with video prompt caching.

## Key Ideas

- Query bank: an embedding model scores each video by its best-matching frame, and videos that score highly for many other queries in the batch are penalized.
- Video notes: a vision-language model writes notes on each candidate video's scenes, people, objects, and actions once, and a language model reranks the candidates from these notes.
- Video prompt caching: a vision-language model predicts the moment's time interval in the top-ranked video, and when several queries select the same video, prompt caching lets it reuse that video's frames.
- Results: without training, RELAY outperforms the trained baselines in video retrieval R@1 on the three VERIFIED benchmarks. With a single margin calibrated on a few labeled queries, it also outperforms them in VCMR at IoU 0.5.
