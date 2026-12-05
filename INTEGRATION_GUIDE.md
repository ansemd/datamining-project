# Integration guide (for the logic teammates)

The interface is finished. Three files in `modules/` are already real:
`data_loader.py`, `explore.py` and `algos/knn.py` (KNN, registered in
`classifiers.py`). Every other file in `modules/` is an
**empty contract**: a signature, type hints, a docstring that says exactly
what to return, and a body that raises `NotImplementedError`. Your job is to
replace those bodies and fill the registries. You never touch `app.py`,
`state.py`, `ui/`, `views/`, `assets/` or `.streamlit/`.

> **Rule: never rename a function or change a signature without telling the
> interface owner (me).** This includes the return format: the interface
> reads every returned key by name.

## How the interface talks to `modules/`

* Every call into a stub module goes through `ui/safe.py` (`safe_call`). It:
  * shows a **"Not implemented yet · Waiting for modules/<file>.py"** card
    for a function that still raises `NotImplementedError`, or a registry
    that is still empty, in the exact place where its result will appear;
  * shows your message in a styled error banner when you
    `raise ValueError("Friendly message")`. **Use ValueError for anything the
    user should read** (wrong column, invalid value, and so on);
  * shows a generic error banner (no traceback) for any other exception;
  * shows "modules/<file>.py could not be loaded" if your file has a syntax
    or import error. The rest of the app keeps working.
* As soon as your function returns data in the documented format, the
  interface draws it. No other change is needed.
* **`modules/` never imports from `ui/` or `views/`.**
* `ui/demo_data.py` (interface owner only) contains a fake version of every
  stub function with the **same signatures and return formats**. It is a
  good reference for what "correct output" looks like.

Find every place to fill:

```bash
grep -rn "TODO (teammate)" modules/
```

---

## 1. Files, owners and functions

| File | Owner | Status | You implement |
|---|---|---|---|
| `modules/data_loader.py` | Visualization | real | nothing (already used by the Import page) |
| `modules/explore.py` | Visualization | real | nothing (already used by Exploration and Preprocessing) |
| `modules/preprocessing.py` | Preprocessing | stub | 7 technique functions + `PREPROCESSING_OPS` |
| `modules/algos/knn.py` | KNN (interface owner) | **real** | nothing: see section 4.1 for its API |
| `modules/algos/naive_bayes.py` | Naive Bayes | stub | `PARAMS`, `train`, `predict`, `predict_proba` (Gaussian **and** Multinomial) |
| `modules/algos/c45.py` | C4.5 + CART | stub | `PARAMS`, `train`, `predict`, `predict_proba`, `export_tree` |
| `modules/algos/cart.py` | C4.5 + CART | stub | `PARAMS`, `train`, `predict`, `predict_proba`, `export_tree` |
| `modules/classifiers.py` | C4.5 + CART (single editor) | KNN wired | register your algorithm in `MODELS`, add its branch in `train_model` / `predict_one` |
| `modules/evaluation.py` | Evaluation / prediction | stub | `compute_metrics` |
| `modules/prediction.py` | Evaluation / prediction | stub | `input_schema`, `predict_instance` |

---

## 2. Visualization (real, for reference)

What the interface uses. **Do not rename these.**

| Name | Used by | How |
|---|---|---|
| `load_data(file)` | Import page | uploaded file or a path from `data/`; must return a DataFrame |
| `DataLoadingError` | Import page | its message is shown in a styled error card |
| `SUPPORTED_FORMATS` | Import page | uploader extensions + format badges |
| `MAX_FILE_SIZE` | Import page | "Max 50 MB" badge (keep `maxUploadSize` in `.streamlit/config.toml` in sync) |
| `render_explore(df, target=..., key="exp")` | Exploration page | drawn inside a card, with the app's matplotlib theme |
| `type_correction_panel(df, key)` | Preprocessing page | returns the changes dict when its button is clicked |
| `apply_type_changes(df, changes)` | Preprocessing page | result is committed to the history (Undo / Reset work) |

The interface styles `render_explore`'s widgets with CSS (radio key
`exp_section`, metrics, dataframes). If you rename the radio key, tell the
interface owner.

## 3. `modules/preprocessing.py` (Preprocessing)

### Technique functions
Each technique is `fn(df, **params) -> pd.DataFrame`. It must:
* work on `df.copy()` and return a **new** DataFrame (call
  `.reset_index(drop=True)` after dropping rows);
* accept the widget values as keyword arguments named after its ParamSpecs;
* raise `ValueError("Select at least one column.")` for invalid input. The
  live preview shows that message.

Stubs with full docstrings: `handle_missing_values`, `remove_duplicates`,
`min_max_normalization`, `z_score_standardization`, `discretization`,
`categorical_encoding`, `drop_columns`. Type correction is **not** here: it
comes from `explore.py` and is already on the page.

### Registering a technique (`PREPROCESSING_OPS`)
The registry is an **empty list**. Add an entry as soon as a technique works.
The page then shows it automatically: list item, category filter, widgets,
before/after preview, Apply, history.

