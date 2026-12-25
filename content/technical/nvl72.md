---
title: "How a Vera Rubin NVL72 is stacked"
date: 2026-12-01
description: "Nvidia’s documented Vera Rubin NVL72 rack, the 1 December 2026 Kyber Galaxy package, and the unconfirmed Kessel midplane."
hideAuthor: true
hideMeta: true
ShowReadingTime: false
build:
  list: never
  render: always
---

Nvidia’s DGX Vera Rubin NVL72 puts 72 Rubin GPUs and 36 Vera CPUs in one NVLink domain. The ground drawings follow the [DGX hardware guide](https://docs.nvidia.com/dgx/dgxvr-user-guide/hardware.html).

On 1 December 2026 NVIDIA named the space package [Kyber Galaxy](/news/nvidia-and-spacex-describe-kyber-galaxy/), codesigned with SpaceX. The [technical post](https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/) keeps that chip count and gives the blade split: 10 compute blades and 4 switch blades on the front, 8 compute blades and 5 switch blades on the rear, joined by a cableless NVLink midplane. Ian Buck said the computer weighs about 0.5 metric tons. The post targets one-third the mass and volume of the ground Oberon rack, and up to 3.6 exaflops of NVFP4 inference per satellite.

The November Kessel report, [written up by Tom’s Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/spacex-develops-its-own-kessel-rack-scale-system-featuring-72-nvidia-rubin-gpus-for-data-centers-in-space-report-claims-replaces-conventional-nvlink-cable-assemblies-with-a-massive-84-layer-printed-circuit-board), put all 18 compute trays on one face of an 84-layer board. NVIDIA’s caption is the split above, and it gives no layer count. The drawing on this page follows the caption.

The August 2026 flight statement is the earlier target: a space-optimized Vera Rubin NVL72 for the fourth quarter of 2027, and significant scale in 2028. The [16 September 2026 AI1 design](/specs/#ai1--starmind) is the spacecraft, up to 4,000 kg. The 0.5 metric ton figure is the computer.

{{< nvl72 mode="preview" >}}

{{< nvl72 mode="full" >}}
