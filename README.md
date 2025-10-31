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

# Create necessary folders for the system
mkdir Attendance StudentDetails StudentImages TrainingImage TrainingImageLabel

# Launch the application
python attendance.py
```

## 📁 Required Folder Structure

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
├── 📁 Attendance/                   # ✅ Stores attendance records (CSV files)
├── 📁 StudentDetails/               # ✅ Stores student information database
├── 📁 StudentImages/                # ✅ Stores captured student images
├── 📁 TrainingImage/                # ✅ Stores training images
└── 📁 TrainingImageLabel/           # ✅ Stores trained model data
```

## 🚀 Usage Guide

### 1. **Folder Setup** ⚠️ IMPORTANT
   - Create these folders manually or run the setup command above:
     - `Attendance/` - for storing attendance records
     - `StudentDetails/` - for student information
     - `StudentImages/` - for captured face images
     - `TrainingImage/` - for training data
     - `TrainingImageLabel/` - for trained models

### 2. **Student Registration**
   - Run `takeimage.py` to capture student facial data
   - Images are automatically saved in `StudentImages/` folder

### 3. **Model Training**
   - Execute `trainimage.py` to train the face recognition model
   - Training data stored in `TrainingImageLabel/` folder

### 4. **Automatic Attendance**
   - Use `attendance.py` for real-time attendance marking
   - Attendance records saved in `Attendance/` folder as CSV files

### 5. **View Reports**
   - Check `show_attendance.py` for detailed attendance records
   - Data is read from `Attendance/` folder

## 🔧 Folder Purposes

- **`Attendance/`** - Stores all attendance records in CSV format with timestamps
- **`StudentDetails/`** - Contains student information and enrollment data
- **`StudentImages/`** - Repository of all captured student face images
- **`TrainingImage/`** - Preprocessed images used for model training
- **`TrainingImageLabel/`** - Trained model files for face recognition

## 👨‍💻 Developer

**Harsh Gupta**  
🎓 Computer Science Engineering Student  
📧 hg932003@gmail.com  
🔗 [GitHub Profile](https://github.com/HARSHGUPTA10123)

---

*Built with ❤️ using Python and OpenCV for smart educational solutions*

**Note**: Make sure all required folders are created before running the application to avoid file path errors.
