## Hourly Data
Column | Description | Type
-- | -- | --
station | The Meteostat ID of the weather station (only if query refers to multiple stations) | String
time | The datetime of the observation | Datetime64
temp | The air temperature in °C | Float64
dwpt | The dew point in °C | Float64
rhum | The relative humidity in percent (%) | Float64
prcp | The one hour precipitation total in mm | Float64
snow | The snow depth in mm | Float64
wdir | The average wind direction in degrees (°) | Float64
wspd | The average wind speed in km/h | Float64
wpgt | The peak wind gust in km/h | Float64
pres | The average sea-level air pressure in hPa | Float64
tsun | The one hour sunshine total in minutes (m) | Float64
coco | The weather condition code | Float64
temp_f | The air temperature in °F | Float64

## Daily Data

Column | Description | Type
-- | -- | --
station | The Meteostat ID of the weather station (only if query refers to multiple stations) | String
time | The date | Datetime64
tavg | The average air temperature in °C | Float64
tmin | The minimum air temperature in °C | Float64
tmax | The maximum air temperature in °C | Float64
prcp | The daily precipitation total in mm | Float64
snow | The snow depth in mm | Float64
wdir | The average wind direction in degrees (°) | Float64
wspd | The average wind speed in km/h | Float64
wpgt | The peak wind gust in km/h | Float64
pres | The average sea-level air pressure in hPa | Float64
tsun | The daily sunshine total in minutes (m) | Float64
tempavg_f | The average air temperature in °C | Float64
tmin_f | The minimum air temperature in °C | Float64
tmax_f | The maximum air temperature in °C | Float64



