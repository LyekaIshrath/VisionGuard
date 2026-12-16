
# VisionGuard 🛡️
### AI-Powered Digital Wellness and Productivity Monitoring System

## 📌 About the Project
VisionGuard is an AI-based web application designed to monitor users' posture, alertness, and computer-use activities using webcam-based computer vision. It helps users maintain better working habits by identifying poor posture, reduced alertness, and attention-related issues.

## 🎯 Key Features
- **Posture Monitoring:** Detects incorrect sitting posture using body landmarks.
- **Alertness Detection:** Monitors eye blinking, yawning, PERCLOS, and head movements.
- **Work Activity Monitoring:** Identifies user attention and activity states.
- **Risk Assessment:** Analyses monitoring signals to identify potential issues.
- **Real-Time Alerts:** Notifies users about posture and alertness issues.
- **Dashboard:** Displays monitoring metrics and activity summaries.
- **Report Generation:** Supports PDF and Excel report exports.
- **User Authentication:** Provides secure user accounts and personalised settings.

## 🛠️ Technologies Used

**Frontend:**
- React.js
- TypeScript
- Vite

**Backend:**
- Python
- FastAPI

**Database:**
- MongoDB

**AI & Computer Vision:**
- OpenCV
- MediaPipe PoseLandmarker
- MediaPipe FaceLandmarker

## ⚙️ System Workflow
1. User Login and Authentication
2. Webcam Access and Posture Calibration
3. Real-Time Camera Frame Processing
4. Face and Body Landmark Detection
5. Posture and Alertness Analysis
6. Risk and Activity Assessment
7. Dashboard Updates and Alerts
8. Report Generation

## 🔒 Privacy and Security
- Webcam frames are processed locally.
- Raw video frames and face images are not stored.
- Biometric vectors and pose landmarks are not stored.
- Only derived monitoring metrics are stored.
- User data is protected through authentication and ownership validation.

## 🚀 Future Enhancements
- Improved AI detection accuracy.
- Advanced productivity analytics.
- Enhanced personalised monitoring.
- Improved reporting and visualisation.
- Better cross-device compatibility.

## 🎓 Project Information
**Project Name:** VisionGuard  
**Domain:** Artificial Intelligence and Computer Vision  
**Application Type:** Web Application  
**Purpose:** Digital Wellness and Productivity Monitoring

## ⚠️ Disclaimer
VisionGuard is an academic project developed to support awareness of posture, alertness, and computer-use habits. It is not intended for medical diagnosis.
