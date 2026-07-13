# Time Series Analysis of Beta Persei (Algol) using TESS Light Curves

## Overview

This project demonstrates how real astronomical observations from NASA's Transiting Exoplanet Survey Satellite (TESS) can be analyzed using Python. The notebook walks through the complete process of downloading light curve data, cleaning it, visualizing brightness variations, and identifying the periodic behaviour of the eclipsing binary star Beta Persei (Algol).

The aim of this project is educational. It introduces beginners to time-domain astronomy and shows how commonly used Python libraries can be applied to real observational data.

---

## Motivation

Astronomical observations are usually recorded as measurements of brightness over time. Such datasets are called **light curves**. Studying these light curves allows astronomers to investigate eclipsing binaries, pulsating stars, stellar rotation and many other astrophysical phenomena.

Beta Persei (Algol) is one of the most famous eclipsing binary systems, making it an excellent target for learning time-series analysis.

---

## Objectives

The notebook performs the following tasks:

- Search and download TESS observations
- Clean the light curve
- Remove missing values and outliers
- Plot brightness variation
- Compute the Lomb–Scargle Periodogram
- Estimate the dominant period
- Compare observations from multiple TESS sectors

---

## Workflow

```
Search Target
      │
      ▼
Download Light Curve
      │
      ▼
Clean Data
      │
      ▼
Visualize Light Curve
      │
      ▼
Period Search
      │
      ▼
Determine Best Period
      │
      ▼
Compare Multiple Sectors
      │
      ▼
Interpret Results
```

---

## Project Structure

```
├── README.md
├── notebooks
├── images
├── docs
├── requirements.txt
```

---

## Python Libraries

- Lightkurve
- Astropy
- NumPy
- Pandas
- Matplotlib

---

## Results

The notebook successfully

- downloads real TESS observations,
- cleans the data,
- visualizes stellar variability,
- estimates the dominant period using Lomb–Scargle analysis,
- compares observations obtained in different observing sectors.

---

## Future Improvements

Possible extensions include

- Phase folding the light curve
- Box Least Squares analysis
- Automated period search
- Machine learning classification of variable stars
- Interactive plots using Plotly

---

## References

- Lightkurve Documentation
- Astropy Documentation
- TESS Mission
- NASA MAST Archive

---

## Author

Nikhil Kumar Manikpuri

M.Sc. Physics (Astronomy & Astrophysics)

Research Interest: Time-Domain Astronomy and Data Analysis and Gravitational-Wave Astronomy
