# Vision-Controlled Bionic Hand (< $28)

A real-time, low-cost computer-vision-controlled bionic hand built under **$28 (~₹2,300)** using a standard laptop webcam instead of expensive EMG or flex sensors.

📖 **Full Step-by-Step Build & Cost Analysis:** [Read on Instructables] ([https://instructables.com](https://www.instructables.com/A-16-Year-Old-Makes-a-Vision-Sensor-Bionic-Hand-Un/))

---

## Key Highlights
* **Zero Expensive Sensors:** Uses real-time hand landmark tracking via a standard webcam (OpenCV / MediaPipe) to mirror human finger movements onto a robotic hand.
* **Frugal Engineering:** Built entirely on a student budget under $28 using accessible microcontrollers and servo actuators.
* **Iterative Engineering:** Refined through **5 hardware and software iterations** over 3 months to improve finger response time, mechanical cable tension, and tracking stability.

---

## Repository Contents
* `hndtrk.py` — Python script for real-time webcam hand tracking and finger-angle calculation.
* `handtrackfinalardide.ino` — Arduino firmware for receiving serial finger data and actuating the servo motors.
* - `Bionic Hand V1 Dhruv Dandawate_20260325_110058_0000.pdf` — Complete project documentation including circuit schematics and Bill of Materials (BOM) cost analysis (< $28).
- `requirements.txt` — Python dependencies required to run the vision tracking script.


---

## Future Roadmap (Version 2)
* Upgrade mechanical structure using 3D-printed components for smoother joint articulation.
* Add closed-loop tactile/force feedback for delicate object grasping.
* Simulate kinematics and control policies in **ROS 2 / MuJoCo**.

## Build Journey & Mechanical Tutorials
* 🎥 **Full Engineering Journey & Prototype Test:** [Watch on YouTube](https://youtu.be/4uMe0hjH7_U?si=O7glBepOlAU7yxte) *(Shows the full build process and real-world test; software tracking runs smoothly while mechanical precision is limited by foamboard friction—to be upgraded in v2).*
* 🛠️ **DIY Foamboard Pulleys Tutorial:** [Watch on YouTube](https://youtu.be/sVGXt8bxHdw?si=t8r79mJDGlAma9_I)
* 🦾 **DIY Foamboard Fingers Tutorial:** [Watch on YouTube](https://youtu.be/BzAy1YMw-i8?si=IrUCDz43EznG0mUi)




