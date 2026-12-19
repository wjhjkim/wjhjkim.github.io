---
title:          "Asynchronous Flow Map Language Models"
anchor:         aFMLM
date:           2026-10-30 00:01:00 +0900
selected:       true
pub:            "ICLR 2027"
# underpub:       "Preprint."
# pub_pre:        "Submitted to "
# pub_post:       'Under review.'
# pub_last:       ' <span class="text-danger">Oral</span>'
pub_date:       ""
semantic_scholar_id: 0a5f19cbf423003efb00c6057ad379cc50aaa229 # use this to retrieve citation count
abstract: >-
  The order in which tokens are predicted in language modeling has a profound impact on the quality of generated sequences. Autoregressive and masked diffusion models iteratively fill in tokens and can exploit such orderings across generation steps, but how to leverage an ordering for one-step parallel language modeling is unclear. We introduce <strong>asynchronous flow map language models (aFMLMs)</strong>, which incorporate prediction order into one-step modeling by learning the flow maps of asynchronous flows. These flows specify an ordering through a tokenwise time schedule that controls the relative denoising progress of tokens. We formulate a general class of asynchronous flows that admit both prescribed and learned, state-adaptive schedules, show that they define valid flow maps, and develop new methods for their flow map distillation. The resulting models can generate all tokens in a single forward pass by internalizing the ordering encoded in the flow into their hidden computations. On Sudoku solving and code generation for GSM8K math word problems, aFMLM establishes new state-of-the-art one-step performance.
cover:          /assets/images/covers/afmlm.png
authors:
  - Chanhyuk Lee
  - Wonjung Kim
  - Patrick Pynadath
  - Jaehoon Yoo
  - Satoshi Hayakawa
  - Ruqi Zhang
  - Jinwoo Kim†
  - Seunghoon Hong†
links:
  Paper: https://arxiv.org/abs/2610.42018
  Code: https://github.com/david3684/async-fmlm
---
