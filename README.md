This project implements a real time face recognition system to automate attendance marking. 
It detects and recognizes faces using computer vision techniques and records attendance automatically with date and time.
Features: Real time face detection, face recogition and matching, automatic attendance recording, timestamp based entry storage, reduced manual attendance errors.
Tech Stack: Python, opencv, numpy, haar cascade, csv file/database for storing attendance.
How it works: Capture and store knowns face images, encode failure features, detect faces from webcam input with stored encodings, mark attendance automatically in a file/database.
Project structure: FaceRecognition-Attendance/Dataset/attendance.csv/main.py/requirement.txt/README.md
How to run: Install required libraries: pip install-r requirements.txt,  Run the main file: python main.py
Outcome: The system auotomates attendance traking and improves efficiency by minimizing manual intervention and proxy attendance issues.
