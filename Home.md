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

Key Features
1. Genomic FASTA Ingestion & Overlap-Preserving Chunking
Accepts .fasta / .fa / .fna / .txt file uploads, raw pasted DNA, or built-in reproducible human reference presets:
Chr17 TP53 Genomic Region (120 Kbp) — NC_000017.11 · 17p13.1
Chr11 HBB Beta-Globin Cluster (180 Kbp) — NC_000011.10 · 11p15.4
GRCh38 Multi-Contig Stress Array (640 Kbp) — GRCh38.p14 · Multi-Chr
Cleans IUPAC whitespace/headers, computes GC%, and splits contigs into VRAM-bounded chunks (64 Kbp, 256 Kbp, 1 Mbp, or 4 Mbp) with spacerLen + pamLen - 1 boundary overlap so off-target loci spanning chunk boundaries are never missed.
2. Dual-Strand CRISPR Alignment & Biological CFD Scoring
Scans both + (sense) and - (reverse-complement antisense) DNA strands across configurable PAM motifs (NGG, NAG, NG, TTTV) and mismatch tolerances (0–4 mismatches).
Implements a 2-bit base encoder (A=0, C=1, G=2, T=3) and biological PAM-proximal 8-nt seed vs. distal scoring matrix, ranking alignments into On-Target, Critical, High, Moderate, and Low severity tiers with red-highlighted mismatched base pairs.
3. Live SSE Streaming & Continuous Sequencer Feed
Chunk-by-Chunk Streaming (POST /api/scan/stream): Streams start, chunk, and complete SSE events with live KPI updates, alignment row insertion, and Stop Scan (AbortController) support.
Continuous Live Sequencer Feed (GET /api/live-feed/stream): Uses EventSource to cycle genomic batches continuously into the Alignment Lab, Interactive Strand Map, and Cluster & GPU rolling 24-chunk telemetry profile.
4. Interactive GeneWeaver Strand Map & SNV Sandbox
Visualizes the 20-nt protospacer duplex (Woven Helix or Linear Matrix), highlighting the Cas9 HNH/RuvC cleavage site (pos 17), 8-nt PAM-proximal seed zone, and real-time single-nucleotide variant (SNV) mutation impact on CFD risk score and severity.
5. Distributed Multi-GPU Telemetry & VRAM Memory Guard
Models round-robin 2x GPU Dask balancing vs. 1x GPU and CPU Sequential Baseline, tracking per-chunk Host-to-Device (H2D) copy, CUDA Kernel compute, and Device-to-Host (D2H) reduction latencies alongside 16,384 MB device VRAM OOM Guard budgets.
6. Comparative CPU vs. Kernel Benchmark Audit
POST /api/benchmark executes a real server-side parity audit on the active contig comparing pure sequential CPU loop matching against the 2-bit packed kernel, verifying identical hit counts and projecting full 3.2 Gbp human genome (GRCh38) runtime.
7. Python HPC Reference Modules (CUDA Source Tab)
Inspect and download the complete Python architecture templates directly from the UI:
cuda_kernels.py — Numba @cuda.jit kernel with 2-bit encoding and 48 KB/SM CUDA Shared Memory tiling
genomic_parser.py — BioPython SeqIO streaming FASTA parser & OOM-safe array chunker
dask_scheduler.py — Dask multi-GPU distributed chunk scheduler
tui_dashboard.py — Textual terminal dashboard for live VRAM, GPU core load, and mismatch inspection