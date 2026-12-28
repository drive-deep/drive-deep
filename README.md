<p align="center">
  <a href="https://tradeflash.online">
    <img src="./assets/banner-v3.svg" alt="Prabhat Ranjan — Senior Backend, Security & Quant Systems Engineer" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/drive-deep">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3200&pause=1000&color=38BDF8&center=true&vCenter=true&width=760&lines=Architecting+Multi-Tenant+NGFW+%26+Cloud+Security+Platforms;Building+Multi-Asset+Quantitative+%26+Systematic+Trading+Systems;Golang+%E2%80%A2+Python+%E2%80%A2+Linux+Networking+%E2%80%A2+Distributed+Systems+%E2%80%A2+DuckDB;300K%2B+PPS+Packet+Engine+%7C+246M%2B+Row+1-Min+Options+Backtester;Zero-to-One+Systems+Builder+%7C+IIIT+Allahabad" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/drive-deep/drive-deep/raw/main/resume_prabhat.pdf">
    <img src="https://img.shields.io/badge/Download-Resume%20PDF-0EA5E9?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Download Resume PDF" />
  </a>
  <a href="https://github.com/drive-deep/drive-deep/blob/main/resume_prabhat.pdf">
    <img src="https://img.shields.io/badge/View-Resume-1E293B?style=for-the-badge&logo=github&logoColor=38BDF8" alt="View Resume" />
  </a>
  <a href="https://tradeflash.online">
    <img src="https://img.shields.io/badge/TradeFlash-Live%20Platform-7C3AED?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="TradeFlash Live Platform" />
  </a>
  <a href="https://www.linkedin.com/in/prabhat-ranjan-47078414a">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:rprabhat760@gmail.com">
    <img src="https://img.shields.io/badge/Email-Reach%20Out-10B981?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### `>_` About Me

Senior Backend & Security Systems Engineer with **5+ years** building high-throughput distributed systems, multi-tenant cloud security platforms, and kernel-level networking products from **zero-to-one**.

```go
type Engineer struct {
    Name        string
    Focus       []string
    Strengths   []string
    Scale       string
    Philosophy  string
}

var Prabhat = Engineer{
    Name:       "Prabhat Ranjan",
    Focus:      []string{"Multi-Tenant NGFW", "Cloud SOAR SaaS", "Distributed Routing & HA", "Quantitative & Systematic Trading"},
    Strengths:  []string{"Golang", "Python", "Linux Namespaces / nftables / FRR", "DuckDB / Parquet", "Kafka / NATS JetStream", "Redis"},
    Scale:      "300K+ pps | 5TB+ daily traffic | 1000+ enterprise tenants | 5M+ alerts/day",
    Philosophy: "Fail-closed security, sub-millisecond hot paths, zero-downtime operations.",
}
```

---

### 📊 Impact at a Glance

| Domain | Headline Impact | Scale & Reliability |
| :--- | :--- | :--- |
| **Next-Gen Firewall (NGFW)** | Built zero-to-one (`50K+ LOC`), **5x throughput** (`60K → 300K pps`), **10x routing latency drop** | **50+ deployments**, `5TB+/day`, **99.99% HA** (`<3s` failover), **Rs. 20+ Cr** gov bids |
| **Multi-Tenant SOAR SaaS** | Re-architected single-tenant → multi-tenant cloud platform, **60% faster alerts** | **1000+ enterprises**, **5M+ alerts/day**, SOC 2 Type II, **$2M+ saved** |
| **Real-Time Telemetry & Observability** | Built streaming telemetry + Prometheus/Grafana/Kafka stack, **8x faster MTTR** (`2h → 15m`) | **500K+ events/min**, `<500ms` full-text query latency |
| **Enterprise Integrations & CI/CD** | Built **15+ security connectors** (Sentinel, CrowdStrike, Splunk, Palo Alto), **75% fewer deploy failures** | **$500K+ ARR**, Fortune 500 renewals, weekly → daily deploys |
| **Quantitative Trading Platform (`TradeFlash`)** | Architected end-to-end multi-asset systematic trading & **246M+ row 1-min options backtester** (`NSE`/`BSE`/`MCX`) | **5Y 1-min options & equity backtests** (`6/6 yrs green`, `+28%–35%` equity CAGR, post-slippage/STT), fail-closed WebSocket execution |

