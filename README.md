<div align="center">

# Navid Nouraei · `@nvdiw`

### Python Backend Engineer · Automation & Trading Systems · Performance Engineering

I design systems that turn research into reliable production software — from multi-year market simulation and intelligent parameter search to live exchange execution and multi-user web platforms.

[![Website](https://img.shields.io/badge/Live_Product-magnal.ir-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.magnal.ir)
[![GitHub](https://img.shields.io/badge/GitHub-nvdiw-181717?style=for-the-badge&logo=github)](https://github.com/nvdiw)
[![Telegram](https://img.shields.io/badge/Telegram-@nvdiw-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/nvdiw)

[English](#english) · [فارسی](#فارسی)

</div>

---

## Engineering at a glance

| What I build | Engineering depth | Product impact |
|---|---|---|
| High-performance research engines | Multiprocessing, vectorization, caching, resumable optimization | Years of market data become actionable strategy parameters |
| Production trading automation | REST APIs, state recovery, idempotency, ownership checks, risk controls | Strategies can execute and recover safely in real exchange accounts |
| Multi-user Django platforms | Authentication, encrypted credentials, dashboards, observability, SEO | One strategy can be operated, monitored, and distributed as a product |

> My core project ecosystem has been under continuous development for approximately **1.5 years**. It connects research, simulation, live execution, data persistence, monitoring, and user-facing product design in one end-to-end engineering workflow.

```mermaid
flowchart LR
    A[4–5 Years of OHLCV Data] --> B[Backtest Trade Engine]
    B --> C[Optimization & Robust Validation]
    C --> D[Selected Strategy Parameters]
    D --> E[Toobit Live Execution Bot]
    D --> F[Magnal Platform]
    F --> G[Multi-user Trade Mirroring]
    F --> H[Dashboards & Bitcoin Intelligence]
    F --> I[Signals & Content Distribution]
```

---

<a id="english"></a>

# English

## Flagship engineering ecosystem

### 1. [Backtest Trade Engine](https://github.com/nvdiw/backtest_trade_engine)

**A research-grade, candle-by-candle backtesting and parameter-optimization engine for leveraged trading strategies.**

The engine evaluates roughly four to five years of historical market behavior, searches large parameter spaces, and ranks configurations using both profitability and risk-aware quality metrics. The goal is not simply to find the highest historical return; it is to identify parameter sets that remain stable across different market regimes and unseen periods.

This project began as **`backtest_traderbot`**. After completing the first-generation engine, I preserved V1 as a historical milestone and continued development under the new name **`backtest_trade_engine`**. It has been an active engineering effort for around 1.5 years and continues to evolve every day.

#### How the optimizer searches for strong parameters

- **Smart adaptive search:** exploration, elite selection, mutation, crossover, local refinement, and duplicate suppression.
- **Grid search:** exhaustive Cartesian evaluation for smaller or tightly controlled parameter spaces.
- **Successive Halving:** inexpensive early-stage tests eliminate weak candidates before costly full-history evaluation.
- **Extra Trees surrogate model:** learns nonlinear parameter interactions and guides candidate selection toward predicted quality and model uncertainty while preserving random exploration.
- **Space-filling and random exploration:** improves coverage and reduces dependence on a narrow local optimum.
- **Multiprocessing workers:** evaluate candidates concurrently while reusing cached market data and indicators.
- **Staged optimization:** separately refines signal, exit, risk, RSI, and scale-in parameter families.
- **Walk-forward and out-of-sample validation:** evaluates finalists across chronological, non-overlapping market windows.
- **Robustness controls:** random-window audits, moving-block bootstrap confidence intervals, Deflated Sharpe Ratio, CSCV/PBO diagnostics, parameter-stability checks, embargo periods, and a sealed holdout that cannot feed results back into optimization.
- **Resumable research:** atomic checkpoints, candidate history, Hall of Fame snapshots, and restart-safe continuous optimization.

#### Exchange-grade simulation

The execution engine is designed to behave much closer to an exchange than a simplified “buy here, sell there” backtest:

- Signals are only known after a candle closes; execution occurs at the next eligible candle open to prevent look-ahead bias.
- Long and short positions, margin, leverage, position sizing, scale-ins, partial portfolio allocation, and monthly risk controls are modeled explicitly.
- Entry/exit fees, slippage, funding costs, liquidation fees, maintenance margin, and intrabar liquidation checks use the candle high/low.
- Realized and unrealized PnL, equity, locked/free balance, fee-free comparison balance, drawdown, profit factor, expectancy, Calmar ratio, win rate, and monthly consistency are tracked independently.
- Every experiment can produce structured JSON, CSV, formatted Excel workbooks, charts, trade reasons, checkpoints, and ranked parameter reports.

**Engineering highlights:** Python, NumPy, pandas, multiprocessing, SQLite/CSV/XLSX reporting, deterministic experiments, automated tests, profiling, caching, and performance-oriented data structures.

---

### 2. [Toobit 8 Percent](https://github.com/nvdiw/toobit_8percent)

**A stateful live-trading execution bot that runs optimized strategies against the real Toobit Futures API.**

`toobit_8percent` is the bridge between research and real execution. It consumes strategy parameters selected by the backtesting engine and is responsible for the operational lifecycle of a trade:

- Fetch and validate market candles and calculate EMA/MA/ADX/ATR/volume-based signals.
- Open and close real long/short positions through authenticated Toobit REST APIs.
- Calculate exchange-compatible quantity, margin, leverage, fees, PnL, and balances.
- Assign bot-owned client order IDs and avoid interfering with manually opened positions.
- Persist orders, balances, runtime flags, cooldowns, monthly locks, and candle data in SQLite.
- Restore open positions and critical strategy state after a restart.
- Reconcile local records with exchange state and fail safely when order ownership cannot be verified.
- Produce structured logs, trade reports, database history, and Telegram notifications.
- Apply operational risk controls such as monthly profit caps, cooldowns, loss-based trade skipping, and drawdown monitoring.

This project demonstrates production API integration, fault-tolerant state management, financial calculation accuracy, observability, and the discipline required when software can affect real funds.

---

### 3. [Magnal](https://github.com/nvdiw/magnal) · [Live website](https://www.magnal.ir)

**A full-stack, multi-user algorithmic-trading platform built with Django.**

Magnal turns the execution bot into a managed web product. It contains its own master strategy runtime, opens and closes real Toobit positions, stores the complete execution history, and exposes operational and market intelligence through a public website and private management dashboards.

#### Product capabilities

- **Central master strategy:** calculates one authoritative signal and mirrors eligible actions to multiple enabled users.
- **Multi-account execution:** users provide their own Toobit API credentials; each trade is executed inside the user’s own exchange account with isolated balance, order, runtime, and mirror state.
- **Secure account onboarding:** credential validation, masked API information, duplicate-account protection, account health status, and explicit bot enable/disable controls.
- **Virtual exchange wallet:** a demo/master portfolio whose margin, leverage, fees, PnL, balances, and trade lifecycle follow the same accounting model as the live Toobit path.
- **Robot and user administration:** account management, bot status, execution attempts, event logs, support workflow, owner console, user management, analytics, and manual emergency actions.
- **Bitcoin market intelligence:** multi-timeframe technical indicators, trend and volatility analysis, support/resistance, Fear & Greed data, and separate 24-hour and 7-day scenario models.
- **Automated signal publishing:** open/close events generate public Persian signal pages, structured text, lightweight WebP cards, SEO metadata, and an owner-controlled manual publishing workflow.
- **Multi-channel distribution:** website and Telegram delivery are automated; generated social cards and publishing architecture provide an Instagram-ready distribution workflow.
- **Reliability controls:** idempotent trade mirroring, failed-execution retries, master/account ownership tracking, restart-safe state, audit trails, and extensive automated tests.
- **Public product engineering:** responsive UI/UX, blog and signal CMS features, sitemap/structured metadata, IndexNow integration, analytics, comments, likes, and public performance views.

Magnal is the clearest example of how I work: I can move from low-level financial calculations and background workers to databases, APIs, security boundaries, dashboards, SEO, and polished user-facing interfaces.

---

## What these projects demonstrate

- Designing a product as a set of clear layers: **research → strategy → risk → execution → persistence → monitoring → user experience**.
- Converting experimental Python code into testable, restart-safe, production-oriented services.
- Optimizing CPU-heavy workflows through multiprocessing, vectorization, caching, bounded history, and careful profiling.
- Modeling real financial state without losing track of fees, margin, locked capital, order ownership, or failure recovery.
- Working across backend, data, automation, frontend, SEO, infrastructure, and operational tooling.
- Making technical decisions that can be explained to engineers and translated into visible product value for users and stakeholders.

## Technology stack

| Area | Technologies and practices |
|---|---|
| Backend | Python, Django, REST APIs, background management commands, authentication and authorization |
| Data & research | pandas, NumPy, SQLite, OHLCV pipelines, statistical validation, CSV/JSON/XLSX |
| Performance | Multiprocessing, vectorization, caching, profiling, checkpointing, bounded-memory workflows |
| Trading systems | Toobit Futures API, long/short execution, leverage, margin, fees, slippage, funding, liquidation, PnL |
| Frontend & product | HTML, CSS, JavaScript, responsive UI/UX, dashboards, SEO, structured data |
| Reliability | Unit/integration tests, logging, retries, idempotency, reconciliation, state recovery, audit trails |

---

<a id="فارسی"></a>

# فارسی

## درباره من

من یک توسعه‌دهنده Python با تمرکز بر Backend، اتوماسیون، بهینه‌سازی عملکرد و سیستم‌های معاملاتی هستم. نقطه قوت اصلی من فقط نوشتن یک استراتژی یا یک اسکریپت نیست؛ من کل زنجیره را طراحی می‌کنم: از تحلیل چند سال داده و پیدا کردن پارامترهای مناسب تا اجرای واقعی معامله، ذخیره‌سازی امن وضعیت، مدیریت چند کاربر، مانیتورینگ و ارائه یک محصول تحت وب.

سه پروژه اصلی من یک اکوسیستم به‌هم‌پیوسته ساخته‌اند که حدود **یک سال و نیم** به‌صورت مستمر روی آن کار کرده‌ام.

## پروژه‌های اصلی

### ۱. [Backtest Trade Engine](https://github.com/nvdiw/backtest_trade_engine)

این پروژه یک موتور حرفه‌ای بک‌تست و بهینه‌سازی پارامتر است که رفتار بازار را در حدود چهار تا پنج سال گذشته، کندل‌به‌کندل بررسی می‌کند. هدف آن صرفاً پیدا کردن بیشترین سود تاریخی نیست؛ سیستم تلاش می‌کند پارامترهایی را انتخاب کند که در دوره‌ها و شرایط مختلف بازار پایداری بیشتری داشته باشند و روی داده‌های دیده‌نشده نیز قابل دفاع باشند.

این پروژه ابتدا با نام **`backtest_traderbot`** توسعه داده شد. پس از تکمیل نسخه اول، آن نسخه را به‌عنوان نقطه تاریخی پروژه نگه داشتم و ادامه توسعه را با معماری قوی‌تر و نام **`backtest_trade_engine`** آغاز کردم. این موتور هر روز در حال کامل‌تر شدن است.

#### الگوریتم‌ها و روش‌های بهینه‌سازی

- جست‌وجوی هوشمند با exploration، انتخاب eliteها، mutation، crossover و local refinement
- Grid Search برای بررسی کامل فضاهای پارامتری کوچک‌تر
- Successive Halving برای حذف سریع گزینه‌های ضعیف پیش از تست‌های سنگین
- مدل surrogate مبتنی بر Extra Trees برای یادگیری ارتباطات غیرخطی بین پارامترها
- ترکیب انتخاب بر اساس کیفیت پیش‌بینی‌شده، عدم‌قطعیت مدل و جست‌وجوی تصادفی
- اجرای موازی تست‌ها با multiprocessing و استفاده مجدد از داده‌ها و اندیکاتورهای cacheشده
- بهینه‌سازی مرحله‌ای پارامترهای سیگنال، خروج، ریسک، RSI و Scale-in
- Nested Walk-Forward، تست Out-of-Sample، random-window audit و sealed holdout
- Moving-block bootstrap، Deflated Sharpe Ratio، CSCV/PBO و بررسی پایداری پارامترها برای کاهش ریسک overfitting
- checkpointهای اتمیک، قابلیت resume و نگهداری تاریخچه کامل آزمایش‌ها

#### شبیه‌سازی نزدیک به صرافی واقعی

تمام محاسبات اصلی معامله با جزئیات پیاده‌سازی شده‌اند: پوزیشن لانگ و شورت، مارجین، اهرم، اندازه پوزیشن، ورود پله‌ای، کارمزد ورود و خروج، slippage، funding fee، maintenance margin، liquidation fee و بررسی لیکوییدشدن با High/Low هر کندل.

برای جلوگیری از look-ahead bias، سیگنال فقط پس از بسته‌شدن کندل قابل استفاده است و اجرای آن روی کندل مجاز بعدی انجام می‌شود. سود و زیان تحقق‌یافته و تحقق‌نیافته، موجودی آزاد و قفل‌شده، equity، drawdown، profit factor، expectancy، Calmar ratio، win rate و عملکرد ماهانه نیز جداگانه محاسبه و گزارش می‌شوند.

---

### ۲. [Toobit 8 Percent](https://github.com/nvdiw/toobit_8percent)

این پروژه یک ربات اجرای معاملات واقعی است که پارامترهای منتخب `backtest_trade_engine` را روی بازار Futures صرافی Toobit اجرا می‌کند.

وظایف اصلی ربات:

- دریافت کندل‌های بازار و محاسبه سیگنال‌ها و اندیکاتورها
- باز و بسته‌کردن واقعی معاملات لانگ و شورت از طریق API صرافی Toobit
- محاسبه حجم سفارش، مارجین، اهرم، کارمزد، PnL و موجودی
- ساخت Client Order ID اختصاصی و جلوگیری از دخالت در معاملات دستی کاربر
- ثبت سفارش‌ها، کندل‌ها، وضعیت اجرا، قفل ماهانه، cooldownها و موجودی در SQLite
- بازیابی پوزیشن باز و تمام stateهای ضروری پس از restart
- تطبیق اطلاعات دیتابیس با وضعیت واقعی صرافی و توقف امن در صورت مشخص‌نبودن مالکیت سفارش
- ساخت log و گزارش معامله و ارسال اعلان‌های Telegram
- مدیریت ریسک شامل سقف سود ماهانه، cooldown، ردکردن معامله پس از زیان‌های متوالی و کنترل drawdown

این پروژه نشان‌دهنده تجربه عملی من در اتصال امن به API خارجی، مدیریت state، طراحی سیستم مقاوم در برابر خطا و کار با محاسباتی است که مستقیماً با سرمایه واقعی ارتباط دارند.

---

### ۳. [Magnal](https://github.com/nvdiw/magnal) · [وب‌سایت زنده](https://www.magnal.ir)

مگنال یک پلتفرم کامل Django برای معاملات الگوریتمی چندکاربره است. این پروژه یک Master Strategy مرکزی دارد که سیگنال را تولید می‌کند، معاملات واقعی Toobit را باز و بسته می‌کند و در صورت فعال‌بودن ربات کاربران، همان عملیات را به‌صورت کنترل‌شده داخل حساب صرافی خودشان اجرا می‌کند.

#### امکانات مگنال

- اجرای واقعی معاملات لانگ و شورت در Toobit و ثبت کامل چرخه سفارش
- دریافت API اختصاصی کاربران و اجرای هم‌زمان معاملات در چند حساب با state و موجودی کاملاً جدا
- اعتبارسنجی و نگهداری امن credentialها، نمایش maskشده کلیدها و کنترل فعال/غیرفعال‌بودن هر ربات
- کیف پول مجازی Master/Demo با محاسبات مشابه مسیر واقعی صرافی شامل مارجین، اهرم، کارمزد، PnL و موجودی
- صفحات مدیریت ربات‌ها، کاربران، حساب‌ها، اجراها، خطاها، پشتیبانی، analytics و عملیات اضطراری مالک
- تلاش مجدد خودکار برای اجرای ناموفق، idempotency، کنترل مالکیت معامله و audit trail
- تحلیل بازار بیت‌کوین در چند تایم‌فریم، اندیکاتورها، حمایت و مقاومت، نوسان، شاخص ترس و طمع و سناریوهای مستقل ۲۴ساعته و هفتگی
- ساخت خودکار صفحه سیگنال، متن فارسی، تصویر سبک WebP و اطلاعات SEO هم‌زمان با ورود یا خروج معامله
- انتشار خودکار در وب‌سایت و Telegram به‌همراه کارت‌های آماده شبکه‌های اجتماعی و جریان انتشار Instagram-ready
- وبلاگ، دیدگاه و لایک، صفحات عمومی عملکرد، sitemap، structured data، IndexNow و UI/UX واکنش‌گرا
- تست‌های واحد و یکپارچه، logging، بازیابی state و مانیتورینگ سلامت سیستم

مگنال نشان می‌دهد که می‌توانم یک مسئله را از پایین‌ترین سطح محاسبات مالی و workerهای پس‌زمینه تا دیتابیس، امنیت، API، پنل مدیریتی، SEO و تجربه کاربری نهایی به یک محصول واقعی تبدیل کنم.

## ارزش من برای یک تیم مهندسی

- مسئله‌های بزرگ را به لایه‌های قابل تست و قابل نگهداری تقسیم می‌کنم.
- به performance فقط در حد شعار نگاه نمی‌کنم؛ با profiling، caching، multiprocessing و طراحی داده آن را اندازه‌گیری و اصلاح می‌کنم.
- برای شرایط شکست، restart، قطعی API، اجرای تکراری و ناسازگاری دیتابیس با سرویس خارجی از ابتدا طراحی می‌کنم.
- می‌توانم بین نیاز محصول، تجربه کاربر و جزئیات عمیق فنی ارتباط برقرار کنم.
- مسئولیت یک قابلیت را از تحقیق و پیاده‌سازی تا تست، استقرار، مانیتورینگ و بهبود مستمر دنبال می‌کنم.

---

## GitHub activity

<div align="center">
  <img src="https://github-readme-stats-sigma-five.vercel.app/api?username=nvdiw&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true" width="48%" alt="Navid's GitHub stats">
  <img src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=nvdiw&layout=compact&theme=tokyonight&hide_border=true" width="48%" alt="Navid's most-used languages">
</div>

## Let’s build reliable systems

I am interested in opportunities involving **Python Backend Engineering, Automation, Data-intensive Systems, Performance Engineering, and FinTech/Trading Infrastructure**.

برای همکاری در موقعیت‌های مرتبط با **Python Backend، اتوماسیون، سیستم‌های داده‌محور، بهینه‌سازی عملکرد و زیرساخت‌های FinTech** آماده گفت‌وگو هستم.

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-@nvdiw-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/nvdiw)
[![GitHub](https://img.shields.io/badge/GitHub-nvdiw-181717?style=flat-square&logo=github)](https://github.com/nvdiw)
[![Website](https://img.shields.io/badge/Website-magnal.ir-7C3AED?style=flat-square&logo=googlechrome&logoColor=white)](https://www.magnal.ir)

**Research deeply. Build carefully. Measure everything.**

</div>
