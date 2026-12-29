# Editing SDL with Pages CMS

The portfolio remains a static GitHub Pages site. [Pages CMS](https://app.pagescms.org/) edits the content files in this repository; it does not replace hosting.

## First-time setup

1. Merge the Pages CMS setup pull request into `main`.
2. Open [Pages CMS](https://app.pagescms.org/) and choose `Seidenfisch/website` on the `main` branch.
3. Refresh the repository if it was already open. You should see **Projects**, **Writing context**, and **Navigation labels** in the sidebar.

## Projects

The Projects archive is available at `/projects` in English, and `/de/projects`, `/fr/projects`, `/ja/projects` in the other languages. Legacy `/photos` URLs redirect to these pages. The individual project URLs remain unchanged.

Open **Projects** to edit a project entry's title, category, date/period, status/whereabouts, description, and ordered image paths. Each entry is one row in `content/projects.json`.

- Keep an existing project's **URL identifier** (`id`) unchanged, so old links keep working.
- The **first image path** is the cover photograph. Paths are relative to the repository root.
- Project photographs are organized in per-project subfolders, e.g. `assets/images/projects/brechschnell/full/Brechschnell (Bicycle).JPEG`. Generic filenames remain directly inside `assets/images/projects/` until manually sorted. The original filenames are preserved.
- To add new photos, upload them through Pages CMS **Media** (stored in `assets/images/uploads/`), then enter `assets/images/uploads/your-image.jpg` in the project's image paths. Move the image path to the first position if it should be the cover.
- Projects without any image paths are excluded from the gallery.

The Home featured projects remain Brechschnell, AEK II, and RotoLamp; their card text and photos follow the corresponding CMS entries.

## Writing context

Open **Writing context** to edit the metadata table and context note for each existing article. The `slug` matches the article's HTML filename and should not be changed.

The **full article text and embedded article images** are still in `writing/*.html`; this initial CMS setup does not turn long-form articles into rich-text CMS entries.

## Navigation labels

Open **Navigation labels** to edit the buttons in the header for **Home**, **Projects**, **Writing**, **Professional**, **About**, and **Say hello**.

- Each button has an English master label and separate German, French, and Japanese labels. You can choose the wording independently in each language.
- **Show button** hides a button in all languages without erasing its labels. Its link remains unchanged if you show it again.
- Only labels and visibility are editable; navigation destinations stay fixed, and the button order is unchanged.
- These short interface labels are **manually managed**, not processed by the DeepL content workflow. Changing the English wording will not overwrite your other languages, and automatic translation runs will not overwrite your choices.
- If a translated label is blank, the English label is used as a fallback.
- If JavaScript is disabled or settings cannot be loaded, the existing HTML navigation labels are shown.

## Professional page

The `professional.html` page (and `de/`, `fr/`, `ja/` versions) is available as a minimal placeholder. Its navigation label and visibility can be changed in **Navigation labels**. Page body content can be expanded later once the professional information and preferred structure are ready.

## About page

Open **About page** in Pages CMS to edit the first headline line, the blue-accent second line, short introduction, interests, portrait image path and descriptive alt text. The image path is relative to the repository root, e.g. `assets/images/about/Seiden (Photo of Author).jpg` or `assets/images/uploads/portrait.jpg`. The lower **Say hello** button uses the label from **Navigation labels** and keeps the fixed email link.

## Credits page

Open **Credits page** to edit each heading and acknowledgement, including the automatic-translation disclaimer and credits for Pages CMS, DeepL and GitHub. Body text supports safe Markdown links in the form `[Pages CMS](https://pagescms.org/)`.

**Translation:** About and Credits text is edited in English. Changes trigger the existing DeepL workflow to update German, French and Japanese. The translation state skips unchanged fields, and advanced manual translation overrides remain available in `content/translation-overrides.json`. The photo path and record identifiers are not translated. Until translations are ready, existing translated HTML remains visible.

## Publishing

Pages CMS commits edits to GitHub. If editing `main`, GitHub Pages normally deploys them automatically. A hard refresh might be necessary if a browser has cached an old page.

The content format is plain JSON, so editing on GitHub directly remains possible.\n\n## Asset folders\n\n- `assets/images/projects/` contains project folders with `full/` for original photographs and `webp/` for optimized versions, plus 28 unassigned camera-named photographs at the top level.\n- `assets/images/articles/` contains writing illustrations; `assets/articles/` retains source PDFs.\n- `assets/images/uploads/` stores new images uploaded through Pages CMS.\n- `assets/images/branding/` contains the SDL logo and older branding graphics.\n- `assets/images/about/` contains the About-page portrait.\n- `favicon.png` remains at the repository root for conventional browser favicon requests.\n\nWhen adding photos directly via GitHub, put them in the matching `assets/images/projects/<project-id>/full/` folder (or the main projects folder if the project is unknown) and add their paths in Pages CMS. Do not move photos without updating the English and translated project JSON records; the translation workflow copies English image paths into translated records on its next run.

## Full-resolution and WebP project photos

Each named project folder has `full/` (original images used by the site for now) and `webp/` (an empty directory with a `.gitkeep` placeholder). When creating a WebP version, place it in that project's `webp/` directory, preferably retaining the same image stem and using `.webp`, e.g. `full/Example.JPG` → `webp/Example.webp`.

**Uploading WebP files alone does not yet switch site thumbnails or galleries to WebP.** A future update should serve the WebP files for regular page display and retain the full-resolution originals for lightboxes. The current CMS `images` list continues to point at `full/` so the site keeps working while image conversion is in progress. Unidentified photos in the main `projects/` folder have not been moved.
