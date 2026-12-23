# 5T 3D TGAS-MRF Standalone Reconstruction Suite (`tgas_mrf_5t`)

Standalone, zero-dependency **Windows x86_64** executable suite for 5T 3D Tiny Golden-Angle Shuffling Magnetic Resonance Fingerprinting (**TGAS-MRF**) reconstruction and quantitative $T_1 / T_2 / \text{PD}$ mapping.

> **Binary Distribution**: Pre-compiled native executable packages are distributed under **[Releases](https://github.com/HeYuhang006/TGAS_MRF_5T/releases)** (no Python, Conda, CUDA Toolkit, FSL, or `dcm2niix` required on the target workstation).

---

## Download (v2.1.0)

Go to **[Releases → v2.1.0](https://github.com/HeYuhang006/TGAS_MRF_5T/releases/tag/v2.1.0)** and download:

- `tgas_mrf_5t_windows_x86_64.zip` (`1,320.9 MB`)
- `tgas_mrf_5t_windows_x86_64.zip.sha256`

Verify checksum (PowerShell):
```powershell
Get-FileHash .\tgas_mrf_5t_windows_x86_64.zip -Algorithm SHA256
# Expected: 6322b5e76cc1e45f9d50396229d0257ccc4f1f470d4c67c4908a5002214ad3ff
```

---

## System Requirements

- **OS**: Windows 10 / Windows 11 (x86_64) — supports both ASCII and Chinese/Unicode folder paths.
- **GPU**: NVIDIA GPU with compute capability **SM 75 / 80 / 86 / 89 / 90 / 120**
  *(RTX 2080 Ti / T4, A100, RTX 3090 / A5000, RTX 4090, H100, RTX 5090)*
- **Driver**: NVIDIA Display Driver **≥ 560** (CUDA 12.6+ runtime compatible).
- **Dependencies**: **None** (all CUDA 12.6 runtime libraries, multi-arch GPU kernels, native 3D phase unwrapping, and UIH JPEG-Lossless DICOM decoders are bundled).

---

## Quick Start

### 1. Self-Test (Verify GPU & Bundled Kernels)
```powershell
cd tgas_mrf_5t_win64
.\tgas_mrf_5t.exe self-test
```

### 2. One-Command End-to-End Reconstruction (`run`)
Provide scanner raw data (`--raw`), GIRF/Skope trajectory (`--traj`), UIH B0/B1/GRE DICOMs or NIfTIs (`--fields-dir`), and sequence/protocol files:

```powershell
.\tgas_mrf_5t.exe run `
  --raw "D:\case01\4_056_scanning1" `
  --traj "D:\case01\coordinates_grid_skope.npy" `
  --fields-dir "D:\case01\uih_field_dicoms" `
  --seq "D:\protocol\TG056_RWSDK_FA.seq" `
  --encoding "D:\protocol\TG056_RWSDK_FA_encoding.npz" `
  --protocol-dir "D:\protocol\cache" `
  --output "D:\case01\output_t1t2"
```

> **Tip**: Keep `--protocol-dir` pointing to a shared folder for the same Pulseq protocol so sequence events, subspace basis, and the `76×76` parabolic EPG dictionary are built once and reused across subjects (subsequent runs do not need `--seq` / `--encoding`).

### 3. Standalone UIH 5T DICOM Converter (`convert-dicom`)
Convert United Imaging 5T B0/B1/GRE DICOM folders (including JPEG Lossless Process 14) into NIfTI volumes and `FIELD_NATIVE_QC.json`:

```powershell
.\tgas_mrf_5t.exe convert-dicom `
  --dicom-dir "D:\case01\uih_field_dicoms" `
  --output "D:\case01\fields_nii"
```

---

## Supported Input Formats

| Option | Supported Formats | Automatic Handling |
|---|---|---|
| `--raw` | • UIH split `.raw` folder (`*.raw.size` + `*.part*`)<br>• UIH single merged `.raw`<br>• Standard ISMRMRD `.h5` / `.hdf5`<br>• Pre-packed coil-compressed `.npy` `(C, F, R)` | Auto-detects format, noise whitening, and SVD coil compression (default `--coils 12`) |
| `--traj` | `.npy`, `.npz`, `.mat` (v5/v7 & v7.3 HDF5), `.h5` | Auto-normalizes axis order to `(N_frames, N_adc, 3)` and unit (`auto \| grid \| cycles_m \| rad_m`) |
| `--fields-dir` | • UIH 5T DICOM folders (`B0Map`, `B1Map_SatQuick`, `Echo1`, `Echo2`)<br>• Or pre-converted `B0_Hz.nii.gz`, `B1_relative.nii.gz`, `GRE_echo1.nii.gz` | Native JPEG-Lossless DICOM decoding, automatic `B0_period_hz` calculation, scout alignment, and built-in 3D B0 phase unwrapping (no FSL required) |

---

## Default 5T Pipeline Settings & Outputs

- **Reconstruction**: `--method fista-llr` (`--iters 16`, `--strength 0.8`; alternatives: `pcg-ts`, `admm-llr`), `--coils 12`, `--rank 5`, `--segments 16`, `--max-abs-hz 350`
- **Matching & Calibration**: `76×76` continuous log-parabolic GPU EPG dictionary, `--b1-scale 1.28`, `--b1-smooth-mm 5.0`, outer-$k_z$ taper enabled
- **Outputs** (`--output`):
  - `T1_ms.nii.gz`, `T2_ms.nii.gz`, `PD_mag.nii.gz`, `IP.nii.gz`, `support.nii.gz`
  - `Synthetic_T1w_MPRAGE.nii.gz`
  - `PIPELINE_SUMMARY.json`

Run `.\tgas_mrf_5t.exe --help` or `.\tgas_mrf_5t.exe run --help` for all options.
