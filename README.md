# Empirical Mode Reconstruction: Preserving Intrinsic Components in Data Augmentation for Intelligent Fault Diagnosis of Civil Aviation Hydraulic Pumps

*Linghui Meng, Minghang Zhao\*, Zhiquan Cui, Xingming Zhang, Shisheng Zhong*  
*Harbin Institute of Technology and China Electronic Product Reliability and Environmental Testing Institute*

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.compind.2021.103557-blue)](https://doi.org/10.1016/j.compind.2021.103557)
[![Free PDF](https://img.shields.io/badge/PDF-Author's_Manuscript-brightgreen)](https://zhao62.github.io/Empirical-Mode-Reconstruction/Empirical-Mode-Reconstruction-Fault-Diagnosis-Meng-2022.pdf)
[![Project Page](https://img.shields.io/badge/Website-Project_Page-informational)](https://zhao62.github.io/Empirical-Mode-Reconstruction/)
[![Journal](https://img.shields.io/badge/Computers_in_Industry_(Elsevier)-2022-orange)](https://doi.org/10.1016/j.compind.2021.103557)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4)](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

### 📄 Free Full-Text Access (Open-Access Author's Manuscript)

* **Download Free PDF:** **[Empirical-Mode-Reconstruction-Fault-Diagnosis-Meng-2022.pdf](https://zhao62.github.io/Empirical-Mode-Reconstruction/Empirical-Mode-Reconstruction-Fault-Diagnosis-Meng-2022.pdf)**
* **Publisher Version (Version of Record):** [ScienceDirect (Elsevier)](https://doi.org/10.1016/j.compind.2021.103557)

> *Copyright & License Notice: This is the author's accepted manuscript of an article published in Computers in Industry, Vol. 134, 103557 (2022), available online at https://doi.org/10.1016/j.compind.2021.103557. Made available under a [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) license for non-commercial use.*

---

## 🔍 Research Problem: Preserving Category Invariance Under Severe Imbalance

In **Prognostics and Health Management (PHM)** of civil aviation hydraulic pumps, normal operational samples vastly outnumber labeled fault records. Under such extreme **class imbalance**, deep convolutional neural networks (ConvNets) tend to overfit scarce minority samples or bias predictions toward the healthy majority class.

Unlike visual data augmentation (e.g., rotating or flipping images), mechanical vibration signals carry subtle amplitude-, frequency-, and phase-modulated fault signatures. Augmentation methods that alter intrinsic physical components risk shifting the true fault label and misleading downstream training.

---

## ⚙️ Methodology Overview (EMR)

<p align="center">
  <img src="fig3.png" alt="Fig. 3. Simulated vibration signal and extracted IMFs" width="85%">
</p>
<p align="center">
  <em>Fig. 3. Intrinsic Mode Functions (IMFs) extracted via Empirical Mode Decomposition (EMD), separating high- and low-frequency vibration components.</em>
</p>

1. **Intrinsic Mode Decomposition (EMD):** Faulty vibration signals are decomposed into a series of Intrinsic Mode Functions (IMFs), isolating vibration components associated with distinct physical sources.

<p align="center">
  <img src="fig4.png" alt="Fig. 4. Eight-step procedure of Empirical Mode Reconstruction" width="50%">
</p>
<p align="center">
  <em>Fig. 4. Eight-step Empirical Mode Reconstruction (EMR) pipeline for class-preserving vibration data augmentation.</em>
</p>

2. **Random IMF Re-Scaling & Reconstruction:** At every training epoch, one IMF is randomly selected and re-scaled with a stochastic weight drawn from a predefined interval before summing all IMFs back into a synthetic 1D vibration signal—preserving intrinsic fault characteristics while injecting controlled sample diversity.
3. **Zero-Mean & Standard Deviation Preservation:** Because vibration standard deviation (STD) strongly correlates with mechanical fault severity, reconstructed signals are zero-averaged and normalized back to match the exact STD (`σ₁ = σ₂`) of the original sample.

---

## 🌐 Key Findings & Cross-Disciplinary Relevance

Evaluated on ground-test civil aviation hydraulic pump vibration data under severe class imbalance (see full paper for detailed experiments, statistical tests, and t-SNE visualizations):

Qualitative Takeaways:
* **Category-Invariant Diversity:** Dynamically reconstructing signals from weighted IMFs at each training epoch expands minority-class coverage and mitigates overfitting without distorting fundamental fault modes.
* **Synergy Between Weighting Range and Network Capacity:** Investigation across multiple stochastic weighting intervals demonstrates that augmentation diversity should be balanced alongside ConvNet capacity via validation tuning.
* **Cross-Disciplinary Applicability:** As a signal-level augmentation technique, **Empirical Mode Reconstruction (EMR)** can be paired with CNNs, ResNets, or Transformers across **rotating/reciprocating machinery, wind turbines, acoustic emission diagnostics, and imbalanced time-series classification**.

---

## 🔗 Related Work in Our Group (PHM & Intelligent Diagnostics)

* **CAAN (Ships and Offshore Structures, 2026):** *Control-aware affine network: a novel framework for reliable fault diagnosis of marine diesel engines in dynamic maneuvers* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Affine-Network/)
* **CA-DANN (Transactions of the Institute of Measurement and Control, 2026):** *Fault diagnosis of marine diesel engine via control-aware domain adversarial network: A control-diagnosis collaboration perspective* — [Project Page & Free PDF](https://zhao62.github.io/Control-Aware-Domain-Adversarial-Network/)
* **TSRF (Measurement, 2025):** *Thermodynamic Simulation-assisted Random Forest: Towards explainable fault diagnosis of combustion chamber components of marine diesel engines* — [Project Page & Free PDF](https://zhao62.github.io/Thermodynamic-Simulation-Assisted-Random-Forest/)
* **SDTL (Journal of Power Sources, 2025):** *Deep transfer learning enabled online state-of-health estimation of lithium-ion batteries under small samples across different cathode materials, ambient temperature and charge-discharge protocols* — [Project Page & Free PDF](https://zhao62.github.io/SDTL-Battery-SOH/)
* **BMSFormer (Energy, 2024):** *BMSFormer: An efficient deep learning model for online state-of-health estimation of lithium-ion batteries under high-frequency early SOC data with strong correlated single health indicator* — [Project Page & Free PDF](https://zhao62.github.io/BMSFormer/)
* **RWE (IEEE TIM, 2022):** *Data Augmentation via Randomized Wavelet Expansion and Its Application in Few-Shot Fault Diagnosis of Aviation Hydraulic Pumps* — [Project Page & Free PDF](https://zhao62.github.io/Randomized-Wavelet-Expansion/)
* **WPD (Advanced Engineering Informatics, 2022):** *Highly Imbalanced Fault Diagnosis of Mechanical Systems Based on Wavelet Packet Distortion and Convolutional Neural Networks* — [Project Page & Free PDF](https://zhao62.github.io/Wavelet-Packet-Distortion/)
* **ResNet-APReLU (IEEE TIE, 2021):** *Deep Residual Networks With Adaptively Parametric Rectifier Linear Units for Fault Diagnosis* — [Project Page & Free PDF](https://zhao62.github.io/Adaptively-Parametric-ReLU/)

---

## 📝 Citation

If you find this method or paper helpful for your research, please consider citing:

```bibtex
@article{meng2022emr,
  title={Empirical mode reconstruction: Preserving intrinsic components in data augmentation for intelligent fault diagnosis of civil aviation hydraulic pumps},
  author={Meng, Linghui and Zhao, Minghang and Cui, Zhiquan and Zhang, Xingming and Zhong, Shisheng},
  journal={Computers in Industry},
  volume={134},
  pages={103557},
  year={2022},
  publisher={Elsevier},
  doi={10.1016/j.compind.2021.103557}
}
```

---

## 📬 Contact

For academic inquiries or full-text PDF requests for personal, non-commercial academic use, please feel free to contact the corresponding author: Minghang Zhao (`zhaomh@hit.edu.cn`). I am always happy to share a personal copy.

* **Google Scholar:** [Minghang Zhao's Google Scholar](https://scholar.google.com/citations?user=k82TzLwAAAAJ&hl=en)

---

**Topics:** `Data Augmentation` · `Empirical Mode Decomposition` · `Class Imbalance` · `Fault Diagnosis` · `Convolutional Neural Network` · `Vibration Signal` · `Aviation Hydraulic Pump` · `PHM`
