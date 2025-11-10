# PQC-data-encoding

This repository contains a jupyter notebook and one pdf report examining the effect different data encodings offer to a quantum machine learning scheme. The effects of different encoding schemes, via single qubit rotation gates is examined. It is shown that PQC ned less parameters than classical neural networks to achieve comparable performance on the same (artificial) dataset.

## Comments

The accompanying .pdf reports on the findings and the methods very thouroughly, an outline is given here for brevity:

 - The data is generated via the `Generator` class using a PQC to create a synthetic dataset.
 - A classical (NN) and quantum (PQC) classifier are then tasked with labeling the data (binary classification).
 - The effect of the PQC encoding is examined in regards to training/ validation accuracy f the classifier
 - The MNIST dataset is used instead of the artificial dtaset (keeping only 2 digits for logitsic regression), using an untrained NN as the encoder.
 - Remarkably, the PQC can still achieve aroun 0.7 accuracy on this dataset even with the inclusion of great noise from the encoder.

 ## Extra notes

 This project was done as part of the Applied Quantum Algorithms MSc course in Leiden University.