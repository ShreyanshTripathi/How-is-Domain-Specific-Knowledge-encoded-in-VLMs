# How is Domain-Specific Knowledge encoded in VLMs

## Authors
- Shreyansh Tripathi
- Ashraf Hesham Raghey Raghey Embaby

## Abstract
Vision-Language Models (VLMs) have advanced rapidly but often operate as "black boxes." This project investigates how domain-specific knowledge is encoded within these models by analyzing neuron-level specificity and internal representations. Using techniques like Domain Activation Probability Entropy (DAPE) and LogitLens, the study ranks neuron specificity across five domains in the LLaVA and InstructBLIP models. Findings reveal the presence of domain-specific neurons and distinct activation patterns, particularly for complex domains such as document analysis.

## Methodology
The study employs two primary mechanistic interpretability methods:
- **Domain Activation Probability Entropy (DAPE):** A neuron-level analysis tool used to identify neurons that are highly specialized for specific domains. Neurons in the 1st percentile of entropy are classified as domain-specific.
- **LogitLens:** A diagnostic tool used to decode hidden representations from both text and vision encoders, tracking how a token evolves into a final prediction through the network layers.

## Models Analyzed
- **LLaVA:** A vision-language model using a single image encoder.
- **InstructBLIP:** An architecture featuring a separate image encoder and text encoder, linked via a Query Transformer (Q-Former).

## Datasets
The analysis was conducted across five distinct domains using balanced data samples:
- **Natural Images:** VQAv2
- **Remote Sensing:** RS-VQA
- **Medical:** PMC-VQA
- **Documents:** DocVQA
- **Autonomous Driving:** LingoQA

## Key Results
- **Neuron Specialization:** Domain-specific neurons were identified across all model layers. The "Documents" domain showed a significantly higher number of specialized neurons compared to other categories, indicating a dedicated subnetwork for processing text-rich visual information.
- **Architectural Differences:** In InstructBLIP, domain specificity is most concentrated in the language module. The vision encoder and Q-Former modules appear to rely more on shared, generalized representations.
- **Processing Stability:** LogitLens analysis revealed that the Document domain follows a more stable and confident processing pattern (lower variance in KL-divergence) through the network layers compared to other domains like autonomous driving.

## Conclusion
Vision encoders demonstrate strong domain-specific activation for challenging tasks like document and remote sensing analysis. However, the language module consistently contains the highest number of domain-specific neurons overall. These findings provide a scientific foundation for improving the robustness and interpretability of VLMs in specialized, high-stakes settings.

## Code
The source code for this project will be uploaded soon.