# From Orbit to Subsurface: A Review of Machine Learning Linking Remote Sensing and Near-Surface Geophysics, with the STRATA Protocol

Companion repository for the survey *From Orbit to Subsurface: A Review of Machine Learning Linking Remote Sensing and Near-Surface Geophysics, with the STRATA Protocol* by Dr Bibin Wilson (2026), available as a preprint on EarthArXiv (version 1, not peer reviewed): [doi.org/10.31223/X57C1R](https://doi.org/10.31223/X57C1R). It holds the paper list, every table of the survey in machine-readable form, the figures and the search queries.

## Contents

- [Paper list](#paper-list): all 169 works cited in the survey, newest first, with arXiv and DOI links.
- `references.csv`: the same references with year, type (journal or proceedings, arXiv-only, other), arXiv ID and DOI.
- `references.bib`: the same references as BibTeX (`@misc` entries; check fields before reuse).
- `tables/`: every table in the paper as CSV, with its caption in the first row. Numbers in the tables are as reported by the original authors, not re-run.
- `figures/`: the figures of the paper (PDF).
- `search/`: the keyword queries behind the literature collection and `search_counts.py`, which counts matching records on arXiv and OpenAlex.

## STRATA reporting protocol and audit

The survey proposes STRATA, a protocol of six items and 15 checks for evaluating and reporting machine-learning models that link remote sensing to near-surface geophysical or subsurface targets (Section 12). Its items are Spatially blocked splits (S), Truth-support matching between label and input depths and footprints (T), Representativeness and area of applicability (R), Acquisition-time alignment of images and surveys (A), Transfer tests across sites, basins or geological strata (T) and Appraisal of uncertainty, including the influence of remote-sensing priors in inversion (A). The checklist of 15 checks (S1 to S3, T1 to T5, R1 and R2, A1 to A5) is given in Section 12.2 of the survey for copying into a paper's supplement, the master table of 60 studies is in [`tables/table-6.csv`](tables/table-6.csv), and the audit in [`tables/table-10.csv`](tables/table-10.csv) applies it retrospectively to 17 published studies from 2014 to 2026, chosen to span the surface-to-property, downscaling, fusion and geodetic-hydrogeophysical families. The entries are the survey's own reading of the main text of each paper, not the original authors' assessment; supplements were not read. Checks listed first are fully met, checks in parentheses partly met, "n.a." means not applicable, and any check not listed is not met. STRATA is meant to sit beside general reporting standards such as REFORMS and STeMP, not to replace them, and it has not yet been tested by independent groups. Section 12.4 of the survey describes a public-data test (SMAP downscaling against International Soil Moisture Network stations and a SoilGrids-style soil-property model under random, blocked and leave-one-stratum-out splits); results of that test, new audit rows and corrections with a page reference are welcome as issues or pull requests. The name is unrelated to the STRATA-S12 Sentinel-1/2 pretraining corpus (arXiv:2610.17680) and to the site-response program Strata (PEER Report 2008/10).

## Tables

| File | Caption | Rows |
| --- | --- | --- |
| [table-1](tables/table-1.csv) | Table 1. Closest existing reviews and how this survey differs. | 18 |
| [table-2](tables/table-2.csv) | Table 2. Sensing depth and physical pathway by remote-sensing modality. Depths are indicative and vary strongly with moisture, salinity and texture. The C-, L- and P-band bare-soil depths are rules of thumb that [21] calculates as half the wavelength, not measurements. | 11 |
| [table-3](tables/table-3.csv) | Table 3. Remote-sensing missions and systems relevant to orbit-to-subsurface studies. – = not verified against the source, omitted. | 16 |
| [table-4](tables/table-4.csv) | Table 4. Near-surface geophysical methods and their role. Depths and supports are indicative orders of magnitude and vary with instrument, layout and ground conditions. | 10 |
| [table-5](tables/table-5.csv) | Table 5. Datasets and resources for training and evaluation. | 16 |
| [table-6](tables/table-6.csv) | Table 6. Taxonomy of representative methods. A to E as defined above. Coupling: D = data-level, F = feature-level, P = physics-level. Model and input cells follow the cited paper or its abstract. | 60 |
| [table-7](tables/table-7.csv) | Table 7. Summary of property-prediction settings. | 6 |
| [table-8](tables/table-8.csv) | Table 8. Remote sensing and geophysics in geohazard assessment. | 6 |
| [table-9](tables/table-9.csv) | Table 9. Strategies for coupling remote sensing with geophysical inversion. | 8 |
| [table-10](tables/table-10.csv) | Table 10. Reported results and STRATA audit (as reported, not re-run). One rule is used for all rows, with the check numbers of Section 12.2: a check listed first is fully met, that is, every part of its wording is answered in the paper; a check in parentheses is partly met; n.a. = not applicable; any check not listed is not met. A4 is n.a. for every row, because no study runs an inversion with a prior, and A2 is n.a. where the target is static, a single-period or single-season value, or tied to single events. S1 to S3 are n.a. where no model is trained [68] or where the same grid is predicted only in later months [10], and T2 is n.a. where the predictors are land-surface model output and its forcing rather than remote-sensing data [10]. A5 is met where code and data are released; whether the exact splits are included was not checked. Rows were scored from the main text only. | 17 |

## Reproducing the search counts

```
python3 search/search_counts.py search/queries.json --since 2000-01-01 --until 2026-12-22
```

The script needs only the Python standard library and network access to export.arxiv.org and api.openalex.org. It counts records published between the two dates.

## Contributing

Corrections, missing papers and new results are welcome as issues or pull requests. Please cite the original paper for every number you add.

## Citation

If you use the review, the tables or STRATA, please cite the preprint:

```bibtex
@misc{wilson2026orbitsubsurface,
  title     = {{From Orbit to Subsurface: A Review of Machine Learning Linking Remote Sensing and Near-Surface Geophysics, with the STRATA Protocol}},
  author    = {Wilson, Bibin},
  year      = {2026},
  publisher = {EarthArXiv},
  doi       = {10.31223/X57C1R},
  url       = {https://doi.org/10.31223/X57C1R},
  note      = {Preprint, version 1}
}
```

## Paper list

### 2026

- [24] A. S. Akingboye, A. A. Bery, M. D. Dick, B. M. Ahmed, T. O. Ale, A. O. Olusola, "State-of-the-art review of artificial intelligence in environmental geophysics and geotechnical engineering," Preprints.org, 2026, doi:10.20944/preprints202605.1511.v1; journal version in Innovative Infrastructure Solutions, vol. 12, no. 1, 2, 2026, doi:10.1007/s41062-026-03107-w. [DOI](https://doi.org/10.20944/preprints202605.1511.v1)
- [25] Y. Dou, X. Wu, H. Gao, et al., "Artificial intelligence for subsurface imaging understanding: a decade review of challenges, methods, benchmarks, and outlook," arXiv:2606.09094, 2026. [arXiv](https://arxiv.org/abs/2606.09094)
- [132] B. Wilson, V. Bevin, K. R. Ragesh, M. Sanjay, S. Vineeth, P. V. Ananthakrishnan, V. Rishikesh, "What survives extreme compression? Vision-language embedding alignment at microcontroller scale," arXiv:2603.00136, 2026. [arXiv](https://arxiv.org/abs/2603.00136)
- [144] M. S. Al Nadabi, M. El-Diasty, T. Etri, M. R. Nikoo, "GRACE downscaling and machine learning models for groundwater prediction: a systematic review," Hydrology, vol. 13, no. 5, 135, 2026, doi:10.3390/hydrology13050135. [DOI](https://doi.org/10.3390/hydrology13050135)
- [151] A. Taghipour, R. Scott, M. Ghahremani, M. Jessell, F. Boussaid, H. Laga, M. Bennamoun, "Artificial intelligence for mineral exploration: methods, foundation models, and future directions," Preprints.org, 2026, doi:10.20944/preprints202607.2303.v1 (not peer reviewed). [DOI](https://doi.org/10.20944/preprints202607.2303.v1)
- [152] M. Nurtas, E. Orynbassarova, M. A. Mohammed, S. Nurmakhambet, A. Altaibek, E. Serikbayeva, B. Iskakov, "Integrated application of artificial intelligence and remote sensing techniques for improved subsurface resource exploration," Engineered Science, vol. 39, 1948, 2026, doi:10.30919/es1948. [DOI](https://doi.org/10.30919/es1948)
- [154] European Space Agency, "Mission overview" (Biomass mission page), Earth Online, https://earth.esa.int/eogateway/missions/biomass/description (accessed December 2026).
- [155] NASA Earthdata, "NISAR L-band data now publicly available," 21 July 2026, https://www.earthdata.nasa.gov/data/alerts-outages/nisar-l-band-data-now-publicly-available (accessed December 2026).
- [157] Y. Zhang, Y. Zhou, L. Niu, Y. Guo, "A global systematic review of land subsidence drivers, technologies, and future directions from monitoring to intelligence," Discover Geoscience, vol. 4, no. 1, 239, 2026, doi:10.1007/s44288-026-00618-y. [DOI](https://doi.org/10.1007/s44288-026-00618-y)
- [158] H. Namazi, M. F. Sulaima, O. Krejcar, A. Panwar, "AI-based multimodal fusion of geophysical and geochemical data for subsurface characterization," Environmental Earth Sciences, vol. 85, no. 14, 348, 2026, doi:10.1007/s12665-026-13089-8. [DOI](https://doi.org/10.1007/s12665-026-13089-8)
- [159] S. Maqbool, M. Tahir, D. Mulla, "Advances in estimating soil moisture from field to regional scale using remote sensing and machine learning models: a review," Remote Sensing, vol. 18, no. 23, 4139, 2026, doi:10.3390/rs18234139. [DOI](https://doi.org/10.3390/rs18234139)
- [160] M. R. Glover, J. L. Peña-Arancibia, D. Sarkar, et al., "Out-scaling apparent conductivity from ground acquired electromagnetic induction using satellite reflectance data to assess regional salinity and waterlogging," Agricultural Water Management, vol. 326, 110135, 2026, doi:10.1016/j.agwat.2026.110135. [DOI](https://doi.org/10.1016/j.agwat.2026.110135)
- [161] C. Zhang, Y. Fan, W. Han, Y. Ge, J. Zhu, T. Che, "High-resolution global groundwater storage anomalies: a 1 km downscaled dataset," Earth System Science Data, vol. 18, no. 10, pp. 7593-7626, 2026, doi:10.5194/essd-18-7593-2026. [DOI](https://doi.org/10.5194/essd-18-7593-2026)
- [162] M. Shi, X. Wang, C. Gu, M. Gao, C. Zhou, H. Gong, "Insights into spatial heterogeneity of land subsidence susceptibility using InSAR and explainable machine learning," Remote Sensing, vol. 18, no. 9, 1298, 2026, doi:10.3390/rs18091298. [DOI](https://doi.org/10.3390/rs18091298)
- [163] Z. Luo, E. Farahbakhsh, S. Hore, R. D. Müller, "DEEP-SEAM: an explainable semi-supervised deep learning framework for mineral prospectivity mapping," Geoscientific Model Development, vol. 19, no. 7, pp. 2593-2625, 2026, doi:10.5194/gmd-19-2593-2026. [DOI](https://doi.org/10.5194/gmd-19-2593-2026)
- [164] Y. Wei, Z. Wu, J. Wang, H. Shen, Y. Chen, "A 1 km gridded dataset of Northern Hemisphere permafrost active layer thickness (2000-2024)," Earth System Science Data, vol. 18, no. 11, pp. 8211-8227, 2026, doi:10.5194/essd-18-8211-2026. [DOI](https://doi.org/10.5194/essd-18-8211-2026)
- [165] J. Du, K. A. Endsley, K. Bakian Dogaheh, et al., "Assessing spatial heterogeneity of active layer thickness over Arctic-foothills tundra, North Slope Alaska," The Cryosphere, vol. 20, no. 8, pp. 4277-4291, 2026, doi:10.5194/tc-20-4277-2026. [DOI](https://doi.org/10.5194/tc-20-4277-2026)
- [166] N. Nakata, J. Liu, G. Chen, R. Nakata, C. Varadharajan, "Subsurface property mapping using Google AlphaEarth Foundations," arXiv:2604.14756, 2026. [arXiv](https://arxiv.org/abs/2604.14756)
- [168] J. Linnenbrink, J. Nowosad, M. Ludwig, A. F. Jablotschkin, F. Schumacher, T. Kattenborn, H. Meyer, "STeMP: Spatio-Temporal Modelling Protocol," arXiv:2607.20592, 2026. [arXiv](https://arxiv.org/abs/2607.20592)

### 2025

- [18] C. F. Brown, M. R. Kazmierski, V. J. Pasquarella, et al., "AlphaEarth Foundations: an embedding field model for accurate and efficient global mapping from sparse label data," arXiv:2507.22291, 2025. [arXiv](https://arxiv.org/abs/2507.22291)
- [19] H. Sheng, X. Wu, X. Si, J. Li, S. Zhang, X. Duan, "Seismic foundation model: a next generation deep-learning model in geophysics," Geophysics, vol. 90, no. 2, pp. IM59-IM79, 2025, doi:10.1190/geo2024-0262.1 (preprint arXiv:2309.02791, 2023). [arXiv](https://arxiv.org/abs/2309.02791) · [DOI](https://doi.org/10.1190/geo2024-0262.1)
- [20] A. M. Morley, T. A. Mather, D. M. Pyle, J.-M. Kendall, "Detecting shallow subsurface anomalies with airborne and spaceborne remote sensing: a review," Science of Remote Sensing, vol. 11, 100187, 2025, doi:10.1016/j.srs.2024.100187. [DOI](https://doi.org/10.1016/j.srs.2024.100187)
- [32] A. S. Akingboye, "Electrical and seismic refraction methods: fundamental concepts, current trends, and emerging machine learning prospects," Discover Geoscience, vol. 3, 87, 2025, doi:10.1007/s44288-025-00169-8 (arXiv:2404.00813). [arXiv](https://arxiv.org/abs/2404.00813) · [DOI](https://doi.org/10.1007/s44288-025-00169-8)
- [128] J. Jakubik, F. Yang, B. Blumenstiel, et al., "TerraMind: large-scale generative multimodality for Earth observation," Proc. IEEE/CVF International Conference on Computer Vision (ICCV), pp. 7383-7394, 2025, doi:10.1109/ICCV51701.2025.00693 (arXiv:2504.11171). [arXiv](https://arxiv.org/abs/2504.11171) · [DOI](https://doi.org/10.1109/ICCV51701.2025.00693)
- [142] Z. Fu, X. Zheng, Y. Yan, X. Xu, F. Zhou, X. Li, Q. Zhou, W. Mai, "The evolution of machine learning in large-scale mineral prospectivity prediction: a decade of innovation (2016-2025)," Minerals, vol. 15, no. 10, 1042, 2025, doi:10.3390/min15101042. [DOI](https://doi.org/10.3390/min15101042)
- [147] A.-M. Tompolidi, L. Mantovani, A. Frigeri, S. Nazzareni, "Remote sensing applications for geological mapping in the Mediterranean region: a review," Geosciences, vol. 15, no. 11, 425, 2025, doi:10.3390/geosciences15110425. [DOI](https://doi.org/10.3390/geosciences15110425)
- [153] European Space Agency, "Biomass takes to the skies," ESA Multimedia, 29 April 2025, https://www.esa.int/ESA_Multimedia/Images/2025/04/Biomass_takes_to_the_skies (accessed December 2026).
- [156] California Department of Water Resources, "DWR Airborne Electromagnetic (AEM) Surveys Data," dataset record, Data.gov, last updated 26 November 2025, https://catalog.data.gov/dataset/dwr-airborne-electromagnetic-aem-surveys-data (accessed December 2026).

### 2024

- [110] T. Davydzenka, P. Tahmasebi, N. Shokri, "Unveiling the global extent of land subsidence: the sinking crisis," Geophysical Research Letters, vol. 51, no. 4, e2023GL104497, 2024, doi:10.1029/2023GL104497. [DOI](https://doi.org/10.1029/2023GL104497)
- [111] L. O. Ohenhen, M. Shirzaei, C. Ojha, et al., "Disappearing cities on US coasts," Nature, vol. 627, no. 8002, pp. 108-115, 2024, doi:10.1038/s41586-024-07038-3. [DOI](https://doi.org/10.1038/s41586-024-07038-3)
- [141] K. Sun, Y. Chen, G. Geng, Z. Lu, W. Zhang, Z. Song, J. Guan, Y. Zhao, Z. Zhang, "A review of mineral prospectivity mapping using deep learning," Minerals, vol. 14, no. 10, 1021, 2024, doi:10.3390/min14101021. [DOI](https://doi.org/10.3390/min14101021)
- [143] V. Nourani, N. Jabbarian Paknezhad, A. W. M. Ng, Z. Wen, D. Dabrowska, S. Üzelaltınbulat, "Application of the machine learning methods for GRACE data based groundwater modeling, a systematic review," Groundwater for Sustainable Development, vol. 25, 101113, 2024, doi:10.1016/j.gsd.2024.101113. [DOI](https://doi.org/10.1016/j.gsd.2024.101113)
- [145] Q. Liu, J. Ma, "Foundation models for geophysics: review and perspective," arXiv:2406.03163, 2024. [arXiv](https://arxiv.org/abs/2406.03163)
- [146] T. Zhao, S. Wang, C. Ouyang, M. Chen, et al., "Artificial intelligence for geoscience: progress, challenges, and perspectives," The Innovation, vol. 5, no. 5, 100691, 2024, doi:10.1016/j.xinn.2024.100691. [DOI](https://doi.org/10.1016/j.xinn.2024.100691)
- [167] S. Kapoor, E. M. Cantrell, K. Peng, et al., "REFORMS: consensus-based recommendations for machine-learning-based science," Science Advances, vol. 10, no. 18, eadk3452, 2024, doi:10.1126/sciadv.adk3452. [DOI](https://doi.org/10.1126/sciadv.adk3452)

### 2023

- [16] J. Jakubik, S. Roy, C. E. Phillips, et al., "Foundation models for generalist geospatial artificial intelligence," arXiv:2310.18660, 2023. [arXiv](https://arxiv.org/abs/2310.18660)
- [135] A. N. Angelopoulos, S. Bates, "Conformal prediction: a gentle introduction," Foundations and Trends in Machine Learning, vol. 16, no. 4, pp. 494-591, 2023, doi:10.1561/2200000101 (arXiv:2107.07511). [arXiv](https://arxiv.org/abs/2107.07511) · [DOI](https://doi.org/10.1561/2200000101)
- [148] M. F. Hasan, R. Smith, S. Vajedian, R. Pommerenke, S. Majumdar, "Global land subsidence mapping reveals widespread loss of aquifer storage capacity," Nature Communications, vol. 14, 6180, 2023, doi:10.1038/s41467-023-41933-z. [DOI](https://doi.org/10.1038/s41467-023-41933-z)

### 2022

- [12] B. Wilson, R. Kumar, N. Bhogapurapu, A. Singh, A. Sethi, "Deriving surface resistivity from polarimetric SAR data using dual-input UNet," arXiv:2207.01811, 2022. [arXiv](https://arxiv.org/abs/2207.01811)
- [15] B. Wilson, A. Singh, A. Sethi, "Appraisal of resistivity inversion models with convolutional variational encoder-decoder network," IEEE Transactions on Geoscience and Remote Sensing, vol. 60, pp. 1-10, 2022, doi:10.1109/TGRS.2022.3217580. [DOI](https://doi.org/10.1109/TGRS.2022.3217580)
- [17] Y. Cong, S. Khanna, C. Meng, et al., "SatMAE: pre-training transformers for temporal and multi-spectral satellite imagery," Advances in Neural Information Processing Systems (NeurIPS), 2022 (arXiv:2207.08051). [arXiv](https://arxiv.org/abs/2207.08051)
- [81] C. Deng, S. Feng, H. Wang, et al., "OpenFWI: large-scale multi-structural benchmark datasets for full waveform inversion," NeurIPS Datasets and Benchmarks Track, 2022 (arXiv:2111.02926). [arXiv](https://arxiv.org/abs/2111.02926)
- [129] B. Wilson, A. Singh, A. Sethi, "Shallow water bathymetry survey using an autonomous surface vehicle," Proc. IEEE International Geoscience and Remote Sensing Symposium (IGARSS), pp. 7898-7901, 2022, doi:10.1109/IGARSS46834.2022.9884007 (arXiv:2207.08492). [arXiv](https://arxiv.org/abs/2207.08492) · [DOI](https://doi.org/10.1109/IGARSS46834.2022.9884007)
- [140] H. Shirmard, E. Farahbakhsh, R. D. Müller, R. Chandra, "A review of machine learning in processing remote sensing data for mineral exploration," Remote Sensing of Environment, vol. 268, 112750, 2022, doi:10.1016/j.rse.2021.112750 (arXiv:2103.07678). [arXiv](https://arxiv.org/abs/2103.07678) · [DOI](https://doi.org/10.1016/j.rse.2021.112750)
- [150] A. Kusupati, G. Bhatt, A. Rege, et al., "Matryoshka representation learning," Advances in Neural Information Processing Systems (NeurIPS), 2022 (arXiv:2205.13147). [arXiv](https://arxiv.org/abs/2205.13147)
- [169] J. Wilford, Y. Ley-Cooper, S. Basak, K. Czarnota, "High resolution conductivity mapping using regional AEM survey and machine learning," in K. Czarnota (ed.), Exploring for the Future: Extended Abstracts, Geoscience Australia, Canberra, 2022, doi:10.26186/146380; data package, 2022, doi:10.26186/146163. [DOI](https://doi.org/10.26186/146380)

### 2021

- [13] B. Rouet-Leduc, R. Jolivet, M. Dalaison, P. A. Johnson, C. Hulbert, "Autonomous extraction of millimeter-scale deformation in InSAR time series using deep learning," Nature Communications, vol. 12, 6480, 2021, doi:10.1038/s41467-021-26254-3. [DOI](https://doi.org/10.1038/s41467-021-26254-3)
- [26] S. Yu, J. Ma, "Deep learning for geophysics: current and future trends," Reviews of Geophysics, vol. 59, no. 3, e2021RG000742, 2021, doi:10.1029/2021RG000742. [DOI](https://doi.org/10.1029/2021RG000742)
- [29] A. M. J.-C. Wadoux, G. B. M. Heuvelink, S. de Bruin, D. J. Brus, "Spatial cross-validation is not the right way to evaluate map accuracy," Ecological Modelling, vol. 457, 109692, 2021, doi:10.1016/j.ecolmodel.2021.109692. [DOI](https://doi.org/10.1016/j.ecolmodel.2021.109692)
- [30] H. Meyer, E. Pebesma, "Predicting into unknown space? Estimating the area of applicability of spatial prediction models," Methods in Ecology and Evolution, vol. 12, no. 9, pp. 1620-1633, 2021, doi:10.1111/2041-210X.13650. [DOI](https://doi.org/10.1111/2041-210X.13650)
- [35] S. Cogliati, F. Sarti, L. Chiarantini, et al., "The PRISMA imaging spectroscopy mission: overview and first performance analysis," Remote Sensing of Environment, vol. 262, 112499, 2021, doi:10.1016/j.rse.2021.112499. [DOI](https://doi.org/10.1016/j.rse.2021.112499)
- [83] L. Poggio, L. M. de Sousa, N. H. Batjes, et al., "SoilGrids 2.0: producing soil information for the globe with quantified spatial uncertainty," SOIL, vol. 7, no. 1, pp. 217-240, 2021, doi:10.5194/soil-7-217-2021. [DOI](https://doi.org/10.5194/soil-7-217-2021)
- [108] T. Li, R. Zuo, Y. Xiong, Y. Peng, "Random-drop data augmentation of deep convolutional neural network for mineral prospectivity mapping," Natural Resources Research, vol. 30, no. 1, pp. 27-38, 2021, doi:10.1007/s11053-020-09742-z. [DOI](https://doi.org/10.1007/s11053-020-09742-z)
- [114] B. Liu, Y. Ren, H. Liu, et al., "GPRInvNet: deep learning-based ground-penetrating radar data inversion for tunnel linings," IEEE Transactions on Geoscience and Remote Sensing, vol. 59, no. 10, pp. 8305-8325, 2021, doi:10.1109/TGRS.2020.3046454. [DOI](https://doi.org/10.1109/TGRS.2020.3046454)

### 2020

- [22] A. M. J.-C. Wadoux, B. Minasny, A. B. McBratney, "Machine learning for digital soil mapping: applications, challenges and suggested solutions," Earth-Science Reviews, vol. 210, 103359, 2020, doi:10.1016/j.earscirev.2020.103359. [DOI](https://doi.org/10.1016/j.earscirev.2020.103359)
- [27] P. Ploton, F. Mortier, M. Réjou-Méchain, et al., "Spatial validation reveals poor predictive performance of large-scale ecological mapping models," Nature Communications, vol. 11, 4540, 2020, doi:10.1038/s41467-020-18321-y. [DOI](https://doi.org/10.1038/s41467-020-18321-y)
- [31] R. Zuo, "Geodata science-based mineral prospectivity mapping: a review," Natural Resources Research, vol. 29, no. 6, pp. 3415-3424, 2020, doi:10.1007/s11053-020-09700-9. [DOI](https://doi.org/10.1007/s11053-020-09700-9)
- [36] R. O. Green, N. Mahowald, C. Ung, et al., "The Earth Surface Mineral Dust Source Investigation: an Earth science imaging spectroscopy mission," Proc. IEEE Aerospace Conference, pp. 1-15, 2020, doi:10.1109/AERO47225.2020.9172731. [DOI](https://doi.org/10.1109/AERO47225.2020.9172731)
- [38] J. B. Fisher, B. Lee, A. J. Purdy, et al., "ECOSTRESS: NASA's next generation mission to measure evapotranspiration from the International Space Station," Water Resources Research, vol. 56, no. 4, e2019WR026058, 2020, doi:10.1029/2019WR026058. [DOI](https://doi.org/10.1029/2019WR026058)
- [41] K. Kellogg, P. Hoffman, S. Standley, et al., "NASA-ISRO synthetic aperture radar (NISAR) mission," Proc. IEEE Aerospace Conference, pp. 1-21, 2020, doi:10.1109/AERO47225.2020.9172638. [DOI](https://doi.org/10.1109/AERO47225.2020.9172638)
- [50] R. Dubayah, J. B. Blair, S. Goetz, et al., "The Global Ecosystem Dynamics Investigation: high-resolution laser ranging of the Earth's forests and topography," Science of Remote Sensing, vol. 1, 100002, 2020, doi:10.1016/j.srs.2020.100002. [DOI](https://doi.org/10.1016/j.srs.2020.100002)
- [54] F. W. Landerer, F. Flechtner, H. Save, et al., "Extending the global mass change data record: GRACE Follow-On instrument and science data performance," Geophysical Research Letters, vol. 47, no. 12, e2020GL088306, 2020, doi:10.1029/2020GL088306. [DOI](https://doi.org/10.1029/2020GL088306)
- [89] D. C. Heath, D. J. Wald, C. B. Worden, E. M. Thompson, G. M. Smoczyk, "A global hybrid VS30 map with a topographic slope-based default and regional map insets," Earthquake Spectra, vol. 36, no. 3, pp. 1570-1584, 2020, doi:10.1177/8755293020911137. [DOI](https://doi.org/10.1177/8755293020911137)
- [94] T. Sun, H. Li, K. Wu, F. Chen, Z. Zhu, Z. Hu, "Data-driven predictive modelling of mineral prospectivity using machine learning and deep learning methods: a case study from southern Jiangxi Province, China," Minerals, vol. 10, no. 2, 102, 2020, doi:10.3390/min10020102. [DOI](https://doi.org/10.3390/min10020102)
- [96] A. Merghadi, A. P. Yunus, J. Dou, et al., "Machine learning methods for landslide susceptibility studies: a comparative overview of algorithm performance," Earth-Science Reviews, vol. 207, 103225, 2020, doi:10.1016/j.earscirev.2020.103225. [DOI](https://doi.org/10.1016/j.earscirev.2020.103225)
- [99] R. G. Smith, S. Majumdar, "Groundwater storage loss associated with land subsidence in western United States mapped using machine learning," Water Resources Research, vol. 56, no. 7, e2019WR026621, 2020, doi:10.1029/2019WR026621. [DOI](https://doi.org/10.1029/2019WR026621)
- [100] L. Mosser, O. Dubrule, M. J. Blunt, "Stochastic seismic waveform inversion using generative adversarial networks as a geological prior," Mathematical Geosciences, vol. 52, no. 1, pp. 53-79, 2020, doi:10.1007/s11004-019-09832-6 (arXiv:1806.03720). [arXiv](https://arxiv.org/abs/1806.03720) · [DOI](https://doi.org/10.1007/s11004-019-09832-6)
- [101] B. Liu, Q. Guo, S. Li, et al., "Deep learning inversion of electrical resistivity data," IEEE Transactions on Geoscience and Remote Sensing, vol. 58, no. 8, pp. 5715-5728, 2020, doi:10.1109/TGRS.2020.2969040. [DOI](https://doi.org/10.1109/TGRS.2020.2969040)
- [104] J. Wang, J. Ding, D. Yu, et al., "Machine learning-based detection of soil salinity in an arid desert region, Northwest China: a comparison between Landsat-8 OLI and Sentinel-2 MSI," Science of the Total Environment, vol. 707, 136092, 2020, doi:10.1016/j.scitotenv.2019.136092. [DOI](https://doi.org/10.1016/j.scitotenv.2019.136092)
- [106] R. Booysen, R. Jackisch, S. Lorenz, et al., "Detection of REEs with lightweight UAV-based hyperspectral imaging," Scientific Reports, vol. 10, 17450, 2020, doi:10.1038/s41598-020-74422-0. [DOI](https://doi.org/10.1038/s41598-020-74422-0)

### 2019

- [10] A. Y. Sun, B. R. Scanlon, Z. Zhang, et al., "Combining physically based modeling and deep learning for fusing GRACE satellite data: can we learn from mismatch?" Water Resources Research, vol. 55, no. 2, pp. 1179-1195, 2019, doi:10.1029/2018WR023333. [DOI](https://doi.org/10.1029/2018WR023333)
- [11] W. M. Seyoum, D. Kwon, A. M. Milewski, "Downscaling GRACE TWSA data into high-resolution groundwater level anomaly using machine learning-based models in a glacial aquifer system," Remote Sensing, vol. 11, no. 7, 824, 2019, doi:10.3390/rs11070824. [DOI](https://doi.org/10.3390/rs11070824)
- [21] E. Babaeian, M. Sadeghi, S. B. Jones, C. Montzka, H. Vereecken, M. Tuller, "Ground, proximal, and satellite remote sensing of soil moisture," Reviews of Geophysics, vol. 57, no. 2, pp. 530-616, 2019, doi:10.1029/2018RG000618. [DOI](https://doi.org/10.1029/2018RG000618)
- [23] J. S. Whiteley, J. E. Chambers, S. Uhlemann, P. B. Wilkinson, J. M. Kendall, "Geophysical monitoring of moisture-induced landslides: a review," Reviews of Geophysics, vol. 57, no. 1, pp. 106-145, 2019, doi:10.1029/2018RG000603. [DOI](https://doi.org/10.1029/2018RG000603)
- [47] S. Quegan, T. Le Toan, J. Chave, et al., "The European Space Agency BIOMASS mission: measuring forest above-ground biomass from space," Remote Sensing of Environment, vol. 227, pp. 44-60, 2019, doi:10.1016/j.rse.2019.03.032. [DOI](https://doi.org/10.1016/j.rse.2019.03.032)
- [48] R. H. Chen, A. Tabatabaeenejad, M. Moghaddam, "Retrieval of permafrost active layer properties using time-series P-band radar observations," IEEE Transactions on Geoscience and Remote Sensing, vol. 57, no. 8, pp. 6037-6054, 2019, doi:10.1109/TGRS.2019.2903935. [DOI](https://doi.org/10.1109/TGRS.2019.2903935)
- [65] R. Smith, R. Knight, "Modeling land subsidence using InSAR and airborne electromagnetic data," Water Resources Research, vol. 55, no. 4, pp. 2801-2819, 2019, doi:10.1029/2018WR024185. [DOI](https://doi.org/10.1029/2018WR024185)
- [77] R. Jackisch, Y. Madriz, R. Zimmermann, et al., "Drone-borne hyperspectral and magnetic data integration: Otanmäki Fe-Ti-V deposit in Finland," Remote Sensing, vol. 11, no. 18, 2084, 2019, doi:10.3390/rs11182084. [DOI](https://doi.org/10.3390/rs11182084)
- [90] J. Padarian, B. Minasny, A. B. McBratney, "Using deep learning for digital soil mapping," SOIL, vol. 5, no. 1, pp. 79-89, 2019, doi:10.5194/soil-5-79-2019. [DOI](https://doi.org/10.5194/soil-5-79-2019)
- [92] P. Abbaszadeh, H. Moradkhani, X. Zhan, "Downscaling SMAP radiometer soil moisture over the CONUS using an ensemble learning method," Water Resources Research, vol. 55, no. 1, pp. 324-344, 2019, doi:10.1029/2018WR023354. [DOI](https://doi.org/10.1029/2018WR023354)
- [102] V. Puzyrev, "Deep learning electromagnetic inversion with convolutional neural networks," Geophysical Journal International, vol. 218, no. 2, pp. 817-832, 2019, doi:10.1093/gji/ggz204. [DOI](https://doi.org/10.1093/gji/ggz204)
- [105] M. M. Rahaman, B. Thakur, A. Kalra, R. Li, P. Maheshwari, "Estimating high-resolution groundwater storage from GRACE: a random forest approach," Environments, vol. 6, no. 6, 63, 2019, doi:10.3390/environments6060063. [DOI](https://doi.org/10.3390/environments6060063)
- [109] O. Ghorbanzadeh, T. Blaschke, K. Gholamnia, S. R. Meena, D. Tiede, J. Aryal, "Evaluation of different machine learning methods and deep-learning convolutional neural networks for landslide detection," Remote Sensing, vol. 11, no. 2, 196, 2019, doi:10.3390/rs11020196. [DOI](https://doi.org/10.3390/rs11020196)
- [119] P. Ghamisi, B. Rasti, N. Yokoya, et al., "Multisource and multitemporal data fusion in remote sensing: a comprehensive review of the state of the art," IEEE Geoscience and Remote Sensing Magazine, vol. 7, no. 1, pp. 6-39, 2019, doi:10.1109/MGRS.2018.2890023. [DOI](https://doi.org/10.1109/MGRS.2018.2890023)
- [126] M. Raissi, P. Perdikaris, G. E. Karniadakis, "Physics-informed neural networks: a deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations," Journal of Computational Physics, vol. 378, pp. 686-707, 2019, doi:10.1016/j.jcp.2018.10.045. [DOI](https://doi.org/10.1016/j.jcp.2018.10.045)
- [127] M. Reichstein, G. Camps-Valls, B. Stevens, et al., "Deep learning and process understanding for data-driven Earth system science," Nature, vol. 566, no. 7743, pp. 195-204, 2019, doi:10.1038/s41586-019-0912-1. [DOI](https://doi.org/10.1038/s41586-019-0912-1)
- [137] K. J. Bergen, P. A. Johnson, M. V. de Hoop, G. C. Beroza, "Machine learning for data-driven discovery in solid Earth geoscience," Science, vol. 363, no. 6433, eaau0323, 2019, doi:10.1126/science.aau0323. [DOI](https://doi.org/10.1126/science.aau0323)

### 2018

- [9] S. R. Kuhn, M. J. Cracknell, A. M. Reading, "Lithologic mapping using random forests applied to geophysical and remote-sensing data: a demonstration study from the Eastern Goldfields of Australia," Geophysics, vol. 83, no. 4, pp. B183-B193, 2018, doi:10.1190/geo2017-0590.1. [DOI](https://doi.org/10.1190/geo2017-0590.1)
- [14] E. Laloy, R. Hérault, D. Jacques, N. Linde, "Training-image based geostatistical inversion using a spatial generative adversarial neural network," Water Resources Research, vol. 54, no. 1, pp. 381-406, 2018, doi:10.1002/2017WR022148 (arXiv:1708.04975). [arXiv](https://arxiv.org/abs/1708.04975) · [DOI](https://doi.org/10.1002/2017WR022148)
- [61] A. Klotzsche, F. Jonard, M. C. Looms, J. van der Kruk, J. A. Huisman, "Measuring soil water content with ground penetrating radar: a decade of progress," Vadose Zone Journal, vol. 17, no. 1, 180052, 2018, doi:10.2136/vzj2018.03.0052. [DOI](https://doi.org/10.2136/vzj2018.03.0052)
- [66] R. Smith, R. Knight, S. Fendorf, "Overpumping leads to California groundwater arsenic threat," Nature Communications, vol. 9, 2089, 2018, doi:10.1038/s41467-018-04475-3. [DOI](https://doi.org/10.1038/s41467-018-04475-3)
- [72] M. Rodell, J. S. Famiglietti, D. N. Wiese, et al., "Emerging trends in global freshwater availability," Nature, vol. 557, no. 7707, pp. 651-659, 2018, doi:10.1038/s41586-018-0123-1. [DOI](https://doi.org/10.1038/s41586-018-0123-1)
- [91] M. E. Miro, J. S. Famiglietti, "Downscaling GRACE remote sensing datasets to high-resolution groundwater storage change maps of California's Central Valley," Remote Sensing, vol. 10, no. 1, 143, 2018, doi:10.3390/rs10010143. [DOI](https://doi.org/10.3390/rs10010143)
- [107] M. Kirsch, S. Lorenz, R. Zimmermann, et al., "Integration of terrestrial and drone-borne hyperspectral and photogrammetric sensing methods for exploration mapping and mining monitoring," Remote Sensing, vol. 10, no. 9, 1366, 2018, doi:10.3390/rs10091366. [DOI](https://doi.org/10.3390/rs10091366)
- [112] N. Anantrasirichai, J. Biggs, F. Albino, P. Hill, D. Bull, "Application of machine learning to classification of volcanic deformation in routinely generated InSAR data," Journal of Geophysical Research: Solid Earth, vol. 123, no. 8, pp. 6592-6606, 2018, doi:10.1029/2018JB015911. [DOI](https://doi.org/10.1029/2018JB015911)
- [113] E. Intrieri, F. Raspini, A. Fumagalli, et al., "The Maoxian landslide as seen from space: detecting precursors of failure with Sentinel-1 data," Landslides, vol. 15, no. 1, pp. 123-133, 2018, doi:10.1007/s10346-017-0915-7. [DOI](https://doi.org/10.1007/s10346-017-0915-7)
- [131] B. Jacob, S. Kligys, B. Chen, et al., "Quantization and training of neural networks for efficient integer-arithmetic-only inference," Proc. IEEE/CVF CVPR, pp. 2704-2713, 2018, doi:10.1109/CVPR.2018.00286. [DOI](https://doi.org/10.1109/CVPR.2018.00286)

### 2017

- [28] D. R. Roberts, V. Bahn, S. Ciuti, et al., "Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure," Ecography, vol. 40, no. 8, pp. 913-929, 2017, doi:10.1111/ecog.02881. [DOI](https://doi.org/10.1111/ecog.02881)
- [51] T. Markus, T. Neumann, A. Martino, et al., "The Ice, Cloud, and land Elevation Satellite-2 (ICESat-2): science requirements, concept, and implementation," Remote Sensing of Environment, vol. 190, pp. 260-273, 2017, doi:10.1016/j.rse.2016.12.029. [DOI](https://doi.org/10.1016/j.rse.2016.12.029)
- [57] B. Meyer, R. Saltus, A. Chulliat, "EMAG2v3: Earth Magnetic Anomaly Grid (2-arc-minute resolution)," NOAA National Centers for Environmental Information, 2017, doi:10.7289/V5H70CVX. [DOI](https://doi.org/10.7289/V5H70CVX)
- [75] S. Uhlemann, J. Chambers, P. Wilkinson, et al., "Four-dimensional imaging of moisture dynamics during landslide reactivation," Journal of Geophysical Research: Earth Surface, vol. 122, no. 1, pp. 398-418, 2017, doi:10.1002/2016JF003983. [DOI](https://doi.org/10.1002/2016JF003983)
- [79] C. Rücker, T. Günther, F. M. Wagner, "pyGIMLi: an open-source library for modelling and inversion in geophysics," Computers & Geosciences, vol. 109, pp. 106-123, 2017, doi:10.1016/j.cageo.2017.07.011. [DOI](https://doi.org/10.1016/j.cageo.2017.07.011)
- [82] T. Hengl, J. Mendes de Jesus, G. B. M. Heuvelink, et al., "SoilGrids250m: global gridded soil information based on machine learning," PLoS ONE, vol. 12, no. 2, e0169748, 2017, doi:10.1371/journal.pone.0169748. [DOI](https://doi.org/10.1371/journal.pone.0169748)
- [84] W. Shangguan, T. Hengl, J. Mendes de Jesus, H. Yuan, Y. Dai, "Mapping the global depth to bedrock for land surface modeling," Journal of Advances in Modeling Earth Systems, vol. 9, no. 1, pp. 65-88, 2017, doi:10.1002/2016MS000686. [DOI](https://doi.org/10.1002/2016MS000686)
- [93] K. Fang, C. Shen, D. Kifer, X. Yang, "Prolongation of SMAP to spatiotemporally seamless coverage of continental U.S. using a deep learning neural network," Geophysical Research Letters, vol. 44, no. 21, pp. 11,030-11,039, 2017, doi:10.1002/2017GL075619. [DOI](https://doi.org/10.1002/2017GL075619)
- [98] R. G. Smith, R. Knight, J. Chen, et al., "Estimating the permanent loss of groundwater storage in the southern San Joaquin Valley, California," Water Resources Research, vol. 53, no. 3, pp. 2133-2148, 2017, doi:10.1002/2016WR019861. [DOI](https://doi.org/10.1002/2016WR019861)
- [103] J. Zhu, L. G. Baise, E. M. Thompson, "An updated geospatial liquefaction model for global application," Bulletin of the Seismological Society of America, vol. 107, no. 3, pp. 1365-1385, 2017, doi:10.1785/0120160198. [DOI](https://doi.org/10.1785/0120160198)
- [124] N. Linde, D. Ginsbourger, J. Irving, F. Nobile, A. Doucet, "On uncertainty quantification in hydrogeology and hydrogeophysics," Advances in Water Resources, vol. 110, pp. 166-181, 2017, doi:10.1016/j.advwatres.2017.10.014. [DOI](https://doi.org/10.1016/j.advwatres.2017.10.014)
- [125] A. Karpatne, G. Atluri, J. H. Faghmous, et al., "Theory-guided data science: a new paradigm for scientific discovery from data," IEEE Transactions on Knowledge and Data Engineering, vol. 29, no. 10, pp. 2318-2331, 2017, doi:10.1109/TKDE.2017.2720168. [DOI](https://doi.org/10.1109/TKDE.2017.2720168)
- [133] B. Lakshminarayanan, A. Pritzel, C. Blundell, "Simple and scalable predictive uncertainty estimation using deep ensembles," Advances in Neural Information Processing Systems (NeurIPS), 2017 (arXiv:1612.01474). [arXiv](https://arxiv.org/abs/1612.01474)
- [136] S. M. Lundberg, S.-I. Lee, "A unified approach to interpreting model predictions," Advances in Neural Information Processing Systems (NeurIPS), 2017 (arXiv:1705.07874). [arXiv](https://arxiv.org/abs/1705.07874)
- [138] X. X. Zhu, D. Tuia, L. Mou, et al., "Deep learning in remote sensing: a comprehensive review and list of resources," IEEE Geoscience and Remote Sensing Magazine, vol. 5, no. 4, pp. 8-36, 2017, doi:10.1109/MGRS.2017.2762307. [DOI](https://doi.org/10.1109/MGRS.2017.2762307)

### 2016

- [85] J. D. Pelletier, P. D. Broxton, P. Hazenberg, et al., "A gridded global data set of soil, intact regolith, and sedimentary deposit thicknesses for regional and global land surface modeling," Journal of Advances in Modeling Earth Systems, vol. 8, no. 1, pp. 41-65, 2016, doi:10.1002/2015MS000526. [DOI](https://doi.org/10.1002/2015MS000526)
- [95] S. A. Naghibi, H. R. Pourghasemi, B. Dixon, "GIS-based groundwater potential mapping using boosted regression tree, classification and regression tree, and random forest machine learning models in Iran," Environmental Monitoring and Assessment, vol. 188, no. 1, 44, 2016, doi:10.1007/s10661-015-5049-6. [DOI](https://doi.org/10.1007/s10661-015-5049-6)
- [118] S. Asadzadeh, C. R. de Souza Filho, "A review on spectral processing methods for geological remote sensing," International Journal of Applied Earth Observation and Geoinformation, vol. 47, pp. 69-90, 2016, doi:10.1016/j.jag.2015.12.004. [DOI](https://doi.org/10.1016/j.jag.2015.12.004)
- [120] D. Tuia, C. Persello, L. Bruzzone, "Domain adaptation for the classification of remote sensing data: an overview of recent advances," IEEE Geoscience and Remote Sensing Magazine, vol. 4, no. 2, pp. 41-57, 2016, doi:10.1109/MGRS.2016.2548504. [DOI](https://doi.org/10.1109/MGRS.2016.2548504)
- [134] Y. Gal, Z. Ghahramani, "Dropout as a Bayesian approximation: representing model uncertainty in deep learning," Proc. ICML, 2016 (arXiv:1506.02142). [arXiv](https://arxiv.org/abs/1506.02142)
- [139] D. J. Lary, A. H. Alavi, A. H. Gandomi, A. L. Walker, "Machine learning in geosciences and remote sensing," Geoscience Frontiers, vol. 7, no. 1, pp. 3-10, 2016, doi:10.1016/j.gsf.2015.07.003. [DOI](https://doi.org/10.1016/j.gsf.2015.07.003)

### 2015

- [1] A. D. Parsekian, K. Singha, B. J. Minsley, W. S. Holbrook, L. Slater, "Multiscale geophysical imaging of the critical zone," Reviews of Geophysics, vol. 53, no. 1, pp. 1-26, 2015, doi:10.1002/2014RG000465. [DOI](https://doi.org/10.1002/2014RG000465)
- [2] A. Binley, S. S. Hubbard, J. A. Huisman, A. Revil, D. A. Robinson, K. Singha, L. D. Slater, "The emergence of hydrogeophysics for improved understanding of subsurface processes over multiple scales," Water Resources Research, vol. 51, no. 6, pp. 3837-3866, 2015, doi:10.1002/2015WR017016. [DOI](https://doi.org/10.1002/2015WR017016)
- [8] J. R. Harris, E. C. Grunsky, "Predictive lithological mapping of Canada's North using random forest classification applied to geophysical and geochemical data," Computers & Geosciences, vol. 80, pp. 9-25, 2015, doi:10.1016/j.cageo.2015.03.013. [DOI](https://doi.org/10.1016/j.cageo.2015.03.013)
- [34] L. Guanter, H. Kaufmann, K. Segl, et al., "The EnMAP spaceborne imaging spectroscopy mission for Earth observation," Remote Sensing, vol. 7, no. 7, pp. 8830-8857, 2015, doi:10.3390/rs70708830. [DOI](https://doi.org/10.3390/rs70708830)
- [46] A. Tabatabaeenejad, M. Burgin, X. Duan, M. Moghaddam, "P-band radar retrieval of subsurface soil moisture profile as a second-order polynomial: first AirMOSS results," IEEE Transactions on Geoscience and Remote Sensing, vol. 53, no. 2, pp. 645-658, 2015, doi:10.1109/TGRS.2014.2326839. [DOI](https://doi.org/10.1109/TGRS.2014.2326839)
- [52] J. St. Clair, S. Moon, W. S. Holbrook, et al., "Geophysical imaging reveals topographic stress control of bedrock weathering," Science, vol. 350, no. 6260, pp. 534-538, 2015, doi:10.1126/science.aab2210. [DOI](https://doi.org/10.1126/science.aab2210)
- [68] K. Schaefer, L. Liu, A. Parsekian, et al., "Remotely sensed active layer thickness (ReSALT) at Barrow, Alaska using interferometric synthetic aperture radar," Remote Sensing, vol. 7, no. 4, pp. 3735-3759, 2015, doi:10.3390/rs70403735. [DOI](https://doi.org/10.3390/rs70403735)
- [80] R. Cockett, S. Kang, L. J. Heagy, A. Pidlisecky, D. W. Oldenburg, "SimPEG: an open source framework for simulation and gradient based parameter estimation in geophysical applications," Computers & Geosciences, vol. 85, pp. 142-154, 2015, doi:10.1016/j.cageo.2015.09.015. [DOI](https://doi.org/10.1016/j.cageo.2015.09.015)
- [130] G. Hinton, O. Vinyals, J. Dean, "Distilling the knowledge in a neural network," arXiv:1503.02531, 2015. [arXiv](https://arxiv.org/abs/1503.02531)

### 2014

- [7] M. J. Cracknell, A. M. Reading, "Geological mapping using remote sensing data: a comparison of five machine learning algorithms, their response to variations in the spatial distribution of training data and the use of explicit spatial information," Computers & Geosciences, vol. 63, pp. 22-33, 2014, doi:10.1016/j.cageo.2013.10.008. [DOI](https://doi.org/10.1016/j.cageo.2013.10.008)
- [63] F. T. Ulaby, D. G. Long, Microwave Radar and Radiometric Remote Sensing, University of Michigan Press, 2014, doi:10.3998/0472119356. [DOI](https://doi.org/10.3998/0472119356)
- [86] T. Gleeson, N. Moosdorf, J. Hartmann, L. P. H. van Beek, "A glimpse beneath earth's surface: GLobal HYdrogeology MaPS (GLHYMPS) of permeability and porosity," Geophysical Research Letters, vol. 41, no. 11, pp. 3891-3898, 2014, doi:10.1002/2014GL059856. [DOI](https://doi.org/10.1002/2014GL059856)
- [97] E. Chaussard, R. Bürgmann, M. Shirzaei, E. J. Fielding, B. Baker, "Predictability of hydraulic head changes and characterization of aquifer-system and fault properties from InSAR-derived ground deformation," Journal of Geophysical Research: Solid Earth, vol. 119, no. 8, pp. 6572-6590, 2014, doi:10.1002/2014JB011266. [DOI](https://doi.org/10.1002/2014JB011266)
- [116] H. Vereecken, J. A. Huisman, Y. Pachepsky, et al., "On the spatio-temporal dynamics of soil moisture at the field scale," Journal of Hydrology, vol. 516, pp. 76-96, 2014, doi:10.1016/j.jhydrol.2013.11.061. [DOI](https://doi.org/10.1016/j.jhydrol.2013.11.061)

### 2013

- [88] Y. Fan, H. Li, G. Miguez-Macho, "Global patterns of groundwater table depth," Science, vol. 339, no. 6122, pp. 940-943, 2013, doi:10.1126/science.1229881. [DOI](https://doi.org/10.1126/science.1229881)
- [115] K. C. Kornelsen, P. Coulibaly, "Advances in soil moisture retrieval from synthetic aperture radar and hydrological applications," Journal of Hydrology, vol. 476, pp. 460-489, 2013, doi:10.1016/j.jhydrol.2012.10.044. [DOI](https://doi.org/10.1016/j.jhydrol.2012.10.044)

### 2012

- [33] M. Drusch, U. Del Bello, S. Carlier, et al., "Sentinel-2: ESA's optical high-resolution mission for GMES operational services," Remote Sensing of Environment, vol. 120, pp. 25-36, 2012, doi:10.1016/j.rse.2011.11.026. [DOI](https://doi.org/10.1016/j.rse.2011.11.026)
- [39] R. Torres, P. Snoeij, D. Geudtner, et al., "GMES Sentinel-1 mission," Remote Sensing of Environment, vol. 120, pp. 9-24, 2012, doi:10.1016/j.rse.2011.05.028. [DOI](https://doi.org/10.1016/j.rse.2011.05.028)
- [56] N. K. Pavlis, S. A. Holmes, S. C. Kenyon, J. K. Factor, "The development and evaluation of the Earth Gravitational Model 2008 (EGM2008)," Journal of Geophysical Research: Solid Earth, vol. 117, no. B4, B04406, 2012, doi:10.1029/2011JB008916. [DOI](https://doi.org/10.1029/2011JB008916)
- [67] L. Liu, K. Schaefer, T. Zhang, J. Wahr, "Estimating 1992-2000 average active layer thickness on the Alaskan North Slope from remotely sensed surface subsidence," Journal of Geophysical Research: Earth Surface, vol. 117, no. F1, F01005, 2012, doi:10.1029/2011JF002041. [DOI](https://doi.org/10.1029/2011JF002041)
- [70] A. Yong, S. E. Hough, J. Iwahashi, A. Braverman, "A terrain-based site-conditions map of California with implications for the contiguous United States," Bulletin of the Seismological Society of America, vol. 102, no. 1, pp. 114-128, 2012, doi:10.1785/0120100262. [DOI](https://doi.org/10.1785/0120100262)
- [76] B. J. Minsley, J. D. Abraham, B. D. Smith, et al., "Airborne electromagnetic imaging of discontinuous permafrost," Geophysical Research Letters, vol. 39, no. 2, L02503, 2012, doi:10.1029/2011GL050079. [DOI](https://doi.org/10.1029/2011GL050079)
- [87] J. Hartmann, N. Moosdorf, "The new global lithological map database GLiM: a representation of rock properties at the Earth surface," Geochemistry, Geophysics, Geosystems, vol. 13, no. 12, 2012GC004370, 2012, doi:10.1029/2012GC004370. [DOI](https://doi.org/10.1029/2012GC004370)
- [117] F. D. van der Meer, H. M. A. van der Werff, F. J. A. van Ruitenbeek, et al., "Multi- and hyperspectral geologic remote sensing: a review," International Journal of Applied Earth Observation and Geoinformation, vol. 14, no. 1, pp. 112-128, 2012, doi:10.1016/j.jag.2011.08.002. [DOI](https://doi.org/10.1016/j.jag.2011.08.002)

### 2011

- [64] D. L. Galloway, T. J. Burbey, "Review: regional land subsidence accompanying groundwater extraction," Hydrogeology Journal, vol. 19, no. 8, pp. 1459-1486, 2011, doi:10.1007/s10040-011-0775-5. [DOI](https://doi.org/10.1007/s10040-011-0775-5)
- [78] W. A. Dorigo, W. Wagner, R. Hohensinn, et al., "The International Soil Moisture Network: a data hosting facility for global in situ soil moisture measurements," Hydrology and Earth System Sciences, vol. 15, no. 5, pp. 1675-1698, 2011, doi:10.5194/hess-15-1675-2011. [DOI](https://doi.org/10.5194/hess-15-1675-2011)

### 2010

- [73] D. Entekhabi, E. G. Njoku, P. E. O'Neill, et al., "The Soil Moisture Active Passive (SMAP) mission," Proceedings of the IEEE, vol. 98, no. 5, pp. 704-716, 2010, doi:10.1109/JPROC.2010.2043918. [DOI](https://doi.org/10.1109/JPROC.2010.2043918)
- [74] Y. H. Kerr, P. Waldteufel, J.-P. Wigneron, et al., "The SMOS mission: new tool for monitoring key elements of the global water cycle," Proceedings of the IEEE, vol. 98, no. 5, pp. 666-687, 2010, doi:10.1109/JPROC.2010.2043032. [DOI](https://doi.org/10.1109/JPROC.2010.2043032)
- [123] J. Doetsch, N. Linde, I. Coscia, S. A. Greenhalgh, A. G. Green, "Zonation for 3D aquifer characterization based on joint inversions of multimethod crosshole geophysical data," Geophysics, vol. 75, no. 6, pp. G53-G64, 2010, doi:10.1190/1.3496476. [DOI](https://doi.org/10.1190/1.3496476)

### 2009

- [43] P. Paillou, M. Schuster, S. Tooth, et al., "Mapping of a major paleodrainage system in eastern Libya using orbital imaging radar: the Kufrah River," Earth and Planetary Science Letters, vol. 277, no. 3-4, pp. 327-333, 2009, doi:10.1016/j.epsl.2008.10.029. [DOI](https://doi.org/10.1016/j.epsl.2008.10.029)
- [55] M. Rodell, I. Velicogna, J. S. Famiglietti, "Satellite-based estimates of groundwater depletion in India," Nature, vol. 460, no. 7258, pp. 999-1002, 2009, doi:10.1038/nature08238. [DOI](https://doi.org/10.1038/nature08238)

### 2008

- [3] D. A. Robinson, A. Binley, N. Crook, et al., "Advancing process-based watershed hydrological research using near-surface geophysics: a vision for, and review of, electrical and magnetic geophysical methods," Hydrological Processes, vol. 22, no. 18, pp. 3604-3635, 2008, doi:10.1002/hyp.6963. [DOI](https://doi.org/10.1002/hyp.6963)

### 2007

- [69] D. J. Wald, T. I. Allen, "Topographic slope as a proxy for seismic site conditions and amplification," Bulletin of the Seismological Society of America, vol. 97, no. 5, pp. 1379-1395, 2007, doi:10.1785/0120060267. [DOI](https://doi.org/10.1785/0120060267)
- [71] M. F. Coolbaugh, C. Kratt, A. Fallacaro, W. M. Calvin, J. V. Taranik, "Detection of geothermal anomalies using Advanced Spaceborne Thermal Emission and Reflection Radiometer (ASTER) thermal infrared images at Bradys Hot Springs, Nevada, USA," Remote Sensing of Environment, vol. 106, no. 3, pp. 350-359, 2007, doi:10.1016/j.rse.2006.09.001. [DOI](https://doi.org/10.1016/j.rse.2006.09.001)
- [149] J. Lin, W.-M. Chen, Y. Lin, J. Cohn, C. Gan, S. Han, "MCUNet: tiny deep learning on IoT devices," Advances in Neural Information Processing Systems (NeurIPS), 2020 (arXiv:2007.10319). [arXiv](https://arxiv.org/abs/2007.10319)

### 2006

- [40] P. A. Rosen, S. Hensley, K. Wheeler, et al., "UAVSAR: a new NASA airborne SAR system for science and technology research," Proc. IEEE Radar Conference, pp. 22-29, 2006, doi:10.1109/RADAR.2006.1631770. [DOI](https://doi.org/10.1109/RADAR.2006.1631770)

### 2005

- [59] D. L. Corwin, S. M. Lesch, "Apparent soil electrical conductivity measurements in agriculture," Computers and Electronics in Agriculture, vol. 46, no. 1-3, pp. 11-43, 2005, doi:10.1016/j.compag.2004.10.005. [DOI](https://doi.org/10.1016/j.compag.2004.10.005)

### 2004

- [53] B. D. Tapley, S. Bettadpur, M. Watkins, C. Reigber, "The gravity recovery and climate experiment: mission overview and early results," Geophysical Research Letters, vol. 31, no. 9, L09607, 2004, doi:10.1029/2004GL019920. [DOI](https://doi.org/10.1029/2004GL019920)
- [62] S. Lambot, E. C. Slob, I. van den Bosch, B. Stockbroeckx, M. Vanclooster, "Modeling of ground-penetrating radar for accurate characterization of subsurface electric properties," IEEE Transactions on Geoscience and Remote Sensing, vol. 42, no. 11, pp. 2555-2568, 2004, doi:10.1109/TGRS.2004.834800. [DOI](https://doi.org/10.1109/TGRS.2004.834800)

### 2003

- [6] G. I. Metternicht, J. A. Zinck, "Remote sensing of soil salinity: potentials and constraints," Remote Sensing of Environment, vol. 85, no. 1, pp. 1-20, 2003, doi:10.1016/S0034-4257(02)00188-8. [DOI](https://doi.org/10.1016/S0034-4257(02)00188-8)
- [44] I. Hajnsek, E. Pottier, S. R. Cloude, "Inversion of surface parameters from polarimetric SAR," IEEE Transactions on Geoscience and Remote Sensing, vol. 41, no. 4, pp. 727-744, 2003, doi:10.1109/TGRS.2003.810702. [DOI](https://doi.org/10.1109/TGRS.2003.810702)
- [122] L. A. Gallardo, M. A. Meju, "Characterization of heterogeneous near-surface materials by joint 2D inversion of dc resistivity and seismic data," Geophysical Research Letters, vol. 30, no. 13, 1658, 2003, doi:10.1029/2003GL017370. [DOI](https://doi.org/10.1029/2003GL017370)

### 2001

- [49] A. Ferretti, C. Prati, F. Rocca, "Permanent scatterers in SAR interferometry," IEEE Transactions on Geoscience and Remote Sensing, vol. 39, no. 1, pp. 8-20, 2001, doi:10.1109/36.898661. [DOI](https://doi.org/10.1109/36.898661)

### 1998

- [37] Y. Yamaguchi, A. B. Kahle, H. Tsu, T. Kawakami, M. Pniel, "Overview of Advanced Spaceborne Thermal Emission and Reflection Radiometer (ASTER)," IEEE Transactions on Geoscience and Remote Sensing, vol. 36, no. 4, pp. 1062-1071, 1998, doi:10.1109/36.700991. [DOI](https://doi.org/10.1109/36.700991)

### 1997

- [45] S. R. Cloude, E. Pottier, "An entropy based classification scheme for land applications of polarimetric SAR," IEEE Transactions on Geoscience and Remote Sensing, vol. 35, no. 1, pp. 68-78, 1997, doi:10.1109/36.551935. [DOI](https://doi.org/10.1109/36.551935)
- [121] E. Haber, D. Oldenburg, "Joint inversion: a structural approach," Inverse Problems, vol. 13, no. 1, pp. 63-77, 1997, doi:10.1088/0266-5611/13/1/006. [DOI](https://doi.org/10.1088/0266-5611/13/1/006)

### 1995

- [4] P. C. Dubois, J. van Zyl, T. Engman, "Measuring soil moisture with imaging radars," IEEE Transactions on Geoscience and Remote Sensing, vol. 33, no. 4, pp. 915-926, 1995, doi:10.1109/36.406677. [DOI](https://doi.org/10.1109/36.406677)

### 1992

- [5] Y. Oh, K. Sarabandi, F. T. Ulaby, "An empirical model and an inversion technique for radar scattering from bare soil surfaces," IEEE Transactions on Geoscience and Remote Sensing, vol. 30, no. 2, pp. 370-381, 1992, doi:10.1109/36.134086. [DOI](https://doi.org/10.1109/36.134086)

### 1982

- [42] J. F. McCauley, G. G. Schaber, C. S. Breed, et al., "Subsurface valleys and geoarcheology of the eastern Sahara revealed by Shuttle radar," Science, vol. 218, no. 4576, pp. 1004-1020, 1982, doi:10.1126/science.218.4576.1004. [DOI](https://doi.org/10.1126/science.218.4576.1004)

### 1980

- [60] G. C. Topp, J. L. Davis, A. P. Annan, "Electromagnetic determination of soil water content: measurements in coaxial transmission lines," Water Resources Research, vol. 16, no. 3, pp. 574-582, 1980, doi:10.1029/WR016i003p00574. [DOI](https://doi.org/10.1029/WR016i003p00574)

### Undated

- [58] G. E. Archie, "The electrical resistivity log as an aid in determining some reservoir characteristics," Transactions of the AIME, vol. 146, no. 1, pp. 54-62, 1942, doi:10.2118/942054-G. [DOI](https://doi.org/10.2118/942054-G)
