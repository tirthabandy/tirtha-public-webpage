---
title: "PROMPT: Probabilistic Motion Primitives based Trajectory Planning"
authors:
- Tobias Low
- admin
- Jason Williams
- Paulo V K Borges
date: "2021-07-01"
doi: "10.15607/RSS.2021.XVII.058"

# Schedule page publish date (NOT publication's date).
# publishDate: "2017-01-01T00:00:00Z"

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["1"]

# Publication name and optional abbreviated publication name.
publication: Robotics Science and Systems 2021
publication_short: RSS 2021

abstract: We present a novel approach to motion planning for autonomous ground vehicles by formulating motion primitives as probabilistic distributions of trajectories (aka probabilistic motion primitives - ProMP) and performing stochastic optimisation on them for ﬁnding an optimal path. We show that compared to the traditional approach of using discrete motion primitives or direct stochastic optimisation of the whole path, incorporating ProMPs enables higher quality of paths by enabling constraint conditioning, combination and blending of probability distributions. We present two motion planners utilizing this approach, feasibility based trajectory sampling (PROMPT-S) and stochastic gradient-based trajectory optimisation (PROMPT-O). We show simulation results of our approach outperforming state of the art optimisation as well as discrete motion primitives based planners. We additionally illustrate the versatility of our approach by showing PROMPT’s ability to handle signiﬁcantly skewed motion primitives, e.g, as induced by steering failure in AGVs as well as composition of motion primitives to perform complex manoeuvres. Finally, we demonstrate the practicality of these planners by implementing them on a real self-driving vehicle navigating on structured and unstructured off-road terrains.

# Summary. An optional shortened abstract.
summary: 

tags:
- Source Themes
featured: true

links:
- name: Publication page
  url: https://research.csiro.au/robotics/paper-prompt-probabilistic-motion-primitives-based-trajectory-planning/
url_pdf: https://www.roboticsproceedings.org/rss17/p058.pdf
# url_code: '#'
# url_dataset: '#'
# url_poster: '#'
url_project: 'project-gator'
url_slides: ''
# url_source: '#'
url_video: 'https://www.youtube.com/watch?v=p2OuLMt8qo4'

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder. 
image:
  # caption: 'Image credit: [**Unsplash**](https://unsplash.com/photos/pLCdAaMFLTE)'
  # focal_point: ""
  # preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects:
- project-gator

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: example
---

<!-- {{% callout note %}}
Click the *Cite* button above to demo the feature to enable visitors to import publication metadata into their reference management software.
{{% /callout %}}

{{% callout note %}}
Create your slides in Markdown - click the *Slides* button to check out the example.
{{% /callout %}} -->

<!-- Supplementary notes can be added here, including [code, math, and images](https://wowchemy.com/docs/writing-markdown-latex/). -->
