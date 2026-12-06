# Solar Flare Class Prediction from SHARP and GOES Data

DS440 Capstone · Domenic Cabibbo, Tjoet Lakmana, Ayanna Norfleet, Darshan Sivarajah, Nur Sakinah Binti Mohammad Zaini

We predict the **largest solar flare an active region will produce in the next 24 hours** (none, C, M or X) from hourly magnetic field measurements, comparing five baseline models from prior studies with four new models.

**Report:** [link] (Still being worked on)

## Data

Our dataset combines two free public sources:

- **SHARP magnetic field data (inputs):** hourly magnetic measurements of each solar active region from NASA's Solar Dynamics Observatory, series `hmi.sharp_720s`, from Stanford's [JSOC](http://jsoc.stanford.edu) (free [registration](http://jsoc.stanford.edu/ajax/register_email.html) required), downloaded with the [`drms`](https://docs.sunpy.org/projects/drms/) Python package.
- **GOES X-ray flare catalog (labels):** NOAA's list of every solar flare with its class, times and active region. We used the XRS Flare Report dating 2010-2026 from this NCEI directory: <https://data.ngdc.noaa.gov/platforms/solar-space-observing-satellites/goes/multi/l2/data/xrsf-l2-flrpt_science/>

Flares were matched to SHARP regions by NOAA region number, using JSOC's [HARP-to-NOAA table](http://jsoc.stanford.edu/doc/data/hmi/harpnum_to_noaa/all_harps_with_noaa_ars.txt). Each hour was labeled with the largest flare the region produced in the next 24 hours: none, C (including A and C class flares), M or X. Gaps of up to 3 hours were forward-filled. Data was split by region in time order: train 2010–2021, validation 2021–2023, test 2023–2026.

**Final dataset:** `flares_dataset.csv` ([https://drive.google.com/file/d/1ChTuN72NsGU-3hWdJ1gqfW-UhLBS-95U/view?usp=sharing](https://drive.google.com/file/d/1RGRjS7M97Uedr1gxe5Ksk4278T2MyxTZ/view?usp=sharing))

### Image Data
The image-based models (Swin and ViT) additionally use active-region **magnetogram cutouts** from the same SHARP series.
- **HMI SHARP CEA `Br` cutouts (inputs):** one 224 x 224 radial magnetic field map per region-hour, from series `hmi.sharp_cea_720s`, segment `Br`, via JSOC. CEA (Cylindrical Equal Area) means the patch is region-centered and corrected for limb foreshortening, so a region looks the same near the solar limb as at disk center. Each pixel is a measured field strength in Gauss, not a rendered image, so the image branch and the 16-parameter branch describe the same physical quantity.

Each cutout was located using the JSOC coordinates for its own timestamp - the flux-weighted centroid (`LAT_FWT`, `LON_FWT`) and the bounding box (`LAT_MIN/MAX`, `LON_MIN/MAX`) - since an active region's position drifts as the Sun rotates. Arrays were cleaned (non-finite values -> 0), clipped to ±1000 G and scaled to [-1, 1], resized to 224 x 224, and stored as `float16`.

**Rows without a usable image were dropped:** those with no matching JSOC coordinate record, those missing SHARP parameters, and those with `|LON_FWT| ≥ 60°` (too foreshortened or clipped even in CEA). From 675,750 tabular rows this leaves 443,685 candidates, of which 282,537 rows across 1,616 active regions have a downloaded image.

**Storage:** images are packed one file per active region rather than one per image - `sharp_packed/<HARPNUM>.npy`, shape `(n_hours, 224, 224)` - which reduces the file count from ~280,000 to ~1,600 and makes loading reliable. `packed_index.csv` maps every row to its HARP and position within that region's array.

**Image dataset:**

`final_with_images.csv`
(https://drive.google.com/file/d/1Sf1GSP-bTwNq1FBaojb2SQEiKtPTs75L/view?usp=drive_link)

`packed_index.csv`
(https://drive.google.com/file/d/1dj_oTk0qltOzgMErtuNNqaPglMWekV40/view?usp=drive_link)

`sharp_packed` folder
(https://drive.google.com/drive/folders/1KrMTUWEoiUs9oUyCXhB1QJczq82uXdm0?usp=drive_link)

## Models

| Model | Notebook | Input |
|---|---|---|
| XGBoost | `Flare_XGBoost_CleanData_Colab.ipynb` | Current hour + 24-hour trend features |
| LSTM | `Flare_LSTM_CleanData_Colab.ipynb` | Past 48 hours |
| DLSTM | `Flare_DLSTM_CleanData_Colab.ipynb` | Past 48 hours |
| 1D CNN | `Flare_1DCNN_CleanData_Colab.ipynb` | Past 24 hours |
| MiniRocket | `Flare_MiniRocket_CleanData_Colab.ipynb` | Past 24 hours |
| EBM | `EBM.ipnyb` | Current hour + 3- and 6-hour changes |
| Mamba | `Mamba.ipynb`| Past 24 hours |
| Swin | `Swin.ipynb` | Magnetogram cutouts |
| ViT | `ViT.ipynb` | Magnetogram cutouts |

## How to run

1. Put `flares_dataset.csv` in Google Drive. Change `DRIVE_PATH` in the settings cell of each notebook to where you have the dataset.
2. Open a notebook in Colab and run.

## Reproducibility

- Seed 42 for all baselines.
- XGBoost and MiniRocket reproduce exactly. The neural networks can vary slightly between GPU runs, especially on the rare X class.
- All tuning used the validation set. The test set was used only for final scores.
- Full results are in the report.

## References

References for the baseline models and data are listed in the report.

## Acknowledgments

SHARP data courtesy of NASA/SDO and the HMI science team via JSOC. GOES flare data courtesy of NOAA NCEI. Parts of the code were written with the help of Claude (Anthropic), as allowed for this course.

## License

MIT. See `LICENSE`.
