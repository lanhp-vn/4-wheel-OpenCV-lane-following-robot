# AutoLaneBot - 4-Wheel Vision-Based Lane Following Robot

An autonomous lane-following robot that uses computer vision and machine learning to navigate roads while detecting traffic signs. Built with Raspberry Pi 4 for vision processing and Arduino UNO for motor control.

## Demo Video
https://www.youtube.com/watch?v=qjU8FjNOHd4

## Hardware Architecture

### Core Components
- **Main Processor**: Raspberry Pi 4 (vision processing & decision making)
- **Motor Controller**: Arduino UNO (motor driver interface)
- **Vision System**: Logitech C270 webcam with OpenCV
- **Drive System**: 4x DC motors with H-bridge drivers
- **Obstacle Detection**: Ultrasonic sensor (HC-SR04)
- **Communication**: Serial UART between Pi and Arduino
- **Chassis**: Clear acrylic with modular mounting system

### System Overview
The robot uses a differential drive system with 4 wheels, controlled by Arduino UNO through H-bridge motor drivers. The Raspberry Pi 4 processes real-time video from the webcam to detect lanes and traffic signs, sending movement commands to the Arduino via serial communication.

## Getting Started

### Prerequisites
- Python 3.7+
- OpenCV
- NumPy
- PySerial
- Arduino IDE

### Installation
1. Clone the repository:
```bash
git clone https://github.com/yourusername/AutoLaneBot.git
cd AutoLaneBot
```

2. Install Python dependencies:
```bash
pip install -r requirements.txt
```

3. Upload Arduino code to your Arduino UNO:
   - Open `Arduino_code/Arduino_code.ino` in Arduino IDE
   - Upload to your Arduino board

### Usage

#### Main Operation
```bash
python MAIN.py
```
This initiates the main loop for lane detection and traffic sign recognition.

#### Development & Testing Tools
- **`get_videoShape.py`** - Analyze video dimensions and properties
- **`select_ROI.py`** - Define regions of interest for processing
- **`get_HSV.py`** - Find optimal HSV color values for sign detection
- **`test_main.py`** - Test lane detection and sign detection without hardware
- **`utlis.py`** - Helper functions used in the main program

## Project Structure

```
AutoLaneBot/
├── Arduino_code/           # Arduino motor control code
│   ├── Arduino_code.ino   # Main Arduino sketch
│   ├── Motor_Driver.cpp   # Motor driver implementation
│   └── Motor_Driver.h     # Motor driver header
├── sample_signs/          # Traffic sign samples for testing
├── sample_videos/         # Test videos for development
├── MAIN.py               # Main robot control program
├── utlis.py              # Utility functions
└── README.md             # This file
```

## Features

- **Real-time Lane Detection**: OpenCV-based lane detection using computer vision
- **Traffic Sign Recognition**: Machine learning-based sign detection and classification
- **Obstacle Avoidance**: Ultrasonic sensor integration for safety
- **Modular Design**: Easy to modify and extend functionality
- **Open Source**: Full source code available for customization

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- OpenCV community for computer vision tools
- Arduino community for microcontroller support
- Raspberry Pi Foundation for the amazing single-board computer

## Contact

For questions or support, please open an issue on GitHub.

---

**Note**: This project is designed for educational and research purposes. Please ensure safe operation when testing with real vehicles or in traffic environments.