```python
PREPROCESSING_OPS = [
    {
        "id": "remove_duplicates",            # unique, never changes
        "label": "Remove duplicates",         # name shown in the list
        "description": "Delete rows that are exact copies of another row.",
        "category": "Cleaning",               # filter pill; new value = new pill
        "icon": ":material/content_copy:",    # any Material Symbols name
        "params": [
            {"name": "keep", "label": "Occurrence to keep", "widget": "radio",
             "options": ["first", "last"], "default": "first"},
        ],
        "apply": remove_duplicates,           # the function itself, not a string
    },
]
```

A full commented example is at the bottom of the file. Remove an entry to
remove a technique, and change `"label"` to rename one.

### ParamSpec reference (also used by the algorithms' `PARAMS`)

| key | meaning |
|---|---|
| `name` | keyword argument passed to your function |
| `label` | widget label |
| `widget` | `selectbox`, `radio`, `slider`, `number`, `multiselect`, `checkbox` |
| `options` | fixed choices (selectbox, radio, multiselect) |
| `options_from` | `columns`, `numeric_columns` or `categorical_columns`: choices taken from the current dataset |
| `default` | initial value. On a multiselect, `"__all__"` selects every option |
| `min`, `max`, `step` | slider / number. Use floats for a float slider |
| `help` | optional tooltip |

## 4. `modules/algos/` (one file per algorithm)

Only the owner edits each file.

> **Same split for every model.** Every algorithm is trained and tested on
> the same split: `train_test_split(X, y, test_size=<the UI's test size>,
> random_state=42)`, stratified on `y` when every class has at least 2 rows,
> otherwise a normal split. Features = every column except the target. If
> your split differs, the comparison on the Evaluation page is not fair.

### 4.1 `knn.py` (implemented, scikit-learn as in TP2)

| Name | Contract |
|---|---|
| `PARAMS` | `k` (slider 1-25, default 5), `metric` (`euclidean`, `manhattan`, `minkowski`), `weights` (`uniform`, `distance`) |
| `train(df, target, params, test_size) -> dict` | split as above, `KNeighborsClassifier(n_neighbors=k, metric, weights)`, `fit`, `predict`, `predict_proba` on the test set |
| `predict(trained, input_row) -> dict` | `trained` needs `"model"` and `"features"`; values are cast to float in the order of `features` |
| `accuracy_vs_k(df, target, test_size, k_max, metric, weights) -> pd.DataFrame` | TP2 "choose k": columns `k` (int) and `accuracy` (float 0-1), one row per k from 1 to `min(k_max, n_train)`, same split as `train` |

`train()` returns:

| key | type |
|---|---|
| `model` | the fitted `KNeighborsClassifier` |
| `features` | list[str], training column order |
| `classes` | list[str], sorted (= `model.classes_`) |
| `y_test`, `y_pred` | list[str], same length and order |
| `y_proba` | list[list[float]], one row per test row, one column per class in the order of `classes` |
| `params` | `{"k": int, "metric": str, "weights": str}` actually used |
| `n_train`, `n_test` | int |

`predict()` returns `{"label": str, "probabilities": {class: float}}`, summing
to 1, most likely first.

`ValueError` messages (shown in the styled error card): non-numeric feature
columns (named, with "encode them on the Preprocessing step"), missing values
in the features (named, with counts) or in the target, a target with fewer
than 2 classes, `k` larger than the training set. `knn.py` computes no
evaluation metric: that is `modules/evaluation.py`.

### 4.2 The stub algorithms (`naive_bayes.py`, `c45.py`, `cart.py`)

| Name | Contract |
|---|---|
| `PARAMS` | list of ParamSpecs, **empty** until you implement. A commented example is in the file. The widgets appear in your card's "Hyperparameters" expander |
| `train(X_train, y_train, params) -> Any` | `X_train`: DataFrame `(n_train, n_features)`; `y_train`: Series of str; `params`: `{name: value}` from your PARAMS. Returns the fitted model (any object) |
| `predict(model, X) -> list[str]` | one label per row of X |
| `predict_proba(model, X) -> pd.DataFrame` | shape `(len(X), n_classes)`, columns = class labels, rows sum to 1 |
| `export_tree(model, feature_names, class_names) -> str` | **C4.5 and CART only:** a Graphviz DOT string (e.g. `sklearn.tree.export_graphviz(..., out_file=None)`), drawn in the browser |

**Naive Bayes** supports both variants in `VARIANTS = ("Gaussian",
"Multinomial")`: `params["variant"]` is one of them, and `params["alpha"]` is
the smoothing used by Multinomial. Multinomial needs non-negative features;
otherwise raise `ValueError("Multinomial Naive Bayes needs non-negative
values: use min-max normalization 0 to 1.")`.

**C4.5:** scikit-learn has no real C4.5 (gain ratio). Document your choice:
your own implementation, a library, or
`DecisionTreeClassifier(criterion="entropy")` as an approximation.

## 5. `modules/classifiers.py` (C4.5 + CART teammate, single editor)

`MODELS` already contains KNN. Register another algorithm once its file works:

