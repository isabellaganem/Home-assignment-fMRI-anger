Exploring the association between anger and brain regions 

Name: Isabella Ganem 

Date: 22/12/2026

Link: https://neurosynth.org/analyses/terms/anger/ 

Project description: 
This project aims to visualise the brain regions associated with anger, using public fMRI data from Neurosynth. A visualisation is created by overlaying the functional map (uniformity-test map) on the anatomical MRI scan, which shows the spatial distribution of statistical assocaitions of anger in the brain. Moreover, a histogram is created to visualise the distribution of positive voxel z-scores. 

Table of contents


- fMRI_anger.ipynb: Jupyter Notebook containing Python code and the visualisations. 
anger_uniformity-test_z_FDR_0.01.nii: functional uniformity-test data for anger. 
- anatomical.nii: anatomical MRI data used for structural background for the brain map. 
- pull_request.png: screenshot of proof of GitHub pull request and peer feedback. 
- README.md: document describing the project and its contents. 

Python packages and modules

- os: to check the current working directory.
- glob: to automatically locate MRI files using wildcards. 
- nibabel: to load MRI images and extract voxel values. 
- nilearn: to visualise the functional map on the anatomical MRI. 
- matplotlib: to create and customise figures. 

