# Studio Library internationalization proposal

**Status** — Implemented locally. The original design and acceptance plan
follow. See the [configuration and contributor guide](config/readme.md) for
the current API. The user preference now takes precedence over the studio
default and is applied on the next plugin load.

## Decision

Keep the English source beside each UI declaration. Give the message a stable
ID and ship optional UTF-8 JSON catalogs. Resolve the language once for the
Studio Library session. Leave Maya, other plugins and the shared Qt
application alone.

The first milestone is the Settings menu and its Item View and Libraries
submenus. A reviewer should be able to change the label of "Show Preview",
open a library named "Save", and trigger an action from a third-party extension
without changing a stored key, a library name or a callback.

Unicode filesystem support belongs in a separate change. A user running the
English UI must be able to load a Chinese animation path without installing
any translation files. Keep `mutils` independent of the UI.

## Options considered

| Option | Strength | Cost in this repository |
| --- | --- | --- |
| [Qt Linguist](https://doc.qt.io/qt-6/linguist-manager.html) and [QTranslator](https://doc.qt.io/qt-6/qtranslator.html) | Designer integration, contexts, plural forms and translator tools | Requires building and distributing QM files. Direct translator lookup can stay local, but dynamically generated forms still need explicit integration. Installing on Maya's application would widen the scope. |
| [Python gettext](https://docs.python.org/3/library/gettext.html#class-based-api) | Mature translation workflow and language-specific plurals. Catalog instances can stay local. | Requires maintaining PO files, building MO files and testing the API across bundled Python versions. |
| Local JSON catalogs | Reviewable diffs, no compilation or extra runtime package, compatible with the current source distribution | We own extraction, validation and plural rules. Limit the initial languages to English and Simplified Chinese. |

Choose JSON for the first two languages. Revisit gettext or Qt if translators
need an established editing workflow or more complex plurals. Keep the public
calls independent of the file format.

## Ownership and lifecycle

| Location | Responsibility |
| --- | --- |
| `src/studiolibrary/i18n.py` | Public lookup functions, locale resolution, private catalog cache and fallback |
| `src/studiolibrary/locales/zh_CN.json` | Reviewed translations only |
| `src/studiolibrary/widgets/` and `src/studiolibrarymaya/` | Declare messages and bind localized text to Qt controls |
| `tools/i18n.py` (proposed) | Extract a translator inventory and check catalogs without importing Maya or Qt |
| `tests/test_catalog.py`, `tests/test_i18n.py` | Validate resources and exercise real Qt widgets, respectively |

1. Read the existing `language` configuration on first UI use, after startup
   code can call `studiolibrary.config.set`. Do not translate at import time.
2. Propose `en` as the upstream default to preserve existing installations.
   Explicit `auto` uses `QLocale.system().name()`. A studio can set
   `{"language": "zh_CN"}` using the existing [configuration mechanism](config/readme.md).
   Do not edit the shipped default configuration.
3. Normalize case and hyphens. Map `zh`, `zh_CN`, `zh_SG`, `zh_Hans` and
   `zh_Hans_CN` to `zh_CN`. Unsupported, malformed and Traditional Chinese
   locales fall back to English until their own catalogs exist. Only registered
   locale names may select a file. Never join raw configuration to a path.
4. Load at most once per locale per module lifetime. English requires no
   file. Read UTF-8 explicitly and preserve Unicode on Python 2 and 3.
   Reject duplicate keys, non-string values and invalid format fields.
   A broken file falls back to English with one warning. A broken entry
   falls back for that ID only. Avoid repeated disk access from paint events.
5. Use one language across all named windows. The existing
   [instance cache](src/studiolibrary/librarywindow.py) reuses windows.
   Closing a dock may leave its widgets alive. Apply configuration changes
   on the next plugin reload or host restart. Never reload automatically,
   close an editor or discard an unfinished save to switch languages.

## Public API and message identity

Use `tr(id, english, **fields)` for ordinary messages and
`trn(id, count, singular, plural, **fields)` for integer counts. Both return
display-ready Unicode. These are the only lookup functions UI authors need.

```python
from studiolibrary.i18n import tr, trn

action = QtWidgets.QAction(tr("settings.showPreview", "Show Preview"), menu)
action.setObjectName("showPreview")
action.setCheckable(True)
action.setChecked(self.isPreviewWidgetVisible())
action.triggered[bool].connect(self.setPreviewWidgetVisible)
menu.addAction(action)

label = tr("libraries.default", u"{name} (default)", name=libraryName)
status = trn("search.results", count,
             u"Found {count} item in {seconds:.3f} seconds.",
             u"Found {count} items in {seconds:.3f} seconds.",
             seconds=elapsed)
```

The catalog for these declarations would contain

```json
{
    "libraries.default": "{name}（默认）",
    "search.results.other": "找到 {count} 个项目，用时 {seconds:.3f} 秒。",
    "settings.showPreview": "显示预览"
}
```

- IDs describe meaning, for example `animation.load.apply` and
  `preferences.apply`. Share an ID only if the meaning and English default
  are identical. Reserve `.one` and `.other` for generated plural keys.
- Require literal IDs and English templates in extractable declarations.
  English is the runtime fallback. A generated inventory records the ID,
  English source, translator note and source locations. It is a development
  artifact, so there is no second English file to keep in sync.
- Use named fields. Compare field names, conversions and format specifications
  before formatting. Reject attribute access, indexing and nested format
  fields in translated templates. Format once. A name such as
  `Save {v2} 走路` is data and must survive unchanged.
- For English, select the singular only for 1. For Simplified Chinese, use
  `.other` for every count. On fallback, choose the English form again using
  the original count. Never build a sentence by appending an English suffix.

## Integration rules

| Surface | Translate | Keep stable |
| --- | --- | --- |
| Toolbar and menus | Action captions, section headers, tooltips and disabled hints | Callbacks, checked state, action IDs, existing object names and English lookup aliases |
| Forms | Explicit field labels and fixed option labels | Schema keys, validation codes, item data, user-entered values and persisted options |
| Tables | Header display text | Field names used for sorting, column widths, visibility and saved layouts |
| Dialogs | Titles, body templates and button captions | Button roles, return values and existing preference keys |
| Library content | Templates around names and counts | Names, paths, comments, tags, namespaces, node names and Maya tokens |
| Errors | Known errors at the UI boundary | Exception type, technical details, original logging and traceback |

**Menus.** Preserve lookups such as `findAction("Show Preview")` through a
source alias stored when creating the action. Match ID or alias before visible
text. Two actions can have the same translation. Do not reverse-translate the
caption to decide which command to execute. Keep existing toolbar object
names used by Qt stylesheets.

**Schemas.** Keep the existing list of choice values. Add an optional
`itemLabels` mapping keyed by those values. Build it when constructing the
schema, without modifying cached plugin schemas.

```python
{
    "name": "option",
    "title": tr("animation.load.mode", "Load mode"),
    "type": "enum",
    "items": ["replace", "merge"],
    "itemLabels": {
        "replace": tr("animation.load.replace", "Replace"),
        "merge": tr("animation.load.merge", "Merge")
    },
    "default": "replace",
    "persistent": True
}
```

The example shows two options for brevity. Preserve every existing value and
its order during migration. Read the original value through Qt item data or a
button property. A third-party schema without labels keeps its existing
title-generation and value behavior. Skip translation for editable options
and dynamically discovered values. Render resolved labels exactly once.

**Dialogs.** [MessageBox](src/studiolibrary/widgets/messagebox.py) currently
derives a preference key from the title. Pass an explicit optional
`settingsKey` before translating the title. For example, retain
`PlayblastTipMessageBox` in both languages. Keep the legacy derivation when
the argument is omitted. Return `Rename` and `Create` to existing callers
even if the button captions are translated.

**Designer files.** The project loads four UI files through
[studioqt.loadUi](src/studioqt/utils.py). Set declared visible properties
immediately after loading and before binding user data. Track every visible
Designer string by file, widget object name and property in the inventory.
Explicitly mark placeholders that are replaced or never displayed. Do not
walk existing widgets looking for English strings or modify vendored Qt code.

## Migration and acceptance

1. Keep the Unicode path fix and its animation round-trip tests independent.
2. Propose the lookup API, catalog checks and one functioning Settings menu
   with a small test catalog. Preserve English by default. Ask maintainers to
   review this slice before converting every widget.
3. Move the remaining UI by feature. Use the working tree's source-text
   catalog to suggest translations offline. Review ambiguous words such as
   "Mirror" and "Set" in context. Replace `translateItems` with explicit
   labels. Remove the transitional source-text lookup after its last caller
   migrates. Do not maintain two runtime catalogs.
4. Deliver the reviewed Simplified Chinese catalog and configuration guide.
   Provide screenshots of the same menus in both languages. Report coverage
   by feature, including missing messages, instead of counting JSON lines.

The proposed checker runs without importing the plugin. It rejects conflicting
defaults, invalid fields and duplicate JSON keys, reports obsolete IDs, and
flags changed English defaults for translator review. Require complete
coverage of each migrated feature. Audit literal UI text in Python and
Designer XML. Include an explicit exemption with a reason for development
examples, technical tokens and intentionally untranslated properties.

| Verification | Passing result |
| --- | --- |
| Catalog tests | Missing file, malformed entry, unsupported locale and missing plural form fall back without blocking startup. Counts 0, 1 and 2 format correctly. |
| Settings menu | All 16 entries in the reported screenshot, optional temp directory action, submenus and shortcuts work in English and Chinese. Triggering the preview toggle invokes the same callback once. |
| Persistence | Save a layout, loading mode and dismissed playblast tip in English. Reopen in Chinese and verify the same keys, then reverse the test. |
| User data | A library named "Save", a Chinese path with spaces, braces in a comment and a custom schema survive unchanged. |
| Lifecycle | Create two named windows and reload in an isolated test session. No duplicate callbacks, stale translations or changes to unrelated Maya widgets. |
| Compatibility | Exercise Maya 2024 and 2025 Qt bindings. Keep runtime code compatible with the project's older Python targets and disclose any untested versions. |
