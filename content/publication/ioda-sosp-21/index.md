---
title: 'IODA: A Host/Device Co-Design for Strong Predictability Contract on Modern
  Flash Storage'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
- Huaicheng Li
- martinputra
- Ronald Shi
- Xing Lin
- Gregory R. Ganger 
- Haryadi S. Gunawi

# Author notes (optional)
# author_notes:
#   - 'Equal contribution'
#   - 'Equal contribution'

# Custom links (uncomment lines below)
links:
- name: PDF
  url: https://dl.acm.org/doi/10.1145/3477132.3483573
# - name: Slides
#   url: https://ucare.cs.uchicago.edu/slides/bibe23-cnt.pptx

date: '2021-10-16'
# doi: 'https://dl.acm.org/doi/10.1145/3477132.3483573'

# Schedule page publish date (NOT publication's date).
publishDate: '2023-12-19T19:16:42.953406Z'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types:
- paper-conference

# Publication name and optional abbreviated publication name.
publication: '*The 28th Symposium on Operating Systems Principles (SOSP), 2021*'
# publication_short: In *BIBE 2023*

abstract: 'Predictable latency on flash storage is a long-pursuit goal, yet unpredictability stays due to the unavoidable disturbance from many well-known SSD internal activities. To combat this issue, the recent NVMe IO Determinism (IOD) interface advocates host-level controls to SSD internal management tasks. Although promising, challenges remain on how to exploit it for truly predictable performance.
We present IODA,1 an I/O deterministic flash array design built on top of small but powerful extensions to the IOD interface for easy deployment. IODA exploits data redundancy in the context of IOD for a strong latency predictability contract. In IODA, SSDs are expected to quickly fail an I/O on purpose to allow predictable I/Os through proactive data reconstruction. In the case of concurrent internal operations, IODA introduces busy remaining time exposure and predictable-latency-window formulation to guarantee predictable data reconstructions. Overall, IODA only adds five new fields to the NVMe interface and a small modification in the flash firmware while keeping most of the complexity in the host OS. Our evaluation shows that IODA improves the 95–99.99th latencies by up to 75×. IODA is also the nearest to the ideal, no disturbance case compared to seven state-of-the-art preemption, suspension, GC coordination, partitioning, tiny-tail flash controller, prediction, and proactive approaches.'

# # Summary. An optional shortened abstract.
# summary: "We present CNT, a novel, semiautomated translator converting CWL workflows into Nextflow ones. CNT can automatically cover up to 81% of the production-grade workflows, substantially reducing development time."

tags: []

# Display this page in the Featured widget?
featured: true


# url_pdf: 'https://ucare.cs.uchicago.edu/pdf/bibe23-cnt.pdf'
# url_slides: 'https://ucare.cs.uchicago.edu/slides/bibe23-cnt.pptx'
# url_video: 'https://youtube.com'
# url_code: 'https://github.com/HugoBlox/hugo-blox-builder'
# url_dataset: 'https://github.com/HugoBlox/hugo-blox-builder'
# url_poster: ''
# url_project: ''
# url_source: 'https://github.com/HugoBlox/hugo-blox-builder'

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# image:
#   caption: 'Image credit: [**Unsplash**](https://unsplash.com/photos/pLCdAaMFLTE)'
#   focal_point: ''
#   preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
# projects:
#   - example

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
# slides: example
---
<!-- {{% callout note %}}
Click the _Cite_ button above to demo the feature to enable visitors to import publication metadata into their reference management software.
{{% /callout %}}

{{% callout note %}}
Create your slides in Markdown - click the _Slides_ button to check out the example.
{{% /callout %}}

Add the publication's **full text** or **supplementary notes** here. You can use rich formatting such as including [code, math, and images](https://docs.hugoblox.com/content/writing-markdown-latex/). -->
---
---

---
date: '2021-01-01'
publishDate: '2023-12-19T19:16:42.963757Z'
publication_types:
- paper-conference
---

