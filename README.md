# راهنمای تعاملی HCM7 | Interactive HCM7 Companion

خلاصه‌ی تعاملی، دوزبانه (فارسی/انگلیسی) و فصل‌به‌فصل از **راهنمای ظرفیت بزرگراه، ویرایش هفتم (Highway Capacity Manual, 7th Edition, 2022)** — با ماشین‌حساب‌های زنده و نمودارهای حساسیت ساخته‌شده با Quarto و Observable JS. هر فصل در یک صفحه‌ی HTML مستقل منتشر می‌شود (مشابه سبک کتاب [R for Data Science](https://r4ds.hadley.nz)).

An interactive, bilingual (Persian/English), chapter-by-chapter companion to the **Highway Capacity Manual, 7th Edition (2022)** — with live calculators and sensitivity charts built with Quarto + Observable JS. Each chapter publishes as its own standalone HTML page, in the spirit of Hadley Wickham's *R for Data Science*.

> ⚠️ **ابزار آموزشی، نه مرجع طراحی رسمی | Educational tool, not an official design reference.**
> این پروژه غیررسمی است و صرفاً برای یادگیری و غربالگری سریع طراحی شده؛ برای تحلیل نهایی و ارسال رسمی، از متن کامل HCM و نرم‌افزارهای معتبر (مانند HCS7) استفاده کنید.
> This project is unofficial and intended for learning and quick screening only. For final design or regulatory submittal, use the full HCM text and certified software (e.g., HCS7).

## Chapters

| # | File | Topic |
|---|------|-------|
| — | `index.qmd` | Welcome, how to use this book, HCM7 volume/chapter map |
| 1 | `01-fundamentals.qmd` | Capacity & LOS fundamentals (HCM Vol. 1, Ch. 4–5) |
| 2 | `02-freeway-facilities.qmd` | Basic freeway segments (HCM Vol. 2, Ch. 10–12) |
| 3 | `03-signalized-intersections.qmd` | Signalized intersections (HCM Vol. 3, Ch. 19) |
| 4 | `04-unsignalized-intersections.qmd` | TWSC / AWSC / roundabouts (HCM Vol. 3, Ch. 20–22) |
| 5 | `05-glossary.qmd` | Formula cheat sheet, glossary, unit conversions |

## Local preview

```bash
quarto preview
```

## Build

```bash
quarto render
```

Output goes to `_book/`.

## Publish to GitHub Pages

A workflow at `.github/workflows/publish.yml` builds the book and pushes it to
the `gh-pages` branch on every push to `main`. One-time setup after your first
push:

1. Push this repository to GitHub.
2. In **Settings → Pages**, set **Source** to "Deploy from a branch" and pick
   the `gh-pages` branch (it will exist after the first workflow run).
3. Subsequent pushes to `main` redeploy automatically.

## Credits & sources

Content summarizes and adapts formulas from the *Highway Capacity Manual, 7th
Edition* (Transportation Research Board, 2022). All equations, LOS thresholds,
and default values were cross-checked against the source chapters (10, 12, 19,
20 and 4) rather than reconstructed from memory. Persian terminology is kept
consistent with the author's own HCM7 translation glossary.
