# SmartGarden

[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Overview
SmartGarden is an advanced IoT-based gardening assistant designed to automate plant care by monitoring soil moisture, temperature, and light levels. It integrates with a mobile app to provide real-time updates and smart watering schedules to keep your garden thriving effortlessly.

## Features
- Real-time sensor data monitoring (soil moisture, temperature, light)
- Automated watering system based on plant needs
- Mobile app integration with push notifications
- Historical data logging and analytics
- Customizable plant profiles

## Tech Stack
- **Hardware:** Arduino, Soil moisture sensors, Temperature sensors, Relay module
- **Backend:** Node.js, Express
- **Mobile App:** React Native
- **Database:** MongoDB
- **Communication:** MQTT protocol

## Installation
1. Clone the repository:
   ```
   git clone https://github.com/mariolipstar854/SmartGarden.git
   ```
2. Navigate to the backend directory and install dependencies:
   ```
   cd SmartGarden/backend
   npm install
   ```
3. Configure environment variables in `.env` file for database and MQTT broker.
4. Start the backend server:
   ```
   npm start
   ```
5. For the mobile app, navigate to the app directory and install dependencies:
   ```
   cd ../app
   npm install
   ```
6. Run the mobile app on your device/emulator:
   ```
   npm run android  # for Android
   npm run ios      # for iOS
   ```
7. Set up your Arduino hardware using the provided code and connect sensors accordingly.

## Usage
- Launch the mobile app and connect it to your SmartGarden backend.
- Add your plants by creating profiles with their care preferences.
- Monitor sensor data and receive watering notifications.
- The system will automate watering schedules based on real-time data.

## Screenshots
![Dashboard](https://via.placeholder.com/600x300?text=SmartGarden+Dashboard)

![Mobile App Sensor Data](https://via.placeholder.com/300x600?text=Mobile+App+Sensor+Data)

## Contributing
Contributions are welcome! Please follow these steps:
1. Fork the repository on GitHub: https://github.com/mariolipstar854/SmartGarden
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

Please ensure your code adheres to the project's coding standards and includes relevant tests.

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

© 2024 [mariolipstar854](https://github.com/mariolipstar854)
