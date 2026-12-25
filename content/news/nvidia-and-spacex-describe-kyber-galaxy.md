---
topics:
  - hardware
  - target
title: "NVIDIA and SpaceX Describe Kyber Galaxy, a Smaller NVL72"
date: 2026-12-01T16:00:00Z
displayDate: "Dec 1, 2026"
description: "NVIDIA and SpaceX described Kyber Galaxy, a cableless Vera Rubin NVL72 for orbit. The chip count matches the ground rack, 72 Rubin GPUs and 36 Vera CPUs. NVIDIA says the package is one-third the size. Ian Buck said it weighs about 0.5 metric tons."
source: "https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex"
icon: "🛰️"
bullets:
  - "Announced 1 December 2026 at GTC Washington. Kyber Galaxy is the compute piece of NVIDIA Space Computing, codesigned with SpaceX for satellites in low Earth orbit. No flight unit is in the announcement"
  - "The chip count is the terrestrial Vera Rubin NVL72: 72 Rubin GPUs and 36 Vera CPUs on one NVLink domain. NVIDIA’s technical post the same day puts 10 compute blades and 4 NVLink switch blades on the front face, and 8 compute blades and 5 switch blades on the rear, joined by a cableless NVLink midplane. It names ConnectX-9 SuperNICs and NVLink 6 switch chips, without a NIC count. It states up to 3.6 exaflops of NVFP4 inference per satellite, called 900× an H100"
  - "Ian Buck told journalists, in Reuters' account of a 30 November briefing, that the space version is about three times smaller in size and weight and weighs about 0.5 metric tons, and that NVIDIA aims to launch it in 2027. Constellation Research, from an analyst briefing the same day, reports the ground rack in that comparison at 1.5 metric tons. The 0.5 metric ton figure is the computer"
  - "Buck told analysts the thermals, the mechanicals, and the electricals were redesigned. The release says liquid-cooling loops and deployable radiators, on SpaceX satellites that are solar powered. NVIDIA's product page says partners supply the spacecraft, the solar arrays, and the cooling. The 16 September spacecraft figures stay up to 4,000 kg, 250 kW peak and 175 kW average"
  - "An 11 November report called Kessel put all 18 compute trays on one face of an 84-layer board and all 9 switch trays on the other. NVIDIA’s caption is the 10/4 and 8/5 split, and it gives no layer count. The layout is on the rack page"
  - "The 2027 window is the same season as the August company target of a fourth-quarter 2027 flight, with significant scale in 2028. It does not put AI1 on a manifest. The 25 November license dates are unchanged"
---

The technical post states up to 3.6 exaflops of NVFP4 inference per satellite, and calls that 900× an H100. That is an inference figure for this package. At the same 72 GPUs and 36 CPUs, a computer of about 0.5 metric tons is also about three times the compute per kilogram of a ground rack near 1.5 metric tons. That multiple is this site's reading of Buck's size-and-weight comparison.

The [rack page](/technical/nvl72/) draws the published faces. Scale-up is the NVLink midplane. Scale-out is the ConnectX-9 SuperNIC, with no published count. The cableless midplane is the Kyber architecture, so a ground hall can drop the same cartridges. Radiation hardening, the solar array, and the deployable radiators stay with the spacecraft. NVIDIA has not said this box will be installed in a terrestrial hall.

Heat rejection sits outside the 0.5 metric ton figure. Cold plates on each blade feed the customer’s radiators. The [16 September spacecraft](/specs/#ai1--starmind) remains a separate record.

[The technical post](https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/) has the faces, the midplane, ConnectX-9, and the 3.6 exaflop figure. [Reuters](https://www.reuters.com/business/media-telecom/nvidia-debuts-supercomputer-space-data-centers-amid-lawmakers-scrutiny-ceo-2026-12-01/) has the 0.5 metric ton figure and the 2027 window. [Constellation Research](https://www.constellationr.com/insights/news/nvidia-shrinks-vera-rubin-nvl72-system-space) has the 1.5 metric ton ground figure.
