# Multilingual OCR Dataset for Six Indic Scripts

## 1. Overview

This repository contains a multilingual character image dataset developed for Optical Character Recognition (OCR) research. It covers six Indic scripts:

- Sarada
- Nandinagari
- Devanagari
- Malayalam
- Bengali
- Kannada

The dataset is designed for deep learning-based character recognition and classification. Each character belongs to one of three categories: Vowels, Consonants, or Numbers.

The dataset supports research in multilingual OCR, Indic script recognition, and character-level classification.

## 2. Dataset Statistics

| Parameter                |     Details |
| ------------------------ | ----------: |
| Number of scripts        |           6 |
| Total character classes  |         375 |
| Total images             |      29,232 |
| Minimum images per class |          65 |
| Maximum images per class |          80 |
| Character categories     |           3 |
| Data format              | Image files |

## 3. Supported Scripts and Class Distribution

| Script      | Vowels | Consonants | Numbers | Total Classes |
| ----------- | -----: | ---------: | ------: | ------------: |
| Sarada      |     17 |         34 |      10 |            61 |
| Nandinagari |     12 |         48 |      10 |            70 |
| Devanagari  |     16 |         33 |      10 |            59 |
| Malayalam   |     18 |         38 |      10 |            66 |
| Bengali     |     12 |         35 |      10 |            57 |
| Kannada     |     16 |         36 |      10 |            62 |
| **Total**   | **91** |    **224** |  **60** |       **375** |

## 4. Dataset Splitting

The dataset is divided into training, validation, and testing subsets.

| Dataset Split | Number of Images | Number of Classes |
| ------------- | ---------------: | ----------------: |
| Training      |           14,274 |               375 |
| Validation    |            3,708 |               375 |
| Testing       |           11,250 |               375 |
| **Total**     |       **29,232** |           **375** |

### Split Details

- Training set: Used to train the deep learning model.
- Validation set: Used for model evaluation during training and hyperparameter tuning.
- Testing set: Used for final model performance evaluation.
- Each split contains samples from all 375 character classes.
- The test set contains exactly 30 images per class.
- No image paths overlap between the three splits.

## 5. Dataset Organization

The dataset follows a hierarchical organization based on script, character category, and character class.

```text
multilingual-ocr/
│
├── dataset/
│   ├── Sarada/
│   │   ├── Vowels/
│   │   ├── Consonants/
│   │   └── Numbers/
│   │
│   ├── Nandinagari/
│   │   ├── Vowels/
│   │   ├── Consonants/
│   │   └── Numbers/
│   │
│   ├── Devanagari/
│   │   ├── Vowels/
│   │   ├── Consonants/
│   │   └── Numbers/
│   │
│   ├── Malayalam/
│   │   ├── Vowels/
│   │   ├── Consonants/
│   │   └── Numbers/
│   │
│   ├── Bengali/
│   │   ├── Vowels/
│   │   ├── Consonants/
│   │   └── Numbers/
│   │
│   └── Kannada/
│       ├── Vowels/
│       ├── Consonants/
│       └── Numbers/
│
├── metadata/
│   ├── class_mapping.csv
│   ├── train.csv
│   ├── validation.csv
│   └── test.csv
│
├── README.md
└── LICENSE
```

## 6. Class Mapping and Label Information

Each character class is assigned a unique global class ID.

The class mapping file contains the following information:

| Column          | Description                                       |
| --------------- | ------------------------------------------------- |
| language        | Name of the Indic script                          |
| category        | Vowel, Consonant, or Number                       |
| class_number    | Character class number within the script/category |
| label           | Character class label                             |
| global_class_id | Unique identifier across all 375 classes          |

The global class IDs range from 0 to 374.

This mapping provides a consistent relationship between character images and their corresponding script and character categories.

## 7. Metadata Files

The `metadata/` directory contains the following files:

| File                | Description                                                    |
| ------------------- | -------------------------------------------------------------- |
| `class_mapping.csv` | Maps all 375 classes to their scripts, categories, and labels. |
| `train.csv`         | Lists image paths and labels for training.                     |
| `validation.csv`    | Lists image paths and labels for validation.                   |
| `test.csv`          | Lists image paths and labels for testing.                      |

The split CSV files contain image paths and their corresponding class information.

Use these files to reproduce the original dataset partitions.

## 8. Intended Applications

This dataset can be used for:

- Multilingual Indic character recognition.
- Indic script identification.
- Character-level OCR.
- Vowel, consonant, and numeral classification.
- CNN-based character classification.
- Deep learning-based multilingual OCR systems.
- Research involving low-resource and historical Indic scripts.

## 9. Citation

If you use this dataset in academic research, please cite the repository:

**Multilingual OCR Dataset for Six Indic Scripts**

Repository: [https://github.com/NamineniBrahmani/multilingual-ocr](https://github.com/NamineniBrahmani/multilingual-ocr)

A formal citation and DOI can be added when a research publication or dataset publication becomes available.

## 10. License

This dataset is licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0).

You are free to:

Share — copy and redistribute the dataset.

Adapt — remix, transform, and build upon the dataset.

Use the dataset for academic and commercial purposes.

**Attribution is required.**

When using this dataset, please credit:

**Multilingual OCR Dataset for Six Indic Scripts**

Repository: https://github.com/NamineniBrahmani/multilingual-ocr

License: https://creativecommons.org/licenses/by/4.0/

## 11. Acknowledgement

This dataset was organized as part of an academic research project focused on multilingual Indic character recognition and Optical Character Recognition (OCR).
