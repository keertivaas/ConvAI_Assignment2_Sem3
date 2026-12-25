# ConvAI Assignment 2 - Semester 3

Conversational AI assignment repository for **AIMLZG521 — Assignment 2, Problem Statement 1: From Benchmarking to Production**.

The project compares an instruction-tuned small language model deployment strategy for a fictional financial-services banking assistant. It evaluates model selection, quantization, serving configurations, concurrency, response quality, reliability, service-level objectives (SLOs), infrastructure cost, and production readiness.

## Repository Contents

- `Group3_AIMLZG521_Assignment2_Final.ipynb` - Executed Jupyter notebook containing the complete analysis, benchmark implementation, experimental results, plots, tables, limitations, references, and final deployment recommendation.
- `Group3_AIMLZG521_Assignment2_Final.pdf` - PDF export of the executed notebook.
- `S1_26_AIMLZG521_Assignment2_PS1_AK.docx` - Original assignment problem statement and submission instructions.
- `Group3_AIMLZG521_Assignment2_Submission.zip` - Submission archive containing the executed notebook and PDF export.

## Assignment Coverage

The notebook includes:

1. **Benchmark design and model selection** - Model comparison, technical justification, a synthetic banking workload, policy data, metrics, and production SLOs.
2. **Quantization and deployment benchmarking** - Evaluation of FP16/BF16 and quantized configurations, memory use, latency, throughput, and output quality.
3. **Load testing and scalability** - Concurrent-request behavior and throughput limits on a Colab T4 GPU.
4. **Quality, reliability, and SLO evaluation** - Banking-specific response quality, edge cases, safety, and reliability risks.
5. **Cost and production recommendation** - Infrastructure assumptions, cost analysis, a consolidated decision matrix, proposed architecture, scalability improvements, and a final deployment conclusion.
