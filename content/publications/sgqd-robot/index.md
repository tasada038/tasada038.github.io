---
title: "Symmetry-Guided Quality-Diversity for Sample-Efficient Locomotion Discovery in Multi-joint Underwater Robots"
authors:
- me
- Renato Miyagusuku
- Koichi Ozaki
date: "2026-12-07T00:00:00Z"

# Schedule page publish date (NOT publication's date).
publishDate: "2026-12-07T00:00:00Z"

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ["article-journal"]

# Publication metadata — structured fields used by citation styles and BibTeX export.
publication:
  name: "IEEE Robotics and Automation Letters"
  # volume: 308
  # issue: 118261

peer_reviewed: true
open_access: true
license: CC-BY-4.0

external_link: https://tasada038.github.io/sgqd-robot/

# Summary. An optional shortened abstract.
summary: Quality-Diversity (QD) algorithms build a repertoire of diverse robot behaviors, but they need many rollouts to cover the archive. For underwater robots this is costly, simulators struggle with fluid dynamics (a large sim-to-real gap), and tethered robots can't run long experiments. This paper proposes Symmetry-Guided Quality-Diversity (SG-QD). Whenever a new niche is found, explicit symmetry operations (left-right, forward-backward, diagonal) are applied to the elite's genotype, and the resulting behavior is predicted analytically. Candidates predicted to land in empty niches are queued and evaluated first, so the archive fills faster within a limited rollout budget.

tags:
- Journal
featured: true

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: 'Image credit: [**Unsplash**](https://unsplash.com/photos/jdD8gXaTZsc)'
  focal_point: ""
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/projects/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: ""
---