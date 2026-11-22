# Ticket 2  Four Office Builds by Workload

All four builds satisfy the mandatory baseline requirements: ** 16 GB RAM**, **1 TB NVMe SSD**, **licensed OS**, and **one monitor per workstation**, while keeping the grand total under **3,000,000 KZT**.

---

## Build 1  Accountant (`accountant`)
* **Load:** 1C:Enterprise (1C:Бухгалтерия 8.3), Excel workbooks with 50,000+ rows, online banking portals, e-invoice web systems (ИС ЭСФ), PDF viewers, and local daily encrypted backups for 8 hours/day.
* **Bottleneck:** **Display workspace, storage reliability, and Windows OS compatibility**  not 3D graphics or high core count. Working with wide multi-column ledgers and side-by-side documents on a cramped screen causes eye strain and input errors, while 1C:Enterprise and Kazakhstani bank crypto-tokens (NCALayer) require native Windows.
* **Trade-off:** Chose an **Intel Core i3-12100** (4P/8T with integrated UHD 730 graphics) on a **Gigabyte H610M H V3 DDR4** board instead of a Core i5 or discrete GPU, saving ~90,000 KZT. Reallocated that budget into a **27-inch WQHD IPS monitor (Xiaomi G27Qi)** for sharp multi-column spreadsheet viewing and a licensed **Windows 11 Home** USB license.
* **Compatibility & Power:** LGA1700 CPU  H610M LGA1700 board; DDR4-3200  2 DDR4 slots; M.2 PCIe 4.0 x4 NVMe SSD  board M.2 slot; estimated peak load ~115 W  500 W MSI MAG A500N-H PSU.
* **Total:** **487,930 KZT** (`budget.csv`, rows 210)

---

## Build 2  Sales Manager (`sales`)
* **Load:** Cloud CRM (Bitrix24/amoCRM) in Chrome with 3545 open tabs, Excel price lists, WhatsApp/Telegram desktop clients, and 45 hours of Zoom/Teams video calls daily with screen sharing, often simultaneously.
* **Bottleneck:** **RAM capacity**, not CPU compute. Chrome with 40 tabs plus an active screen-sharing video call consumes ~1113 GB of physical RAM; on 16 GB, background tabs and OS services begin swapping mid-call, causing audio/video stutter.
* **Trade-off:** Selected an **AMD Ryzen 5 5600GT** (6C/12T with integrated Radeon Vega 7 graphics) on an **MSI B550-A PRO AM4 DDR4** board and a **24" IPS FHD monitor (iiyama ProLite XU2493HSU-B7)** instead of an AM5 DDR5 platform or 27" QHD screen, saving ~165,000 KZT. Invested that budget directly into **32 GB (216 GB) Kingston FURY Beast DDR4-3200** so the browser and video calls never hit swap.
* **Compatibility & Power:** AM4 Ryzen 5 5600GT  MSI B550-A PRO AM4 board; DDR4-3200  4 DDR4 slots; M.2 NVMe SSD  board M.2 slot; estimated peak load ~135 W  500 W MSI MAG A500N-H PSU.
* **Total:** **658,630 KZT** (`budget.csv`, rows 1119)

---

## Build 3  Web Developer (`developer`)
* **Load:** Docker containers (PostgreSQL, Redis, Nginx, backend API), VS Code / JetBrains IDE, local Node.js/Python build watchers, multiple browser instances for testing, and Git operations for 89 hours/day.
* **Bottleneck:** **RAM capacity and multi-core CPU / NVMe IOPS**. Running Docker containers, an IDE language server, and local databases simultaneously easily consumes 2024 GB of RAM and saturates disk I/O during package installs or container builds.
* **Trade-off:** Saved **82,990 KZT** on the OS license by deploying **Ubuntu Desktop 24.04 LTS** (free, open-source, commercially licensed under GPL/Canonical terms without per-seat fees, and native to Linux Docker containers without WSL2 overhead) and skipped a discrete GPU (using integrated Radeon graphics on **Ryzen 5 7600X**). Invested the saved budget into the modern **AM5 platform (MSI PRO B650M-B)**, **32 GB DDR5-6000**, a **PCIe 4.0 1 TB NVMe SSD**, and a **27" WQHD IPS monitor**.
* **Compatibility & Power:** AM5 Ryzen 5 7600X  MSI PRO B650M-B AM5 board; DDR5-6000  2 DDR5 slots; M.2 PCIe 4.0 x4 NVMe SSD  board M.2 slot; estimated peak load ~165 W  500 W MSI MAG A500N-H PSU.
* **Total:** **691,440 KZT** (`budget.csv`, rows 2028)

---

## Build 4  Graphic / UI Designer (`designer`)
* **Load:** Adobe Photoshop, Illustrator, Figma (multi-page design systems), Lightroom batch exports, and occasional 1080p/4K promo cuts in Premiere Pro for 8 hours/day.
* **Bottleneck:** **Color-accurate WQHD IPS display, GPU VRAM/CUDA acceleration, and scratch-disk bandwidth**. Without a high-resolution IPS panel, fine typography and colors suffer; without dedicated VRAM ( 8 GB), GPU-accelerated filters, neural tools, and large PSD canvases lag severely.
* **Trade-off:** Chose a **6-core Ryzen 5 7500F** (no integrated graphics) and **32 GB DDR5** instead of a Ryzen 7 or 64 GB RAM, saving ~90,000 KZT, and put that money into an **NVIDIA GeForce RTX 4060 Ti 8 GB** (for CUDA/Studio acceleration) and a **27-inch WQHD (25601440) IPS monitor (Xiaomi G27Qi)**.
* **Compatibility & Power:** AM5 Ryzen 5 7500F  MSI PRO B650M-B AM5 board; DDR5-6000  2 DDR5 slots; PCIe 4.0 x16 RTX 4060 Ti  board PCIe x16 slot; M.2 PCIe 4.0 x4 NVMe SSD  board M.2 slot; estimated peak load ~295 W  650 W 80+ Bronze MSI MAG A650BN PSU.
* **Total:** **1,019,320 KZT** (`budget.csv`, rows 2938)

---

## Summary Totals
* **Accountant:** 487,930 KZT
* **Sales Manager:** 658,630 KZT
* **Web Developer:** 691,440 KZT
* **Designer:** 1,019,320 KZT
* **Grand Total:** **2,857,320 KZT** *(142,680 KZT under the 3,000,000 KZT cap  leaves buffer for keyboards, mice, surge protectors, and Ethernet patch cords).*
