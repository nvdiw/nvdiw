# Navid Nouraei · @nvdiw

**Junior Python Backend Developer · Django · Data Processing · Automation**

I build Python services and tools that handle external APIs, persisted state and reproducible data workflows. I develop Magnal and Backtest Trade Engine as independent projects alongside my work in host operations. I’m open to junior backend and internship opportunities.

[Portfolio](https://www.magnal.ir) · [LinkedIn](https://www.linkedin.com/in/navid-nouraei-28b943398/) · [Telegram](https://t.me/nvdiw) · [فارسی](#persian)

## Selected projects

### Magnal · Django backend for multi-account trading

- Built account-scoped JSON endpoints for execution readiness and balance snapshots. Added regression tests for cross-account access, query limits and slow exchange responses.
- Profiled private Django views and replaced full execution-history loads with indexed queries that return the latest attempt per account. Moved exchange balance refreshes off the request path. In a local server-side profile, median account-list view time fell from **1,399 ms to 66 ms**.
- Used Django ORM transactions to apply capital changes at the next eligible entry. Added session revocation and MFA checks for sensitive actions, plus encrypted SQLite backups and restore tooling.

[Live site](https://www.magnal.ir) · [Repository](https://github.com/nvdiw/magnal)

### Backtest Trade Engine · Python simulation and optimization

- Built a candle-by-candle runner with strategy plugins and shared accounting for position sizing, fees, margin and liquidation. Standard signals fill at the next candle open.
- Implemented multiprocessing for Grid and Smart parameter search, with validated checkpoints for resuming runs. Added monthly walk-forward evaluation that locks selected parameters before each evaluation month.
- Verified CSV source metadata against the input’s SHA-256 and recorded market identity with run history. Built Trade Desk, a local Python HTTP interface for launching CLI jobs and comparing saved runs.

[Repository and quick start](https://github.com/nvdiw/backtest_trade_engine)

### Toobit 8 Percent · Exchange automation

Built a standalone Python worker for the Toobit REST API. It persists execution state in SQLite and reconciles bot-owned orders after a restart.

[Repository](https://github.com/nvdiw/toobit_8percent)

## Technical skills

| Area | Tools and practices |
|---|---|
| Backend | Python, Django, Django ORM, HTTP/JSON APIs, SQLite, SQL |
| Data and performance | pandas, NumPy, multiprocessing, caching, profiling, SQL indexes |
| Reliability | Unit and integration tests, checkpoints, state recovery, Python logging, Git |

<a id="persian"></a>

## نوید نورائی · توسعه‌دهنده جونیور بک‌اند پایتون

روی توسعهٔ API، پردازش داده، ثبت و بازیابی وضعیت و تست خودکار کار می‌کنم. به دنبال موقعیت توسعه‌دهنده جونیور بک‌اند پایتون یا کارآموزی هستم.

- **مگنال** — ساخت API وضعیت آماده‌به‌کار حساب‌ها در Django، کنترل دسترسی، بهینه‌سازی پرس‌وجوهای SQLite و دریافت موجودی صرافی در پس‌زمینه. در پروفایل محلی سمت سرور، میانهٔ زمان اجرای نمای فهرست حساب‌ها از ۱٬۳۹۹ به ۶۶ میلی‌ثانیه رسید. [وب‌سایت](https://www.magnal.ir) · [مخزن](https://github.com/nvdiw/magnal)
- **Backtest Trade Engine** — ساخت موتور بک‌تست کندل‌به‌کندل با استراتژی‌های قابل‌افزودن، پردازش موازی و ادامهٔ جست‌وجو از نقطهٔ ذخیره. در ارزیابی ماهانه، پارامترها پیش از آزمون ماه بعد ثبت می‌شوند. رابط Trade Desk هویت بازار و سابقهٔ اجراها را نمایش می‌دهد. [مخزن و راهنمای اجرا](https://github.com/nvdiw/backtest_trade_engine)
- **Toobit 8 Percent** — اتصال به API صرافی، ثبت وضعیت اجرا در SQLite و تطبیق سفارش‌های ربات پس از راه‌اندازی دوباره. [مخزن](https://github.com/nvdiw/toobit_8percent)
