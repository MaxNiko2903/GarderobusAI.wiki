# ⚙️ Technology

## 🖥️ Hardware Components

The **GarderobusAI Weather Station** is built using the following components:

- **Controller and Display**:  
  - Waveshare e-Paper ESP8266  
  - 7.5” E-Ink Display (640×384 resolution, red v1)  

- **Sensors**:  
  - Indoor Temperature and Humidity Sensor  
  - Indoor Pressure Sensor  
  - CO2 Sensor  
  - Outdoor Temperature and Humidity Sensor  

- **Microcontroller**: ESP32 for advanced processing and connectivity.

## 🌐 Integration with OpenWeather API

The weather station integrates real-time data from the [OpenWeather API](https://openweathermap.org/) to complement the data collected by the physical sensors. This allows for accurate weather insights both indoors and outdoors.

## 🛠️ Key Features

- **Low Power Consumption**: The E-Ink display ensures minimal energy usage while providing clear, persistent visuals.  
- **IoT Connectivity**: ESP32 enables seamless communication with the mobile app via Wi-Fi.  
- **Modular Design**: Each sensor can be upgraded or replaced independently, ensuring flexibility and scalability.  

## 📡 Data Flow

1. **Data Collection**: Sensors measure temperature, humidity, pressure, and CO2 levels (indoor and outdoor).  
2. **Data Processing**: The ESP32 processes sensor data and combines it with weather forecasts from the OpenWeather API.  
3. **Data Display**: Information is shown on the E-Ink display for local visibility and sent to the mobile app for remote access.

## 📊 Tech Stack

- **Backend**:  
  - **Language**: Python  
  - **Framework**: FastAPI  
  - **AI Library**: TensorFlow  
  - **Database**: PostgreSQL for storing user preferences and weather history  
  - **API Integration**: OpenWeather API for real-time weather data

- **Frontend**:  
  - **Cross-platform Framework**: Flutter  
  - **Platforms**: Android and iOS  
  - **Features**: User-friendly interface for viewing recommendations and managing settings

