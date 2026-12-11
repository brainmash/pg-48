# PG-48 · AI brain MRI explorer

Built files for the PG-48 website, an educational 3D brain MRI explorer by Brainmash. The AI that outlines tumours runs entirely in your browser, and scans you try are never uploaded.

**Not a medical device.** For learning and demonstration only. Never use it to diagnose or make health decisions.

This repository only holds the published site; it is generated, so don't edit it by hand.

## Data and credits

- Healthy brain scans: IXI dataset (brain-development.org/ixi-dataset), CC BY-SA 3.0.
- Glioblastoma case `cases/upenn_014`: UPENN-GBM-00014 from The Cancer Imaging Archive (doi.org/10.7937/TCIA.709X-DN49), CC BY 4.0; S. Bakas et al., Scientific Data 9, 2022 (doi.org/10.1038/s41597-022-01560-7). The tumour outlines shown are PG-48's own.
- The AI model was trained on the BraTS 2023 Adult Glioma data (CC BY-NC 4.0, non-commercial). Full citations are on the site's Results page.
- Viewer: NiiVue. AI: MONAI SegResNet, run with ONNX Runtime Web.
