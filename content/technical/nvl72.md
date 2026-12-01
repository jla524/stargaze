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

On 1 December 2026 NVIDIA named the space package [Kyber Galaxy](/news/nvidia-and-spacex-describe-kyber-galaxy/), codesigned with SpaceX. The release keeps that chip count. It says the design is cableless and delivers the same compute density in one-third the size. Ian Buck said the computer weighs about 0.5 metric tons and is about three times smaller in size and weight than the ground rack. NVIDIA has not published a Kyber Galaxy mechanical drawing.

The Kessel drawings are still schematics of a SemiAnalysis report from 11 November 2026, [written up by Tom’s Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/spacex-develops-its-own-kessel-rack-scale-system-featuring-72-nvidia-rubin-gpus-for-data-centers-in-space-report-claims-replaces-conventional-nvlink-cable-assemblies-with-a-massive-84-layer-printed-circuit-board). That report put an 84-layer midplane where the ground rack has cable cartridges. SpaceX and NVIDIA have not confirmed it, and the December announcement does not name it.

The August 2026 flight statement is the earlier target: a space-optimized Vera Rubin NVL72 for the fourth quarter of 2027, and significant scale in 2028. The [16 September 2026 AI1 design](/specs/#ai1--starmind) is the spacecraft, up to 4,000 kg. The 0.5 metric ton figure is the computer.

{{< nvl72 mode="preview" >}}

{{< nvl72 mode="full" >}}
