Gesture Controlled System Volume (Python + OpenCV + MediaPipe)
Control your Windows system volume in real time using hand gestures and computer vision.
This project uses your webcam to detect the distance between your thumb and index finger and adjusts the system volume accordingly.

Features

- Real-time hand tracking using MediaPipe
- Live webcam feed with FPS counter
- Controls actual Windows master volume
- On-screen volume bar and percentage display
- Smooth and responsive gesture control

Technologies Used

- Python 3.8+
- OpenCV
- MediaPipe
- Pycaw (Windows audio control)
- NumPy

How It Works

- The webcam captures live video
- MediaPipe detects hand landmarks
- Pycaw updates the real Windows master volume.
