<div align="center">

<img src="assets/freelance-scraper-banner.svg" alt="web-scraper-for-freelance-jobs project banner" width="100%">

</div>

<div align="center">

# 🕸️ Freelance Web-Design Project Scraper

**Collect web-design project listings from Ponisha and Karlancer into a local JSON file.**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![Requests](https://img.shields.io/badge/HTTP-Requests-2E8B57?style=for-the-badge)](https://requests.readthedocs.io/)
[![BeautifulSoup](https://img.shields.io/badge/Parsing-BeautifulSoup-59666C?style=for-the-badge)](https://www.crummy.com/software/BeautifulSoup/)

</div>

---

## 🇬🇧 Overview

A small Python scraper that collects web-design project listings from **Ponisha** and **Karlancer**, extracts project titles, required skills, and links, then stores the results in `output.json`.

### What it collects

- Project title
- Required skills
- Original project URL
- Results from multiple listing pages where supported
- Existing results are merged into the local JSON output

### Requirements

- Python 3
- Requests
- BeautifulSoup4
- Colorama

### Quick start

```bash
git clone https://github.com/m-Researcher-Dev/web-scraper-for-freelance-jobs.git
cd web-scraper-for-freelance-jobs
python -m venv .venv
# Activate the virtual environment, then:
pip install requests beautifulsoup4 colorama
python scraper.py
```

The script writes collected results to `output.json` in the working directory.

### Notes

- The scraper relies on the target websites' current HTML structure; site changes may require selector updates.
- Requests include delays, but this does not guarantee uninterrupted access.
- Use responsibly and respect each website's terms, robots guidance, and rate limits.
- The script is a lightweight prototype, not a hosted scraping service.

---

## 🇮🇷 معرفی فارسی

این پروژه یک اسکریپر پایتونی برای جمع‌آوری آگهی‌های پروژه طراحی سایت از **پونیشا** و **کارلنسر** است. عنوان پروژه، مهارت‌های موردنیاز و لینک آگهی استخراج شده و در فایل `output.json` ذخیره می‌شوند.

### اطلاعات استخراج‌شده

- عنوان پروژه
- مهارت‌های موردنیاز
- لینک اصلی آگهی
- جمع‌آوری از صفحات فهرست، در محدوده پشتیبانی‌شده اسکریپت
- ادغام نتایج جدید با داده‌های قبلی فایل JSON

### نصب و اجرا

```bash
git clone https://github.com/m-Researcher-Dev/web-scraper-for-freelance-jobs.git
cd web-scraper-for-freelance-jobs
python -m venv .venv
pip install requests beautifulsoup4 colorama
python scraper.py
```

خروجی در فایل `output.json` ساخته یا به‌روزرسانی می‌شود.

**محدودیت:** ساختار HTML سایت‌ها ممکن است تغییر کند و باعث نیاز به اصلاح Selectorها شود. هنگام استفاده، محدودیت نرخ درخواست و قوانین وب‌سایت‌ها را رعایت کنید.

---

<div align="center">

*Small tools. Clear purpose. Useful data.*

</div>


---

## License

No open-source license is currently provided in this repository. Please contact the author before reusing, modifying, or redistributing the project.
