# Structural and Functional Connectomes  
### Diffusion MRI and Resting-State fMRI (Project 3)

## Masters in Biomedical Engineering – Neuroimaging Project  
**Second Semester, Third Period, 2025/26**

**Group Members:**  
- Afonso Martins (ist1102790)  
- David Lopes (ist1106185)  
- Leonor Caldeira (ist1105844)  
- Leonor Ferreira (ist1106758)  
- José Caldeira (ist1107206)  

---

## Abstract

This project investigates the relationship between structural and functional brain connectivity in the context of brain tumour pathology. Using data from the OpenNeuro ds001226 dataset, we compared a healthy control (sub-CON07) with an oligodendroglioma II patient (sub-PAT28). Structural connectomes were derived from diffusion MRI through fibre orientation estimation and tractography, while functional connectomes were constructed from resting-state fMRI after standard preprocessing and nuisance regression. Both modalities were parcellated using the Schaefer 100 atlas. Structure–function coupling was quantified using similarity measures, such as Spearman correlation and cosine similarity, to assess the correspondence between modalities, alongside additional structural measures including edge weight and fractional anisotropy. Our results suggest that tumour presence disrupts structural and functional connectivity, altering global network organisation. These findings highlight the impact of brain tumours on large-scale brain networks and demonstrate the value of multimodal neuroimaging for understanding pathological connectivity changes.

---

## References

### Software & Tools
- **FSL (FMRIB Software Library)**  
  Jenkinson, M., Beckmann, C. F., Behrens, T. E., Woolrich, M. W., & Smith, S. M. (2012). *NeuroImage*, 62(2), 782–790.

- **MRtrix3**  
  Tournier, J. D., et al. (2019). *NeuroImage*, 202, 116137.  
  https://doi.org/10.1016/j.neuroimage.2019.116137

- **Schaefer Atlas (2018)**  
  https://github.com/ThomasYeoLab/CBIG/tree/v0.14.3-Update_Yeo2011_Schaefer2018_labelname/stable_projects/brain_parcellation/Schaefer2018_LocalGlobal/Parcellations

---

### Dataset
- **OpenNeuro ds001226**  
  Hannelore Aerts and Daniele Marinazzo (2018). BTC_preop. OpenNeuro. [Dataset] doi: null

---

### Articles
1. Falcó-Roget, J., et al. (2024). *Communications Biology*, 7(1), 419.  
   https://doi.org/10.1038/s42003-024-06119-3  

2. Lozada, P. S. M., et al. (2025). *Cancers*, 17(13), 2174.  
   https://doi.org/10.3390/cancers17132174  

3. Jütten, K., et al. (2021). *Scientific Reports*, 11(1), 16790.  
   https://doi.org/10.1038/s41598-021-95932-5  

---

### Course Materials
- Xavier, M., & Mehta, N. (2026). *Lab Functional MRI – Part 1: Preprocessing*.  
  Neuroimaging 2025/2026, Instituto Superior Técnico. Tutors: B. Vale & V. Miguel.

- Xavier, M., & Mehta, N. (2026). *Lab Functional MRI – Part 3: Resting-state fMRI preprocessing*.  
  Neuroimaging 2025/2026, Instituto Superior Técnico. Tutors: B. Vale & V. Miguel.

- Xavier, M., & Mehta, N. (2026). *Lab Diffusion MRI*.  
  Neuroimaging 2025/2026, Instituto Superior Técnico. Tutors: B. Vale & V. Miguel.

---

**Note:** Analysis pipelines were adapted from course-provided laboratory notebooks.