---

### 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,py,bash,linux,aws,docker,kubernetes,terraform,postgres,redis,kafka,prometheus,grafana,githubactions&theme=dark" alt="Core Tech Stack" />
</p>

| Layer | Technologies |
| :--- | :--- |
| **Languages** | `Golang (100K+ LOC)` • `Python` • `TypeScript` • `Bash` • `C++` |
| **Backend & APIs** | `Gin` • `Fiber` • `Chi` • `FastAPI` • `gRPC` • `REST` • `WebSockets` • `GORM` |
| **Networking & Security** | `Linux Namespaces` • `nftables / iptables` • `FRR (BGP / OSPF / RIP)` • `Keepalived (VRRP)` • `OAuth2 / JWT / mTLS` |
| **Messaging & Data** | `NATS JetStream` • `Apache Kafka` • `DuckDB / Parquet` • `Redis Cluster` • `PostgreSQL` • `MariaDB` • `ManticoreSearch` |
| **Cloud & DevOps** | `AWS (Lambda, EC2, S3, EKS, Step Functions, API Gateway)` • `Docker` • `Kubernetes` • `Helm` • `Terraform` • `GitHub Actions` • `ArgoCD` |
| **Observability** | `Prometheus` • `Grafana` • `Jaeger` • `Elasticsearch / Kibana` • `CloudWatch` |

---

### 🚀 Featured Systems & Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🛡️ <a href="https://github.com/drive-deep/waf">Multi-Tenant Virtual Firewall (WAF / NGFW)</a></h4>
      <p>Multi-tenant firewall isolation using Linux network namespaces, kernel-level <code>nftables/iptables</code> packet filtering, and high-throughput Go control plane.</p>
      <p><code>Golang</code> <code>Linux NetNS</code> <code>nftables</code> <code>Bash</code></p>
    </td>
    <td width="50%" valign="top">
      <h4>💸 <a href="https://github.com/drive-deep/money-transfer-system">Money Transfer System</a></h4>
      <p>Fault-tolerant backend ledger and transfer engine in Go designed for transactional consistency, concurrency safety, and clean microservice boundaries.</p>
      <p><code>Golang</code> <code>PostgreSQL</code> <code>ACID</code> <code>Microservices</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>⚡ <a href="https://github.com/drive-deep/task-microservice">Event-Driven Task & Auth Microservices</a></h4>
      <p>Distributed Go microservices (<a href="https://github.com/drive-deep/task-microservice">task</a> &amp; <a href="https://github.com/drive-deep/auth-microservices">auth</a>) built for scalable alert orchestration, RBAC/JWT security, and async worker pipelines.</p>
      <p><code>Golang</code> <code>Kafka</code> <code>JWT</code> <code>Distributed Systems</code></p>
    </td>
    <td width="50%" valign="top">
      <h4>📈 <a href="https://tradeflash.online">TradeFlash — Multi-Asset Quantitative Trading Platform</a></h4>
      <p>End-to-end systematic trading &amp; research engine across NSE/BSE options, MCX commodities, and equities: 246M+ row 1-min <code>DuckDB</code> backtesting with realistic slippage/tax modeling, fail-closed WebSocket/REST execution, automated regime shields (VRP/Instability), and open-source building blocks (<a href="https://github.com/drive-deep/strategy-orchastrator">orchestrator</a> &amp; <a href="https://github.com/drive-deep/stock_market_analyzer">analyzer</a>).</p>
      <p><code>Python</code> <code>Golang</code> <code>DuckDB</code> <code>PostgreSQL</code> <code>WebSockets</code> <code>React</code></p>
    </td>
  </tr>
</table>

---

### 📈 [TradeFlash (`tradeflash.online`)](https://tradeflash.online) — Quantitative Trading & Research Platform

End-to-end multi-asset systematic trading, backtesting, and risk-management platform built from scratch for Indian derivatives (`NSE` / `BSE` index options), commodities (`MCX`), and equities.

