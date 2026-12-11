# Jiaxin Pan — Physics & AI for Science

2026-11-04 OAL sharing update: `papers/Auckland_Study_Abroad_Sharing_2026.pdf` is linked from both the Auckland Visiting Student entry and the Study Abroad Student Ambassador experience. Chinese link label: 查看奥克兰境外学习分享会幻灯片（PDF） →. Both live links were verified in Chinese, with zero missing translations. Translation and navigation resource version parameters were refreshed to avoid reusing cached files after recent updates. Do not infer additional event dates or CV changes from hosting slides.

A bilingual research portfolio built with static HTML, CSS and JavaScript. No build step is required.

## Files

- `index.html`: shared semantic layout, English content and verified links.
- `translations.zh.js`: Chinese copy, accessible labels and metadata.
- `styles.css`: light editorial design and responsive layouts.
- `script.js`: language selection, section navigation and project deep links.
- `visuals.js`: Canvas2D spin fields, crystal geometry and subtle pointer parallax.
- `images/`: existing portraits, logos and icons.
- `papers/`: reviewed public PDFs; see the [public materials catalogue](papers/README.md) for reports, course writing and conference slides.

## Preview and checks

Serve the project directory with a local static server, for example:

```sh
python -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/`. Check desktop and mobile layouts, both languages, navigation and expandable project details.

```sh
node --check script.js
node --check translations.zh.js
node --check visuals.js
git diff --check
```

First-time visitors see English. The EN / 中文 control remembers a manual choice in local storage when available. Both languages share the same panels and project links; changing language preserves expanded details. The document language, title, descriptions and accessible labels update with the selection.

English text in `index.html` serves as the translation key. When editing it, update the corresponding key and Chinese copy in `translations.zh.js`. The page reports missing translations in the console and exposes their count as `document.documentElement.dataset.translationMissing` (expected: `0`). Names and technology identifiers may remain in English intentionally.

The graphics are conceptual artwork, not research outputs or physical simulations. Motion can be paused and respects the system's reduced-motion preference. Rendering stops when the page is hidden or all canvases are outside the viewport. Parallax is restricted to a fine pointer over the hero illustration.

The enlarged hero shows only a 23×23 conceptual XY spin lattice with a moving vortex, rotating arrows, traveling phase modulation and subtle pointer parallax. It uses a dedicated renderer; the two selected-research cards retain their original spin and crystal renderers. The hero is conceptual artwork; experiments now include 4×4 and 16×16 lattices. The About Me email is displayed with `[at]` and `[dot]` separators and has no `mailto:` link; this reduces direct harvesting of a literal address but does not prevent a determined crawler from reconstructing it.

## Content and publishing

Keep confirmed roles separate from project-wide work, and retain provisional titles, ongoing status and scientific limitations. HSSRLM preprocessing, candidate verification and the three-structure audit are confirmed individual contributions. The metal-node registry remains project-level work; individual ownership is not asserted. No research repository links should be added without verification that the URL is appropriate for public sharing.

The research content was reconciled with both projects' current chats and primary files on 2026-12-02. CrysSpec / HSSRLM has a complete working manuscript prepared for coauthor review, with confirmed co-first authorship. ACL remains the planned venue, with final submission arrangements awaiting team confirmation. The latest project evidence includes a 17-record T5-small pilot, a 20-description T5/Qwen development comparison, controlled ten-case revision experiments and a 30-record node registry. Describe these as bounded development studies, retaining the correct-node hints, prompt-length confound and offline nature of node-line assembly when presenting the revision results.

PHY4270 now covers shared-temperature Free/Nelson SPS, a frozen Nelson checkpoint evaluated at 12 temperatures on 4×4 lattices, and 16×16 scaling controls. The current multi-temperature comparison uses one training seed per model. Acceptance, candidate importance ESS, retained-chain statistics and physical-observable agreement are distinct quantities. The PHY4270 project was completed and defended in December 2026. The Research card links to the GitHub repository, final report and defense slides. Larger-lattice equilibration remains unresolved. Both downloadable CVs reflect this scope, with the research CV kept at two pages. Private report drafts remain in their source research projects.

Push and publish changes only when the user authorizes them. Certificate PDFs are linked from the corresponding certification, award or conference entry. Award years and conference details should follow the supplied certificates; mark certificates that have not yet been issued without adding placeholder links.

The URC2026 entry links to `papers/URC2026_Paper_Public.pdf`, the privacy-reviewed copy of the presented research paper. The student-number line, WeChat contact-card image and six Microsoft Forms editor URLs have been permanently removed. The unredacted original and local output folder are ignored by Git. Publish only the reviewed copy when updating this paper.

The related journal manuscript, "Mathematics self confidence and STEM major choice in an undergraduate survey", is listed separately as submitted to Reinvention: an International Journal of Undergraduate Research, awaiting editorial assessment, based on the user's submission receipt. It is not listed as accepted or confirmed in external peer review. The linked Zenodo and SSRN records contain the same final paper submitted to URC2026; Zenodo additionally includes presentation slides, as confirmed by the user on 2026-10-20. No private dashboard link or submission files are published.

The four conference photographs use responsive lossless WebP previews in `images/previews/` at 640px and 1200px widths. The links retain the original full-resolution JPEGs. Resizing reduces detail beyond the preview resolution, while lossless encoding avoids additional compression artifacts; visitors can open the unchanged originals for full detail.

