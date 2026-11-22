\# Ticket 2 — Kitting out the new office



\## 1. What was asked

> \*\*From:\*\* Daniyar K. (Director)  

> \*\*Subject:\*\* computers for the new office  

>  

> We are opening the second office and need four computers — accountant, sales, web developer, designer. Budget 3,000,000 tenge for everything. Everyone says we should just buy the same four machines, is that right? Make sure they last a few years. Monitors included.



\---



\## 2. What was actually needed



\### Why four identical machines is wrong

Buying four identical PCs either wastes money or cripples productivity:

\* If we buy four entry-level office PCs (\~480k KZT each), the \*\*accountant\*\* works comfortably, but the \*\*sales manager\*\* hits RAM swapping with 40 browser tabs + video calls, the \*\*web developer\*\* hits severe RAM/disk bottlenecks running Docker containers, and the \*\*designer\*\* cannot run GPU-accelerated Adobe workflows without a discrete GPU.

\* If we buy four designer-grade workstations (\~1,020k KZT each), we exceed the \*\*3,000,000 KZT\*\* budget by over a million tenge while paying for RTX 4060 Ti GPUs that sit idle in 1C:Enterprise and Excel.



\### What the request left out

1\. \*\*Operating system licenses:\*\* Windows 11 Home licenses (82,990 KZT per seat at `shop.kz`) were not mentioned, yet accounting software in Kazakhstan requires Windows.

2\. \*\*Input devices, webcam, and cabling:\*\* Keyboards, mice, a webcam/headset for the sales manager's daily calls, surge protectors, and Ethernet patch cords (covered by our 142,680 KZT remaining buffer).

3\. \*\*Specific software stack \& workload intensity:\*\* Whether the designer edits 4K video or 2D vector/UI assets, whether the developer runs local Docker/VMs, and which accounting suite is used.

4\. \*\*Definition of "last a few years" \& upgradeability:\*\* A 3–4 year lifecycle requires avoiding soldered RAM, leaving upgrade headroom, and choosing reliable PCIe 4.0 NVMe SSDs and 80+ Bronze PSUs.

5\. \*\*Pre-built vs. custom assembly \& warranty logistics:\*\* Who assembles the machines and handles component warranties in Almaty.



\### What I would ask Daniyar vs. what I assumed instead

\* \*\*Questions I would ask Daniyar:\*\*

&#x20; 1. Does the accountant use local \*\*1C:Enterprise 8.3\*\* with Kazakhstani bank e-tokens (NCALayer/eGov), or a cloud-only service?

&#x20; 2. Does the designer work mainly in \*\*2D UI/print\*\* (Figma, Photoshop, Illustrator) or heavy \*\*3D/4K video rendering\*\* (Blender, After Effects)?

&#x20; 3. Does the developer need \*\*Windows\*\* for .NET/IIS work, or is \*\*Ubuntu Linux\*\* acceptable for web/Docker development?

&#x20; 4. Should the 3,000,000 KZT budget also cover keyboards, mice, webcams, and surge protectors?

\* \*\*What I assumed instead:\*\*

&#x20; 1. Assumed \*\*1C:Enterprise + bank tokens\*\* for the accountant ➔ budgeted licensed \*\*Windows 11 Home\*\* and a \*\*27" WQHD IPS\*\* monitor.

&#x20; 2. Assumed \*\*Windows 11\*\* for the sales manager (for Office/CRM compatibility) + \*\*32 GB DDR4 RAM\*\* for 40+ browser tabs and daily video calls.

&#x20; 3. Assumed \*\*Ubuntu Desktop 24.04 LTS\*\* is ideal for the web developer (saving 82,990 KZT in OS licensing to fund \*\*32 GB DDR5-6000\*\* and a \*\*27" WQHD IPS\*\* monitor).

&#x20; 4. Assumed \*\*2D graphic/UI design + 1080p/4K video editing\*\* for the designer ➔ budgeted an \*\*RTX 4060 Ti 8 GB\*\* and a \*\*27" WQHD IPS\*\* monitor.

&#x20; 5. Kept a \*\*142,680 KZT buffer\*\* below the 3,000,000 KZT limit to cover keyboards, mice, surge protectors, and patch cords.



