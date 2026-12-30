<div align="center">
 <img src="./frontend/public/banner.png" alt="WeatherGPT Banner" width="100%" />

  <br /><br />

  **Forecast with clarity. Respond before the storm.**

  An AI-powered meteorological assistant and disaster alert platform built for India—combining live weather data, streaming Gemini guidance, sector advisories, and automated emergency alerts.

  <br />

 <p>
    <img src="https://img.shields.io/badge/Google_Gemini-AI-4285F4?style=flat-square&labelColor=24292e" alt="Google Gemini" />
    <img src="https://img.shields.io/badge/OpenWeather-Live_Data-EB6E4B?style=flat-square&labelColor=24292e" alt="OpenWeather" />
    <img src="https://img.shields.io/badge/IMD-Aligned-2EA44F?style=flat-square&labelColor=24292e" alt="IMD Aligned" />
    <img src="https://img.shields.io/badge/Frontend-Vercel-000000?style=flat-square&labelColor=24292e" alt="Vercel" />
    <img src="https://img.shields.io/badge/Backend-Render-46E3B7?style=flat-square&labelColor=24292e" alt="Render" />
    <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square&labelColor=24292e" alt="MIT License" />
  </p>

  <br /><br />

  [Features](#what-you-can-do) · [How to Use](#how-to-use) · [Getting Started](#getting-started) · [Deployment](#deployment) · [License](#license)
</div>

---

## About WeatherGPT

**WeatherGPT** is a meteorological disaster management and weather forecasting web app designed for India. Instead of making citizens, farmers, and administrators dig through raw forecast tables, it pairs real-time OpenWeather data with a conversational Google Gemini assistant so anyone can ask plain questions and get direct, actionable guidance.

The goal is simple: put live conditions, IMD-aligned advisories, historical climate trends, and early severe-weather alerts in one clean place.

> Live site: [weather-gpt-gamma.vercel.app](https://weather-gpt-gamma.vercel.app/) · Backend API: [weathergpt-backend-5p0l.onrender.com](https://weathergpt-backend-5p0l.onrender.com)

## What you can do

| Feature | What it includes | Availability |
| :--- | :--- | :--- |
| **Conversational AI** | Streaming weather Q&A powered by Google Gemini and live OpenWeather data, with quick-prompt chips (*Current weather*, *5 day forecast*, *Weather alerts*) | Available |
| **Disaster Alerts** | Background threshold monitoring that sends emergency SMS and browser notifications for high winds or heavy rainfall | Available |
| **Sector Advisories** | IMD-aligned recommendations tailored for agriculture, aviation, and marine operations | Available |
| **Forecast & Trends** | Hourly and 5-day weather breakdowns alongside 20-year climate history and temperature analytics | Available |
| **Location Mapping** | Automatic browser GPS detection paired with a top-bar search for any Indian city or region | Available |

## How to Use

1. **Open the App:** Visit the live deployment at [weather-gpt-gamma.vercel.app](https://weather-gpt-gamma.vercel.app/).
2. **Set Your Location:** Allow browser GPS for automatic detection, or search for any city or region from the top navigation bar.
3. **Ask the Assistant:** Use the chat panel to type your own questions or tap a quick-prompt chip (*Current weather*, *5 day forecast*, *Weather alerts*).
4. **Check Forecasts & Advisories:** Switch between the dashboard tabs to view hourly/5-day forecasts, 20-year temperature trends, and sector-specific guidance.

## Getting Started

### Prerequisites

- A modern web browser
- API keys for **Google Gemini** and **OpenWeather**
- Local runtime for your frontend and backend (update this list with your exact versions)

### Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/Kallol-JU/weatherGpt.git
cd weatherGpt

# 2. Configure environment variables
# Add your Gemini, OpenWeather, and alert service keys to .env

# 3. Install dependencies and start both services
# Replace with your exact frontend and backend start commands
