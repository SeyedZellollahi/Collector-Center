
<div align="center">

<img src="assets/banner.svg" alt="Collector Center Banner" width="100%" />

<br/>

<img src="assets/logo.svg" alt="Collector Center Logo" width="110" />

# 🎯 Collector Center

**مرکز یکپارچه‌ی کالکتورهای متن‌باز — MTProto و V2Ray**

**Unified hub for open-source collectors — MTProto & V2Ray**
---
### 🔱 PWA Link : https://seyedzellollahi.github.io/Collector-Center/ 🔱

<br/>

[![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-Live-06B6D4?style=for-the-badge&logo=githubpages&logoColor=white)](https://seyedzellollahi.github.io/Collector-Center/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Made by SeyedZellollahi](https://img.shields.io/badge/Made_by-SeyedZellollahi-6366F1?style=for-the-badge&logo=github)](https://github.com/SeyedZellollahi)

<br/>

[![Proxy-Collector](https://img.shields.io/badge/🛰️_Proxy--Collector-6366F1?style=for-the-badge)](https://github.com/SeyedZellollahi/Proxy-Collector)
[![V2ray-Collector](https://img.shields.io/badge/🚀_V2ray--Collector-0EA5E9?style=for-the-badge)](https://github.com/SeyedZellollahi/V2ray-Collector)

</div>

---

## 📖 فهرست / Table of Contents

- [🇮🇷 فارسی](#-فارسی)
  - [درباره پروژه](#درباره-پروژه)
  - [ویژگی‌ها](#ویژگی‌ها)
  - [کالکتورهای موجود](#کالکتورهای-موجود)
  - [نقشه‌ی معماری](#نقشهی-معماری)
  - [افزودن کالکتور جدید](#افزودن-کالکتور-جدید)
  - [راه‌اندازی](#راهاندازی)
  - [ساختار پروژه](#ساختار-پروژه)
  - [توسعه‌دهنده](#توسعهدهنده)
- [🇬🇧 English](#-english)
  - [About](#about)
  - [Features](#features)
  - [Available Collectors](#available-collectors)
  - [Architecture Map](#architecture-map)
  - [Adding a New Collector](#adding-a-new-collector)
  - [Setup](#setup)
  - [Project Structure](#project-structure)
  - [Author](#author)
- [📄 License](#-license)

---

## 🇮🇷 فارسی

### درباره پروژه

**Collector Center** یک صفحه‌ی ایستای تک‌فایلی است که به‌عنوان **نقطه‌ی ورودی مرکزی** برای همه‌ی کالکتورهای متن‌باز شما عمل می‌کند. این صفحه به‌صورت **زنده** آمار هر کالکتور را از فایل‌های JSON آن‌ها می‌خواند و در یک رابط کاربری مدرن، شیک و کاملاً واکنش‌گرا نمایش می‌دهد.

این پروژه **بدون بک‌اند**، **بدون بیلد** و **بدون GitHub Actions** کار می‌کند — فقط HTML، CSS و JS خالص. همین ویژگی آن را فوق‌العاده سبک، قابل نگهداری و جاودانه کرده است.

> 🔗 توسعه‌دهنده: **[SeyedZellollahi](https://github.com/SeyedZellollahi)**

### ویژگی‌ها

- ✨ **رابط کاربری بسیار شیک**: طراحی گلَسمورفیزم، گرادیان‌های متحرک، تایپوگرافی وزیرمتن
- 🌗 **حالت تاریک / روشن**: با ذخیره‌سازی در `localStorage`
- 📡 **خواندن زنده‌ی آمار**: هر کارت به‌طور موازی آخرین خروجی JSON کالکتور را می‌خواند
- 🩺 **نشانگر تازگی داده**: نمایش بصری «به‌روز / اخیر / قدیمی» برای هر کالکتور
- 🔍 **جستجو و فیلتر**: بر اساس نام، توضیحات، تگ‌ها و دسته‌بندی
- 🔃 **مرتب‌سازی**: بر اساس نام، تعداد یا تازگی
- 🔄 **به‌روزرسانی خودکار**: هر ۵ دقیقه (فقط وقتی صفحه فعال است)
- 📋 **اکشن‌های سریع**: کپی لینک خام، دانلود JSON، باز کردن داشبورد، مشاهده‌ی مخزن
- 📱 **واکنش‌گرا**: از موبایل تا دسکتاپ
- 🧩 **افزودن آسان کالکتور**: فقط یک آبجکت به `collectors.json` اضافه کن

### کالکتورهای موجود

| کالکتور | دسته | داشبورد | خروجی خام |
|---|---|---|---|
| 🛰️ **Proxy-Collector** | تلگرام / MTProto | [داشبورد](https://seyedzellollahi.github.io/Proxy-Collector/) | [`proxies.txt`](https://raw.githubusercontent.com/SeyedZellollahi/Proxy-Collector/main/proxies.txt) |
| 🚀 **V2ray-Collector** | V2Ray (VLESS/VMess/Trojan/SS) | [داشبورد](https://seyedzellollahi.github.io/V2ray-Collector/) | [`all_configs.txt`](https://raw.githubusercontent.com/SeyedZellollahi/V2ray-Collector/main/all_configs.txt) |

### نقشه‌ی معماری

```text
                    ┌────────────────────────┐
                    │   Collector Center     │  ← این مخزن (hub)
                    │   index.html           │
                    └───────────┬────────────┘
                                │
              ┌─────────────────┴─────────────────┐
              │                                   │
              │       collectors.json             │
              │  (نقشه‌ی کالکتورهای موجود)        │
              │                                   │
              └─────────────────┬─────────────────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        │                                               │
        ▼                                               ▼
┌──────────────────────┐                    ┌──────────────────────┐
│   Proxy-Collector    │                    │   V2ray-Collector    │
│   (مخزن جداگانه)     │                    │   (مخزن جداگانه)     │
│   ├── proxies.json   │                    │   ├── configs.json   │
│   ├── proxies.txt    │                    │   ├── all_configs.txt│
│   └── index.html     │                    │   └── index.html     │
└──────────────────────┘                    └──────────────────────┘
        ▲                                               ▲
        │                                               │
        └───────────────────┬───────────────────────────┘
                            │
                GitHub Actions (خودکار، هر ۶ ساعت)
```

**نکات کلیدی این معماری:**

1. **جدایی مخازن**: هر کالکتور مخزن مستقل خود را دارد و مستقلاً اجرا می‌شود. خرابی یکی بر دیگری اثری ندارد.
2. **داده‌ی زنده**: `Collector Center` فقط داده‌ها را **از راه دور** می‌خواند؛ هیچ داده‌ای کپی یا ذخیره نمی‌کند. بنابراین همیشه آخرین نسخه را نشان می‌دهد.
3. **افزودن آسان**: با اضافه کردن یک آبجکت به `collectors.json`، کالکتور جدید به‌صورت خودکار در داشبورد ظاهر می‌شود — بدون هیچ تغییری در HTML/JS.
4. **جاودانگی**: چون این مخزن هیچ Workflow‌ای ندارد، هرگز با مشکل «غیرفعال شدن Actions پس از ۶۰ روز» مواجه نمی‌شود.

### افزودن کالکتور جدید

فرض کن یک کالکتور جدید به نام `Shadowsocks-Collector` ساخته‌ای. فقط این آبجکت را به `collectors.json` اضافه کن:

```json
{
  "id": "shadowsocks-collector",
  "name": "Shadowsocks-Collector",
  "name_fa": "شدوساکس‌کالکتور",
  "description": "Automated Shadowsocks configs collection",
  "description_fa": "جمع‌آوری خودکار کانفیگ‌های Shadowsocks",
  "icon": "🔐",
  "category": "shadowsocks",
  "category_fa": "شدوساکس",
  "color": "emerald",
  "repo_url": "https://github.com/SeyedZellollahi/Shadowsocks-Collector",
  "dashboard_url": "https://seyedzellollahi.github.io/Shadowsocks-Collector/",
  "stats_url": "https://raw.githubusercontent.com/SeyedZellollahi/Shadowsocks-Collector/main/stats.json",
  "raw_url": "https://raw.githubusercontent.com/SeyedZellollahi/Shadowsocks-Collector/main/all_configs.txt",
  "raw_label": "all_configs.txt",
  "usage_fa": "لینک خام را به کلاینت Shadowsocks خود اضافه کن.",
  "usage_en": "Add the raw URL to your Shadowsocks client.",
  "tags": ["Shadowsocks", "SS"]
}
```

**پیش‌نیازهای فایل `stats.json` کالکتور جدید:**

```json
{
  "updated_at": "2025-12-14T00:00:00Z",
  "count": 123,
  "stats": { "alive": 45 }
}
```

اگر `stats.json` ساختار متفاوتی دارد (مثلاً فیلد `proxies` یا `configs` به‌جای `count`)، کد به‌صورت خودکار تلاش می‌کند طول آرایه را بشمارد.

### راه‌اندازی

#### ۱. ساخت مخزن

یک مخزن عمومی با نام `Collector-Center` بساز و همه‌ی فایل‌ها را در آن قرار بده.

#### ۲. فعال‌سازی GitHub Pages

- **Settings → Pages** → Source: **Deploy from a branch** → `main` → `/ (root)`
- پس از چند دقیقه، داشبورد در آدرس زیر در دسترس است:
  `https://<USER>.github.io/Collector-Center/`

> ⚠️ **مهم**: برای اینکه `Collector Center` بتواند آمار کالکتورها را بخواند، کالکتورها باید **عمومی** باشند و خروجی JSON آن‌ها در `main` قرار داشته باشد. با این حال اگر به هر دلیلی یکی از کالکتورها در دسترس نبود، کارت آن با نشانگر خطا نمایش داده می‌شود و بقیه‌ی صفحه سالم می‌ماند.

#### ۳. اجرای محلی (اختیاری)

چون این یک صفحه‌ی ایستاست، فقط کافی است یک وب‌سرور محلی راه بیندازی:

```bash
python -m http.server 8000
# سپس در مرورگر: http://localhost:8000
```

یا با `npx serve`:

```bash
npx serve
```

### ساختار پروژه

```text
Collector-Center/
├── index.html            # داشبورد تک‌فایلی
├── collectors.json       # نقشه‌ی کالکتورها
├── assets/
│   ├── logo.svg          # لوگوی اختصاصی
│   └── banner.svg        # بنر متحرک README
├── README.md
├── LICENSE
└── .gitignore
```

### توسعه‌دهنده

<div align="center">

**SeyedZellollahi**

[![GitHub](https://img.shields.io/badge/GitHub-SeyedZellollahi-181717?style=for-the-badge&logo=github)](https://github.com/SeyedZellollahi)

</div>

---

## 🇬🇧 English

### About

**Collector Center** is a single-file static page that serves as the **central entry point** for all your open-source collectors. It reads live stats from each collector's JSON output and displays them in a modern, elegant, and fully responsive UI.

This project works **without a backend**, **without a build step**, and **without GitHub Actions** — just pure HTML, CSS, and JS. That makes it lightweight, maintainable, and effectively immortal.

> 🔗 Author: **[SeyedZellollahi](https://github.com/SeyedZellollahi)**

### Features

- ✨ **Polished UI**: glassmorphism, animated gradients, Vazirmatn typography
- 🌗 **Dark / light mode**: persisted in `localStorage`
- 📡 **Live stats**: each card fetches its collector's latest JSON in parallel
- 🩺 **Freshness indicator**: visual "fresh / recent / stale" badge per collector
- 🔍 **Search & filter**: by name, description, tags, or category
- 🔃 **Sorting**: by name, count, or freshness
- 🔄 **Auto refresh**: every 5 minutes (only while the tab is visible)
- 📋 **Quick actions**: copy raw URL, download JSON, open dashboard, view repo
- 📱 **Responsive**: from mobile to desktop
- 🧩 **Easy to extend**: just add one object to `collectors.json`

### Available Collectors

| Collector | Category | Dashboard | Raw output |
|---|---|---|---|
| 🛰️ **Proxy-Collector** | Telegram / MTProto | [Dashboard](https://seyedzellollahi.github.io/Proxy-Collector/) | [`proxies.txt`](https://raw.githubusercontent.com/SeyedZellollahi/Proxy-Collector/main/proxies.txt) |
| 🚀 **V2ray-Collector** | V2Ray (VLESS/VMess/Trojan/SS) | [Dashboard](https://seyedzellollahi.github.io/V2ray-Collector/) | [`all_configs.txt`](https://raw.githubusercontent.com/SeyedZellollahi/V2ray-Collector/main/all_configs.txt) |

### Architecture Map

```text
                    ┌────────────────────────┐
                    │   Collector Center     │  ← this repo (hub)
                    │   index.html           │
                    └───────────┬────────────┘
                                │
              ┌─────────────────┴─────────────────┐
              │       collectors.json             │
              │  (map of available collectors)    │
              └─────────────────┬─────────────────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        ▼                                               ▼
┌──────────────────────┐                    ┌──────────────────────┐
│   Proxy-Collector    │                    │   V2ray-Collector    │
│   (separate repo)    │                    │   (separate repo)    │
│   ├── proxies.json   │                    │   ├── configs.json   │
│   ├── proxies.txt    │                    │   ├── all_configs.txt│
│   └── index.html     │                    │   └── index.html     │
└──────────────────────┘                    └──────────────────────┘
        ▲                                               ▲
        └───────────────────┬───────────────────────────┘
                            │
                GitHub Actions (automatic, every 6 hours)
```

**Key architectural notes:**

1. **Repo separation**: each collector lives in its own repository and runs independently. One failing collector does not affect the others.
2. **Live data**: `Collector Center` only **reads** data remotely — nothing is copied or cached. It always shows the latest version.
3. **Easy extension**: adding a single object to `collectors.json` is enough for a new collector to appear — no HTML/JS change needed.
4. **Immortal**: this repo has no Workflow at all, so it can never hit the "60-day Actions disable" issue.

### Adding a New Collector

Suppose you build a `Shadowsocks-Collector`. Just append this object to `collectors.json`:

```json
{
  "id": "shadowsocks-collector",
  "name": "Shadowsocks-Collector",
  "name_fa": "شدوساکس‌کالکتور",
  "description": "Automated Shadowsocks configs collection",
  "description_fa": "جمع‌آوری خودکار کانفیگ‌های Shadowsocks",
  "icon": "🔐",
  "category": "shadowsocks",
  "category_fa": "شدوساکس",
  "color": "emerald",
  "repo_url": "https://github.com/SeyedZellollahi/Shadowsocks-Collector",
  "dashboard_url": "https://seyedzellollahi.github.io/Shadowsocks-Collector/",
  "stats_url": "https://raw.githubusercontent.com/SeyedZellollahi/Shadowsocks-Collector/main/stats.json",
  "raw_url": "https://raw.githubusercontent.com/SeyedZellollahi/Shadowsocks-Collector/main/all_configs.txt",
  "raw_label": "all_configs.txt",
  "usage_fa": "لینک خام را به کلاینت Shadowsocks خود اضافه کن.",
  "usage_en": "Add the raw URL to your Shadowsocks client.",
  "tags": ["Shadowsocks", "SS"]
}
```

**`stats.json` contract for a new collector:**

```json
{
  "updated_at": "2025-12-14T00:00:00Z",
  "count": 123,
  "stats": { "alive": 45 }
}
```

If a collector's `stats.json` uses a different structure (e.g. a `proxies` or `configs` array instead of `count`), the code automatically falls back to counting the array length.

### Setup

#### 1. Create the repo

Create a public repository named `Collector-Center` and add all files.

#### 2. Enable GitHub Pages

- **Settings → Pages** → Source: **Deploy from a branch** → `main` → `/ (root)`
- After a couple of minutes, the dashboard is live at:
  `https://<USER>.github.io/Collector-Center/`

> ⚠️ **Note**: for `Collector Center` to be able to read collector stats, the collectors must be **public** with their JSON outputs on `main`. However, if a collector is temporarily unreachable, its card shows an error indicator and the rest of the page stays healthy.

#### 3. Local run (optional)

Since it's a static site, just start any local web server:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

or with `npx serve`:

```bash
npx serve
```

### Project Structure

```text
Collector-Center/
├── index.html            # single-file dashboard
├── collectors.json       # map of collectors
├── assets/
│   ├── logo.svg          # custom logo
│   └── banner.svg        # animated README banner
├── README.md
├── LICENSE
└── .gitignore
```

### Author

<div align="center">

**SeyedZellollahi**

[![GitHub](https://img.shields.io/badge/GitHub-SeyedZellollahi-181717?style=for-the-badge&logo=github)](https://github.com/SeyedZellollahi)

</div>

---

## 📄 License

MIT © [SeyedZellollahi](https://github.com/SeyedZellollahi)
