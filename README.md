# 🌦️ Weather App

A simple and responsive Weather App built using **HTML, CSS, and JavaScript** that allows users to check the current weather conditions of any city.

The application fetches real-time weather information using the free **Open-Meteo API** and displays temperature, humidity, wind speed, and weather conditions.

## 🚀 Features

- 🔍 Search weather by city name.
- 🌡️ Display current temperature in Celsius.
- 💧 Display humidity percentage.
- 💨 Display wind speed in km/h.
- ☁️ Show weather conditions such as clear sky, cloudy, rain, snow, and thunderstorms.
- ⌨️ Search using the Enter key.
- 📱 Responsive user interface for mobile and desktop.
- 🎨 Modern glassmorphism design with a gradient background.
- 🌐 Free API integration without requiring an API key.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive design |
| JavaScript | Functionality and API integration |
| Open-Meteo API | Weather data |
| Geocoding API | Convert city names into coordinates |

## 📁 Project Structure

```text
Weather-App/
│
├── weather.html
├── weather.js
├── wather.css
│
└── README.md
```

## ⚙️ How It Works

1. User enters a city name in the search box.
2. JavaScript sends a request to the Open-Meteo Geocoding API.
3. The API returns the city's latitude and longitude.
4. JavaScript uses these coordinates to fetch current weather information.
5. The application displays the weather details on the webpage.

## 🔗 APIs Used

**1. Geocoding API**

Converts the city name into geographical coordinates.

https://geocoding-api.open-meteo.com/v1/search

**2. Weather Forecast API**

Fetches current weather information using latitude and longitude.

https://api.open-meteo.com/v1/forecast

API documentation: https://open-meteo.com/

## 💻 How to Run the Project

1. Download or clone this repository.
2. Open the project folder in VS Code.
3. Make sure all three project files are in the same folder.
4. Open `weather.html` using the Live Server extension.
5. Enter any city name in the search box.
6. Click Search or press Enter.
7. View the current weather information.

## 📸 Application Output

The application displays:

- City Name
- Temperature (°C)
- Humidity (%)
- Wind Speed (km/h)
- Weather Condition

## 🔮 Future Improvements

- Add a 5-day weather forecast.
- Display weather icons.
- Add location-based weather detection.
- Show sunrise and sunset times.
- Add light and dark mode.
- Improve error handling and loading indicators.

## 👨‍💻 Author

**Ayush Vishwakarma**

Computer Science & Engineering Student

## 📄 License

This project is open-source and available for educational and learning purposes.
