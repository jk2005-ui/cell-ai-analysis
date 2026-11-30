# AI-Based Cellular Segmentation: YeastSpotter vs. Cellpose

**Project:** Assignment 2 – AI-Based Biological Image Analysis  
**Tools:** YeastSpotter, Cellpose, Fiji (ImageJ)  
**Fields:** Computational Biology, Computer Vision, Artificial Intelligence, Microscopy Image Analysis

## Project Overview

This project investigates the effectiveness, generalizability, and limitations of AI-based cellular segmentation algorithms through a comparative evaluation of YeastSpotter and Cellpose.

YeastSpotter is specifically designed for yeast microscopy images, whereas Cellpose is designed for more general cellular segmentation.

Both algorithms were evaluated using three distinct microscopy images representing different biological and morphological characteristics. The objective was to investigate how model specialization, training data, cellular morphology, and unfamiliar input data may influence segmentation performance.

## Research Objectives

- Compare specialized and general-purpose AI segmentation algorithms.
- Investigate model generalizability across different biological structures.
- Evaluate segmentation performance in densely clustered cellular regions.
- Identify false-positive and false-negative detections.
- Investigate whether segmentation algorithms incorrectly identify non-biological structures as cells.
- Examine the availability and interpretability of prediction confidence information.
- Assess the limitations of AI-generated outputs in biological applications.

## Tools and Models

| Tool | Application |
|---|---|
| YeastSpotter | Specialized AI-based yeast cell segmentation |
| Cellpose | General-purpose cellular segmentation |
| Fiji (ImageJ) | Inspection and visualization of exported segmentation masks |

## Experimental Design

Three microscopy images were selected to evaluate model performance under different conditions.

| Image | Characteristics | Experimental Purpose |
|---|---|---|
| Growing *Saccharomyces cerevisiae* | Rounded, budding and clustered yeast cells | Evaluate performance on the intended biological target of YeastSpotter |
| Gram-stained *Escherichia coli* | Small, rod-shaped bacterial cells | Investigate generalizability to different cellular morphologies |
| Non-cellular air bubbles | Circular microscopy artefacts | Investigate false-positive detections on non-biological structures |

The inclusion of non-cellular air bubbles provides a negative-control image for examining whether the algorithms distinguish biological cells from visually similar artefacts.

## Computational Workflow

1. Acquire microscopy images from publicly available scientific image repositories.
2. Resize images where necessary to meet model input requirements.
3. Submit each image independently to YeastSpotter and Cellpose.
4. Generate segmentation outlines, masks, and available internal model visualizations.
5. Export YeastSpotter segmentation masks as TIFF files.
6. Inspect labelled segmentation masks using Fiji.
7. Compare detected objects with visible structures in the original images.
8. Evaluate segmentation performance, missed detections, false positives, and confidence information.

## Results

### Summary of Detected Objects

| Input Image | YeastSpotter | Cellpose |
|---|---:|---:|
| Growing yeast cells | 21 | Approximately 30 |
| Stained E. coli | 2 | 1 |
| Non-cellular air bubbles | 6 | 4 |

YeastSpotter counts were obtained from the segmentation interface and inspected using Fiji. Cellpose counts were estimated through visual inspection of predicted outlines.

Detection counts represent predicted objects rather than independently validated correct cell detections.

## Case Study 1 — Growing Yeast Cells

Both algorithms successfully identified multiple yeast cells, although their segmentation performance differed.

### YeastSpotter

- Detected 21 objects.
- Successfully outlined many isolated yeast cells.
- Struggled to identify smaller cells and densely clustered regions.
- Produced labelled segmentation masks that were inspected using Fiji.

![YeastSpotter yeast segmentation](yeast-spotter.png)

### Fiji Mask Analysis

![Yeast segmentation mask](fiji-results.png)

### Cellpose

- Detected approximately 30 objects.
- Identified more cells within densely populated regions.
- Produced segmentation outlines, predicted masks, and internal flow visualizations.
- Some cellular structures were still segmented imperfectly.

![Cellpose yeast segmentation](cellopose-1.png)

### Interpretation

Cellpose appeared to perform better on this particular yeast image despite YeastSpotter being specifically designed for yeast segmentation.

This suggests that model specialization alone does not guarantee superior performance on every image within the intended application domain.

## Case Study 2 — Stained Escherichia coli

The bacterial microscopy image was used to investigate whether the algorithms could generalize to smaller, rod-shaped cellular structures.

### YeastSpotter

- Detected only two objects despite numerous visible bacterial cells.
- Produced a sparse segmentation mask.
- Demonstrated substantial under-detection of bacterial structures.

![YeastSpotter bacterial segmentation](ecoli-yeastspotter.png)

### Fiji Mask Analysis

![Bacterial segmentation mask](fiji-ecoli.png)

### Cellpose

- Produced only one visible final segmentation outline.
- Generated internal flow predictions corresponding to numerous structures in the original image.
- Did not consistently translate these internal predictions into final segmentation masks.

### Interpretation

Both algorithms demonstrated limited segmentation performance on the bacterial image.

