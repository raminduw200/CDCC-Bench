# Beyond 2D Layout: Depth-Aware, Segmentation-Grounded Evaluation of Text-to-Image Compositionality

## Abstract

This work presents a comprehensive evaluation framework for assessing the compositionality capabilities of text-to-image generative models (T21) that incorporate depth and segmentation information. Unlike traditional approaches relying solely on pixel-wise metrics or 2D layout analysis, our method leverages multi-modal assessments including YOLOv8 semantic segmentation for object detection and counting, monocular depth estimation for relative 3D positioning, and per-pixel color consistency checks against ground-truth masks. By evaluating 1,236 prompts across multiple seeds to ensure robust generation, we generate holistic per-category scores in four orthogonal dimensions: count accuracy, spatial position (depth-aware composition), color fidelity, and overall compositional coherence. This depth-grounded evaluation pipeline enables rigorous benchmarking of modern generative models beyond superficial visual similarity, providing fine-grained insights into how T21 systems genuinely compose scene elements based on textual specifications.

---

**Ramindu Walgama**^a, **Sathiyamohan Nishankara**^b, **Pubudu Sanjeewanii**^c, **Asanka Perera**^d

^aInformatic Institute of Technology, Colombo, Sri Lanka
^bFaculty of Engineering, University of Moratuwa, Sri Lanka
^cSchool of Computing Technologies, RMIT University, Melbourne, Australia
^dSchool of Engineering & Digital Technologies, University of Southern Queensland, Brisbane, Australia