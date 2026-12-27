# OD_Image_Distill_KD

**Phase 2 item `KnowledgeDistillation` - S-verification (works + converges on simple data) on FashionLetters36**

Part of the Physical AI Spider Grid (PAI-SG) Phase 2 series of the Statera Working Group. This repository is at the **S level**: one setting, no tuning, seed 777 (other seeds where listed). It shows that the method runs and converges on the controlled data named above; it is not a benchmark, and differences smaller than the seed spread below are not evidence. The detailed verification (D) is added later.

## Status

| item | function (Taxonomy v0.8) | learning paradigm | evidence_level | S verdict (seed 777) | value |
|---|---|---|---|---|---|
| KnowledgeDistillation | M01 perception.detection | supervised (labels) + teacher outputs | from_scratch | pass | 0.573 mean over 12 seeds (range 0.553 - 0.604) |

## Method

ResNet-10-style CenterNet student (8.16 M) trained with the labels plus the teacher heat map as a soft focal target and size / offset at teacher peaks (teacher = fp32 reference CenterNet, 14.43 M).

Paper: Hinton, Vinyals & Dean, Distilling the Knowledge in a Neural Network (arXiv:1503.02531); heat-map distillation adapted to CenterNet

## Results (FL36 test, 1,024 images)

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| kd_res10 | 777 | pass | mAP50_FL36_36cls | 0.553 | 13.841 -> 1.593 | 0.87 | sec_per_epoch=104.200, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s778 | 778 | pass | mAP50_FL36_36cls | 0.553 | 13.596 -> 1.601 | 0.87 | sec_per_epoch=104.000, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s779 | 779 | pass | mAP50_FL36_36cls | 0.573 | 13.556 -> 1.602 | 0.86 | sec_per_epoch=103.100, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s780 | 780 | pass | mAP50_FL36_36cls | 0.578 | 13.158 -> 1.585 | 0.90 | sec_per_epoch=107.900, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s781 | 781 | pass | mAP50_FL36_36cls | 0.563 | 13.089 -> 1.636 | 0.90 | sec_per_epoch=107.300, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s782 | 782 | pass | mAP50_FL36_36cls | 0.591 | 13.510 -> 1.592 | 0.89 | sec_per_epoch=106.500, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s783 | 783 | pass | mAP50_FL36_36cls | 0.564 | 13.883 -> 1.593 | 0.90 | sec_per_epoch=107.100, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s784 | 784 | pass | mAP50_FL36_36cls | 0.553 | 13.386 -> 1.592 | 0.89 | sec_per_epoch=106.100, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s785 | 785 | pass | mAP50_FL36_36cls | 0.564 | 13.287 -> 1.629 | 0.91 | sec_per_epoch=108.100, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s786 | 786 | pass | mAP50_FL36_36cls | 0.600 | 13.755 -> 1.597 | 0.91 | sec_per_epoch=108.400, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s787 | 787 | pass | mAP50_FL36_36cls | 0.577 | 13.295 -> 1.640 | 0.90 | sec_per_epoch=107.300, peak_vram_gb=0.880, params=8163769 |
| kd_res10_s788 | 788 | pass | mAP50_FL36_36cls | 0.604 | 13.021 -> 1.565 | 0.90 | sec_per_epoch=108.000, peak_vram_gb=0.880, params=8163769 |

Reference - student, labels only:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| student_res10 | 777 | pass | mAP50_FL36_36cls | 0.648 | 7.781 -> 0.879 | 0.67 | sec_per_epoch=79.300, peak_vram_gb=0.820, params=8163769 |
| student_s778 | 778 | pass | mAP50_FL36_36cls | 0.578 | 8.041 -> 0.926 | 0.66 | sec_per_epoch=78.500, peak_vram_gb=0.820, params=8163769 |
| student_s779 | 779 | pass | mAP50_FL36_36cls | 0.639 | 8.644 -> 0.873 | 0.66 | sec_per_epoch=78.800, peak_vram_gb=0.820, params=8163769 |
| student_s780 | 780 | pass | mAP50_FL36_36cls | 0.633 | 7.619 -> 0.887 | 0.69 | sec_per_epoch=82.500, peak_vram_gb=0.820, params=8163769 |
| student_s781 | 781 | pass | mAP50_FL36_36cls | 0.654 | 7.649 -> 0.882 | 0.69 | sec_per_epoch=82.200, peak_vram_gb=0.820, params=8163769 |
| student_s782 | 782 | pass | mAP50_FL36_36cls | 0.628 | 7.386 -> 0.893 | 0.68 | sec_per_epoch=81.200, peak_vram_gb=0.820, params=8163769 |
| student_s783 | 783 | pass | mAP50_FL36_36cls | 0.588 | 7.822 -> 0.905 | 0.68 | sec_per_epoch=81.500, peak_vram_gb=0.820, params=8163769 |
| student_s784 | 784 | pass | mAP50_FL36_36cls | 0.635 | 7.936 -> 0.880 | 0.68 | sec_per_epoch=81.600, peak_vram_gb=0.820, params=8163769 |
| student_s785 | 785 | pass | mAP50_FL36_36cls | 0.636 | 7.970 -> 0.890 | 0.69 | sec_per_epoch=82.700, peak_vram_gb=0.820, params=8163769 |
| student_s786 | 786 | pass | mAP50_FL36_36cls | 0.638 | 8.527 -> 0.868 | 0.69 | sec_per_epoch=82.600, peak_vram_gb=0.820, params=8163769 |
| student_s787 | 787 | pass | mAP50_FL36_36cls | 0.593 | 7.843 -> 0.912 | 0.69 | sec_per_epoch=82.000, peak_vram_gb=0.820, params=8163769 |
| student_s788 | 788 | pass | mAP50_FL36_36cls | 0.637 | 7.231 -> 0.897 | 0.69 | sec_per_epoch=82.400, peak_vram_gb=0.820, params=8163769 |