```python
from modules.algos import knn, naive_bayes

MODELS = [
    {"id": "knn", ...},                                   # already there
    {"id": "naive_bayes", "label": "Naive Bayes", "short": "Naive Bayes",
     "family": "Probabilistic",
     "description": "Applies Bayes' rule assuming features are independent given the class.",
     "icon": ":material/percent:", "is_tree": False,
     "params": naive_bayes.PARAMS, "module": naive_bayes},
]
```

Then add its branch in `train_model` and `predict_one` (the `else` branches
still raise `NotImplementedError`). While an algorithm is not registered,
the Modeling page shows a "Waiting for" card naming it.

The ids the interface expects are `knn`, `naive_bayes`, `c45` and `cart`.
`is_tree: True` makes the interface draw `tree_dot`.

### `train_model(model_id, df, target, params, test_size) -> dict`
Find the entry, then train. KNN: `knn.train(df, target, params, test_size)`.
Other algorithms: split exactly like section 4 (`X = df.drop(columns=[target])`,
`y = df[target].astype(str)`), call `module.train`, then `module.predict`
(and `predict_proba`) on the test set, then `module.export_tree` for trees.
Return exactly these keys:

| key | type |
|---|---|
| `model_id` | str |
| `label` | str (registry label) |
| `model` | dict `{"model_id": str, "fitted": <object returned by module.train>}`. Stored and passed back to `predict_one` |
| `classes` | list[str], sorted |
| `features` | list[str], training column order (builds the Prediction form) |
| `y_test`, `y_pred` | list[str], same length and order |
| `y_proba` | list[list[float]] (columns in the order of `classes`), or None |
| `n_train`, `n_test` | int |
| `params` | dict actually used |
| `train_time_s` | float |
| `tree_dot` | str (trees) or None |
| `trained_at` | str `"HH:MM:SS"` |

### `predict_one(model, input_row) -> dict`
`model` is the `"model"` dict above. Read `model["model_id"]`. KNN:
`knn.predict(model["fitted"], input_row)`. Others: build
`X = pd.DataFrame([input_row])` and call that module's
`predict_proba(model["fitted"], X)`. Returns
`{"label": str, "probabilities": {class: float}}`, with probabilities summing
to 1 and sorted most likely first.

## 6. `modules/evaluation.py` (Evaluation / prediction)

**`compute_metrics(y_true, y_pred, labels) -> dict`**, called right after each
training with `y_test`, `y_pred` and `classes` of the `train_model` result
(`y_proba` is also stored there if you need it, e.g. for ROC curves):

| key | type |
|---|---|
| `accuracy`, `precision`, `recall`, `f1` | float in [0, 1], macro averages |
| `labels` | list[str], same as the argument |
| `confusion_matrix` | list[list[int]] `(k, k)`, rows = true, columns = predicted |
| `report` | DataFrame `(k, 4)`, index = class, columns `Precision`, `Recall`, `F1-score`, `Support` |

The interface ranks the models itself (F1, then accuracy) and gives the first
one the BEST badge.

## 7. `modules/prediction.py` (Evaluation / prediction)

**`input_schema(df, features) -> list[dict]`**: one field per feature, in
training order.

```python
{"name": "sepal_length", "kind": "numeric", "default": 5.8,
 "min": 4.3, "max": 7.9, "step": 0.1, "integer": False}
{"name": "color", "kind": "categorical", "options": ["blue", "red"], "default": "red"}
```

**`predict_instance(train_result, input_row) -> dict`**: `train_result` is
the whole `train_model` dict, and `input_row` is `{feature: value}` from the
form. Returns `{"label": str, "probabilities": {class: float}, "confidence":
float}`. Typical implementation: cast the values to the training dtypes, then
call `classifiers.predict_one(train_result["model"], input_row)`.

Until this file is implemented, the Prediction page still works for a real
model (KNN): the interface builds the form itself (median / most frequent
defaults) and calls `classifiers.predict_one` directly.

---

## 8. Session state (read-only for you)

The interface stores your outputs in `st.session_state` (documented in
`state.py`): `trained_models[model_id]` = your `train_model` dict, and
`metrics[model_id]` = your `compute_metrics` dict. Whenever the data changes,
the interface clears them automatically.

## 9. Checking your work

1. `streamlit run app.py` with `DEMO_MODE = False` (the default).
2. The "Waiting for" card for your function should be replaced by real content.
3. Compare with the design preview (`DEMO_MODE = True` in `ui/demo_data.py`):
   same shapes, same keys.
4. Quick headless check that no page crashes (needs at least one dataset in `data/`):

```python
from streamlit.testing.v1 import AppTest
at = AppTest.from_file("app.py", default_timeout=60).run()
next(b for b in at.button if b.label == "Use sample dataset").click().run()
for step in ["exploration", "preprocessing", "modeling", "evaluation", "prediction"]:
    button = at.button(key=f"navbtn-{step}")
    if not button.disabled:          # steps stay locked until their inputs exist
        button.click().run()
assert not at.exception, at.exception
print("No page crashed.")
```