| Layer | Capabilities & Engineering Highlights |
| :--- | :--- |
| **Tick & Bar Research Engine** | `DuckDB` + Parquet 1-minute option-chain backtester (**246M+ rows** across 5 years of NIFTY, BANKNIFTY, SENSEX) with exact STT, GST, exchange fee, and `0.5%–1.0%` slippage modeling |
| **Multi-Asset Research Sleeves** | Uncorrelated systematic strategies across index derivatives, macro-event volatility, commodity trend, and equity factor/momentum — all validated out-of-sample with realistic brokerage, STT, GST & slippage |
| **Execution & Broker Gateway** | Unified `DEMO` / `LIVE` execution microservice (`FastAPI` + `PostgreSQL` + WebSocket live tick feeds) with fail-closed order validation, wing-first hedge leg sequencing, and bounded transient retries |
| **Risk Shields & Analytics** | Automated Volatility Risk Premium (`VRP`), Intraday Instability Shield, dynamic target-lock ratchets, real-time MTM & drawdown tracking, and automated Daily / Weekly / Monthly CSV/PDF/Email reporting |

#### 📊 Selected Backtested Strategy Highlights *(Post-Slippage, STT & Brokerage)*

| Strategy Sleeve | Market & Data | Horizon | Key Backtest Metrics | Robustness |
| :--- | :--- | :--- | :--- | :--- |
| **Systematic Index Volatility Harvesting** | NSE / BSE Index Options (1-min) | `2021 – 2026` (5Y) | **PF `1.53 – 3.11`** • `63% – 76%` Win Rate | **6/6 years profitable**, regime-shielded |
| **Index Momentum Breakout (Overnight)** | NSE / BSE Index Options (1-min) | `2021 – 2026` (5Y) | **PF `1.25 – 1.48`** • `1,600+` Trades | **6/6 years profitable**, survives `1%–2%` harsh slip |
| **Macro-Catalyst Volatility Sleeve** | NSE Index Options (1-min) | `2024 – 2026` *(5Y X-val)* | **`+46.5%` XIRR** • **PF `13.99`** • `72%` WR | Minimal capital tie-up, ultra-low drawdown |
| **Systematic Equity Factor & Accumulation** | NSE / BSE Equities (Daily) | `4 – 4.5 Years` | **`+28.5% – 35.2%` CAGR** • **PF `1.9 – 5.2`** | `17.2%` max DD (core), ex-outlier validated |

