# Vazhithunai - Smart transportation and Comprehensive Traffic Management System

![Vazhithunai Logo](logo.jpg)

## About
Vazhithunai is a Smart transportation and comprehensive traffic management system designed for Tamil Nadu. The application provides a range of services to make travel experiences smoother and safer.

## Features

- **🗺️ Predictive Routing**  
  Get intelligent route suggestions with real-time traffic updates and predictive analytics to avoid congestion.

- **🅿️ Parking Management**  
  Find and reserve parking spaces in advance with IoT-integrated parking management system.

- **🚌 Public Transportation**  
  Track public transport in real-time and plan your journey with accurate arrival predictions.

- **🚑 Accident Management**  
  Access first aid instructions, emergency contacts, and alternative routes in case of accidents.

- **⚡ EV Charging Stations**  
  Locate nearest EV charging stations, check availability, and plan charging stops.

- **🚗 Carpooling**  
  Join community-driven carpooling network to share rides, reduce costs, and minimize traffic.

- **💳 FASTag Management**  
  Check FASTag balance, locate toll plazas, and manage toll payments efficiently.

- **🚧 Event Reporting**  
  Report and view construction, roadblocks, or events affecting traffic in your area.

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Git

### Local Installation

## Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/vazhithunai.git
cd vazhithunai

# Install dependencies
pip install -r dependencies.txt

# Run the application
streamlit run app.py
```

## Deployment
This application is set up for deployment on Render's free tier. Follow these steps to deploy:

1. Fork/push this repository to your GitHub account
2. Create a new Web Service on Render
3. Connect your GitHub repository
4. Use the following settings:
   - Build Command: `pip install -r dependencies.txt`
   - Start Command: `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`

## License
© 2023 Vazhithunai | Traffic Management

## Contact
For feedback and support: support@vazhithunai.com
