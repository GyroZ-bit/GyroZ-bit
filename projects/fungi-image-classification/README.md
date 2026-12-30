# Fungal Microscopy Image Classification

DSCI 552 final project comparing five pretrained CNN backbones on a five-class microscopy image dataset. I built a TensorFlow/Keras notebook to resize images, augment training data, train classification heads on frozen feature extractors and compare held-out performance.

## Results at a glance

| Model | Weighted F1 | Macro F1 | Macro ROC AUC (one-vs-rest) |
| --- | ---: | ---: | ---: |
| ResNet50 | 0.83 | 0.85 | **0.9676** |
| EfficientNetB0 | 0.83 | 0.85 | 0.9591 |

These two rows agree between the notebook's stored evaluation output and summary table. Other backbone rows have inconsistent labels or values across those records.

## Evaluation setup

The notebook used stratified image-level splits of approximately 75% training, 15% validation and 10% testing. The test set contained 912 images across five classes, with class support ranging from 74 to 440 images. The split was at the image level, so the results do not establish performance on held-out specimens or independently collected images.

**Stack** · Python, TensorFlow, Keras, scikit-learn, OpenCV