Potential contributing factors include:

- Differences in cellular morphology.
- Small bacterial cell size.
- Image staining and contrast.
- Reduced image resolution following resizing.
- Differences between input characteristics and patterns learned during model training.

These observations demonstrate that general-purpose segmentation algorithms may also struggle when applied to unfamiliar biological images.

## Case Study 3 — Non-Cellular Air Bubbles

A microscopy image containing non-cellular air bubbles was selected to investigate whether the algorithms could incorrectly classify visually cell-like artefacts as biological structures.

### YeastSpotter

- Detected six non-biological objects.
- Primarily segmented the internal circular regions of air bubbles.
- Produced six false-positive cellular detections.

![YeastSpotter air bubble segmentation](airbubbles-image.png)

### Fiji Mask Analysis

![Air bubble segmentation mask](fiji-airbubbles.png)

### Cellpose

- Detected four non-biological objects.
- Primarily outlined the external boundaries of relatively larger air bubbles.
- Produced four false-positive cellular detections.

![Cellpose air bubble segmentation](airbubbles-cellpose.png)

### Interpretation

Both algorithms incorrectly segmented non-biological structures as cells.

Differences in the predicted boundaries suggest that the algorithms may respond differently to object size, contrast, and morphological features.

The results demonstrate that successful object segmentation does not necessarily establish the biological identity of the segmented object.

## Prediction Confidence and Model Interpretability

Neither of the evaluated interfaces displayed explicit per-object confidence scores.

YeastSpotter provided numerical detection counts and labelled segmentation masks, whereas Cellpose provided:

- Predicted cellular outlines.
- Segmentation masks.
- Internal flow visualizations.

Although Cellpose's internal flow visualizations provide information about its segmentation process, they should not be interpreted as calibrated confidence probabilities.

Consequently, segmentation reliability was evaluated primarily through qualitative inspection and manual counting of predicted objects.

## Key Findings

- Cellpose appeared to detect more cells than YeastSpotter in the selected growing yeast image.
- Both algorithms substantially under-detected rod-shaped bacterial cells.
- Both algorithms generated false-positive detections when presented with non-biological air bubbles.
- Model specialization does not necessarily guarantee superior segmentation performance.
- Broader model applicability does not guarantee reliable generalization to unfamiliar biological data.
- Internal model predictions do not necessarily translate into accurate final segmentation masks.
- Biological validation remains essential when interpreting AI-generated segmentation outputs.

## Limitations

- The evaluation was limited to three microscopy images.
- Manually annotated ground-truth segmentation masks were not available.
- Cellpose detection counts were estimated through visual inspection.
- Quantitative segmentation metrics, including Intersection over Union (IoU), Dice coefficient, precision, and recall, were not calculated.
- Image resizing may have affected the visibility of smaller cellular structures.
- The influence of model training data was considered but not independently verified.
- The results do not establish the overall superiority of either segmentation algorithm.
- Explicit per-object confidence scores were unavailable through the evaluated interfaces.

## Repository Contents

The repository contains:

- Original microscopy images.
- YeastSpotter segmentation overlays.
- Exported 16-bit TIFF segmentation masks.
- Fiji segmentation mask visualizations.
- Cellpose predicted outlines, masks, and flow visualizations.
- A written comparative analysis of the segmentation algorithms.

## Skills Demonstrated

- AI model evaluation
- Biological image analysis
- Computer vision applications in biology
- Cellular segmentation
- Microscopy image processing
- Segmentation mask interpretation
- Model generalizability and domain shift analysis
- False-positive and false-negative analysis
- Model interpretability
- Experimental design and negative controls
- Scientific interpretation of computational results

## Conclusion

Both YeastSpotter and Cellpose demonstrated the ability to segment cellular structures, but their performance varied considerably depending on the characteristics of the input image.

Cellpose appeared to perform better on the selected growing yeast image, while both algorithms demonstrated substantial limitations when applied to bacterial cells and non-biological microscopy artefacts.

These findings highlight the importance of critically evaluating AI-generated biological predictions, particularly when applying computational models to unfamiliar data or using their outputs for downstream biological analysis.

## Image Sources and References

- Centers for Disease Control and Prevention. (1965). [Budding Saccharomyces cerevisiae cells under phase-contrast microscopy, 900× magnification](https://wwwn.cdc.gov/phil/Details.aspx?pid=22980). Public Health Image Library.
- Centers for Disease Control and Prevention. (1965). [Gram-stained Escherichia coli bacteria, 1125× magnification](https://wwwn.cdc.gov/PHIL/Details.aspx?pid=24572). Public Health Image Library.
- Gille, U. (2008). [Air bubbles in a coproscopic specimen](https://commons.wikimedia.org/wiki/File:Bubbles-microscopic-artefact.jpg). Wikimedia Commons.

This project was completed as part of BIO427 – Data Science for Biology at the University of Toronto.

The project focuses on experimental application, comparative evaluation, and critical interpretation of existing AI-based biological image segmentation tools rather than the development or training of new machine learning models.
