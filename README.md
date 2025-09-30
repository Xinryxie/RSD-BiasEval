# RSD-BiasEval
We introduce RSD-BiasEval, the first framework for systematic bias evaluation in remote sensing datasets. 

🚀 Overview
RSD-BiasEval is the first systematic and quantifiable framework designed to evaluate bias in remote sensing datasets. We address the critical challenge of dataset bias—a key factor causing models to fail in real-world scenarios despite extensive training.

❓ The Problem
Models trained on remote sensing data often generalize poorly due to inherent biases from subjective data selection and objective sampling limitations. Traditional methods like data augmentation offer limited improvements at high costs.

💡 Our Solution

Qualitative Analysis: We model the physical process of dataset creation to identify and define five distinct types of bias (Size, Angle, Class, Density, Scene).

Quantitative Metrics: We convert bias into a measurable distribution and employ Shannon's and Simpson's indices to quantify diversity and evenness, resulting in a precise bias score.

🎯 Key Result
Our framework enables data-efficient training. By identifying and mitigating bias, we achieve performance close to using 100% of the data with only 80% of the training volume, effectively reducing data requirements by 20% while maintaining stable accuracy.

📂 Repository Contents

Source code for the RSD-BiasEval framework.

Bias calculation scripts and evaluation metrics.

Documentation and examples for dataset analysis.

🌟 We provide a data-centric perspective to enhance model robustness and generalization in remote sensing.
