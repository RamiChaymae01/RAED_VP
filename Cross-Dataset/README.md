# RAED-VP – BDD100K External Validation

This directory contains the implementation and supplementary materials for the external multi-class evaluation of RAED-VP on the BDD100K MOT dataset.

## Files

- **DataPreparation.ipynb**: Dataset preprocessing, video-level partitioning, and YOLO-format annotation preparation.
- **RAED_VP.ipynb**: Implementation and experimental evaluation of the RAED-VP adaptive inference framework.
- **BDD100K_split_manifest.csv**: Exact sequence identifiers, dataset partitions, video-frame counts, and class-wise annotation statistics.

## Dataset Partitioning

A total of 961 video sequences were partitioned into three non-overlapping subsets:

| Split | Number of videos |
|---|---:|
| Training | 861 |
| Validation | 50 |
| Test | 50 |
| Total | 961 |


The four target classes are pedestrian, car, bus, and truck.

The supplementary split manifest is provided to ensure transparency and facilitate experimental reproducibility.
