# Website redesign preview

The `docs/` directory contains only public website files. The original website
pages at the repository root are unchanged. While GitHub Pages publishes from the
repository root, open `docs/` beneath the live site's URL to view the redesign.
Selecting `/docs` as the publishing source instead serves the redesign at the
site's root URL.
Repository documentation, `.gitignore`, and `CNAME` remain at the repository root.
Both ignore files were blank when the nested copy was removed; there were no
additional ignore rules to merge.

## Pages

- [Home](docs/index.html): profile, professional links, research overview, and InsightX lab invitation.
- [Research](docs/research.html): recent Scholar publications followed by the
  existing publication list, preserved in its original order.
- [Teaching](docs/teaching.html): the eight supplied numbered courses and the
  special-topics course "Generative AI in Health." Its course number has not been
  verified. The future-courses section is commented out; replace its illustrative
  content with a confirmed schedule before removing the enclosing HTML comment.
- [Contact](docs/contact.html): existing contact information and professional links.
- [Theme comparison](docs/themes.html): four lighter alternatives with pure
  black body text, plus an optional original-palette reference. The self-contained
  experiment compares colors, typography, contrast, and interactive link styles.
  Option 04 is marked as selected and is applied to the preview website. Jumping
  between samples does not change the applied theme. Fonts use local system stacks,
  so their appearance can vary by device.

The selected theme is **Cool & clear (option 04)**: `#F5F9FF` page background,
`#000000` body and secondary text, `#273C75` indigo links and buttons, and `#E9F0FD`
panels. Headings and body text use `Verdana, Geneva, sans-serif`; body text is 18px
with a 1.75 line height. Large callouts also use pale panels with black text.

All internal page, stylesheet, and image links are relative to `docs/`.
Professional profiles, the lab website, and email links use their external URLs.
There are no scripts, external fonts, package dependencies, or build steps.

Google Scholar, GitHub, LinkedIn, and faculty-profile links appear beneath the
home-page affiliation. The pages have no footer. Only assets referenced by the
five HTML entry points, including their stylesheet dependencies, are kept in
`docs/`; the theme-comparison page is retained as an entry point.

The header stays visible while scrolling. Browsers supporting CSS scroll-driven
animations gradually compact its spacing over the first 120 pixels of scrolling
and add a subtle shadow. Other browsers keep the standard sticky header.
Reduced-motion preferences disable the scroll animation.

## Academic content sources

The title is Associate Teaching Professor, as supplied and confirmed by the
[Northeastern faculty profile](https://www.khoury.northeastern.edu/people/divya-chaudhary/).
The five research areas and eight numbered courses were supplied by the site owner.
No course terms or levels have been inferred.

The [Google Scholar profile](https://scholar.google.co.in/citations?user=s4AxRs8AAAAJ&hl=en&pagesize=100&sortby=pubdate)
was checked on December 21, 2026 (66 records). Thirty-four missing works were added
with source links, retaining all 21 original entries, including entries not on
Scholar and the original duplicate. Duplicate Scholar records and preprint/published
versions were grouped rather than imported as repeated titles. Related workshop
versions are linked within the corresponding entry where applicable.

Three Scholar records were not imported because their authorship does not match
the Northeastern faculty profile:

- "Wealth Gradient in Non-Communicable Diseases and Financial Risk: Evidence from
  Panel Data in India": the [publisher lists a same-name author at a school of economics](https://revistas.usc.gal/index.php/rge/article/view/11266),
  with ORCID 0000-0001-9572-3532.
- "Causal Impact of Primary Care and Publicly Funded Health Insurance on Catastrophic
  Health Spending From Climate-Sensitive Diseases in India":
  [Europe PMC](https://europepmc.org/article/MED/42219435) identifies the same economics
  affiliation and ORCID, not Northeastern.
- "Investigating the Influence of Frontline Healthcare Workers' Ecological,
  Personal, and Behavioural Awareness of Planetary Health on Patient Care":
  the [publisher's author list](https://tpmap.org/submission/index.php/tpm/article/view/2671)
  does not include Divya Chaudhary.

Confirm these with the site owner before considering them for inclusion. No
existing website publication was removed on the basis of Scholar membership.

## Local preview

From the repository root, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit `http://127.0.0.1:8000/docs/` or open
`http://127.0.0.1:8000/docs/themes.html` for the theme experiment.
Stop the server with Ctrl+C. The pages also work when opened directly as files.

## Publishing with GitHub Pages

When approved, in the repository's **Settings > Pages**, choose **Deploy from a
branch**, select the deployment branch, and choose **/docs** as the source folder.
Save the setting after pushing the renamed directory. This publishes the redesign
at the site's root URL without copying files over the original website or changing
internal links. Repository Pages settings are not changed by the directory rename.
If using a custom domain, confirm it in Pages settings for the new publishing
source. The theme experiment can be removed once it is no longer needed.