# Hand Gesture Racing Game

A real-time, touch-free racing game controlled using **hand gestures and computer vision**. The project uses a webcam to detect hand movements and translates them into in-game controls such as steering, acceleration, braking, and other actions.

## Features

* Real-time hand gesture detection
* Touch-free racing controls
* Webcam-based interaction
* Gesture-to-game action mapping
* Real-time response with low interaction latency
* Simple and intuitive controls
* Works without specialized hardware

## How It Works

```text
Webcam
   ↓
Hand Detection
   ↓
Gesture Recognition
   ↓
Gesture → Game Control
   ↓
Racing Game
```

The webcam captures the player's hand movements. The computer-vision system processes the frames, identifies the hand gesture, and maps the detected gesture to a corresponding racing action.

## Gesture Controls

| Gesture / Movement    | Game Action      |
| --------------------- | ---------------- |
| Move hand left        | Steer left       |
| Move hand right       | Steer right      |
| Specific hand gesture | Accelerate       |
| Specific hand gesture | Brake            |
| Neutral position      | Maintain control |

> Gesture mappings can be customized according to the implementation.

## Tech Stack

* **Python**
* **OpenCV**
* **Computer Vision**
* **Hand Gesture Recognition**
* **Webcam**
* **Racing Game**

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/hand-gesture-racing-game.git
cd hand-gesture-racing-game
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python main.py
```

Make sure your webcam is connected and accessible before starting the application.

## Project Structure

```text
hand-gesture-racing-game/
│
├── main.py
├── requirements.txt
├── README.md
├── assets/
│   └── screenshots/
└── src/
    ├── gesture_detection.py
    └── game_controller.py
```

## Demo

Add screenshots or a short demo GIF/video here:

```text
[ Add your project demo here ]
```

## Why This Project?

Traditional racing games rely on keyboards, controllers, or steering wheels. This project explores an alternative **human-computer interaction (HCI)** approach where natural hand movements become the input mechanism.

The project demonstrates the practical application of **computer vision, real-time gesture recognition, and game interaction**.

## Future Improvements

* Add more gesture-based controls
* Improve gesture recognition accuracy
* Support multiple racing games
* Add machine-learning-based gesture classification
* Improve robustness under different lighting conditions
* Add customizable gesture mappings
* Optimize processing for lower-end hardware

## Contributors

Developed as a computer-vision and human-computer-interaction project.

## License

This project is available for educational and personal use.
