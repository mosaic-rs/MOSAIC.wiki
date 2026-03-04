# What is MOSAIC?
MOSAIC(AKA Motor-Oral, Speech Analysis, and Integrated Computation) is an articulatory phonetics program, designed to correlate articulatory movement with a Praat analysis [Pareselmouth](https://parselmouth.readthedocs.io/en/stable/). MOSAIC has quite a lot of features for analyzing articulation, and this wiki will cover every feature that MOSAIC has, how to use those features, and how to interpret them. 

# MOSAIC Structure
MOSAIC is broken up into 8 modules(or tiles if you will). 
* UMD/Drivers - The Universal Measurement Data Structure (UMD) uses drivers to format all common Electromagnetic Articulography devices and video-based facial tracking software in to the same columnbar base data file. 

* Data Cleaning - Within the UMD code sits some data cleaning logic which centers your coordinates around 0,0,0 (or 0,0 for 2d data) and corrects for head rotation.

* Core Measurements - This calculates core metrics which are essential for in depth analysis on articulation. This includes Euclidean distances of points, angles, curvature, and area. 

* Complex Measurements - Complex measurements provide in depth analysis into articulation, such as observing what part of the lips round the fastest during vowels, or the jerk of tongue curvature during retroflex articulation. 

* Data Scaling- Using temporal measurements, MOSAIC can artificially scale your tracking sample rate. This is to priorities speech data and create a rich kinematic profile. 

* Praat Analysis - MOSAIC uses Parselmouth, a python API to use the Praat software for speech analysis. 

* Statistics Engine - MOSAIC has a native statistics engine, useful for doing intra and interpersonal statistics. 

* Shell - For HPC, MOSAIC utilizes a shell with a read eval print loop and custom context prompt for intuitive use. 




