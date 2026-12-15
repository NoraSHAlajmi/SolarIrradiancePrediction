
# Predicting Solar Irradiance

## Course
CpE 439 - Deep Learning
Kuwait University

## Team Members
- Nora Alajmi
- Dalal AlMojil

## Project Description
This project predicts solar irradiance one hour ahead
in Kuwait using historical weather data.

## Dataset
Source: Open-Meteo Historical Weather API (ERA5)
Licence: CC BY 4.0
Dataset size: 52,608 hourly records
Period: 2020-2025

https://open-meteo.com/en/docs/historical-weather-api

Data provided through Open-Meteo and Copernicus.

## Data Split
- Training: 2020-2023
- Validation: 2024
- Testing: 2025

## Environment
- Google Colab CPU
- NumPy 2.4.6
- Pandas 2.2.3
- Matplotlib 3.10.0
- PyTorch 2.14.1

## Model Settings
- Model: MLP
- Hidden layer: 128 neurons
- Activation: ReLU
- Optimizer: SGD
- Learning rate: 0.02
- Momentum: 0.9
- Batch size: 64
- Epochs: 30
- Loss function: MAE
- Seeds: 0, 1, 2

## Model Configurations
- A: Irradiance only, 24 hours
- B: All five features, 24 hours
- C: All five features, 12 hours
- D: Irradiance and temperature, 24 hours
- E: Irradiance and humidity, 24 hours
- F: Irradiance and cloud cover, 24 hours
- G: Irradiance and wind speed, 24 hours

## Reproduction Instructions
1. Open the final notebook in Google Colab.
2. Select a CPU runtime.
3. Upload the original CSV file to the Files panel.
4. Make sure the CSV filename is:
   open-meteo-29.25N48.00E14m.csv
5. Check the library versions in requirements.txt.
6. Select Runtime and Run all.
7. The notebook prepares the datasets and trains the models.
8. The best epoch is selected using daytime validation MAE.
9. The final model is selected using mean validation MAE.
10. The selected model and baseline are evaluated on 2025.
11. The notebook generates the results, graphs and predictions.

## Evaluation
Daytime MAE is calculated using hours with actual
solar irradiance greater than zero.

The final MLP score is the average MAE of three seeds.

## Final Test Results
- Selected model: A
- Baseline: Same hour yesterday
- Baseline MAE: 28.83 W/m²
- Model A MAE: 13.46 W/m²
- Standard deviation: 0.31 W/m²

Results may vary slightly depending on the runtime
and software environment.
