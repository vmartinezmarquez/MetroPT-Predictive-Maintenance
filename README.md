# MetroPT – Predictive Maintenance Analytics

## Project Overview

This project explores real-world industrial sensor data collected from an Air Production Unit (APU) of a railway train operating in Porto, Portugal.

The main objective is to characterize operational behavior, identify statistical anomalies, and provide actionable insights to support condition monitoring and maintenance decision-making.

The project combines data analytics techniques with mechanical engineering and industrial maintenance knowledge.

## Project Highlights

| Key Indicator | Result |
|---|---:|
| Sensor records processed | 10,773,588 |
| Operational periods identified | 22,979 |
| Complete operational periods analyzed | 22,673 |
| Incomplete periods preserved | 306 |
| Temporal discontinuities identified | 152 |
| Atypical duration periods | 1,153 |
| Additional low-pressure periods | 1,400 |
| Total flagged operational periods | 2,553 |
| Percentage of complete periods flagged | 11.26% |

## Business and Engineering Objectives

- Understand the operational behavior of the air production system.
- Evaluate data quality and temporal continuity.
- Characterize operational states using sensor measurements.
- Identify statistically atypical operating conditions.
- Investigate relationships between pressure, motor current, temperature, and operational duration.
- Prioritize events for further maintenance investigation.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Google Colab
- Jupyter Notebook
- Git and GitHub

## Methodology

### 1. Data Understanding and Quality Assessment

- Dataset structure and sensor identification.
- Data type validation.
- Missing value assessment.
- Temporal continuity analysis.
- Identification of systematic and irregular data gaps.

### 2. Large-Scale Data Processing

The dataset contains more than 10 million sensor records.

To manage memory consumption, the original CSV file was processed incrementally using Pandas chunks.

Custom Python functions were developed to segment consecutive operational states while preserving continuity across processing chunks.

### 3. Operational State Characterization

Operational periods were classified according to the binary COMP signal.

For each period, several indicators were calculated:

- Operational duration.
- Average and maximum motor current.
- Maximum TP2 pressure.
- Minimum and maximum TP3 pressure.
- Maximum DV pressure.
- Temporal completeness.

### 4. Statistical Anomaly Detection

The Interquartile Range (IQR) method was applied independently to each operational state.

Additional analysis included:

- Descriptive statistics.
- Boxplots and histograms.
- Scatter plots.
- Pearson correlation.
- Spearman correlation.
- Comparison against historical operational references.

## Key Findings

### Atypical Duration Overview

Approximately 5.09% of complete operational periods exhibited statistically atypical durations.

![Atypical duration by operational state](./images/atypical_duration.png)

### COMP = 0

- 5.34% of complete operational periods exhibited atypical durations.
- Four operational periods exceeded 30 minutes.
- The longest event lasted more than six hours.
- 1,400 additional periods exhibited statistically low minimum TP3 pressure despite having typical durations.

![Operational periods by detection criterion](./images/anomaly_detection.png)

### COMP = 1

- 4.83% of complete operational periods exhibited atypical durations.
- A strong negative relationship was identified between operational duration and average motor current.
- Pearson correlation: -0.850.
- Spearman correlation: -0.959.
- Prolonged periods exhibited higher median maximum DV pressure.

### Case Study: Extended Operational Event

A particularly atypical operational period lasting approximately 6 hours and 9 minutes was investigated.

The analysis revealed:

- Sustained motor current.
- Considerable reductions in pressure.
- Strong correlations between motor current and pressure variables.
- Average oil temperature approximately 15.59°C above the historical average for the same operational state.

These findings highlight the importance of evaluating multiple sensor variables rather than relying exclusively on operational duration.

## Maintenance Recommendations

- Monitor operational duration using state-specific statistical references.
- Prioritize events involving multiple atypical sensor measurements.
- Investigate potential pneumatic pressure losses and abnormal demand conditions.
- Monitor oil temperature during extended operational periods.
- Integrate historical maintenance records to validate statistical findings.
- Establish technical thresholds based on equipment specifications.

## Project Notebook

The complete analysis, Python code, visualizations, and conclusions are available in:

[MetroPT Analytics Notebook](./MetroPT_Analytics.ipynb)

The notebook is documented in Spanish.

## Dataset Source and Attribution

- **Dataset:** MetroPT: A Benchmark dataset for predictive maintenance
- **Authors:** Bruno Veloso, João Gama, Rita Ribeiro and Pedro Pereira.
- **Publication year:** 2022.
- **Version:** V1.
- **Platform:** Zenodo.
- **Original file:** dataset_train.csv (1.6 GB).
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0).
- **DOI:** 10.5281/zenodo.6854240.

[Original Dataset and Download](https://zenodo.org/records/6854240)

[Associated Scientific Publication](https://doi.org/10.1038/s41597-022-01877-3)

## Reproducibility

The analysis was developed and executed in Google Colab.

To reproduce the analysis:

1. Obtain the original MetroPT dataset.
2. Place `dataset_train.csv` inside the `data/raw/` directory.
3. Install the required Python libraries.
4. Configure the project directory in the notebook.
5. Execute the notebook from top to bottom.

The original dataset is not included in this repository due to its size.

## Limitations

- Statistical anomalies do not necessarily represent mechanical failures.
- IQR thresholds are not manufacturer-defined operating limits.
- The additional low-pressure criterion was applied exclusively to COMP = 0 periods with typical durations.
- The overall percentage of flagged periods must not be interpreted as an equipment failure rate.
- Correlation does not imply causation.
- Mechanical hypotheses require further technical validation.

## Future Work

- Validation against documented maintenance events.
- Multivariate anomaly detection.
- Complete operational cycle characterization.
- Condition monitoring dashboards.
- Predictive maintenance and machine learning models.

## Author

**Víctor Rafael Martínez Márquez**

Mechanical Engineer | Maintenance Management Specialist | Data Analyst

Combining industrial engineering experience with data analytics to support operational efficiency, equipment reliability, and data-driven decision-making.