\---



\## 3. What I did



I mapped each role's daily workload to its primary hardware bottleneck and allocated budget where it prevents swapping or UI lag, while saving on unneeded components (such as discrete GPUs for office roles and an OS license for the Linux developer machine). Every build meets the hard requirements (\*\*≥ 16 GB RAM, 1 TB NVMe SSD, licensed OS, 1 monitor\*\*), and all prices were verified in tenge on \*\*2026-11-22\*\* from \*\*Bely Veter (`shop.kz`)\*\*, which delivers across Almaty and Kazakhstan.



\* Detailed workload, bottleneck, and trade-off analysis: \[`builds.md`](./builds.md)

\* Full itemized pricing and vendor URLs: \[`budget.csv`](./budget.csv)



\### Answers to the Director's Three Questions



1\. \*\*Which machine will I upgrade first, 18 months from now, and why?\*\*  

&#x20;  The \*\*Accountant's PC\*\* (`accountant`), specifically upgrading \*\*RAM from 16 GB (2×8 GB) to 32 GB (2×16 GB)\*\* (or adding a secondary 1 TB SATA/NVMe drive for local 1C archive backups). While 16 GB is comfortable today, 1C:Enterprise databases, Chrome tax portals (ИС ЭСФ / Кабинет налогоплательщика), and Windows 11 cumulative updates steadily grow their memory footprint over 18–24 months.



2\. \*\*Pre-built vs. custom-built comparison (price, gains, and losses):\*\*  

&#x20;  Buying four comparable pre-built office/gaming PCs from a Kazakhstani vendor (e.g., HP ProDesk / Lenovo ThinkCentre for office roles + ASUS ROG / Lenovo Legion tower for the designer, plus separate monitors and Windows licenses) costs approximately \*\*3,150,000–3,450,000 KZT\*\* as of `2026-11-22` (exceeding the 3,000,000 KZT budget).  

&#x20;  \* \*\*What the company gains with pre-builts:\*\* Single-point-of-contact \*\*1–3 year whole-system warranty\*\*, zero assembly time, and factory burn-in testing.  

&#x20;  \* \*\*What the company loses:\*\* \*\*Component choice and upgrade path\*\* (pre-builts often ship with proprietary motherboards/PSUs, single-channel RAM, and lower-wattage power supplies that block future GPU/RAM upgrades), plus \*\*15–20% higher cost\*\* for the same effective performance.



3\. \*\*Who will complain about performance within a month, and about what?\*\*  

&#x20;  The \*\*Designer\*\* will complain first — specifically about \*\*scratch-disk / project load delays and RAM pressure when keeping Photoshop, Illustrator, Figma, and Premiere Pro open simultaneously\*\* with large multi-layer PSD/RAW assets. To stay within the 3,000,000 KZT office budget, I traded off a secondary scratch SSD and 64 GB RAM in favor of a single 1 TB NVMe drive and 32 GB DDR5; under heavy multi-app Adobe switching, Windows will page large PSD history states to the single SSD.



\---



\## 4. Evidence



\* \[`builds.md`](./builds.md) — Load, bottleneck, trade-off, and compatibility breakdown for all four workstations.

\* \[`budget.csv`](./budget.csv) — Itemized parts list in KZT with `shop.kz` links and `2026-11-22` check dates.

\* \[`evidence/pcpartpicker-links.md`](./evidence/pcpartpicker-links.md) — PCPartPicker compatibility and wattage check links for all four builds.

\* \[`evidence/vendor-quotes/`](./evidence/vendor-quotes/) — 16 dated screenshots of `shop.kz` product pages showing prices in tenge and system clock (`2026-11-22`).



\---



\## 5. What I would do differently

Next time, I would \*\*collect actual usage telemetry (or 1-week task lists) from existing employees before locking specs\*\*, and allocate \*\*120,000 KZT of the remaining budget buffer to a small 2-bay NAS (or UPS + external backup drive)\*\* for the accountant and designer so critical 1C ledgers and source design files have automated local redundancy rather than relying solely on single-drive workstation storage.

