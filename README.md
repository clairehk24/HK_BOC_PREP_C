# Athletic Training BOC Exam Study Guide, 3rd Edition

This repository contains the browser-based companion study guide for the third edition of the Athletic Training BOC Exam Study Guide. It is a static website built with HTML, CSS, JavaScript, JSON, and image assets. There is no framework, build process, database, or server-side application.

## Quick start

The study pages load their JSON with `fetch()`, so the project should be viewed through a local web server rather than by double-clicking the HTML files.

From the project folder, run:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000/>. Stop the server with `Ctrl+C`.

An internet connection is used to load Google Fonts. The study content and question images are stored locally.

## Active pages

| File | Purpose | Data source |
| --- | --- | --- |
| `index.html` | Home page and navigation hub | None |
| `boc_flash_cards.html` | Glossary flash-card study tool | `flash_card_terms.json` |
| `boc_practice_questions.html` | Practice questions filterable by BOC domain | `BOC Practice Questions.json` |
| `practice-test-1.html` | Full-length Practice Test 1 | `practice_test_1_questions.json` |
| `practice-test-2.html` | Full-length Practice Test 2 | `practice_test_2_questions.json` |

The shared site title is **Athletic Training BOC Exam Study Guide**, with **3rd Edition** displayed below it. The Human Kinetics logo is shown in each page footer from `images/HK logo horizontal 4C.png`.

## Project structure

```text
.
|-- index.html
|-- boc_flash_cards.html
|-- boc_practice_questions.html
|-- practice-test-1.html
|-- practice-test-2.html
|-- flash_card_terms.json
|-- BOC Practice Questions.json
|-- practice_test_1_questions.json
|-- practice_test_2_questions.json
|-- BOC Copyright Page.docx
|-- images/
|   |-- HK logo horizontal 4C.png
|   |-- Practice Test Questions/
|   |-- Practice Test 1/
|   `-- Practice Test 2/
|-- Word Questions/
|-- edits/
`-- Old working files/
```

- `images/` contains the published logo and question artwork.
- `Word Questions/` contains review/source spreadsheets used during content preparation.
- `edits/` contains editorial logsheets.
- `Old working files/` and `questions_old.json` are archival material and are not loaded by the active site.
- `BOC Copyright Page.docx` is linked from every footer. Keep its name or update all five footer links.

## How the site works

Each study page includes its own CSS and JavaScript directly in the HTML file. On page load, JavaScript fetches the corresponding JSON file, creates the study interface, checks answers, and records progress in the browser.

Because styles and shared header/footer markup are duplicated, a site-wide visual or branding change usually needs to be applied to all five active HTML files.

### Flash cards

The flash-card page supports:

- front/back card flipping;
- previous and next navigation;
- shuffling;
- a user-created “My Study Deck”;
- removal and reset controls; and
- saved state between visits.

The current dataset contains 180 cards. `flash_card_terms.json` is a top-level JSON array. Each card uses this structure:

```json
{
  "id": "unique-card-id",
  "chapter": 0,
  "category": "Glossary Terms",
  "front": "Term",
  "back": "Definition"
}
```

Keep every `id` unique and stable. Changing an ID makes the browser treat the card as a new card.

### Practice questions and practice tests

The question pages support randomized study sets, randomized option order, answer feedback, rationales, a wrong-answer stack, attempt history, and a stopwatch. Practice Tests 1 and 2 show current-session results after the final item, including correct and incorrect counts and the overall percentage. The BOC practice-question page also filters questions by Domain 1 through Domain 5. The two practice tests omit domain filtering.

Current content snapshot:

| Dataset | Top-level items | Notes |
| --- | ---: | --- |
| `BOC Practice Questions.json` | 406 | Five domains; includes standalone questions and 15 focused testlets |
| `practice_test_1_questions.json` | 125 | Includes 10 focused testlets |
| `practice_test_2_questions.json` | 130 | Includes 11 focused testlets |

Top-level question types are:

- `mc`: multiple choice;
- `ms`: multiple select;
- `match`: matching; and
- `ft`: focused testlet containing a scenario and nested questions.

Focused testlets can additionally contain `dd` (drag/drop ordering), `hs` (hotspot), and, in Practice Test 1, `dd_hotspot` questions.

### Basic question formats

Multiple choice answers use a **zero-based** choice index. In this example, `1` means the second choice:

```json
{
  "id": "unique-question-id",
  "type": "mc",
  "prompt": "Question text",
  "choices": ["First choice", "Second choice", "Third choice"],
  "answer": 1,
  "rationale": "Explanation shown after answering."
}
```

Multiple select uses an array of zero-based indices:

```json
{
  "id": "unique-question-id",
  "type": "ms",
  "prompt": "Choose all that apply.",
  "choices": ["First choice", "Second choice", "Third choice"],
  "answer": [0, 2],
  "rationale": "Explanation shown after answering."
}
```

Matching questions use left/right pairs:

