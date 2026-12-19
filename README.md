# Beyond 2D Layout: Depth-Aware, Segmentation-Grounded Evaluation of Text-to-Image Compositionality

<p align="center">
  <strong>Ramindu Walgama</strong><sup>a</sup>,
  <strong>Sathiyamohan Nishankara</strong><sup>b</sup>,
  <strong>Asanka Perera</strong><sup>c</sup>
  <strong>Pubudu Sanjeewani</strong><sup>d</sup>,
</p>

<p align="center">
  <sup>a</sup> Informatics Institute of Technology, Colombo, Sri Lanka<br>
  <sup>b</sup> Faculty of Engineering, University of Moratuwa, Sri Lanka<br>
  <sup>c</sup> School of Engineering &amp; Digital Technologies, University of Southern Queensland, Brisbane, Australia<br>
  <sup>d</sup> School of Computing Technologies, RMIT University, Melbourne, Australia<br>
</p>

---

## Abstract

This work presents a comprehensive evaluation framework for assessing the compositionality capabilities of text-to-image generative models (T2I) that incorporate depth and segmentation information. Unlike traditional approaches relying solely on pixel-wise metrics or 2D layout analysis, our method leverages multi-modal assessments including YOLOv8 semantic segmentation for object detection and counting, monocular depth estimation for relative 3D positioning, and per-pixel color consistency checks against ground-truth masks. By evaluating 1,236 prompts across multiple seeds to ensure robust generation, we generate holistic per-category scores in four orthogonal dimensions: count accuracy, spatial position (depth-aware composition), color fidelity, and overall compositional coherence. This depth-grounded evaluation pipeline enables rigorous benchmarking of modern generative models beyond superficial visual similarity, providing fine-grained insights into how T2I systems genuinely compose scene elements based on textual specifications.

## Pipeline

<p align="center">
  <img src="pipeline.png" alt="Overview of the depth-aware, segmentation-grounded evaluation pipeline" width="100%">
</p>