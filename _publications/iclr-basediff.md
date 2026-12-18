---
title: "Base Composition Confounds Classifier-Free Guidance in DNA Diffusion Models"
collection: publications
permalink: /publication/iclr-basediff
redirect_from:
  - /publication/review-basediff
excerpt: "In diffusion models that design cell-type-specific enhancer sequences, stronger classifier-free guidance raises predicted chromatin accessibility while shifting base composition away from real sequences and distorting motif frequencies. Composition-neutral guidance removes sequence-wide base preferences from the guidance update without retraining and improves the accessibility-quality trade-off of a compact convolutional discrete diffusion model."
date: 2027-04-01 # only the year is displayed; ICLR 2027 meets in April 2027
venue: International Conference on Learning Representations (ICLR 2027)
paperurl: "https://openreview.net/forum?id=9CLIgl5JGV"
citation: #
authors: Anand, P., <u>Jeong, M.</u>, and Sankararaman, S.
category: conferences
note: "Accepted; to appear"
figure: /images/figures/basediff.svg
figure_alt: "Three small line plots, one per cell type, of the GC content of designed enhancers against guidance strength. With standard guidance the GC content moves away from the level of real enhancers as guidance increases, downward in GM12878 and HepG2 and upward in K562. With composition-neutral guidance it stays close to the real level."
figure_caption: "GC content of designed enhancers against guidance strength, from the paper. Standard classifier-free guidance moves base composition away from real enhancers, and composition-neutral guidance keeps it close."
---
