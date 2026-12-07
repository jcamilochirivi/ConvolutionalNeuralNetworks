# FML image classification workshop — repaired project

This project contains all seven course notebooks and their challenge solutions.
The setup helpers are inside each notebook. No workshop_utils.py file is required.

## Start

1. Extract the entire ZIP and open the extracted project folder in VS Code.
2. Select your Python 3.12 environment. Your existing TensorFlow 2.19 / Keras 3.10
   environment is supported. If dependencies are missing, run:
   python -m pip install -r requirements.txt
3. Open a notebook in CourseNotebooks, restart its kernel, and choose Run All.
4. Keep the data folder beside CourseNotebooks. Prepared real cat/dog images are
   included, so this folder does not need to be downloaded again.

The notebooks use project-relative discovery and absolute paths after setup.
They create model folders before saving. All image splits are checked before use.
Existing complete splits are reused; incomplete splits are backed up before repair.
MNIST and ImageNet weights may download automatically on their first use.

## Data

The included Microsoft Cats vs Dogs images are prepared as RGB JPEG files:
- train: 1,000 cats and 1,000 dogs
- validation: 500 cats and 500 dogs
- test: 1,000 cats and 1,000 dogs

The manifest records which source image produced each prepared image.
The full Microsoft archive and unused raw images are omitted to keep the ZIP smaller.
Source data: https://www.microsoft.com/en-us/download/details.aspx?id=54765
Preparation reference: https://keras.io/examples/vision/image_classification_from_scratch/
Dataset license: Community Data License Agreement — Permissive, Version 2.0.
The original license text is included under data/DATA_LICENSE.pdf.

## Training and validation

Normal execution keeps the original epoch settings. Run All includes the original
examples and the challenge experiments, so CNN/VGG training can take hours on a CPU.
For a quick execution check, set VALIDATION_MODE = True in the setup cell, after its
environment-variable assignment. This runs one epoch per fit with the same datasets.
The challenge bonuses are included; set RUN_BONUS = False if you want to skip them.

Saved notebook outputs come from the reported execution check, using actual MNIST
and Microsoft cat/dog images, real ImageNet weights, and one epoch per experiment.
These outputs verify execution and are not final model-quality conclusions.
For your final analysis, rerun the normal training and read the resulting curves.

## Repairs

- Embedded setup removes the missing-helper-file error.
- Unified project/data/model paths work from the project or CourseNotebooks folder.
- MNIST uses model.export for inference and tf.saved_model.load(...).serve to reload.
- An uncompiled model copy is exported to avoid serializing training state.
- Image preparation supports Kaggle flat names, PetImages folders and local ZIPs.
- Corrupt and exact duplicate source files within each class are skipped.
- The compact requirements file avoids Windows-only packages and unrelated tools.
- requirements_original.txt preserves the previous package list for reference.
- Generated models are recreated by the notebooks and are not bundled in this ZIP.

Model architectures and challenge questions have been kept. Necessary setup,
paths and export operations have been repaired. New code uses simple English
and short comments. The original course README is kept as README_course_original.md.
