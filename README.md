# 🔬 آزمایشگاه HCM | HCM Lab

### [👉 باز کردن آزمایشگاه HCM (وب‌اپ زنده) | Open HCM Lab (live web app) 👈](https://sabernaseralavi-60.github.io/2022HCM/)

خلاصه‌ی تعاملی، دوزبانه (فارسی/انگلیسی) و فصل‌به‌فصلِ **راهنمای ظرفیت بزرگراه، ویرایش هفتم (Highway Capacity Manual, 7th Edition, 2022)** — با ماشین‌حساب‌های زنده و نمودارهای حساسیت ساخته‌شده با Quarto و Observable JS. هر فصل از این کتابچه دقیقاً همان شماره‌ی فصلِ HCM7 خودش را دارد و در یک صفحه‌ی HTML مستقل منتشر می‌شود — با نوار کناریِ ناوبری، جستجو، دکمه‌ی فصل قبلی/بعدی، و تم روشن/تاریک (مشابه سبک کتاب [R for Data Science](https://r4ds.hadley.nz) اثر هدلی ویکهام). محتوای هر فصل از نو و با زبان ساده نوشته شده — نه رونویسی از متن اصلی — تا هم برای تازه‌واردان قابل‌فهم باشد و هم برای مهندسان حرفه‌ای کاربردی.

An interactive, bilingual (Persian/English) companion to the **Highway Capacity Manual, 7th Edition (2022)** — with live calculators and sensitivity charts built with Quarto + Observable JS. Every chapter carries its actual HCM7 chapter number and publishes as its own standalone HTML page — with a navigation sidebar, search, previous/next buttons, and a light/dark theme, in the spirit of Hadley Wickham's *R for Data Science*. Each chapter is written fresh in plain language — not copied from the source text — so it works for first-time learners and practicing engineers alike.

> ⚠️ **ابزار آموزشی، نه مرجع طراحی رسمی | Educational tool, not an official design reference.**
> این پروژه غیررسمی است و صرفاً برای یادگیری و غربالگری سریع طراحی شده؛ برای تحلیل نهایی و ارسال رسمی، از متن کامل HCM و نرم‌افزارهای معتبر (مانند HCS7) استفاده کنید.
> This project is unofficial and intended for learning and quick screening only. For final design or regulatory submittal, use the full HCM text and certified software (e.g., HCS7).

## Chapters — one file per official HCM7 chapter

| HCM7 Ch. | File | Topic |
|:---:|------|-------|
| — | `index.qmd` | Welcome, how to use this book, HCM7 volume/chapter map |
| 4 | `ch04-capacity-concepts.qmd` | Traffic Operations and Capacity Concepts (demand, capacity, v/c, PHF) |
| 5 | `ch05-los-concepts.qmd` | Quality and Level-of-Service Concepts (LOS as a step function, multimodal LOS) |
| 10 | `ch10-freeway-facilities-core.qmd` | Freeway Facilities Core Methodology (time–space domain, weighted facility density) |
| 12 | `ch12-basic-freeway-segments.qmd` | Basic Freeway and Multilane Highway Segments (FFS, speed–flow–density) |
| 19 | `ch19-signalized-intersections.qmd` | Signalized Intersections (control delay d₁/d₂/d₃) |
| 20 | `ch20-twsc-intersections.qmd` | Two-Way STOP-Controlled Intersections (gap acceptance) |
| 21 | `ch21-awsc-intersections.qmd` | All-Way STOP-Controlled Intersections (departure headway) |
| 22 | `ch22-roundabouts.qmd` | Roundabouts (entry capacity regression model) |
| 9 | `ch09-glossary.qmd` | Quick reference: formula sheet, LOS thresholds, symbols, glossary |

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

The site is already built and pushed to the `gh-pages` branch of this repo.
One manual, one-time step is needed to make it live (GitHub doesn't allow
enabling Pages through a restricted API token):

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment → Source**, choose "Deploy from a branch."
3. Set **Branch** to `gh-pages`, folder `/ (root)`, then **Save**.
4. The site will be live at `https://sabernaseralavi-60.github.io/2022HCM/`
   within a minute or two.

### Keeping it updated automatically

A ready-to-use workflow lives locally at `.github/workflows/publish.yml` (it
wasn't pushed because the token used to publish this repo doesn't have the
`workflow` permission). To enable auto-deploy on every push to `main`:

- Either add `workflow` scope/permission to a token and push that one file, or
- Use GitHub's web UI ("Add file → Create new file" at that exact path) and
  paste in the workflow content, which re-renders and redeploys `gh-pages` on
  every push to `main`.

Until then, redeploy manually after edits:

```bash
quarto render
git switch gh-pages   # or: git worktree add gh-pages-wt gh-pages
cp -r _book/* .
git add -A && git commit -m "Update site" && git push origin gh-pages
git switch main
```

## Credits & sources

Content summarizes and adapts formulas from the *Highway Capacity Manual, 7th
Edition* (Transportation Research Board, 2022). All equations, LOS thresholds,
and default values were cross-checked against the source chapters (4, 5, 9,
10, 12, 19, 20, 21, 22) rather than reconstructed from memory. Persian
terminology is kept consistent with the author's own HCM7 translation
glossary.
