# Core facility market rates: what universities and companies pay for the same service

> **Interactive Q1 2027 Wet-Lab Stack & Budget Tools (Labweave):** [4-Sheet Verified Facility & Wet-Lab Shortlist Excel ($29 once, free 3-lab sample)](https://labweave.co/labs/compare/shortlist?utm_source=github) | [140 US/EU Shared Wet-Lab Space Rates](https://labweave.co/labs/space?utm_source=github) | [Interactive Q1 2027 Estimator (GitHub Pages)](https://founden-bot.github.io/labweave-mcp/) | [AI Experiment Validation Planner (free, no account)](https://labweave.co/labs/plan?utm_source=github) | [33 Cost Calculators](https://labweave.co/labs/cost-calculator?utm_source=github)


University and institute core facilities print what they charge outside customers, each in its own words and units. This dataset puts the same service side by side: an hour on a confocal microscope, a NovaSeq lane, a proteomics run, a paraffin block. It gives the middle price and the middle half of the prices, for customers from other universities and for companies, in the United States and Europe.

**Prices read: 2026-12-25** · 3,931 prices · 503 core facilities · 125 services with a market

| File | What it holds |
|---|---|
| [`data/market-rates.csv`](data/market-rates.csv) / [`json`](data/market-rates.json) | One row per service, region and customer: number of cores, lower quarter, middle and upper quarter of their prices |

## United States, in dollars

The middle price, with the number of cores in brackets. An empty cell means fewer than 5 cores print a price.

### Light microscopy

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [Confocal microscope, run by the user](https://labweave.co/labs/market-rates/confocal-user) | hour | $52 (26) | $61 (23) |
| [Confocal microscope, with staff](https://labweave.co/labs/market-rates/confocal-staff) | hour | $85 (9) | $110 (7) |
| [Spinning disk confocal](https://labweave.co/labs/market-rates/spinning-disk) | hour | $59 (10) | $63 (9) |
| [Widefield fluorescence microscope](https://labweave.co/labs/market-rates/widefield) | hour | $31 (13) | $62 (12) |
| [Super-resolution microscope](https://labweave.co/labs/market-rates/super-resolution) | hour | $60 (7) | $87 (7) |
| [Multiphoton microscope](https://labweave.co/labs/market-rates/multiphoton) | hour | $53 (8) | $72 (8) |
| [Light sheet microscope](https://labweave.co/labs/market-rates/light-sheet) | hour | $48 (8) | $53 (8) |
| [Slide scanning, brightfield](https://labweave.co/labs/market-rates/slide-scan) | slide | $14.12 (10) | $31 (6) |
| [Slide scanning, fluorescence](https://labweave.co/labs/market-rates/slide-scan-fluorescence) | slide | $22 (8) | $55 (6) |
| [Image analysis workstation](https://labweave.co/labs/market-rates/image-workstation) | hour | $22 (11) | $23 (11) |
| [Slide scanner time](https://labweave.co/labs/market-rates/slide-scanner-time) | hour | $67 (10) | $71 (8) |

### Electron microscopy

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [Transmission electron microscope, run by the user](https://labweave.co/labs/market-rates/tem-user) | hour | $110 (17) | $180 (14) |
| [Scanning electron microscope, run by the user](https://labweave.co/labs/market-rates/sem-user) | hour | $72 (18) | $158 (17) |
| [FIB-SEM](https://labweave.co/labs/market-rates/fib-sem) | hour | $120 (13) | $250 (10) |
| [Cryo-EM at 300 kV (Titan Krios)](https://labweave.co/labs/market-rates/cryo-em-300kv) | day | $2,399 (7) |  |
| [Cryo-EM screening at 200 kV](https://labweave.co/labs/market-rates/cryo-em-screening) | hour | $100 (9) | $215 (7) |
| [Ultramicrotome](https://labweave.co/labs/market-rates/ultramicrotome) | hour | $52 (6) |  |

### Flow cytometry and cell sorting

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [Flow cytometer, run by the user](https://labweave.co/labs/market-rates/analyzer-user) | hour | $90 (15) | $100 (15) |
| [Flow cytometer, with staff](https://labweave.co/labs/market-rates/analyzer-staff) | hour | $146 (6) | $170 (5) |
| [Cell sorting with an operator](https://labweave.co/labs/market-rates/sorter-staff) | hour | $197 (11) | $197 (9) |
| [Cell sorter, run by the user](https://labweave.co/labs/market-rates/sorter-user) | hour | $125 (7) | $170 (7) |
| [Imaging flow cytometer](https://labweave.co/labs/market-rates/imaging-cytometer) | hour | $117 (5) | $123 (5) |

### Sequencing runs

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [Sanger sequencing](https://labweave.co/labs/market-rates/sanger) | reaction | $7.75 (10) | $8 (9) |
| [NextSeq 1000/2000 P1 flow cell](https://labweave.co/labs/market-rates/nextseq-p1) | flow cell | $1,900 (13) | $1,999 (12) |
| [NextSeq 1000/2000 P2 flow cell](https://labweave.co/labs/market-rates/nextseq-p2) | flow cell | $3,837 (12) | $4,054 (11) |
| [NextSeq 2000 P3 flow cell](https://labweave.co/labs/market-rates/nextseq-p3) | flow cell | $4,951 (8) | $4,924 (9) |
| [NextSeq 2000 P4 flow cell](https://labweave.co/labs/market-rates/nextseq-p4) | flow cell | $6,318 (7) | $5,097 (7) |
| [MiSeq v3 run](https://labweave.co/labs/market-rates/miseq-v3) | run | $2,367 (8) | $2,300 (7) |
| [MiSeq nano run](https://labweave.co/labs/market-rates/miseq-nano) | run | $889 (5) | $889 (5) |
| [MiSeq i100 25M run](https://labweave.co/labs/market-rates/miseq-i100) | run | $1,605 (8) | $1,605 (6) |
| [NovaSeq X 25B lane, 300 cycles](https://labweave.co/labs/market-rates/novaseq-x-25b-lane) | lane | $3,445 (7) | $3,493 (7) |
| [NovaSeq X 10B lane, 300 cycles](https://labweave.co/labs/market-rates/novaseq-x-10b-lane) | lane | $1,950 (9) | $1,934 (8) |
| [NovaSeq X 10B flow cell, 300 cycles](https://labweave.co/labs/market-rates/novaseq-x-10b) | flow cell | $14,000 (5) |  |
| [NovaSeq X 25B flow cell, 300 cycles](https://labweave.co/labs/market-rates/novaseq-x-25b) | flow cell | $23,708 (6) |  |
| [PacBio Revio SMRT Cell](https://labweave.co/labs/market-rates/revio-cell) | cell | $2,220 (7) | $2,304 (5) |
| [NovaSeq X 1.5B flow cell, 100 cycles](https://labweave.co/labs/market-rates/novaseq-x-1-5b-100) | flow cell | $3,474 (6) |  |
| [NovaSeq X 10B flow cell, 100 cycles](https://labweave.co/labs/market-rates/novaseq-x-10b-100) | flow cell | $11,200 (5) |  |
| [MiSeq i100 5M run, 300 cycles](https://labweave.co/labs/market-rates/miseq-i100-5m) | run | $714 (5) |  |

### Library preparation and sample QC

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [mRNA library preparation](https://labweave.co/labs/market-rates/mrna-library) | sample | $153 (24) | $164 (22) |
| [Total RNA library preparation](https://labweave.co/labs/market-rates/total-rna-library) | sample | $213 (17) | $246 (14) |
| [Small RNA library preparation](https://labweave.co/labs/market-rates/small-rna-library) | sample | $235 (18) | $245 (14) |
| [Whole-genome DNA library preparation](https://labweave.co/labs/market-rates/dna-library) | sample | $120 (28) | $135 (25) |
| [Exome library with capture](https://labweave.co/labs/market-rates/exome-library) | sample | $358 (6) |  |
| [ChIP-seq, CUT&RUN or ATAC-seq library](https://labweave.co/labs/market-rates/chip-atac-library) | sample | $178 (10) | $200 (9) |
| [16S or amplicon library](https://labweave.co/labs/market-rates/amplicon-library) | sample | $57 (7) | $84 (6) |
| [Long-read library (PacBio or Nanopore)](https://labweave.co/labs/market-rates/long-read-library) | sample | $858 (11) | $858 (9) |
| [Bioanalyzer, TapeStation or Fragment Analyzer](https://labweave.co/labs/market-rates/bioanalyzer) | sample | $15 (20) | $15 (19) |
| [Qubit or fluorometric quantification](https://labweave.co/labs/market-rates/qubit) | sample | $6.05 (11) | $7 (10) |
| [DNA extraction](https://labweave.co/labs/market-rates/dna-extraction) | sample | $45 (9) | $43 (8) |
| [RNA extraction](https://labweave.co/labs/market-rates/rna-extraction) | sample | $48 (5) |  |
| [Low-input RNA library preparation](https://labweave.co/labs/market-rates/low-input-rna-library) | sample | $193 (5) |  |
| [DNA methylation library](https://labweave.co/labs/market-rates/methylation-library) | sample | $195 (5) |  |

### Single-cell and spatial

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [10x Genomics 3' gene expression](https://labweave.co/labs/market-rates/10x-3prime) | sample | $2,800 (7) | $2,800 (7) |
| [10x Genomics Multiome (ATAC and gene expression)](https://labweave.co/labs/market-rates/10x-multiome) | sample | $5,069 (6) | $5,069 (6) |
| [10x Genomics single-cell ATAC](https://labweave.co/labs/market-rates/10x-atac) | sample | $3,475 (6) | $3,475 (6) |

### Proteomics and mass spectrometry

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [Whole proteome, label-free or DIA](https://labweave.co/labs/market-rates/proteome-lfq) | sample | $466 (7) | $674 (6) |
| [Protein digestion](https://labweave.co/labs/market-rates/digestion) | sample | $63 (9) | $95 (8) |
| [Intact protein mass](https://labweave.co/labs/market-rates/intact-mass) | sample | $129 (9) | $140 (8) |
| [Orbitrap or timsTOF instrument time](https://labweave.co/labs/market-rates/orbitrap-hour) | hour | $137 (14) | $179 (14) |
| [Triple quadrupole LC-MS time](https://labweave.co/labs/market-rates/triple-quad-hour) | hour | $93 (7) | $136 (6) |
| [MALDI-TOF time](https://labweave.co/labs/market-rates/maldi-hour) | hour | $155 (7) | $228 (8) |
| [MALDI-TOF mass of a sample](https://labweave.co/labs/market-rates/maldi-sample) | sample | $51 (7) | $100 (6) |
| [Accurate mass of a small molecule](https://labweave.co/labs/market-rates/small-molecule-ms) | sample | $82 (8) | $143 (7) |
| [Untargeted metabolomics](https://labweave.co/labs/market-rates/metabolomics-untargeted) | sample | $143 (6) | $198 (6) |
| [Targeted metabolomics panel](https://labweave.co/labs/market-rates/metabolomics-targeted) | sample | $138 (11) | $163 (11) |
| [Lipidomics](https://labweave.co/labs/market-rates/lipidomics) | sample | $204 (8) | $253 (8) |
| [LC-MS/MS run of a prepared peptide sample](https://labweave.co/labs/market-rates/lcms-run) | run | $173 (7) | $244 (6) |

### Histology and pathology

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [Paraffin processing and embedding](https://labweave.co/labs/market-rates/embedding) | block | $15 (11) | $21 (7) |
| [Unstained paraffin section](https://labweave.co/labs/market-rates/unstained-section) | slide | $5.75 (10) | $6.57 (8) |
| [Frozen section](https://labweave.co/labs/market-rates/cryosection) | slide | $10 (7) |  |
| [H&E slide](https://labweave.co/labs/market-rates/he-stain) | slide | $12.67 (16) | $19.65 (11) |
| [Special stain](https://labweave.co/labs/market-rates/special-stain) | slide | $19.50 (13) | $27 (9) |
| [Immunohistochemistry, one antibody](https://labweave.co/labs/market-rates/ihc) | slide | $47 (11) | $63 (8) |
| [RNAscope or in situ hybridization](https://labweave.co/labs/market-rates/rnascope) | slide | $232 (5) |  |
| [Tissue processing without embedding](https://labweave.co/labs/market-rates/tissue-processing) | sample | $10 (5) |  |

### NMR, X-ray and biophysics

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [NMR at 300 to 500 MHz, run by the user](https://labweave.co/labs/market-rates/nmr-400) | hour | $35 (10) | $69 (9) |
| [NMR at 600 to 700 MHz](https://labweave.co/labs/market-rates/nmr-600) | hour | $39 (12) | $74 (10) |
| [NMR at 800 MHz and above](https://labweave.co/labs/market-rates/nmr-800) | hour | $23 (5) | $79 (5) |
| [X-ray diffraction, powder or thin film](https://labweave.co/labs/market-rates/powder-xrd) | hour | $61 (12) | $139 (11) |
| [Single-crystal X-ray structure](https://labweave.co/labs/market-rates/crystal-structure) | structure |  | $1,075 (5) |
| [Isothermal titration calorimetry](https://labweave.co/labs/market-rates/itc) | hour |  | $75 (5) |
| [Circular dichroism](https://labweave.co/labs/market-rates/circular-dichroism) | hour |  | $75 (5) |
| [Dynamic light scattering](https://labweave.co/labs/market-rates/light-scattering) | hour | $50 (8) | $75 (9) |
| [Single-crystal X-ray dataset](https://labweave.co/labs/market-rates/crystal-dataset) | dataset | $175 (7) | $175 (5) |
| [Small-angle X-ray scattering (SAXS)](https://labweave.co/labs/market-rates/saxs) | hour | $68 (6) | $153 (6) |

### Animal models and imaging

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [Small-animal MRI](https://labweave.co/labs/market-rates/mouse-mri) | hour | $307 (7) | $368 (5) |
| [Micro-CT](https://labweave.co/labs/market-rates/mouse-ct) | hour | $163 (10) | $192 (9) |
| [Small-animal PET or SPECT](https://labweave.co/labs/market-rates/mouse-pet) | hour | $221 (6) | $331 (6) |
| [Optical imaging of animals (IVIS)](https://labweave.co/labs/market-rates/ivis) | hour | $124 (7) | $150 (7) |
| [Small-animal ultrasound](https://labweave.co/labs/market-rates/ultrasound) | hour | $135 (5) |  |
| [Mouse made with CRISPR, knock-in or conditional](https://labweave.co/labs/market-rates/knock-in-mouse) | project | $12,089 (5) |  |
| [Transgenic mouse by DNA injection](https://labweave.co/labs/market-rates/pronuclear-injection) | project | $7,501 (6) | $9,000 (5) |
| [ES cell injection into blastocysts](https://labweave.co/labs/market-rates/es-injection) | project | $6,107 (5) |  |
| [Sperm cryopreservation of a mouse line](https://labweave.co/labs/market-rates/sperm-freezing) | line | $1,293 (9) | $1,293 (7) |
| [Embryo cryopreservation of a mouse line](https://labweave.co/labs/market-rates/embryo-freezing) | line | $1,988 (7) | $2,446 (5) |
| [IVF for a mouse line](https://labweave.co/labs/market-rates/ivf) | project | $3,337 (7) | $6,600 (5) |
| [Rederivation of a mouse line](https://labweave.co/labs/market-rates/rederivation) | line | $2,800 (9) | $4,204 (6) |
| [Mouse cage](https://labweave.co/labs/market-rates/mouse-cage) | day | $2.17 (6) | $2.06 (5) |

### Cells, vectors and screening

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [Mycoplasma test](https://labweave.co/labs/market-rates/mycoplasma-test) | sample | $54 (8) | $70 (7) |
| [PBMC isolation](https://labweave.co/labs/market-rates/pbmc) | sample | $266 (7) | $297 (7) |
| [Karyotype (G-banding)](https://labweave.co/labs/market-rates/karyotype) | sample | $981 (6) | $1,075 (6) |
| [Luminex or MSD plate](https://labweave.co/labs/market-rates/luminex-plate) | plate | $150 (5) | $200 (5) |
| [Plate reader](https://labweave.co/labs/market-rates/plate-reader) | hour | $55 (9) | $66 (9) |
| [High-content imager](https://labweave.co/labs/market-rates/high-content-imager) | hour | $114 (7) | $113 (5) |
| [Liquid handling robot](https://labweave.co/labs/market-rates/liquid-handler) | hour | $124 (8) | $184 (6) |

### Materials and cleanroom

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [X-ray photoelectron spectroscopy (XPS)](https://labweave.co/labs/market-rates/xps) | hour | $95 (7) | $193 (6) |
| [Atomic force microscope](https://labweave.co/labs/market-rates/afm) | hour | $61 (12) | $157 (11) |
| [FTIR spectrometer](https://labweave.co/labs/market-rates/ftir) | hour | $39 (9) | $63 (7) |
| [Thermal analysis (DSC or TGA)](https://labweave.co/labs/market-rates/thermal-analysis) | hour | $64 (5) |  |
| [X-ray fluorescence (XRF), per sample](https://labweave.co/labs/market-rates/xrf-sample) | sample | $65 (5) | $120 (5) |
| [Carbon and nitrogen isotopes, per sample](https://labweave.co/labs/market-rates/isotope-cn) | sample | $12.50 (12) | $14.67 (6) |
| [Carbon and oxygen isotopes of a carbonate, per sample](https://labweave.co/labs/market-rates/isotope-carbonate) | sample | $16.80 (8) |  |
| [Hydrogen and oxygen isotopes of water, per sample](https://labweave.co/labs/market-rates/isotope-water) | sample | $20 (6) |  |
| [Ellipsometer or profilometer](https://labweave.co/labs/market-rates/ellipsometer) | hour | $50 (5) |  |
| [Electron beam lithography](https://labweave.co/labs/market-rates/e-beam-lithography) | hour | $85 (6) | $251 (6) |
| [Mask aligner or photolithography](https://labweave.co/labs/market-rates/mask-aligner) | hour | $59 (6) | $105 (5) |
| [Plasma etching (RIE or DRIE)](https://labweave.co/labs/market-rates/dry-etch) | hour | $73 (6) | $145 (5) |
| [Film deposition (evaporator, sputter, ALD, CVD)](https://labweave.co/labs/market-rates/film-deposition) | hour | $58 (7) | $124 (6) |
| [Cleanroom access](https://labweave.co/labs/market-rates/cleanroom-access) | hour | $58 (6) | $108 (5) |
| [UV-Vis spectrophotometer](https://labweave.co/labs/market-rates/uv-vis) | hour | $50 (5) | $101 (5) |

### Staff time and analysis

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [Technical staff time](https://labweave.co/labs/market-rates/staff-time) | hour | $121 (132) | $150 (109) |
| [Training on an instrument](https://labweave.co/labs/market-rates/training) | hour | $85 (27) | $128 (22) |
| [Bioinformatics analysis](https://labweave.co/labs/market-rates/bioinformatics) | hour | $150 (15) | $150 (13) |

## Europe, in euros

| Service | Per | Other universities | Companies |
|---|---|---|---|
| [Confocal microscope, run by the user](https://labweave.co/labs/market-rates/confocal-user) | hour | €24 (18) | €87 (14) |
| [Spinning disk confocal](https://labweave.co/labs/market-rates/spinning-disk) | hour | €27 (6) |  |
| [Widefield fluorescence microscope](https://labweave.co/labs/market-rates/widefield) | hour | €14.17 (16) | €37 (11) |
| [Super-resolution microscope](https://labweave.co/labs/market-rates/super-resolution) | hour | €19.71 (6) | €79 (6) |
| [Multiphoton microscope](https://labweave.co/labs/market-rates/multiphoton) | hour | €25 (5) |  |
| [Light sheet microscope](https://labweave.co/labs/market-rates/light-sheet) | hour | €15.90 (7) | €75 (5) |
| [Image analysis workstation](https://labweave.co/labs/market-rates/image-workstation) | hour | €11.50 (8) |  |
| [Slide scanner time](https://labweave.co/labs/market-rates/slide-scanner-time) | hour |  | €41 (5) |
| [Stereo microscope](https://labweave.co/labs/market-rates/stereo-microscope) | hour | €10 (5) | €21 (5) |
| [Transmission electron microscope, run by the user](https://labweave.co/labs/market-rates/tem-user) | hour | €76 (9) | €175 (10) |
| [Scanning electron microscope, run by the user](https://labweave.co/labs/market-rates/sem-user) | hour | €50 (9) | €100 (9) |
| [FIB-SEM](https://labweave.co/labs/market-rates/fib-sem) | hour | €59 (5) | €197 (5) |
| [Cryo-EM at 300 kV (Titan Krios)](https://labweave.co/labs/market-rates/cryo-em-300kv) | day | €2,450 (5) |  |
| [Flow cytometer, run by the user](https://labweave.co/labs/market-rates/analyzer-user) | hour | €49 (9) | €96 (12) |
| [Flow cytometer, with staff](https://labweave.co/labs/market-rates/analyzer-staff) | hour |  | €143 (6) |
| [Cell sorting with an operator](https://labweave.co/labs/market-rates/sorter-staff) | hour | €90 (13) | €162 (15) |
| [Nanopore PromethION flow cell](https://labweave.co/labs/market-rates/promethion-cell) | flow cell | €1,160 (5) |  |
| [mRNA library preparation](https://labweave.co/labs/market-rates/mrna-library) | sample | €142 (5) |  |
| [Whole-genome DNA library preparation](https://labweave.co/labs/market-rates/dna-library) | sample | €107 (5) |  |
| [Paraffin processing and embedding](https://labweave.co/labs/market-rates/embedding) | block | €7.91 (5) |  |
| [H&E slide](https://labweave.co/labs/market-rates/he-stain) | slide | €4.08 (5) |  |
| [Micro-CT](https://labweave.co/labs/market-rates/mouse-ct) | hour | €100 (5) |  |
| [High-content imager](https://labweave.co/labs/market-rates/high-content-imager) | hour | €11.94 (5) |  |
| [Technical staff time](https://labweave.co/labs/market-rates/staff-time) | hour | €50 (23) | €86 (22) |
| [Training on an instrument](https://labweave.co/labs/market-rates/training) | hour | €53 (6) |  |
| [Bioinformatics analysis](https://labweave.co/labs/market-rates/bioinformatics) | hour | €70 (7) |  |

## Do companies pay more?

Of the 392 US cores in the data, 127 ask everyone outside the same price. The 168 that print a price for universities and one for companies ask companies 1.42 times as much, at the middle core.

## How it was made

- Every price was printed on the core's own public page on the day it was read. Two separate readings decided which service a price belongs to, and a third where they differed.
- A core counts once per service, with the middle of its own prices when it prints several. A rate that several cores of one institution share counts once.
- Prices for members, federal users and start-ups, discounts, night rates and bulk steps are left out.
- European prices are converted to euros at the European Central Bank's rate of 2026-12-24.
- A core sets its own prices, and its quote is what binds.

## Use it

- **You run a core:** [see where your own prices stand](https://labweave.co/labs/market-rates/core). The first three services are free. For a research office there is [one view of all cores of an institution](https://labweave.co/labs/market-rates/institution).
- **You set rates for outside customers:** [how to set external rates for a core facility](https://labweave.co/blog/core-facility-external-rates) explains the rules and the steps.
- **Compare labs side by side (44 experiments):** [compare US and European cores and CROs](https://labweave.co/labs/compare) by indicative published price range, typical turnaround time, accepted sample types, and automation.
- **Request structured quotes from commercial CROs:** [compare 356 contract research labs](https://labweave.co/labs/commercial) across sequencing, proteomics, assays, cell lines, organoids, and animal studies, and send one brief.
- **You buy lab work:** each service on [Labweave](https://labweave.co/labs/market-rates) shows cores from the lowest price to the highest, and every core's own price list has a link to the page it is printed on.
- **Interactive experiment cost calculators (32 experiments):** [add up a whole experiment](https://labweave.co/labs/cost-calculator) from live US core facility medians with copy-ready grant budget justification wording, including [X-ray crystallography](https://labweave.co/labs/cost-calculator/x-ray-crystallography), [NMR spectroscopy](https://labweave.co/labs/cost-calculator/nmr-spectroscopy), [PacBio Revio long-read sequencing](https://labweave.co/labs/cost-calculator/long-read-sequencing), [cryo-EM screening](https://labweave.co/labs/cost-calculator/cryo-em), [cleanroom and nanofabrication](https://labweave.co/labs/cost-calculator/nanofabrication-cleanroom), [materials characterization (XPS, XRD, AFM, FTIR)](https://labweave.co/labs/cost-calculator/materials-characterization), [protein biophysics (DLS and SAXS)](https://labweave.co/labs/cost-calculator/protein-binding-biophysics), and [mouse colony housing per diem](https://labweave.co/labs/cost-calculator/mouse-housing).
- **MCP server & technical guide:** query live core facility rates and commercial labs directly from Claude, Cursor, or Python via Labweave's keyless MCP server ([tutorial on DEV.to](https://dev.to/labweave/querying-live-research-core-facility-prices-and-listed-company-rd-pipelines-via-mcp-no-api-key-535c)).

A number that looks wrong is worth an issue here.

## Cite and license

Labweave. *Core facility market rates in the US and Europe* [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.25552409](https://doi.org/10.5281/zenodo.25552409)

The compiled data and this README are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Labweave is not connected to the facilities.

- **33 Standardized US Experiment Cost Models (93 configurations, CSV + JSON, CC BY 4.0):** `data/experiment-cost-models-33.csv` · Zenodo DOI https://doi.org/10.5281/zenodo.25644067 · Interactive calculators: https://labweave.co/labs/cost-calculator


![Commercial vs external university markups across US core facilities](https://raw.githubusercontent.com/founden-bot/core-facility-market-rates/main/charts/cost-models-33.png)

- **Figshare archive (33-Experiment US Cost Models + Markup Chart, CC BY 4.0):** [DOI 10.6084/m9.figshare.35494606](https://doi.org/10.6084/m9.figshare.35494606)

## Companion Labweave Open Datasets (CC BY 4.0)

- **Corporate R&D Publication Exposure (4,189 Listed Companies, 3.32M Papers, 20 Themes):** [Zenodo DOI 10.5281/zenodo.25631233](https://doi.org/10.5281/zenodo.25631233) | [Interactive rankings](https://labweave.co/companies) | [GitHub dataset](https://github.com/founden-bot/company-research-exposure)
- **French MESR CIR-Approved R&D Laboratories (2,932 Labs):** [Zenodo DOI 10.5281/zenodo.25644399](https://doi.org/10.5281/zenodo.25644399) | [CIR directory](https://labweave.co/fr/agrement-cir)
- **Free MCP Server & OpenBB Workspace Integration:** [labweave-mcp](https://github.com/founden-bot/labweave-mcp) | Endpoint `https://labweave.co/api/mcp`

## AI Experiment Validation Planner & Python/R CLI

Turn an AI prediction or computational biology finding into an ordered wet-lab validation plan matched to 356 US and European commercial CROs and university core facilities with published indicative prices, typical turnarounds, and quote links:

- Interactive web planner (free, no account): https://labweave.co/labs/plan
- Python CLI, R client, Google Colab notebook & keyless MCP server (MIT): https://github.com/founden-bot/labweave-mcp
- Self-serve Pro ($19/mo) and Lab Team ($59/mo) plans for saved plans, Word/Excel grant exports, and read-only lab share links: https://labweave.co/pricing#plans


## Commercial CRO Price & Turnaround Transparency (226 US & European Labs)

Across 226 verified US and European commercial CRO websites read in December 2026, only **43 (19%)** publish direct pricing and **72 (32%)** state turnaround times (0 of 21 organoid CROs and 2 of 33 animal-study CROs print a price).

![Price and turnaround transparency across 226 commercial CROs](docs/cro-transparency-2026.png)

- Browse all 226 commercial labs by service area: https://labweave.co/labs/commercial
- Antibody & protein production CROs (39 labs): https://labweave.co/labs/commercial/antibodies-proteins
- Plan a wet-lab validation workflow free (1 saved plan free; Pro $19/mo and Lab Team $59/mo add Word & Excel exports across calculators, rate sheets, CRO shortlists, lab comparisons, and journal lists): https://labweave.co/labs/plan and https://labweave.co/pricing

## New Open Datasets Added (26 December 2026, CC BY 4.0)

<!-- lab-space-prices:start -->
- **Shared lab and biotech incubator rents in the US and Europe** (23 Dec 2026 to 28 Dec 2026). 140 locations, 46 with at least one published price. The median for a full bench is $1,900 a month across 18 US locations.
  - [CSV](data/shared-lab-space-prices.csv) · [JSON](data/shared-lab-space-prices.json) · [Browse locations](https://labweave.co/labs/space) · [Calculate bench rent for your stay](https://labweave.co/labs/space#budget)
  - Each location contributes its lowest listed company rate for one full bench. A price per person, shared seat, member-only rate or disputed quote does not qualify. Private lab prices cover the whole room. Rates per bench in a private room and rates per unit of area are separate. Blank prices mean no comparable published rate. See rates_read for each check date and pricing_note for conflicting quotes.
  - [Cite the dataset](https://doi.org/10.5281/zenodo.25652815). The December 26 version counted a disputed rate in St. Louis. It also treated a fume cupboard at Alderley Park and a San Diego office package as private labs. This revision excludes them from those columns. [Original archive](https://zenodo.org/records/25652816).
  - [Monthly rent by US location](assets/shared-lab-space-pricing-2026.png)
<!-- lab-space-prices:end -->
- **US & European Commercial Biotech CRO Pricing and Turnaround Transparency (226 CROs across 14 service categories; 19.0% publish prices, 31.9% state turnarounds):**
  - Data: [`data/commercial-cro-transparency.csv`](data/commercial-cro-transparency.csv) · [`data/commercial-cro-transparency.json`](data/commercial-cro-transparency.json)
  - Zenodo DOI: https://doi.org/10.5281/zenodo.25652838 (record https://zenodo.org/records/25652839)
  - ELIXIR bio.tools: https://bio.tools/labweave_commercial_cro_directory · https://bio.tools/labweave_mcp_server
  - Interactive directory: https://labweave.co/labs/commercial

## Germany Forschungszulage 2026 (FZulG) Eligible EU/EEA CROs

Under Germany's 2026 *Forschungszulage* (FZulG §§ 2–4), outsourced research (*Auftragsforschung*) at EU/EEA labs counts at **70% plus a 20% overhead allowance (84% effective base)** up to EUR 12M/year, returning up to **29.4% for SMEs** (35% rate, max EUR 4.2M/yr) and **21.0% for large enterprises** (25% rate, max EUR 3.0M/yr).

- Dataset: [`data/germany-fzulg-2026-eu-eea-cros.csv`](data/germany-fzulg-2026-eu-eea-cros.csv) (61 verified EU/EEA commercial CROs, including 24 in Germany)
- Interactive German calculator: [labweave.co/de/forschungszulage](https://labweave.co/de/forschungszulage)
- Searchable EU/EEA lab directory: [labweave.co/de/auftragsforschung](https://labweave.co/de/auftragsforschung)
- Electrophysiology & patch clamp CRO comparison: [labweave.co/blog/electrophysiology-patch-clamp-cost](https://labweave.co/blog/electrophysiology-patch-clamp-cost)

![Contract Lab R&D Tax Credit Recovery 2026](charts/fzulg-2026-eu-cros.png)


## Q1 2027 Commercial CRO Directory (306 US & European Labs)

- Compare all 306 verified commercial CROs across 14 experiment areas (published prices, stated turnaround, GLP/GMP/ISO standards, accepted samples): https://labweave.co/labs/commercial?utm_source=github
- Request scoped quotes via free mutual-consent matching (shared only with labs you approve; direct quotes, you keep 100% of IP): https://labweave.co/labs/commercial?utm_source=github#quotes
- Open CSV & JSON dataset (CC BY 4.0, Zenodo v2): https://doi.org/10.5281/zenodo.25668798
- Commercial labs and CROs (free, non-exclusive referral terms): https://labweave.co/labs/for-providers?utm_source=github

## Q1 2027 Companion Benchmarks & Interactive Tools (Labweave)
- **Full Q1 2027 Biotech Commercial Labs (385), Core Rates (3,931), LIMS Contracts (289), and Preclinical Safety CSVs + Python Quote Benchmarker:** https://founden-bot.github.io/biotech-lab-rates-2027/ ([GitHub repo](https://github.com/founden-bot/biotech-lab-rates-2027))
- **Interactive Commercial Lab & Core Facility Excel Shortlist Builder (free 3-lab sample):** https://labweave.co/labs/compare/shortlist
- **LIMS & Lab Software Public Contract Benchmark (260 US + 29 EU public awards, median $26,262/yr):** https://labweave.co/labs/software
- **Keyless Remote MCP Endpoint (Claude, Cursor, scientific agents):** `https://labweave.co/api/mcp`
