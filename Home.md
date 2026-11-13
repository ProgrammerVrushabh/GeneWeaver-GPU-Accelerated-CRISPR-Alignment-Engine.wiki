# Welcome to the GeneWeaver Wiki!

**GeneWeaver** is a full-stack **GPU-Accelerated CRISPR Off-Target Alignment Engine** workbench designed for computational biology and high-performance computing (HPC) workflows. It pairs an interactive web workbench (React + TypeScript + Tailwind CSS) with a live Node/Express Server-Sent Events (SSE) streaming backend and downloadable Python HPC reference modules (**BioPython**, **Numba CUDA**, **Dask**, and **Textual**).

---

## Architecture Overview

```text
┌───────────────────────────────────────────────────────────────────────────┐
│                         React + TypeScript Frontend                       │
│  LoadingScreen · Alignment Lab · GeneWeaverStrandMap · Cluster · CUDA Src │
└───────────────────────────────┬───────────────────────────────────────────┘
                                │ HTTP / SSE (Port 3000)
┌───────────────────────────────▼───────────────────────────────────────────┐
│                     Express Streaming Backend (server.ts)                 │
│   GET /api/health · POST /api/scan/stream · GET /api/live-feed/stream     │
│                         POST /api/benchmark                               │
└───────────────────────────────┬───────────────────────────────────────────┘
                                │
┌───────────────────────────────▼───────────────────────────────────────────┐
│                  Core Alignment & Bioinformatics Engine                   │
│   fastaParser.ts (FASTA & Chunking) · crisprEngine.ts (2-Bit & CFD Score) │
│   presets.ts (GRCh38 Loci & Guides) · pythonTemplates.ts (Python HPC Src) │
└───────────────────────────────────────────────────────────────────────────┘

