# Blindless Bracelet: An RFID-Based Navigation System 🦯
**A wearable solution for self-independence and enhanced mobility for the visually impaired.**

---

### 1. Project Overview
In Egypt, approximately 1 million people are blind and 3 million are visually impaired. Current Electronic Travel Aids (ETAs) are often too expensive. This project utilizes **RFID technology** and **Arduino Nano** to create a low-cost, high-precision navigation system that provides real-time auditory feedback to the user.

### 2. How it Works (System Architecture)
The system follows a specific procedural logic:
1. **RFID Tags:** Placed on buildings/landmarks with unique codes.
2. **RFID Reader (RC522):** Integrated into a leather bracelet to scan tags.
3. **Arduino Nano:** Processes the tag signal.
4. **DF Player & SD Card:** Retrieves specific voice notes associated with the tag (e.g., "Hospital 5 meters away").
5. **Audio Output:** Auditory guidance delivered via earphones.

### 3. Technical Specifications & Materials
- **Microcontroller:** Arduino Nano
- **Sensors:** RFID RC522 Reader + RFID Tags
- **Audio:** DF Player Mini + 8GB SD Card
- **Power:** 9V Panasonic Battery (Calculated lifespan: ~27.7 hours)
- **Casing:** Ergonomic leather bracelet (10x25 cm)

### 4. Performance & Analysis
Based on 3 stages of testing:
- **Accuracy Rates:** 95% in Localization, 93% in Obstacle Detection, and 96% in Multilingual support.
- **Read Speed:** Analyzed using a constant function $f(x) = 1$ if $x \le 1ms$, ensuring real-time identification.
- **Mathematical Validation:** Applied Binomial distribution $P(x) = C(n, x) \cdot p^x \cdot q^{(n-x)}$ to calculate sensor efficiency at various inclinations.

### 5. Future Recommendations
- Integration of **AI and Machine Learning** for dynamic environment response.
- Replacing wired earphones with **Bluetooth/AirPods** for a more streamlined user experience.

### 6. The Team
- Nada Wagdy Abdalaziz
- Mariem Khaled Mohamed
- Manar Amer Eid
*(Qena STEM School - 2024)*
