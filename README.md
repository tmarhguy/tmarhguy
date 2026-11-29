<div align="center">

# Tyrone Marhguy

**Computer Engineering · University of Pennsylvania**

_RTL · FPGA · RTL-to-GDS · verification_

<br />

[![tmarhguy.com](https://img.shields.io/badge/tmarhguy.com-visit-1b2fbf?style=flat-square&labelColor=f2f1ec&color=0e1116)](https://tmarhguy.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-profile-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/tmarhguy)
[![Email](https://img.shields.io/badge/email-tmarhguy%40engineering.upenn.edu-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:tmarhguy@engineering.upenn.edu)

</div>

<img src="public/images/me.jpg" alt="Tyrone Marhguy" width="220" align="right" />

**I build computer systems from discrete MOSFETs through RTL-to-GDS flows.**

I am a Computer Engineering junior at the [University of Pennsylvania](https://www.upenn.edu) specializing in computer architecture, RTL design, and hardware verification. I thrive at the intersection of hardware and software—architecting boards, writing SystemVerilog, and building the constrained-random environments that prove them.

- **Currently:** Computer Engineering junior at the [University of Pennsylvania](https://www.upenn.edu) — RTL · FPGA · RTL-to-GDS.
- **Previously:** Software Engineer at [Aragorn AI](https://www.aragorn.ai). Hardware & Firmware Engineer at [Vero Electric](https://veroelectric.com/) (PCB design & Board bring-up).

## Open Source Contributions

- **[Coyote](https://github.com/fpgasystems/Coyote)** [![GitHub stars](https://img.shields.io/github/stars/fpgasystems/Coyote?style=flat-square)](https://github.com/fpgasystems/Coyote/stargazers) — Drops stale RDMA metadata and the unused RAW path [![merged · 0.3.0](https://img.shields.io/badge/merged%20·%200.3.0-d6dcfa?style=flat-square)](https://github.com/fpgasystems/Coyote/pull/259) · [#259](https://github.com/fpgasystems/Coyote/pull/259)
- **[LibreLane](https://github.com/librelane/librelane)** [![GitHub stars](https://img.shields.io/github/stars/librelane/librelane?style=flat-square)](https://github.com/librelane/librelane/stargazers) — Fixes `chk.rpt` so **pre- and post-synth errors both count**; [![shipped as 3.0.10](https://img.shields.io/badge/shipped%20as%203.0.10-d6dcfa?style=flat-square)](https://github.com/librelane/librelane/releases/tag/3.0.10) · [#1016](https://github.com/librelane/librelane/pull/1016)
- **[LibreLane](https://github.com/librelane/librelane)** [![GitHub stars](https://img.shields.io/github/stars/librelane/librelane?style=flat-square)](https://github.com/librelane/librelane/stargazers) — Fixes Yosys ≥ 0.68 `abc -fast` so **synthesis does not die**; [![shipped as 3.0.8](https://img.shields.io/badge/shipped%20as%203.0.8-d6dcfa?style=flat-square)](https://github.com/librelane/librelane/releases/tag/3.0.8) · [#1015](https://github.com/librelane/librelane/pull/1015)
- **[Verilator](https://github.com/verilator/verilator)** [![GitHub stars](https://img.shields.io/github/stars/verilator/verilator?style=flat-square)](https://github.com/verilator/verilator/stargazers) — Fixes Linux peak-memory stats so **`--stats` matches real RSS** · [#8070](https://github.com/verilator/verilator/pull/8070)
- **[OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD)** [![GitHub stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenROAD?style=flat-square)](https://github.com/The-OpenROAD-Project/OpenROAD/stargazers) — Fixes `MINWIDTH WRONGDIRECTION` so **production LEF files load** · [#11107](https://github.com/The-OpenROAD-Project/OpenROAD/pull/11107)
- **[OpenFPGA](https://github.com/lnis-uofu/OpenFPGA)** [![GitHub stars](https://img.shields.io/github/stars/lnis-uofu/OpenFPGA?style=flat-square)](https://github.com/lnis-uofu/OpenFPGA/stargazers) — Fixes contribution and interconnect docs so **syntax matches the parser** · [#2682](https://github.com/lnis-uofu/OpenFPGA/pull/2682) · [#2683](https://github.com/lnis-uofu/OpenFPGA/pull/2683)

**[Build log →](https://tmarhguy.com/projects/#open-source-title)**

## Working on

Highlights below — **[all projects →](https://tmarhguy.com/projects/)** · **[full résumé →](https://tmarhguy.com/resume/)**

**Hardware**

- **[Tomato](https://tomato.tmarhguy.com)** ([GitHub](https://github.com/tmarhguy/tomato)) — custom 32-bit CPU · discrete logic through PCB tapeout
- **[Pineapple GPU P1](https://github.com/tmarhguy/PineappleGPU)** ([Manual](https://tmarhguy.github.io/gpu/)) — programmable 3D GPU on Nexys A7-100T · rendered on silicon
- **[16-Bit MAC (Sky130)](https://github.com/tmarhguy/mac)** ([Manual](https://tmarhguy.github.io/mac/)) — BFloat16 MAC · OpenLane · TinyTapeout
- **[100 Mbps UDP/IP Stack](https://github.com/tmarhguy/udp-stack)** — RMII/MAC/ARP/IP/UDP · sub-200 ns loopback
- **[16×4 SRAM](https://github.com/tmarhguy/64b-sram)** — 6T macro in 22 nm HP · StrongARM sense amp · 4.571 GHz fmax
- **[SRAM-Based 4-bit MAC — ESE 5700](https://tmarhguy.github.io/mac-unit/)** ([GitHub](https://github.com/tmarhguy/mac-unit)) — 6T cell, 16×4 macro, 17-cycle dot product · GPDK 18 nm
- **[NASDAQ ITCH 5.0 Parser](https://github.com/tmarhguy/itch-hw)** — market-data FPGA on Artix-7 · cocotb
- **[Out-of-Order RISC-V CPU](https://github.com/tmarhguy/riscv)** ([Manual](https://tmarhguy.github.io/riscv/)) — RV64IMAC · 2-wide superscalar out-of-order · Tomasulo + ROB/LSQ · AXI4-Lite
- **[8-Bit Discrete ALU](https://alu.tmarhguy.com)** — 3,488 MOSFETs · 1.24M+ automated test vectors
- **[SPICE Automation](https://github.com/tmarhguy/spice-automation)** — NGSpice fmax binary search · parametric PPA sweeps

**Software & systems**

- **[SeaLion](https://github.com/tmarhguy/sealion-search-engine)** ([Manual](https://tmarhguy.github.io/sealion/)) — full-text search engine from first principles · BM25 · Rust
- **[FramePort](https://tmarhguy.github.io/frameport/)** ([GitHub](https://github.com/tmarhguy/frameport)) — HDMI/USB capture in VS Code · PNG screenshots · silent MP4 recording · [![Open VSX version](https://img.shields.io/open-vsx/v/tmarhguy/frameport?style=flat-square)](https://open-vsx.org/extension/tmarhguy/frameport) [![Open VSX downloads](https://img.shields.io/open-vsx/dt/tmarhguy/frameport?style=flat-square)](https://open-vsx.org/extension/tmarhguy/frameport)
- **[Lobster](https://github.com/tmarhguy/lobster)** ([Manual](https://tmarhguy.github.io/lobster/)) — systems language + optimizing compiler for dual-LUT3/Tomato · Rust
- **[Envelop](https://envelop.tmarhguy.com)** ([GitHub](https://github.com/tmarhguy/envelop)) — browser-to-FPGA remote compute for Tomato · verified BLE · labeled Physical/Virtual
- **[FigDB](https://github.com/tmarhguy/figDB)** ([Manual](https://tmarhguy.github.io/figDB/)) — transactional database from first principles · LSM + WAL · Rust
- **[Mango Tools](https://github.com/tmarhguy/tools)** — offline CLI for PDF, media & images
- **[Orange Metrics API](https://github.com/tmarhguy/metrics-api)** — Vivado & OpenLane PPA ingestion · FastAPI · PostgreSQL · Docker
- **[QueuePaste](https://github.com/tmarhguy/QueuePaste)** — macOS clipboard queue · ⌥ Space to paste
- **[Music & You](https://github.com/tmarhguy/music-and-you)** — personality from Spotify listening · Next.js · scikit-learn
- **[UniBridge Ghana](https://github.com/tmarhguy/unibridgeGhana)** — university admissions platform · FastAPI · PostgreSQL
- **[SVD Compression Engine](https://svd.tmarhguy.com)** — cache-optimized matrix ops from scratch

## Past Experience

- **[Aragorn AI](https://www.aragorn.ai/)** — Software Engineer Intern · May–Aug 2026 · production backends & APIs
- **[Vero Electric](https://veroelectric.com/)** — Hardware & Firmware Engineer · battery management infrastructure · May–Aug 2026
- **[Howard STEM Achievers](https://education.howard.edu/affiliated-programs/stem-summer-camp-verizon-innovative-learning)** — STEM Instructor · AR/VR · Jun–Jul 2026
- **[Fife-Penn](https://fife.cis.upenn.edu/)** — Programming & Engineering Instructor · Feb–May 2025
- **[Penn Engineering](https://www.upenn.edu)** — CIS 1100 Teaching Assistant

## Skills

**Hardware** · SystemVerilog · UVM / SVA · cocotb · Verilator · SymbiYosys · Questa · Vivado · Yosys / nextpnr · RISC-V · Wishbone · Digital · KiCad · LibreLane / OpenROAD / Sky130 · NGSpice · embedded C/C++ · SPI/I²C · Arduino  
**Software** · Python · C/C++ · TypeScript · Next.js · Swift · FastAPI · PostgreSQL · Pytest · Docker  
**Practice** · constrained-random + golden-model scoreboards · formal (SymbiYosys) · timing closure · board bring-up · FOSS FPGA bring-up

## Press

<p align="center">
  <a href="https://3news.com/news/education/tyrone-marhguy-guba-award"><img src="https://img.shields.io/badge/3News-GUBA%202026-1b2fbf?style=flat-square&labelColor=0e1116" alt="3News · GUBA 2026" height="24" /></a>
  &nbsp;
  <a href="https://www.graphic.com.gh/news/general-news/tyrone-marhguy-named-as-recipient-of-guba-2026-frontier-innovation-award.html"><img src="https://img.shields.io/badge/Graphic-Online-c8102e?style=flat-square" alt="Graphic Online" height="24" /></a>
  &nbsp;
  <a href="https://gubaawards.com/2026-winners/"><img src="https://img.shields.io/badge/GUBA-Frontier%20Innovation-0e1116?style=flat-square&labelColor=f2f1ec&color=1b2fbf" alt="GUBA Frontier Innovation Award" height="24" /></a>
  &nbsp;
  <a href="https://apnews.com/article/africa-religion-education-ghana-186c67bd473f892c054e5d1f9368b555"><img src="https://img.shields.io/badge/AP-FF322E?style=flat-square&logo=apnews&logoColor=white" alt="Associated Press" height="24" /></a>
  &nbsp;
  <a href="https://www.voanews.com/a/rastafarian-teen-fights-to-keep-dreadlocks/6276979.html"><img src="https://img.shields.io/badge/VOA-0033A0?style=flat-square&logo=voiceofamerica&logoColor=white" alt="Voice of America" height="24" /></a>
  &nbsp;
  <a href="https://www.dw.com/en/ghana-rastafarians-start-school-after-court-victory/video-57864466"><img src="https://img.shields.io/badge/DW-00A5E5?style=flat-square&logo=deutschewelle&logoColor=white" alt="Deutsche Welle" height="24" /></a>
  &nbsp;
  <a href="https://www.bbc.com/pidgin/world-57306291"><img src="https://img.shields.io/badge/BBC-000000?style=flat-square&logo=bbc&logoColor=white" alt="BBC" height="24" /></a>
  &nbsp;
  <a href="https://en.wikipedia.org/wiki/Tyrone_Marhguy"><img src="https://img.shields.io/badge/Wikipedia-000000?style=flat-square&logo=wikipedia&logoColor=white" alt="Wikipedia" height="24" /></a>
</p>

<div align="center">

![Profile views](https://komarev.com/ghpvc/?username=tmarhguy&label=profile%20views&color=6e7681&style=flat-square)

</div>

## This repository

Source for **[tmarhguy.com](https://tmarhguy.com)**. Setup, commands, and credits: [`docs/getting-started.md`](./docs/getting-started.md).

Licensed under the [MIT License](./LICENSE).
