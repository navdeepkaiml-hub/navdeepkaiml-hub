<h1 align="center">Navdeep Kumar</h1>
<p align="center">AI &amp; ML student | AI safety, model evaluation and reliable ML</p>
<p align="center">
  <a href="https://www.linkedin.com/in/navdeep-kumar-aiml/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&amp;logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:navdeepkaiml@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?logo=gmail&amp;logoColor=white" alt="Email"></a>
  <a href="https://drive.google.com/file/d/16c9WlC_Vh_2zp9WmemIP97mflie7PGmf/view?usp=drivesdk"><img src="https://img.shields.io/badge/Research_manuscript-4285F4?logo=googledrive&amp;logoColor=white" alt="Research manuscript"></a>
</p>

## About me

I'm a B.Tech Computer Science and Engineering (AI & ML) student at Roorkee Institute of Technology. My independent research focuses on testing whether AI systems are reliable when their answers, evidence or evaluation conditions change.

I work with natural language processing, machine learning and statistical evaluation. I'm interested in research internships and collaborations in AI safety, language model evaluation and financial AI reliability.

## Independent research

### Evidence selection and dataset shortcuts in RAGTruth hallucination detection

[![GitHub](https://img.shields.io/badge/Code-181717?logo=github&logoColor=white)](https://github.com/navdeepkaiml-hub/ragtruth-evidence-verification)
[![Google Drive](https://img.shields.io/badge/Read_paper-4285F4?logo=googledrive&logoColor=white)](https://drive.google.com/file/d/16c9WlC_Vh_2zp9WmemIP97mflie7PGmf/view?usp=drivesdk)

Independent research manuscript, December 2026 (not peer reviewed).

I evaluated MiniLM similarity, BART-MNLI and simpler baselines on RAGTruth, a dataset of 17,790 generated responses and 131,110 derived sentence claims. I studied the effect of evidence selection, metadata shortcuts and review budgets using source-grouped analysis.

- Exhaustive evidence raised test sentence AP from 0.2159 to 0.2322. The paired source-bootstrap 95% interval for the difference was 0.00755 to 0.02530.
- Top-five selection missed the highest BART-defined entailment unit for 18.34% of test claims.
- A supervised metadata-only baseline scored 0.2758 AP without reading evidence. This is a diagnostic for dataset shortcuts, not a direct comparison with zero-shot detectors.

The [repository](https://github.com/navdeepkaiml-hub/ragtruth-evidence-verification) has the code, audited results, limitations and a CPU-only check of selected findings.

## Selected projects

| Project | What I investigated or built |
|---|---|
| [![GitHub](https://img.shields.io/badge/-EvalFlips-181717?logo=github&logoColor=white)](https://github.com/navdeepkaiml-hub/evalflips) | Open-source evaluation regression analysis: paired case-level changes, exact McNemar tests and traffic-mix sensitivity. [Live demo](https://navdeepkaiml-hub.github.io/evalflips/) |
| [![GitHub](https://img.shields.io/badge/-UPI_Fraud_Robustness-181717?logo=github&logoColor=white)](https://github.com/navdeepkaiml-hub/upi-fraud-robustness) | Evaluation of fraud detection under simulated distribution shift; PR-AUC fell from 0.747 to 0.239 in the studied setting. |
| [![GitHub](https://img.shields.io/badge/-Safe_Blood_Typing-181717?logo=github&logoColor=white)](https://github.com/navdeepkaiml-hub/safe-bloodtyping) | Synthetic image classification with temperature scaling, split conformal prediction and out-of-distribution gating. A research prototype, not a clinical tool. |
| [![GitHub](https://img.shields.io/badge/-Razorpay_Risk_Manager-181717?logo=github&logoColor=white)](https://github.com/navdeepkaiml-hub/razorpay-risk-manager) | Payment-risk prototype with model-based scoring, manual-review routing and audit logs. |
| [MyCrushPDF](https://mycrushpdf.com/) | A web toolkit for merging, splitting, compressing and editing PDF documents. |

## Tools I use

**Research and ML:** Python, PyTorch, scikit-learn, Hugging Face Transformers, sentence-transformers, NumPy, Pandas, SciPy, Matplotlib, Jupyter, MLflow.

**Software and data:** JavaScript, C, Java, SQL, PostgreSQL, MySQL, Git, GitHub Actions, Power BI, Tableau.

## Education

**Roorkee Institute of Technology**  
B.Tech, Computer Science and Engineering (AI & Machine Learning) · Expected graduation: 2028
