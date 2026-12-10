# Aldo Naranjo: Portfolio Website

A Quarto portfolio site published with GitHub Pages: https://naran115.github.io/m10-portfolio-website/

| Tab | Source |
|:--|:--|
| Home | `index.qmd` |
| Digital Marketing | `digital-marketing.qmd`, `projects/marketing/` |
| Marketing Analytics | `analytics.qmd`, `projects/analytics/`, `dashboard-portal.qmd`, `dashboard.qmd` |
| Member Insights Deck (Revealjs) | `presentation.qmd`, `presentation/member-insights.qmd`, `presentation/deck.scss` |
| Website Analytics (GA4) | `traffic.qmd`, `_ga4.html` |
| Resume | `resume.qmd`, `files/Aldo_Naranjo_Resume.pdf` |

Site settings live in `_quarto.yml` and styling in `custom.scss`. The rendered site is in `docs/`.

To rebuild: `quarto render` (needs Python with pandas, matplotlib, plotly, and pyreadstat).