<sub>*Proprietary entry/exit parameters, strike rules, and live risk thresholds are intentionally omitted. Live execution & analytics run on [tradeflash.online](https://tradeflash.online).*</sub>

<details>
<summary><b>🔬 Expand TradeFlash Quant & Systems Deep-Dive</b></summary>
<br />

- **Microservice Architecture:** Decoupled services for **Broker Gateway** (WebSocket quotes, order routing, scrip master), **Strategy Executor** (scheduled & event-driven F&O/MCX execution, live risk monitors), **Equity Scanner & Factor Engine** (Stage-2 multi-factor, 16W/52W Dual-RS, 5m intraday momentum, steep-curve institutional accumulation), and **React/TypeScript Analytics UI**.
- **Research Rigor:** Out-of-sample validation, Monte Carlo & ex-outlier robustness checks, regime gating (`India VIX`, `20W/200D EMA`), and strict transaction-cost accounting before any strategy is promoted from research to forward paper/live execution.
- **Safety-First Live Controls:** Single-source per-strategy `demo`/`live` routing, fail-closed exit guards (never desyncing DB state on broker rejection), idempotent slot locks, and automated `15:15 IST` intraday square-off.

</details>

---

### 💼 Experience

| Role | Organization | Period | Focus |
| :--- | :--- | :--- | :--- |
| **Senior Software Engineer** | **Wijungle** | `May 2025 – Present` | Zero-to-one Multi-Tenant NGFW, 300K pps engine, HA (NATS + Keepalived), FRR routing, 500K events/min telemetry |
| **Software Development Engineer** | **Trellix / FireEye** | `Aug 2020 – May 2025` | Multi-tenant SOAR SaaS (1000+ tenants, 5M+ alerts/day), AWS serverless pipelines, 15+ security connectors, SOC 2 |
| **Software Engineer Intern** | **Samsung Research Institute** | `Jan 2020 – May 2020` | Python log automation for Cell Analyzer — cut manual triage from 4 hrs → 30 min across 50+ global engineers |

<details>
<summary><b>🔍 Expand Full Engineering Deep-Dive</b></summary>
<br />

#### **Wijungle — Senior Software Engineer** (`May 2025 – Present` • Gurugram)
- **Zero-to-One NGFW Architect:** Solely designed and built a production-ready Next-Gen Firewall platform (`0 → 50K+ LOC`, `95%+` test coverage, `50+` enterprise deployments) enabling **Rs. 20+ crore** in government contract bids under *Make in India*.
- **High-Throughput Data & Control Planes:** Built a `300K pps` packet processing engine (`<8ms` p99, **5x** speedup) handling `5TB+` daily traffic, Linux namespace multi-tenant isolation (`50+` VLOCs), and FRR dynamic routing (`BGP/OSPF/RIP`, `<100ms` convergence).
- **Enterprise HA & Real-Time Telemetry:** Engineered active-standby HA via **NATS JetStream + Keepalived (VRRP)** (`<3s` failover, `99.99%` SLA, zero data loss) and a `500K+ events/min` telemetry pipeline using **Redis Cluster + ManticoreSearch**.

#### **Trellix / FireEye — Software Development Engineer** (`Aug 2020 – May 2025` • Bengaluru)
- **Multi-Tenant SOAR Platform (TuAR):** Re-architected single-tenant orchestration into multi-tenant cloud SaaS serving **1000+ enterprise customers** and **5M+ alerts/day**, delivering **60% faster** alert response, SOC 2 Type II isolation, and **$2M+ cost savings** over 3 years.
- **Serverless Event Pipelines & Connectors:** Built multi-region AWS pipelines (`Lambda`, `Step Functions`, `API Gateway`, `S3`, `<200ms` p99) and **15+ enterprise security connectors** (Azure Sentinel, Splunk, CrowdStrike, VirusTotal, DarkTrace, Palo Alto) driving **$500K+ ARR**.
- **Reliability & Mentorship:** Cut MTTR **8x** (`2h → 15m`) with Prometheus/Grafana/Kafka, reduced DB load **70%** via Redis clustering, mentored **8+ engineers**, and led **300+ code reviews**.

#### **Samsung Research Institute — Software Engineer Intern** (`Jan 2020 – May 2020` • Bengaluru)
- Built a Python automation suite for **Cell Analyzer** processing global customer network logs, improving resolution efficiency by **35%** (`4h → 30m`) and adopted by **50+ support engineers** worldwide.

</details>

---

### 📈 GitHub Activity

<p align="center">
  <img height="175em" src="https://github-readme-stats.vercel.app/api?username=drive-deep&show_icons=true&count_private=true&theme=tokyonight&hide_border=true&bg_color=0D1526&title_color=38BDF8&icon_color=10B981&text_color=CBD5E1" alt="GitHub Stats" />
  <img height="175em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=drive-deep&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1526&title_color=38BDF8&text_color=CBD5E1" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=drive-deep&theme=tokyonight&hide_border=true&background=0D1526&ring=38BDF8&fire=10B981&currStreakLabel=38BDF8" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=drive-deep&bg_color=0D1526&color=38BDF8&line=10B981&point=E2E8F0&area=true&hide_border=true" alt="Contribution Activity Graph" />
</p>

---

### 🎓 Education & Highlights

- **B.E. in Electronics & Communication Engineering** — *Indian Institute of Information Technology (IIIT) Allahabad* (`2016 – 2020`, GPA `7.9/10`)
- **Problem Solving:** `500+` algorithmic problems solved across LeetCode & HackerEarth
- **Honors:** Top **1%** in JEE-Main (`AIR 15,773` / `1.5M` candidates) • Passed Samsung Advanced Software Competency Test (`2020`)
- **GitHub Badges:** Pull Shark (x2) • Pair Extraordinaire • Arctic Code Vault Contributor

---

<p align="center">
  <sub>Open to collaborating on high-throughput Go systems, network security, distributed architectures, and quantitative trading systems.</sub>
</p>