The quantum harmonic oscillator course-project entry links to the 15-page
`papers/PHY2650_Quantum_Harmonic_Oscillator_Public.pdf`. This public copy preserves
both authors' names and the report content while permanently removing the student
numbers on page 1 and the contact-email sentence on page 12. The original
`PHY2650_Project_PAN_ZHU.pdf` is kept locally and ignored by Git.

On 2026-10-18 the user supplied Zenodo record 23439036 for the computational physics report. Public API metadata confirms DOI `10.5281/zenodo.23439036`, technical-note resource type, creators Jiaxin Pan and Mengxiang Zhu, and deposit date 2026-10-17. The original coursework date remains Spring 2025. The remotely deposited PDF has its first-page student numbers removed but retains a contact email on page 12; it is a different file from the site's existing privacy-reviewed copy. The site keeps the local public copy and adds the Zenodo DOI separately. Repository deposit is not claimed as conference publication or peer review.

On 2026-10-20, the user supplied an SSRN confirmation email stating that the paper is now posted (record 7625599). The website and both CVs therefore label it as a preprint posted on SSRN, superseding the previous platform-screening status. Reinvention remains submitted and awaiting editorial assessment; SSRN posting does not establish journal acceptance or peer review. Automated public-page access remains unavailable; the posting status is supported by the supplied confirmation, and no SSRN DOI or exact posting date is inferred.

## Choral music

The Experience panel contains three choir entries, linked directly by `#choir`.
Use **School of Music Choir, CUHK-SZ** in English and **音乐学院合唱班** in Chinese;
the university chorus retains its official English name **CUHK-SZ Chorus**.
The Auckland exchange semester is Spring 2026, confirmed by the user and the supplied
concert materials. The December 2025 poster spells the concert title **Winter Carols**.

`arts/AUSC_Performance_Record.pdf` is a two-page public performance record with
award-application headings removed. Its editable Overleaf project is in `arts/ausc/`;
compile `main.tex` together with `assets/` in Overleaf. When TeX is unavailable,
`python arts/ausc/build_pdf.py` reads the source's event/image macros and generates
the PDF through ReportLab. This is a limited renderer, not a LaTeX compiler.
The original application ZIP remains local and is ignored by Git.

Chorus photographs use responsive lossless WebP previews at 640px and 1200px widths,
loaded lazily inside a gallery that is open by default and can be collapsed.
Posters use 320px lossless previews; the AUSC May concert also has a 640px preview.
The May concert preview uses a clarity-enhanced derivative of the user-supplied
digital poster and links to the unchanged digital source. The AI-enhanced image
is a display derivative, not an official master. The performance-record PDF uses
the digital source rather than this derivative. Its ANZAC Eve poster was downloaded
from the [official Art of Remembrance 2026 event page](https://www.kahuistdavids.nz/events/art-of-remembrance-2026);
the downloaded 2500 × 3535 PNG is retained, with a resized lossless PNG used in the
PDF. Both photographed originals remain in `arts/ausc/assets/`.
Other previews link to their original supplied images. The six-video YouTube playlist was
verified on the choir's public channel; it opens on request rather than loading
an embedded player with the main page. The comprehensive CV includes all three
choir experiences and performance links; the two-page research CV stays focused
on research.

High-school education is archived in an HTML comment in `index.html` and a TeX
comment in the comprehensive CV, following the user's advisor's recommendation.
Economics Club precedes the Physics Society in both. The four URC originals were
renamed to `images/URC-1.jpg` through `URC-4.jpg`; their bytes and existing previews
are unchanged. `images/CUSZ-Chorus.png` preserves the supplied emblem screenshot;
`images/cuhksz-chorus-restored.png` is the AI-cleaned display version, not an
official vector master.

## Traditional CVs

`cv/research-cv.tex` is the research-application version; `cv/comprehensive-cv.tex` is the complete version. Both are standalone moderncv documents with no external image or input-file dependencies. The About Me section links to their PDF counterparts. See `cv/README.md` for regeneration, compilation limitations and the content-sync checklist.

## License

MIT


2026-10-20: Verified seven public works through ORCID 0009-0000-3877-646X and Zenodo record APIs. Added five course-writing entries and the URC preprint DOI; the numerical report retains its existing DOI. Zenodo resource types take precedence over ORCID imported labels. Bell report is omitted because no public record was confirmed. Added ORCID to both CVs. Repository name restored to J.Pan_CV. Preserve the existing project Pages URL because it is already used in applications; do not rename this repository without preserving that URL.

2026-10-21: Chinese course-work display titles checked against the public PDFs in Zenodo records 23448898, 23449042, 23449095 and 23447654. Preserve the Yuan Shikai proposal's original Chinese title and wordplay: 袁大头是冤大头？！——被历史误解的袁世凯. The three reflective journals have English-only original titles; their Chinese display names translate those originals without repository-added explanatory subtitles.

2026-10-21: Added Fall 2026 USTF reappointment (21 October–18 December), supporting MAT1001 Calculus, CSC1005 and PHY1001. Dates and Help Room role verified against the supplied private service agreement; course allocation verified against the supplied image. Retained the separate 2025 appointment. Do not publish the agreement or screenshot; only the reviewed factual text is public.
