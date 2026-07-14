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
and default values were cross-checked against the source chapters (10, 12, 19,
20 and 4) rather than reconstructed from memory. Persian terminology is kept
consistent with the author's own HCM7 translation glossary.
