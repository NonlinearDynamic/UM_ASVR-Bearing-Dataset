# UM-ASVR Bearing Dataset

Experimental metadata and original recording identifiers for the UM-ASVR bearing dataset used in the ASWA-GAN study.

> **Data availability:** This repository provides dataset documentation. Raw `.ASC` recordings should be added only when redistribution is permitted.

## 1. Dataset and bearing specifications

| Parameter | Specification |
|---|---|
| Bearing | SKF 1200 ETN9, double-row self-aligning ball bearing |
| Bearing dimensions (SKF specification) | 10 mm bore diameter, 30 mm outside diameter, 9 mm width |
| Bearing states | Normal, inner-race defect, ball defect, outer-race defect |
| Fault fabrication | Artificial defects produced by mechanical grinding using an electric grinder |

### Defect dimensions

| Defect location | Measured dimension |
|---|---:|
| Inner race | 2 mm |
| Ball | 1 mm |
| Outer race | 2 mm |

## 2. Experimental setup and data acquisition

| Parameter | Specification |
|---|---|
| Rotational speed settings | 1500 rpm (25 Hz) and 1200 rpm (20 Hz) |
| Sampling frequency | 51.2 kHz |
| Sensor | Triaxial accelerometer |
| Signal used in the study | `Write 3 [g]`, identified in the study as the Z-axis vibration component |
| Rotor-disc mass | 600 g |
| Rotor unbalance | 189 g·mm, introduced by an eccentrically mounted screw on the rotor disc |
| Loading | The rotor disc supplied the gravitational radial-load component. The rotor configuration stayed fixed during the tests. |
| Test-bearing specimens | Four specimens, one per bearing state |

## 3. Original recording identifiers

The table lists the eight `pt4` recordings used in the study. Recording duration is the number of samples per channel divided by 51,200 Hz.

| Bearing state | Class label | Speed (rpm) | Original filename | Samples per channel | Duration (s) |
|---|---:|---:|---|---:|---:|
| Normal | 0 | 1500 | `normal 25hz 51.2k pt4.ASC` | 851,968 | 16.64 |
| Normal | 0 | 1200 | `normal 20hz 51.2k pt4.ASC` | 688,128 | 13.44 |
| Inner race | 1 | 1500 | `bpfi 25hz 51.2k pt4.ASC` | 851,968 | 16.64 |
| Inner race | 1 | 1200 | `bpfi 20hz 51.2k pt4.ASC` | 688,128 | 13.44 |
| Ball | 2 | 1500 | `bsf 25hz 51.2k pt4.ASC` | 884,736 | 17.28 |
| Ball | 2 | 1200 | `bsf 20hz 51.2k pt4.ASC` | 819,200 | 16.00 |
| Outer race | 3 | 1500 | `bpfo 25hz 51.2k pt4.ASC` | 851,968 | 16.64 |
| Outer race | 3 | 1200 | `bpfo 20hz 51.2k pt4.ASC` | 425,984 | 8.32 |

Use the filename prefixes to identify the physical bearing state. The inventory follows the manuscript convention of 0 for `normal`, 1 for `bpfi`, 2 for `bsf`, and 3 for `bpfo`. In the historical cache inspected during the audit, label 2 corresponds to `bpfo` and label 3 to `bsf`.

| Filename/configuration item | Description |
|---|---|
| Recording suffix | The recording archive uses `pt3` and `pt4`. The inventory above lists `pt4` recordings. |
| Operating-condition keys | `1500rpm` and `1200rpm` identify shaft speed. |

## 4. Data partitioning protocol

The benchmark draws few-shot training, generative-quality evaluation, and classifier test windows from the original recordings. The audited ASWA-GAN implementation discards the first 200,000 samples of each recording and then constructs 2,048-sample windows at a stride of 500 samples. It selects 40 classifier test windows per class across the two speeds after segmentation. This is a within-recording evaluation. In one saved ball-fault run, a GAN training window and a classifier test window shared raw samples.

## 5. Citation and contact

Please cite the associated ASWA-GAN paper when using the dataset or configuration in academic work.

| Item | Information |
|---|---|
| Study | *Adaptive Stochastic Wavelet-Augmented Generative Adversarial Network for Few-Shot Bearing Fault Diagnosis Under Variable Operating Conditions* |
| Authors | Teng Wang, Zhi Chao Ong, Shin Yee Khoo, Pei Yi Siow, Tao Wang, and J.C. Ji |
| Dataset contact | Wang Teng ([wangteng_1009@163.com](mailto:wangteng_1009@163.com)) |
