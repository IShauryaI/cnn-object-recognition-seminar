# CNNs and Transformers for object recognition

A seminar for COMP-8510 Visual Processing at the University of Windsor, presented by Shaurya Parshad in September 2025. It explains how computers find objects in pictures, and a 2023 paper that joins two methods into one.

**[Open the slides (PDF, 29 pages)](slides/deck.pdf)**

| | | |
| --- | --- | --- |
| ![First slide](slides/preview_1.png) | ![The model from the paper](slides/preview_2.png) | ![Results from the paper](slides/preview_3.png) |

## The short version

- A **CNN** looks at small areas. It is good at edges and texture.
- A **Transformer** looks at the whole picture. It is good at context.
- The **Dynamic Dual-Processing** model uses both and decides, for each area, which one to trust. The authors report similar accuracy with 46% less computing than a comparable model.

The model and its results are the work of Zhang, Bu and Hu. This repository holds the seminar slides, not code.

```mermaid
graph LR
    A[Picture] --> B[Shared features]
    B --> C[CNN: local detail]
    B --> D[Transformer: whole picture]
    C --> E[Combined features]
    D --> E
    E --> F[Objects found]
```

## Papers

1. Zhang, M., Bu, T., and Hu, L. (2023). *A Dynamic Dual-Processing Object Detection Framework Inspired by the Brain's Recognition Mechanism*. ICCV 2023.
2. Berrios, W., and Deza, A. (2022). *Joint Rotational Invariance and Adversarial Training of a Dual-Stream Transformer Yields State of the Art Brain-Score for Area V4*.

[BibTeX file](references/citations.bib)

## License

MIT, see [LICENSE](LICENSE).