Reference - teacher (fp32 reference):

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| base_fp32 | 777 | pass | mAP50_FL36_36cls | 0.578 | 7.828 -> 0.908 | 0.83 | sec_per_epoch=98.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s778 | 778 | pass | mAP50_FL36_36cls | 0.607 | 7.858 -> 0.893 | 0.83 | sec_per_epoch=98.800, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s779 | 779 | pass | mAP50_FL36_36cls | 0.587 | 7.513 -> 0.915 | 0.81 | sec_per_epoch=97.000, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s780 | 780 | pass | mAP50_FL36_36cls | 0.591 | 7.302 -> 0.915 | 0.86 | sec_per_epoch=102.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s781 | 781 | pass | mAP50_FL36_36cls | 0.640 | 7.760 -> 0.852 | 0.86 | sec_per_epoch=102.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s782 | 782 | pass | mAP50_FL36_36cls | 0.568 | 7.293 -> 0.925 | 0.84 | sec_per_epoch=100.500, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s783 | 783 | pass | mAP50_FL36_36cls | 0.601 | 7.605 -> 0.879 | 0.84 | sec_per_epoch=100.400, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s784 | 784 | pass | mAP50_FL36_36cls | 0.605 | 8.330 -> 0.880 | 0.85 | sec_per_epoch=100.900, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s785 | 785 | pass | mAP50_FL36_36cls | 0.450 | 7.577 -> 1.039 | 0.87 | sec_per_epoch=103.300, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s786 | 786 | pass | mAP50_FL36_36cls | 0.610 | 7.803 -> 0.861 | 0.86 | sec_per_epoch=102.300, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s787 | 787 | pass | mAP50_FL36_36cls | 0.588 | 7.635 -> 0.921 | 0.85 | sec_per_epoch=101.900, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s788 | 788 | pass | mAP50_FL36_36cls | 0.588 | 7.967 -> 0.929 | 0.86 | sec_per_epoch=102.000, peak_vram_gb=0.840, params=14434489 |

S verdict rule: completed; training loss of the last 10 % of the steps <= 0.8 x the first 10 % (1.05 for a fine-tune that starts from a converged model, 0.95-1.0 for adaptation); value >= the job's minimum (stored in `results/<run>/result.json`). `loss.jsonl` holds every step.

## Weights (Release v1.0)

| file | run | SHA-256 |
|---|---|---|
| kd_res10_model.pth | kd_res10 | `90a70ae165b0c278836c86d3f76613ffdb3a02b0b76ad5fe6510a3b6c839f374` |

## Reproduce

```bash
git clone https://github.com/Statera-Workshop/OD_Image_1-Stage_CenterNet od_repo && git -C od_repo checkout f323948   # FL36 generator + detector code
export P2_ROOT=$PWD/p2 P2_OD_REPO=$PWD/od_repo   # FL36: generate with od_repo/data_processing_fl36.py into $P2_ROOT/datasets
cd code && python data_prep.py fl36c && python data_prep.py semseg   # derived FL36-C / FL36_SemSeg
python det_train.py --method kd --name kd_res10 --epochs 30 --lr 0.0001 --teacher $P2_ROOT/results/base_fp32/model.pth
```

Environment of the results: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4, torchvision 0.20.1. Detector, data, loss, post-processing and mAP50 come unchanged from Statera-Workshop/OD_Image_1-Stage_CenterNet (commit f323948); `code/` adds only the method and the per-step loss log.

## Limitations

- S level: one seed per row, no hyper-parameter search, short schedules (CenterNet 30 epochs; official 140).
- The data are small and controlled; nothing here is a robot, Jetson or driving-stack result.
- Laptop GPU numbers (time, memory) are for reference only.
