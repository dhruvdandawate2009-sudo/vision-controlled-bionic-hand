# Vision-Controlled Bionic Hand (< $28)

A real-time, low-cost computer-vision-controlled bionic hand built under **$28 (~₹2,300)** using a standard laptop webcam instead of expensive EMG or flex sensors.

📖 **Full Step-by-Step Build & Cost Analysis:** [Read on Instructables](https://instructables.com)

---

## Key Highlights
* **Zero Expensive Sensors:** Uses real-time hand landmark tracking via a standard webcam (OpenCV / MediaPipe) to mirror human finger movements onto a robotic hand.
* **Frugal Engineering:** Built entirely on a student budget under $28 using accessible microcontrollers and servo actuators.
* **Iterative Engineering:** Refined through **5 hardware and software iterations** over 3 months to improve finger response time, mechanical cable tension, and tracking stability.

---

## Repository Contents
* `hndtrk.py` — Python script for real-time webcam hand tracking and finger-angle calculation.
* `handtrackfinalardide.ino` — Arduino firmware for receiving serial finger data and actuating the servo motors.
* *(Optional: Add your Cost Analysis PDF or iteration video link here!)*

---

## Future Roadmap (Version 2)
* Upgrade mechanical structure using 3D-printed components for smoother joint articulation.
* Add closed-loop tactile/force feedback for delicate object grasping.
* Simulate kinematics and control policies in **ROS 2 / MuJoCo**.
