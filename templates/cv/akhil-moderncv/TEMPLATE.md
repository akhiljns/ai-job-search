# Template: akhil-moderncv

- **Type:** CV
- **Source extension:** .tex
- **Engine/toolchain:** lualatex
- **Page limit:** 1 page
- **Fonts:** Lato (distribution font via the `lato` package; installed with TeX Live / TinyTeX)
- **Class/packages:** moderncv (classic style, blue), geometry, enumitem, lato, fontenc

## Compile command

    cd cv && rm -f main_<company>_<role>.pdf && mkdir -p build && lualatex -interaction=nonstopmode -output-directory=build main_<company>_<role>.tex && mv build/main_<company>_<role>.pdf ./

## Style rules

- moderncv `classic` style, `blue` color, 11pt sans, A4. Keep the preamble exactly as in `template.tex`.
- Section order: Experience, Projects, Skills, Education. Experience entries are most recent first, written as `\cventry` with a bulleted `itemize`.
- Dates are `Mon YYYY - Mon YYYY` (or `-- Present`). Keep `\hintscolumnwidth` at 3.5cm so the dates stay on one line.
- Keep the page limit by cutting lowest-relevance bullets first (see the relevance-weighted cutting in `05-cv-templates.md`); never shrink the geometry or font.
- The header title (`\title`) is tailored to the role, for example "Engineering Manager - Fintech and Marketplace Platforms".

## Known pitfalls

- The `hintscolumnwidth` the template was originally built with (2.6cm) wraps dates onto two lines and the ATS text layer then splits them ("Feb 2024 - Oct" / "2025"); 3.5cm fixes it but uses more width, so the full master CV runs about 5 lines over one page and needs tailoring cuts.
- Icons render as text noise in extraction ("MOBILE-ANDROID-ALT"); harmless, since email and phone also appear as literal text.
- `\\` is not allowed inside `\cventry` bullet text; use separate `\item`s.
- Write date ranges with an ASCII hyphen (`Mon YYYY - Mon YYYY`), never `--`: moderncv renders `--` as an en dash and an ATS may split ranges only on `-` (`verify_pdf.py --ascii-dates` fails otherwise).
