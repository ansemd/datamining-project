# Design notes (for the oral presentation)

## 1. Design system

### Colour tokens (`assets/styles.css`, `:root`)

| Token | Hex | Role | Contrast |
|---|---|---|---|
| `--q-carbon` | #101114 | main text, sidebar, error banners, result cards | 16.5:1 on Mist |
| `--q-mist` | #EEF0F2 | app background, text on dark surfaces | AAA |
| `--q-electric` | #2547E8 | primary buttons, links, active tab, focus ring | 5.8:1 on Mist |
| `--q-violet` | #5F31C4 | step badges, accents, warning banners, timeline | 6.8:1 on Mist |
| `--q-lime` | #C6F04A | done steps, success, BEST badge, energy CTA | Carbon text only, 14.3:1 |
| `--q-steel` | #55606D | secondary text, borders, disabled | 5.6:1 on Mist, never on Carbon |
| `--q-white` | #FFFFFF | card surfaces | |

Hover states, surfaces and borders use only transparent tints of these six
colours (for example `--q-electric-06` or `--q-steel-20`). No other hue appears.
Since the palette has no red, an **error** is a Carbon banner with a Mist X icon
and a Lime "ERROR" label. It is the darkest, highest-contrast message in the app.

### Typography (Inter)

| Level | Size / weight | Use |
|---|---|---|
| Display | 44 px / 800, -0.035em | page title |
| H2 | 24 px / 700 | section titles |
| H3 | 18 px / 700 | card titles |
| Metric | 32 px / 750, tabular numbers | KPI values |
| Body | 15 px / 400 | text |
| Small | 13 px / 500 | captions, labels |
| Overline | 11 px / 700, +0.14em, UPPERCASE | badges ("STEP 03"), section labels |

### Shape, depth, spacing
Radius 8 / 10 / 12 px, plus pills. Cards are white with a 1 px Steel-tint
border and a 1-2 px shadow. Spacing follows a 4 px grid (4, 8, 12, 16, 24,
32, 48).

### Components (`ui/components.py`)
`page_header` (step pill + display title), `section_title`, `card` / `card_title`,
`badge` / `step_badge`, `metric_card` / `metric_row`, `banner`
(info / success / warning / error), `empty_state`, `require` (prerequisite guard),
`pending_card` ("Not implemented yet · Waiting for modules/<file>.py"),
`styled_dataframe`, `html_table` (with a BEST row),
`timeline`, `diff_summary`, `render_params` (widgets from a schema), `icon`
(inline SVG set), `logo_svg`, the Plotly template `quarry` with `plot()`, and
`apply_matplotlib_theme()` for the charts drawn by `modules/explore.py`.

### Integrating the teammates' real modules without editing them
`modules/explore.py` draws its own widgets and matplotlib charts. The
interface never edits it; instead it:
* wraps `render_explore` in a page header and a white card;
* sets matplotlib `rcParams` before the call: sans-serif (Inter when
  installed), Carbon text, Steel ticks and grid, transparent figure on the
  card, no top/right spines, and the colour cycle Electric, Violet, Lime,
  Steel (Lime patches get a thin Carbon edge for contrast);
* styles its section radio as pill tabs (`.st-key-exp_section`), its metrics
  as KPI cards (`data-testid="stMetric"`), and its tables and buttons through
  the same stable hooks as the rest of the app.
Charts where `explore.py` picks its own seaborn palette or fixed colours keep
those colours: changing them would mean editing the teammate's file.
`type_correction_panel` / `apply_type_changes` become a "Type correction"
card on the Preprocessing page, committed to the same history as every other
operation, so it can be undone.

## 2. Design choices you can defend

1. **A guided workflow rather than free navigation.** Data mining is
   sequential: you cannot evaluate before you train. The sidebar stepper shows
   where you are (NOW) and what is finished (Lime DONE + check). By default a step
   is LOCKED (padlock) until its input exists. One switch
   (`UNLOCK_ALL_STEPS` in `state.py`) opens every step for review; a page
   whose prerequisite is missing then explains what is missing and offers a
   button to the right step.
2. **Status never relies on colour alone** (WCAG 1.4.1). Every state has an
   icon and a word: DONE, LOCKED, BEST, INFO, ERROR. Charts print their
   values (heatmap cells, bar labels), and the predicted class has a ✓.
