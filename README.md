# Weather Forecast App 🌦️

A simple, user-friendly weather application that provides real-time weather information using the OpenWeatherMap API.

## Features

- 🔍 **City Search**: Enter any city name to get current weather information
- 🌡️ **Temperature Display**: Shows current temperature in Celsius
- ☁️ **Weather Conditions**: Displays current weather conditions (Clear, Rainy, Cloudy, etc.)
- 💧 **Humidity Level**: Shows humidity percentage
- 💨 **Wind Speed**: Displays wind speed in m/s
- 🎨 **Responsive Design**: Clean and centered UI with a blue gradient background
- ✅ **Error Handling**: Displays helpful messages for invalid cities or connection errors

## Technology Stack

- **HTML5**: Structure and layout
- **CSS3**: Styling and responsive design
- **JavaScript (Vanilla)**: API integration and DOM manipulation
- **OpenWeatherMap API**: Real-time weather data

## How to Use

1. Open `index.html` in your web browser
2. Enter the name of a city in the input field
3. Click the "Check Weather" button
4. View the weather information displayed below

## API Details

This application uses the OpenWeatherMap API:
- **API Endpoint**: `https://api.openweathermap.org/data/2.5/weather`
- **Units**: Metric (Celsius for temperature)

## File Structure

```
weather_forecast/
├── index.html      # Main application file
└── README.md       # This file
```

## Project Flow

See the flowchart below to understand how the application works:

```
┌─────────────────────────────────┐
│   User Opens Weather App        │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  User Enters City Name          │
└────────────┬────────────────────┘
             │
             ▼
┌─────────────────────────────────┐
│  User Clicks Check Weather      │
└────────────┬────────────────────┘
             │
             ▼
     ┌───────────────────┐
     │  Is input empty?  │
     └────┬──────────────┘
          │
    ┌─────┴─────┐
    │ Yes       │ No
    ▼           ▼
  Error    ┌──────────────────────┐
Message    │ Fetch API Request    │
    │      │ (OpenWeatherMap)     │
    │      └──────────┬───────────┘
    │                 │
    │                 ▼
    │      ┌──────────────────────┐
    │      │ Parse JSON Response  │
    │      └──────────┬───────────┘
    │                 │
    │                 ▼
    │      ┌──────────────────────┐
    │      │ Is city found?       │
    │      └────┬─────────────────┘
    │           │
    │      ┌────┴─────┐
    │      │ Yes      │ No
    │      ▼          ▼
    │   Display   Error: City
    │  Results   Not Found
    │      │         │
    └──────┴─────────┘
             │
             ▼
   ┌──────────────────────┐
   │ Show Weather Info:   │
   │ • Temperature        │
   │ • Condition          │
   │ • Humidity           │
   │ • Wind Speed         │
   └──────────────────────┘
```

## Notes

- Make sure you have an active internet connection to fetch weather data
- City names are case-insensitive
- The API key is embedded in the code (for demo purposes)

## Future Enhancements

- [ ] Add weather forecast for multiple days
- [ ] Store favorite cities
- [ ] Add temperature unit toggle (°C / °F)
- [ ] Add more weather details (pressure, UV index)
- [ ] Implement geolocation feature
- [ ] Add weather icons/animations
- [ ] Store search history