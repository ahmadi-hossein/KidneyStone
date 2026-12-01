# Kidney Stone Detection from Ultrasound Images

A custom PyTorch CNN that classifies ultrasound images as stone or no stone, built on 9,416 ultrasound images from the Kidney Stone Classification and Object Detection dataset on Kaggle (IMT ChallengeHub).

## The honest headline

A random train/test split of this dataset reports 100% test accuracy. That number is wrong, and this repo exists to show why.

An exact and near-duplicate audit found 2,737 duplicate clusters covering 9,366 of the 9,416 images. Under a random split, 85.8% of test images also appear in training, so the model is tested on images it has already seen. After a cluster-based, leakage-free split, the same custom CNN scores 99.72% accuracy (Wilson 95% CI 99.27-99.89). The model is strong, but the 100% figure was evidence of leakage, not of a perfect model.

## Leakage audit

- Duplicate detection: MD5 exact matching plus perceptual-hash near-duplicate matching, clustered so no near-duplicate pair is split across train and test.
- Leakage-free split: cluster-based split, so all images in a duplicate cluster stay on one side.
- Acquisition-bias probe: after full deduplication (2,787 cluster representatives), a source-label probe still scores 89.59% against a 74.67% majority baseline, so acquisition signal survives deduplication. The dataset carries scanner and site signal that a model can lean on.

The audit tooling is published separately as [leakage-audit](https://github.com/ahmadi-hossein/leakage-audit), with a live demo at https://leakage-audit.streamlit.app/

## Model

- Framework: PyTorch
- Architecture: custom CNN
- Task: binary classification, stone vs no stone
- Augmentation: Albumentations
- Data: 9,416 ultrasound images

## Results

| Metric | Value |
| --- | --- |
| Test accuracy, random split (leaked) | 100% - inflated by duplicate leakage, do not cite |
| Test accuracy, leakage-free split | 99.72% (Wilson 95% CI 99.27-99.89) |
| Duplicate clusters | 2,737 clusters covering 9,366 of 9,416 images |
| Test images leaked into train, random split | 85.8% |

## Figures

Augmented ultrasound training samples:

![Augmented ultrasound training samples](__results___31_0.png)

Sample predictions, Normal class:

![Sample predictions, Normal class](__results___6_1.png)

## Object detection

YOLOv8 detection experiments are in the notebook. No mAP figure is reported here because the detection results were not validated the same way as the classification results.

## Paper

This audit is written up as "Perfect Accuracy, Imperfect Evidence: A Duplicate-Leakage and Acquisition-Bias Audit of Ultrasound Kidney-Stone Detection", submitted to IICAI 2027 (Paper ID 1004, Track 3, under review).

## Dataset

- Source: [Kidney Stone Dataset on Kaggle](https://www.kaggle.com/datasets/imtkaggleteam/kidney-stone-classification-and-object-detection)
- Format: JPG images with YOLO-formatted annotations
- Note: the dataset has no patient IDs, so patient-level leakage could not be tested.

## Pipeline

1. Exploratory data analysis
2. Duplicate and near-duplicate audit (MD5 + perceptual hash)
3. Cluster-based, leakage-free train/test split
4. Data augmentation with Albumentations
5. Custom CNN design and training in PyTorch
6. Evaluation with leakage-free metrics and an acquisition-bias probe

## License

This project is licensed under the MIT License.

## Contact

Developed by Hossein Ahmadi

- Kaggle: ahmadihossein
- GitHub: ahmadi-hossein
