# Driver Drowsiness Detection System

A real-time computer vision system that detects driver drowsiness using facial landmark analysis and provides audio-visual alerts to prevent accidents.

## 🚗 Features

- **Real-time Detection**: Live webcam feed analysis for continuous monitoring
- **Facial Landmark Analysis**: Uses MediaPipe Face Mesh for accurate eye tracking
- **Eye Aspect Ratio (EAR) Calculation**: Advanced algorithm to detect eye closure
- **Multi-level Alerts**:
  - Warning alert after 3 seconds of eye closure
  - Critical alert after 5 seconds with sound and visual notifications
- **Data Logging**: CSV logging of sleep periods with timestamps
- **Visual Analytics**: Generates detailed sleep analysis plots at session end
- **Snapshot Capture**: Saves images when critical drowsiness is detected
- **Audio Alerts**: Integrated sound notifications using pygame

## 📋 Requirements

- Python 3.8+
- Webcam
- Audio output device
- Operating System: Windows/macOS/Linux

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Adarshkumar24/drowseniess_driver_detection.git
   cd drowseniess_driver_detection
   ```

2. **Create virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download sound files**
   Place `warning.mp3` and `alert.mp3` in the project root directory.

## 🎯 Usage

1. **Run the application**
   ```bash
   python drowsiness_detection.py
   ```

2. **Position yourself**
   - Ensure your face is clearly visible to the webcam
   - Maintain proper lighting conditions
   - Keep a distance of 1-2 feet from the camera

3. **Monitoring**
   - The system will display real-time video with facial annotations
   - Green rectangles around eyes, blue rectangle around face
   - Warning text appears for prolonged eye closure
   - Audio alerts play at different thresholds

4. **Exit**
   - Press `ESC` key to end the session
   - System generates sleep analysis plot and summary

## 📊 Output Files

- `sleep_log.csv`: Detailed log of sleep periods with timestamps
- `detailed_analysis.png`: Visual plot of sleep patterns
- `drowsy_face_*.jpg`: Snapshot images captured during critical alerts

## 🏗️ Project Structure

```
drowseniess_driver_detection/
│
├── drowsiness_detection.py      # Main application script
├── requirements.txt             # Python dependencies
├── .gitignore                   # Git ignore rules
├── README.md                    # Project documentation
├── TODO.md                      # Development tasks
│
├── alert.mp3                    # Critical alert sound
├── warning.mp3                  # Warning sound
│
└── output/                      # Generated files directory
    ├── sleep_log.csv
    ├── detailed_analysis.png
    └── drowsy_face_*.jpg
```

## 🔧 Configuration

### Threshold Settings

Modify these values in `drowsiness_detection.py`:

```python
EYE_CLOSED_THRESHOLD = 0.25    # Eye aspect ratio threshold
WARNING_TIME = 3               # Seconds before warning
ALERT_TIME = 5                 # Seconds before critical alert
```

### Audio Files

Replace `warning.mp3` and `alert.mp3` with your preferred audio files.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

This system is designed for research and educational purposes. It should not be used as a substitute for professional driver monitoring systems in real-world applications. Always prioritize safety and consult with experts for production use.

## 📞 Support

For questions or issues:
- Open an issue on GitHub
- Check the troubleshooting section in documentation

## 🔄 Future Enhancements

- [ ] Mobile app integration
- [ ] Cloud-based monitoring
- [ ] Multi-camera support
- [ ] Machine learning model improvements
- [ ] Real-time dashboard
- [ ] Integration with vehicle systems

---

**Made with ❤️ for road safety**
