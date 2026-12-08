<p align="center"><img src="assets/banner.svg" alt="NeuroVision: retrieving viewed images from EEG" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/PyTorch-1d4ed8?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/Google%20Colab-0b1b3a?style=flat-square&logo=googlecolab&logoColor=white" alt="Google Colab">
<img src="https://img.shields.io/badge/top--1-18.6%25-06b6d4?style=flat-square&labelColor=0b1b3a" alt="Top-1 18.6%">
<img src="https://img.shields.io/badge/top--5-43.8%25-6d28d9?style=flat-square&labelColor=0b1b3a" alt="Top-5 43.8%">
</p>

## 🔷 The idea

A person looks at a picture while **EEG** sensors record their brain activity. **From that recording alone, can we find the picture they saw?**

NeuroVision searches 200 images from object concepts it never saw in training (*zero-shot retrieval*). It uses the public **THINGS-EEG2** dataset.

> [!NOTE]
> This decodes previously recorded EEG. It is not mind reading or a real-time brain-computer interface.

## 🔷 How it works

<img src="assets/pipeline.svg" alt="EEG goes through a CNN and images through ResNet-50 into a shared space, then 200 images are ranked" width="100%">

The model learns to place a brain recording close to the image that caused it. At test time, it ranks all 200 images by that closeness.

## 🔷 Results

<img src="assets/results.svg" alt="CNN 18.6% top-1 and 43.8% top-5; ridge baseline 14.2% top-1; chance 0.5% and 2.5%" width="100%">

- **18.6% top-1**, about 37 times better than random guessing.
- **43.8% top-5**: the right image is often among the first five.
- **+4.5 points** over a ridge-regression (linear) baseline at 14.2% top-1.

### When does the brain signal matter?

<img src="assets/timeline.svg" alt="The signal is concentrated in the first 400 ms" width="100%">

## 🔷 Experiments

| Experiment | Question |
|:--|:--|
| Ridge baseline | Does the CNN beat a simple linear model? |
| Time windows | Which part of the signal carries the information? |
| Multi-window encoder | Does mean or attention pooling help? |
| Leave-one-subject-out | Does it work on a person it never trained on? |
| Shuffled labels | Does accuracy fall to chance when pairs are broken? |

Settings are chosen on separate validation concepts, never on the test images. Comparisons between methods use paired permutation tests across subjects.

## 🔷 Run it

1. Open `NeuroVision.ipynb` in Google Colab.
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Click **Run all**. For a short trial, set `SUBJECTS = [1, 2, 3]`.

The first run downloads about 10 GB. Finished runs are cached, so you can resume after a disconnect. Results are saved to `MyDrive/NeuroVisionLite/`.

## 🔷 Data

[THINGS-EEG2](https://osf.io/anp5v/): 10 subjects, 17 channels over the back of the head. The EEG is released under CC BY 4.0; the [images](https://osf.io/y63gw/) are for research use only.