3. **Accessible contrast.** Each text/background pair is one of the verified
   ratios. Lime always carries Carbon text. Lime bars in charts get a thin
   Carbon outline, so they still meet the 3:1 minimum for graphics on a light
   background. Keyboard focus is a 3 px Electric ring, Lime in the dark sidebar.
4. **Hierarchy through size contrast.** A very large title, a medium section
   title and small uppercase labels let the eye scan a page in three levels.
   Generous whitespace and white cards on Mist group related controls.
5. **Safe experimentation.** Preprocessing has a live before/after preview,
   with changed cells highlighted and changed rows shown first, before you
   commit. Applied operations form a timeline, with Undo and Reset (Reset asks
   for confirmation). The imported file itself is never modified. When the
   data changes, trained models are cleared and the user is told, so no metric
   is ever stale.
6. **No raw errors, even with an empty back end.** Every call into the logic
   layer goes through `ui/safe.py`. A function that is not written yet shows a
   dashed Violet "Not implemented yet · Waiting for modules/<file>.py" card,
   in the exact place where its result will appear, so the team can see what
   is missing at a glance. A teammate's `ValueError` becomes a readable error
   banner. Any other failure, or even a broken module file, shows a generic
   banner instead of a traceback. A loader `DataLoadingError` (two sheets,
   formulas, file too large) is shown as a styled error card with its own
   message, next to hints about the accepted formats.
7. **A design preview independent of the back end.** `DEMO_MODE` in
   `ui/demo_data.py` fills every page with fake data that has the same format
   as the real functions. Screenshots and rehearsals never depend on the
   teammates' progress, and `modules/` stays free of any fake data. Import
   and Exploration always use the real modules, even in demo mode.
8. **Built for the team.** The pages are generated from registries
   (`PREPROCESSING_OPS`, `MODELS`). Adding a technique or an algorithm is a
   data change, not a UI change. Models are split into one file per algorithm,
   so teammates never edit the same file. The UI and the logic only meet
   through documented signatures.
9. **Not a default Streamlit look.** The app has its own theme, dark sidebar,
   custom stepper in place of `pages/` navigation, cards, pills, an SVG icon
   set and a Plotly template. The CSS only targets stable hooks (`data-testid`,
   ARIA roles, `st-key-*` classes from widget keys), never generated class names.

## 3. How a page is organised (same grammar everywhere)

`STEP 0X` pill → large title → one-line purpose → KPI cards (when relevant) →
working area in cards → next-step button at the bottom right. Once users learn
one page, they know all six.

## 4. KNN: how it works

K-Nearest Neighbors (`modules/algos/knn.py`, scikit-learn
`KNeighborsClassifier`, as in TP2) has no real training phase: it memorises
the training rows and decides at prediction time.

1. **Store** the training set (features + class of each row).
2. **Measure** the distance between the new row and every training row:
   Euclidean (straight line, `sqrt(sum (a - b)^2)`), Manhattan
   (`sum |a - b|`) or Minkowski (here with p = 2, so equal to Euclidean).
3. **Select** the k closest rows (the k nearest neighbors).
4. **Vote**: the predicted class is the majority class among them. With
   `weights = distance`, closer neighbors count more (weight 1 / distance).
   The class probabilities shown on the Prediction page are the vote shares.

**Role of k.** A small k follows the training data closely (sensitive to
noise, overfitting); a large k smooths the decision (it can ignore small
classes, underfitting). An odd k avoids ties between two classes. The
"Choose k" chart trains KNN for k = 1 to 25 on the same split and plots the
test accuracy; the best k is marked with a Lime star and a "Best k = …"
label (not colour alone), and "Use best k" copies it into the k slider.

**Why normalization matters.** The distance adds up the differences of all
features, so a feature measured in large units (e.g. income in thousands)
outweighs one in small units (e.g. a 0-1 ratio) just because of its scale.
Min-max normalization (0 to 1) or z-score standardization puts every
feature on the same scale, so each one counts equally. For the same reason
KNN needs numeric features without missing values: text columns must be
encoded and gaps filled first. The KNN card reminds this with a warning and
a button to the Preprocessing step, and `train()` refuses such data with a
plain error message.

**Fair comparison.** Every model uses the same split (test size from the
Modeling page, `random_state = 42`, stratified when possible), so the
Evaluation page compares the algorithms on exactly the same test rows.

