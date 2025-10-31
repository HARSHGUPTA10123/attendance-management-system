# 🎯 Attendance Management System using Face Recognition

## 📋 Overview
A complete AI-powered attendance tracking system with real-time face detection and automated reporting capabilities.

## ✨ Features
- **Real-time Face Recognition** using OpenCV and Haar Cascades
- **Automated Attendance Marking** with precise timestamp
- **Excel Report Generation** using pandas
- **Multi-user Support** for classroom environments
- **User-friendly Tkinter GUI** interface
- **Manual Attendance Entry** as backup option
- **Data Reset Functionality** for system maintenance

## 🛠️ Technologies Used
- **Python** - Core programming language
- **OpenCV** - Computer vision and face detection
- **Pandas** - Data manipulation and CSV/Excel reports
- **Tkinter** - Graphical user interface
- **NumPy** - Numerical computations
- **PIL (Pillow)** - Image processing
- **Haar Cascades** - Pre-trained face detection models

## 📦 Installation & Setup

```bash
# Clone the repository
git clone https://github.com/HARSHGUPTA10123/attendance-management-system.git

# Navigate to project directory
cd attendance-management-system

# Install required dependencies
pip install -r requirements.txt

# Launch the application
python attendance.py
```

## 🚀 Usage Guide

### 1. **Student Registration**
   - Run `takeimage.py` to capture student facial data
   - System captures multiple angles for better recognition

### 2. **Model Training**
   - Execute `trainimage.py` to train the face recognition model
   - Creates trained dataset for accurate identification

### 3. **Automatic Attendance**
   - Use `attendance.py` for real-time attendance marking
   - System automatically detects and records presence

### 4. **View Reports**
   - Check `show_attendance.py` for detailed attendance records
   - Export data to Excel for further analysis

### 5. **Manual Options**
   - `takenmanually.py` for manual attendance entry
   - `reset.py` for system data reset when needed

## 📁 Project Structure

```
attendance-management-system/
│
├── 📄 attendance.py                 # Main application entry point
├── 📄 automaticAttendance.py        # Core automatic attendance logic
├── 📄 takeimage.py                  # Student image capture module
├── 📄 trainimage.py                 # Face recognition model trainer
├── 📄 show_attendance.py            # Attendance reports viewer
├── 📄 reset.py                      # System data reset utility
├── 📄 takenmanually.py              # Manual attendance entry
├── 📄 requirements.txt              # Project dependencies list
│
├── 🎭 haarcascade_frontalface_alt.xml    # Primary face detection model
├── 🎭 haarcascade_frontalface_default.xml # Alternate face detection model
├── 🖼️ AMS.ico                       # Application icon
│
├── 📁 TrainingImageLabel/           # Trained model data storage
├── 📁 StudentDetails/               # Student information database
├── 📁 Attendance/                   # Attendance records storage
└── 📁 StudentImages/                # Captured student images database
```

## 🔧 Module Details

- **`attendance.py`** - Main GUI application with dashboard
- **`automaticAttendance.py`** - Real-time face detection and recognition engine
- **`takeimage.py`** - Handles student enrollment and image capture
- **`trainimage.py`** - Machine learning model training pipeline
- **`show_attendance.py`** - Report generation and data visualization
- **`reset.py`** - System cleanup and data management
- **`takenmanually.py`** - Backup manual entry system

## 👨‍💻 Developer

**Harsh Gupta**  
🎓 Computer Science Engineering Student  
📧 hg932003@gmail.com  
🔗 [GitHub Profile](https://github.com/HARSHGUPTA10123)

---

*Built with ❤️ using Python and OpenCV for smart educational solutions*