```json
{
  "id": "unique-question-id",
  "type": "match",
  "prompt": "Match each item.",
  "matching": {
    "pairs": [
      { "left": "Item A", "right": "Match A" },
      { "left": "Item B", "right": "Match B" }
    ]
  },
  "rationale": "Explanation shown after answering."
}
```

A focused testlet wraps nested questions:

```json
{
  "id": "unique-testlet-id",
  "type": "ft",
  "title": "Testlet 1",
  "scenario": "Shared scenario text",
  "questions": [
    {
      "id": "unique-nested-question-id",
      "type": "mc",
      "prompt": "Question about the scenario",
      "choices": ["First choice", "Second choice"],
      "answer": 0,
      "rationale": "Explanation"
    }
  ],
  "rationale": ""
}
```

The BOC practice-question records also use `domain`, `category`, and `source_question_number`. Preserve those fields when editing because domain filtering and editorial traceability depend on them.

For specialized formats (`dd`, `hs`, or `dd_hotspot`), copy the complete structure of a working question of the same type from the same JSON file. Those formats include nested configuration such as tokens, zones, image coordinates, and tolerances that must remain consistent with the page renderer.

## Adding or changing images

Question images normally use:

```json
"image": {
  "src": "images/Practice Test 1/example.jpg",
  "alt": "Concise description of the relevant visual information."
}
```

When updating images:

1. Put the asset in the appropriate subfolder under `images/`.
2. Use a project-relative path in JSON. Forward slashes are preferred.
3. Match the filename exactly, including spaces, capitalization, and extension.
4. Supply useful `alt` text for accessibility.
5. Update the JSON file's `image_manifest` if the image is part of a question dataset.
6. Test the question in the browser, including any hotspot or drag/drop behavior.

Do not rename or move an existing image without updating every JSON reference to it.

## Saved browser data

Study state is stored only in the user's browser using `localStorage`; it is not sent to a server.

| Page | Storage keys |
| --- | --- |
| Flash cards | `bocFlashcardsState` |
| BOC practice questions | `boc_practice_questions_attempts_v1`, `boc_practice_questions_order_v1`, `boc_practice_questions_option_orders_v1` |
| Practice Test 1 | `quiz_attempts_v1`, `practice_test_1_progress_v1`, `practice_test_1_order_v1`, `practice_test_1_option_orders_v1` |
| Practice Test 2 | `quiz_attempts_v1`, `practice_test_2_progress_v1`, `practice_test_2_order_v1`, `practice_test_2_option_orders_v1` |

Keep question and card IDs stable when correcting text. IDs are used to associate saved progress with content. If IDs, answer choices, or ordering logic change substantially, test with cleared site data or use the page's reset controls so stale browser state does not hide a problem.

## Recommended editing workflow

1. Make a backup or work in a version-control branch.
2. Edit the relevant JSON for content changes or all affected HTML files for shared layout changes.
3. Validate the JSON syntax.
4. Start a local web server and open `index.html` through `localhost`.
5. Test desktop and narrow/mobile widths.
6. Exercise every changed interaction, not just the first question.
7. Check the browser developer console for loading or JavaScript errors.
8. Confirm images, rationales, answer scoring, reset controls, and navigation.

Validate all active JSON files in PowerShell with:

```powershell
$files = @(
  'flash_card_terms.json',
  'BOC Practice Questions.json',
  'practice_test_1_questions.json',
  'practice_test_2_questions.json'
)

foreach ($file in $files) {
  Get-Content -LiteralPath $file -Raw | ConvertFrom-Json | Out-Null
  Write-Output "Valid JSON: $file"
}
```

## Pre-release checklist

- Open the home page and follow all four internal links.
- Confirm each page loads its JSON without an error message.
- Answer at least one question of every modified type.
- Verify correct and incorrect feedback and rationale text.
- Test domain filters on the BOC practice-question page.
- Test the wrong stack, reset controls, stopwatch, and saved progress.
- Test flash-card flipping, shuffling, and “My Study Deck.”
- Confirm every changed image loads and has appropriate alternative text.
- Confirm the footer logo and copyright link appear on all five pages.
- Test at a mobile-width viewport and with keyboard-only navigation.
- Check the browser console for errors.

## Common pitfalls

- Opening an HTML file directly with a `file://` URL can prevent JSON loading. Use a local server.
- JSON does not allow comments or trailing commas.
- Answer indices are zero-based, not one-based.
- A missing comma, quote, or brace can prevent an entire dataset from loading.
- Duplicate or changed IDs can corrupt or disconnect saved progress.
- Renaming a JSON file requires changing its hard-coded `fetch()` path in the matching HTML page.
- Renaming shared assets such as the logo or copyright document requires updating all five pages.
- Site-wide CSS and header/footer code are duplicated across pages.
- Archived files may look similar to live files; only the active files listed above are published by the home page.

## Deployment

Deploy the active HTML files, all four active JSON files, `images/` with its directory structure intact, and `BOC Copyright Page.docx` to the same web root. No compilation step is required. The host must serve JSON and image files as static assets, and filenames containing spaces must remain accessible.

After deployment, perform the pre-release checklist on the hosted URL because web-server path handling can differ from local Windows path handling.
