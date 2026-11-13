├── server.ts                          # Express HTTP/SSE backend + Vite middleware
├── index.html                         # HTML entry & metadata
├── package.json                       # Scripts & dependencies
└── src/
    ├── App.tsx                        # Main workbench state, SSE stream reader & EventSource feed
    ├── index.css                      # Tailwind CSS v4 theme tokens & scan animations
    ├── engine/
    │   ├── types.ts                   # Shared TypeScript interfaces
    │   ├── fastaParser.ts             # FASTA parser & overlap-preserving cluster chunker
    │   ├── crisprEngine.ts            # CPU baseline, 2-bit kernel, CFD scoring & VRAM estimator
    │   ├── presets.ts                 # Reproducible Chr17/Chr11/GRCh38 FASTA & sgRNA presets
    │   ├── pythonTemplates.ts         # Downloadable Numba/BioPython/Dask/Textual Python modules
    │   └── crisprEngine.test.ts       # Automated unit tests (node:test)
    └── components/
        ├── LoadingScreen.tsx          # Staged startup initialization & DNA helix scanner
        ├── TopNav.tsx                 # 3-zone responsive header & Run/Stop Scan CTA
        ├── ScanControlSidebar.tsx     # FASTA loader, sgRNA/PAM controls & VRAM Guard config
        ├── AlignmentLabView.tsx       # Live KPIs, filters, CSV export & mobile/desktop results
        ├── GeneWeaverStrandMap.tsx    # Interactive 20-nt duplex & SNV mutation sandbox
        ├── ClusterTelemetryView.tsx   # 2x GPU Dask balancing, OOM audit & SVG latency chart
        ├── BenchmarkView.tsx          # Server-backed CPU vs. CUDA kernel performance audit
        └── CudaSourceView.tsx         # Python HPC module browser & downloader