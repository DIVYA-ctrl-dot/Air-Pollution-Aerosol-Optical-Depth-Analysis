# Air-Pollution-Aerosol-Optical-Depth-Analysis
 Estimate air pollution using MODIS AOD (Aerosol Optical Depth) datasets.
🔹 Step 1: Install & Authenticate GEE
pip install earthengine-api geemap
earthengine authenticate

🔹 Step 2: Python Code (GEE + geemap)

This script fetches MODIS Aerosol Optical Depth (MOD04_L2 or MOD08_M3) and plots maps + time-series.

import ee
import geemap
import datetime

# Authenticate & initialize
ee.Initialize()

# Define region of interest (example: Delhi, India)
roi = ee.Geometry.Point([77.1025, 28.7041])  # lon, lat

# Load MODIS Aerosol Optical Depth dataset (MOD08_M3 = monthly)
dataset = ee.ImageCollection('MODIS/006/MOD08_M3').select('Aerosol_Optical_Depth_Land_Ocean_Mean_Mean')

# Define time range
start_date = '2020-01-01'
end_date   = '2021-01-01'

# Filter dataset
aod_data = dataset.filterDate(start_date, end_date).filterBounds(roi)

# Create map
Map = geemap.Map(center=[28.7041, 77.1025], zoom=5)

# Get mean AOD over the year
mean_aod = aod_data.mean()

# Visualization parameters
aod_vis = {
    'min': 0,
    'max': 1,
    'palette': ['blue', 'green', 'yellow', 'orange', 'red']
}

# Add to map
Map.addLayer(mean_aod, aod_vis, 'Mean AOD 2020')
Map.addLayer(roi, {}, "Delhi Location")
Map.add_colorbar_branca(aod_vis, label="AOD", orientation="horizontal")
Map

🔹 Step 3: Time-Series Chart of AOD

You can generate a time-series over your region:

import matplotlib.pyplot as plt

# Function to reduce AOD over ROI
def get_aod_time_series(img):
    stat = img.reduceRegion(
        reducer=ee.Reducer.mean(),
        geometry=roi,
        scale=50000,
        maxPixels=1e9
    )
    return ee.Feature(None, {
        'date': img.date().format('YYYY-MM-dd'),
        'AOD': stat.get('Aerosol_Optical_Depth_Land_Ocean_Mean_Mean')
    })

# Apply function
features = aod_data.map(get_aod_time_series).getInfo()['features']

# Extract data
dates = [f['properties']['date'] for f in features]
aod_values = [f['properties']['AOD'] for f in features]

# Plot
plt.figure(figsize=(10,5))
plt.plot(dates, aod_values, marker='o')
plt.xticks(rotation=45)
plt.ylabel("AOD")
plt.title("MODIS AOD Time-Series over Delhi (2020)")
plt.grid(True)
plt.tight_layout()
plt.show()
