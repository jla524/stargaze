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
  - "The chip count is the terrestrial Vera Rubin NVL72: 72 Rubin GPUs and 36 Vera CPUs on one NVLink domain. NVIDIA says the package is cableless and delivers the same compute density in one-third the size, with radiation tolerance, single-event upset recovery, and low-outgas materials. The release gives no new FLOPS, memory, or power figure"
  - "Ian Buck told journalists, in Reuters' account of a 30 November briefing, that the space version is about three times smaller in size and weight and weighs about 0.5 metric tons, and that NVIDIA aims to launch it in 2027. Constellation Research, from an analyst briefing the same day, reports the ground rack in that comparison at 1.5 metric tons. The 0.5 metric ton figure is the computer"
  - "Buck told analysts the thermals, the mechanicals, and the electricals were redesigned. The release says liquid-cooling loops and deployable radiators, on SpaceX satellites that are solar powered. NVIDIA's product page says partners supply the spacecraft, the solar arrays, and the cooling. The 16 September spacecraft figures stay up to 4,000 kg, 250 kW peak and 175 kW average"
  - "An 11 November report called Kessel described an 84-layer midplane in place of the ground rack's NVLink cable cartridges. SpaceX and NVIDIA have not confirmed that board. This announcement says the design is cableless and does not name it"
  - "The 2027 window is the same season as the August company target of a fourth-quarter 2027 flight, with significant scale in 2028. It does not put AI1 on a manifest. The 25 November license dates are unchanged"
---

The performance claim is the same Vera Rubin NVL72 in a smaller, lighter package. NVIDIA does not say the Rubin GPU is faster in this box. At the same 72 GPUs and 36 CPUs, a computer of about 0.5 metric tons is about three times the compute per kilogram of a ground rack near 1.5 metric tons. That multiple is this site's reading of Buck's size-and-weight comparison. It is not a published FLOPS ratio.

The mechanism NVIDIA names is the package. The [ground rack](/technical/nvl72/) carries NVLink in four rear cable cartridges. Kyber Galaxy is cableless. Buck's line to analysts is that the thermals, the mechanicals, and the electricals were redesigned for a compact space-qualified platform. NVIDIA has not published the drawing, so the missing kilograms are not assigned to a particular board, manifold, or power shelf. The Kessel midplane remains an unconfirmed report of one way to drop those cartridges.

Heat rejection sits outside the 0.5 metric ton figure. The release puts liquid-cooling loops and deployable radiators on the satellite, and NVIDIA says the partner supplies that cooling along with the solar arrays. The [16 September spacecraft](/specs/#ai1--starmind) remains a separate record.

[Reuters](https://www.reuters.com/business/media-telecom/nvidia-debuts-supercomputer-space-data-centers-amid-lawmakers-scrutiny-ceo-2026-12-01/) has the 0.5 metric ton figure and the 2027 window. [Constellation Research](https://www.constellationr.com/insights/news/nvidia-shrinks-vera-rubin-nvl72-system-space) has the 1.5 metric ton ground figure and the redesign quote. The layout page keeps the ground rack and the Kessel schematic apart from this announcement.
