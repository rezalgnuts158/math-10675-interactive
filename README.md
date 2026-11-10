# MATH 10675 · Interactive class notebook

A class blog and growing archive of interactive HTML lessons. Entries include **Quantities & change** (Module 2 Investigations 1 and 2), **Constant rates & proportionality** (Investigations 3 and 4), **Exploring Average Speed** (Investigation 5), **Distance & circles** (Investigation 6), **Absolute value & tolerance** (Investigation 7), **The box problem** (Module 3 Investigation 1), **Functions & domains** (Module 3 Investigation 2), **Using & interpreting function notation** (Module 3 Investigation 3), and **Introducing the difference quotient** (Module 3 Investigation 7).

## Update or add an interactive lesson

1. Put the self-contained HTML file in `lessons/`, using a lowercase hyphenated filename.
2. Add a record to `content/posts.json`. Copy the existing record as a template: give it a unique `slug`, title, date (`YYYY-MM-DD`), module, investigations, description, lesson filename, topics, sections, and source note. Add `"status": "Under construction"` to label drafts on the archive and notes page. Include the label inside the lesson too.
3. Run `node build.mjs` (Node.js 18 or later; no packages to install).
4. Preview `docs/index.html` in a browser. Check the new post and lesson.
5. Commit the edited source files and generated `docs/` files, then push to `main`. GitHub Pages publishes the `docs/` folder automatically.

The builder creates the home-page archive and a dedicated notes page for each lesson, sorts entries newest first, copies the interactive lesson, and adds an “All lessons” link. Keep each lesson's assets self-contained for offline use.

## Files

- `lessons/`: canonical interactive lesson sources.
- `content/posts.json`: archive and post content.
- `style.css`, `favicon.svg`: shared class-blog presentation.
- `theme.css`, `theme.js`: shared light/dark styling and preference switch, embedded in generated pages for offline use. The initial theme follows the device setting; an explicit choice is saved locally and shared across the website.
- `build.mjs`: dependency-free static site builder.
- `docs/`: generated GitHub Pages site; avoid editing generated files directly.

The activities run in the browser. There is no account system, server, analytics, or answer collection. Module 2 Investigations 1–4, 6, and 7, and Module 3 Investigations 1–3 and 7 retain answers only in the open lesson. Investigation 5 saves responses in browser local storage and provides a reset control.

## Source attribution

The first lesson includes scenario text from *Pathways Precalculus*, Module 2 Investigations 1 and 2, ©2026 Rational Reasoning LLC, supplied for this class. Source attributions and adaptation notes are included in the lesson. Original PDFs and instructor-note files are not part of this repository. No license is granted here for third-party course content.


## Mathematical notation

All archive pages and investigations load the shared `math-format.js` / `math-format.css` renderer and the locally packaged MathJax 3.2.2 SVG engine in `vendor/mathjax/`. Existing numeric and formula notation is converted to TeX, including graph labels and values added by sliders and question generators. Native inputs and select options remain editable browser controls.

For new content, prefer explicit inline LaTeX, for example `\(\Delta y = m\Delta x\)` and `\(y = \frac{3}{2}x\)`. In JavaScript or JSON strings, escape each backslash as `\\`, or use a JavaScript `String.raw` template. Text outside the delimiters remains prose. The renderer also understands the legacy Unicode formulas used in the first lessons.

MathJax is Apache-2.0 licensed; its license is included with the vendored engine. It is served from this repository, without a CDN dependency. Run `node build.mjs --standalone` to export offline copies with the shared theme and MathJax engine embedded. Investigation 5 uses the same header, stage navigation, cards, theme switch, and math rendering as the other lessons, while retaining expression entry and browser-saved responses.

## Module 3 Investigation 4

Function composition is an under-construction interactive lesson in lessons/function-composition.html. It follows the supplied running, square, table, carnival, and symbolic activities, with eight practice questions. Carnival graphs are explicitly labeled reconstructions of approximate readings. Responses remain only in the open page and clear on reload.

## Module 4 Investigations 1 and 2

Percent change & exponential behavior is available in lessons/percent-change-and-exponential-behavior.html. Six stages connect reference amounts, multipliers, repeated change, device models, interval comparisons, and eight practice questions. It uses the shared MathJax renderer and light/dark theme. Responses remain only in the open page.

## Module 4 Investigation 3

Growth factors & percent change is available in lessons/growth-factors-and-percent-change.html. Six stages include a doubling chessboard with exact counts, equal-interval graphs, a factor and percent translator, original source models, and twelve practice problems. Responses remain only in the open page and clear on reload.

## Module 4 Investigations 4 and 5

Partial & multi-unit growth factors is available in lessons/partial-and-multi-unit-growth.html. Six stages connect fractional exponents, adjustable factor conversions, original source scenarios, formulas and spaced tables, and ratios versus average rates. Each page has a reset control, with a separate reset for practice. Sixteen practice questions have individual feedback. Exact source ratios are retained in calculations, with rounded or inconsistent displayed source values identified. Responses remain only in the open page and clear on reload.

## Module 4 Investigation 7

Compound interest & the number e is available in lessons/compound-interest-and-e.html. Six stages connect periodic compounding, APY, the limiting sequence defining e, continuous-compounding formulas, doubling time, and fourteen practice problems. All thirty-four questions have individual feedback, and each stage has a reset. High-frequency calculations use log1p/expm1 to avoid cancellation. The source APY differences are recalculated and labeled in percentage points. M4I6 was supplied as a blank PDF, so the preparation section is an added teaching guide rather than attributed I6 content. Responses remain only in the open page and clear on reload.

## Function transformations

Function transformations is an original supplementary lesson in lessons/function-transformations.html. Six stages cover vertical and horizontal shifts, scales and reflections, combined transformations, domain and range, and sixteen practice questions. Five graph tools compare an asymmetric piecewise-linear parent and four familiar parent functions with their transformations. The input equation derives the corresponding-point rule, and the domain/range guide preserves endpoint inclusion under negative multipliers. Thirty-four checks have individual feedback; six page resets and a practice reset clear the current responses. No numbered source investigation is attributed. Responses remain only in the open page and clear on reload.
