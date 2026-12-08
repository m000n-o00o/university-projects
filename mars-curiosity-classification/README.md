# Mars Curiosity Image Classification

**Course:** Data Modeling (DS3122) · Group project (4 members)
**My part:** Transfer Learning and MLP (Experiments 4, 5, 6 and 9)

Can a model sort images taken by NASA's Curiosity rover into what they show: wheels, drill, scoop, ground, horizon and more? We compared ten experiments across four approaches on the same data, split and metrics.

## Dataset
[Mars surface image (Curiosity rover) labeled data set](https://doi.org/10.5281/zenodo.1049137), NASA JPL, on Zenodo.

- 6,691 labeled images, 24 classes, fixed split: 3,746 train / 1,640 validation / 1,305 test
- Split by sol (Martian day), so test images come from a later period than training images
- Highly imbalanced: the *ground* class is 63% of the training set, while some classes have only 4 to 8 images

Because of the imbalance, **Macro F1** is the main metric, alongside test accuracy and the number of classes each model ever predicts.

## Approaches

| Approach | Experiments | Idea |
|---|---|---|
| CNN from scratch | 0 to 3 | Baseline, more depth, dropout, batch normalization |
| Transfer Learning | 4 to 6 | MobileNetV2 (frozen, then fine-tuned) and VGG16 (frozen), pretrained on ImageNet |
| Classical ML | 7 and 8 | SVM and Random Forest on HOG + color histogram features |
| MLP | 9 | Fully connected network on flattened 64 x 64 images |

## Results

| Exp. | Model | Test Acc. (%) | Macro F1 | Classes predicted |
|---|---|---|---|---|
| 5 | **MobileNetV2 (fine-tuned)** | **71.42** | **0.651** | 23 / 24 |
| 4 | MobileNetV2 (frozen) | 68.43 | 0.624 | 23 / 24 |
| 6 | VGG16 (frozen) | 65.59 | 0.582 | 23 / 24 |
| 7 | SVM | 45.67 | 0.446 | 18 / 24 |
| 0 | CNN (baseline) | 44.75 | 0.377 | 21 / 24 |
| 8 | Random Forest | 41.23 | 0.421 | 19 / 24 |
| 9 | MLP | 17.24 | 0.050 | 8 / 24 |

Full results for all ten experiments are in the report and the notebook.

## My part: why these choices

- **Why Transfer Learning:** the CNNs trained from scratch overfit (about 98% training vs. 57 to 63% validation accuracy). With under 4,000 training images, reusing features learned on ImageNet works better than learning them from zero.
- **Why MobileNetV2:** about 2.2M parameters in its base vs. 14.7M in VGG16, so less risk of overfitting on a small dataset, and fast to train on Colab.
- **Why VGG16 as a comparison:** it is the model used in the course textbook, and about 7 times heavier, so it tests whether a bigger model helps here. It did not: it did slightly better on validation but worse on the test set, likely because it fit the training period more closely.
- **Fine-tuning setup:** train the new head first, then unfreeze only the last 20 layers (BatchNormalization kept frozen) with a small learning rate (1e-5) and augmentation, so the pretrained features are adjusted, not erased.
- **Why an MLP:** to add a non-convolutional deep model. It scored lowest and labeled most images as *ground*, which shows why convolutional layers matter for images: flattening loses the spatial structure.

## Limitations
- Rare classes (4 to 8 training images) remain the main weakness; class weights and early stopping are the next things to try.
- In Experiment 5, fine-tuning and augmentation were changed together, so their separate effects are not measured.

## Files
| File | Content |
|---|---|
| `mars_classification.ipynb` | All experiments (Google Colab, T4 GPU) |
| `report.pdf` | Full project report |
| `presentation.pptx` | Project presentation |

## How to run
Open the notebook in Google Colab, run the seed cell, then the *Standalone setup* cell at the start of Part 3. It downloads the dataset from Zenodo, and any part from Part 3 onward then runs on its own.
