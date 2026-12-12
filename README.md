# India's UPI Growth & Transaction Economics (2016–2026)
### From Digital Payment Adoption to Merchant-Side Transaction Economics

**Author:** Kingkar Mandal | M.A. Economics (University of Calcutta) | Business & Data Analyst Portfolio  
**Tools Used:** Python (Pandas, NumPy, SciPy, Matplotlib) • MySQL 8.0 • Microsoft Excel • Power BI (DAX) + Interactive HTML Explorer  
**Complete Project Files (v2 Final PDF Report, 6-Slide Carousel, Excel Workbook, Python Notebook, SQL, CSV & Interactive HTML Dashboard):** https://drive.google.com/drive/folders/1fdr4CTM68Yy5_OAdKerX0j7AHMkjII3M

## Central Research Question
> *Is India's UPI growth translating into a meaningful shift towards merchant payments, or is transaction growth telling only part of the story?*

## Executive Verdict
Headline transaction volume tells only half the story. UPI scaled from **1.80 crore transactions (FY2016–17)** to **24,161.69 crore transactions worth ₹314.23 lakh crore (FY2025–26)** and is tracking an illustrative annualized extrapolation of **~28,602 crore in FY2026–27** (peaking at **25.47 billion in October 2026**, with November's average daily pace edging higher to **823.8M/day** vs. **821.5M/day** in October).

While **Person-to-Merchant (P2M)** payments now drive **63% of total volume**, they generate only **29% of total value** because **86% of P2M transactions are micro-payments below ₹500** (~131 billion annual sub-₹500 merchant transactions, or ~10.9 billion/month; implied P2M ticket size: **₹599** vs. **₹2,496** for P2P — a **4.17x gap**). Because direct MDR-based monetization is prohibited for UPI transactions up to ₹2,000 (covering all P2P and ~96% of P2M transactions, with MDR restricted to specified merchant transactions above ₹2,000), strategic monetization opportunities center on **Credit Lines on UPI, RuPay Credit on UPI, merchant working-capital lending, Soundbox SaaS, and UPI Lite offloading**.

## Key Verified Metrics (NPCI, RBI, MoF, PIB, ORF)
- **FY2025–26 Annual Scale:** 24,161.69 Cr transactions (+30.0% YoY) | ₹314.23 Lakh Cr value (+20.6% YoY) | 84% of Indian digital payment volume
- **5-Year CAGR (FY21–FY26):** 61.0% Volume / 50.3% Value
- **Blended Ticket-Size Pattern:** ₹1,838 (FY21 peak) → ₹1,301 (FY26) → ₹1,260 (Nov 2026) (-29.2% from peak; descriptive inverted-U pattern across 9 annual points)
- **P2M vs. P2P Benchmark (FY26):** P2M 63% Volume / 29% Value (86% < ₹500) | P2P 37% Volume / 71% Value (59% < ₹500)
- **Ecosystem Concentration:** 763 live banks (Nov 2026, official NPCI table) | PhonePe (45.64%) + Google Pay (32.26%) = 77.9% volume share | Top-3 HHI floor: 3,188

## Deliverables Included (via Google Drive Folder)
1. **11-Page Research Report (`India_UPI_Growth_Transaction_Economics_Report_v2_Final.pdf`)**
2. **6-Slide LinkedIn Carousel (`India_UPI_LinkedIn_Carousel_6Slides_v2_Final.pdf`)**
3. **Dynamic Excel Workbook (`India_UPI_Analytics_Workbook.xlsx`)** — 4 sheets with live formulas and native charts
4. **MySQL 8.0 Query Script (`upi_analytics_queries.sql`)** — star schema, joins, CTEs, window functions, and HHI
5. **Executed Python Notebook (`India_UPI_Transaction_Economics.ipynb`)** — Pandas, SciPy, Matplotlib
6. **Cleaned Master Dataset (`India_UPI_Dataset_2016_2026.csv`)** — ready for Power BI Desktop import
7. **Interactive HTML Visual Explorer + Power BI DAX Pack (`India_UPI_PowerBI_Dashboard.html`)** — browser-based dashboard preview + ready-to-paste Power BI DAX measures (not a native `.pbix` binary)

## Methodology & Data Coverage Note
Official public NPCI/PIB P2P vs. P2M splits and ticket-size bands (<₹500 / >₹500) are published as aggregate FY2025–26 benchmarks rather than a complete 2016–2026 monthly series. No synthetic monthly splits were fabricated; blended ATS is presented as an exploratory longitudinal indicator rather than causal proof of QR adoption alone.
