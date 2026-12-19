# Project documentation guide

## Which file should I edit?

Each project has one Markdown content file in the `projects/` folder. For example:

- `projects/aircraft-da62.md`
- `projects/balcony-project.md`
- `projects/fea-static.md`
- `projects/solidworks-bom.md`

Edit the matching Markdown file to update the detailed content shown on that project's full page. The homepage modal preview is generated from the beginning of the same Markdown file, so you do not need to maintain a second copy of the project description.

## How the homepage preview works

The modal uses a short excerpt from the start of the Markdown file. Keep the project title and opening introduction concise. The full project page displays the complete Markdown file, including all sections and project images.

The homepage project-card title and short card description are separate HTML content in the root `index.html`. Edit that file only when you want to change the text displayed directly on a project card, or the card's link and metadata.

## Recommended case-study structure

Use `projects/PROJECT-CASE-STUDY-TEMPLATE.md` as a starting point when creating or substantially expanding a project page. The suggested structure is:

1. Project introduction and overview
2. Objectives and constraints
3. Engineering approach
4. Technical implementation
5. Tools and technologies
6. Results and validation
7. Deliverables
8. Project gallery
9. Lessons learned and next steps

Not every project needs every section. Remove sections that do not apply rather than publishing empty headings. Do not add confidential client information, unsupported performance claims, or results that have not been verified.

## Adding images

1. Add the image to the existing `img/` folder.
2. Give it a descriptive filename, for example `balcony-assembly-overview.png`.
3. Reference it from the project's Markdown file using a relative path, for example:

   `![Balcony assembly overview](../img/balcony-assembly-overview.png)`

4. Use a short caption or explanatory sentence so visitors understand what the image shows.

## Other files

- `project-page.css`: styling shared by the dedicated project pages.
- `index.html`: homepage, project cards, modal preview behaviour, and card descriptions.
- `img/ingetalent-logo.webp`: main IngeTalent logo used in page headers.
- `img/ingetalent-favicon.png` and `img/ingetalent-favicon.ico`: browser-tab icons.

The dedicated project pages under `projects/<project-name>/index.html` load their content from the corresponding `projects/<project-name>.md` file. Normally, edit the Markdown file rather than editing the generated HTML page directly.
