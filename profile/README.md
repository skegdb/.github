<p align="center">
  <a href="https://skegdb.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://skegdb.com/brand/skeg-logo-color.svg">
      <img src="https://skegdb.com/brand/skeg-logo-black.svg" alt="Skeg" width="320">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://skegdb.com/">Website</a> ·
  <a href="https://skegdb.com/docs/">Documentation</a> ·
  <a href="https://github.com/skegdb/skeg/releases">Releases</a> ·
  <a href="https://skegdb.github.io/bench/">Benchmarks</a>
</p>

Skeg is an open-source vector database and key-value store. You supply the
embeddings and can attach metadata to each vector so searches can be filtered
by fields such as language or category. A disk-backed index uses compressed
codes to find candidates and reads their full-precision vectors to rerank them.

## Get started

- [Install Skeg](https://skegdb.com/docs/install/) and follow the
  [first search guide](https://skegdb.com/docs/learn/first-search/).
- Browse the [engine source](https://github.com/skegdb/skeg) or use the
  [Rust client](https://github.com/skegdb/skeg-client-rs),
  [Python client](https://github.com/skegdb/skeg-py) or
  [command-line tools](https://github.com/skegdb/skeg-cli).

## Benchmarks

The [benchmark dashboard](https://skegdb.github.io/bench/) shows how recall,
latency and throughput vary with the embedding dataset and search settings.
Each report describes the workload and the conditions under which it ran.
