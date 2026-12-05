# NeuroVerse
# 👁️ NeuroVerse – AI-Powered Hands-Free Digital Navigation

### Look. Interact. Navigate. Experience a more accessible digital world.

NeuroVerse is an AI-assisted accessibility platform designed to enable hands-free digital interaction using eye tracking, facial gestures, and voice commands. It uses a standard webcam to detect facial landmarks, estimate gaze direction, recognise selected facial gestures, and support interaction with elements inside the web application.

The project aims to make digital navigation more inclusive for individuals who experience difficulties using traditional keyboards and mouse devices.

---

## 🌟 Project Overview

Traditional computer interfaces depend heavily on physical input devices such as keyboards and mice. This can create accessibility barriers for people with limited hand or finger mobility.

NeuroVerse explores an alternative approach by combining computer vision, eye tracking, facial gesture recognition, and voice interaction into a single web-based platform.

**Our Mission:** To explore affordable, intelligent, and accessible digital interaction through multimodal AI technologies.

## 🚀 Live Demo

Try the application:

[Open NeuroVerse Live Demo](https://eye-nav-eye-controlled-computer-acc.vercel.app/#/demo)

---

## 📸 Project Screenshots

### 1. NeuroVerse Dashboard
![NeuroVerse Dashboard](Dashboard.png)

### 2. Eye Tracking Calibration
![Calibration Interface](calibration.png)

### 3. Live Interaction Demo
![Live Demo](Live%20demo.png)

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 👁️ Eye Tracking | Detects facial and eye landmarks using MediaPipe |
| 🎯 Gaze Calibration | Nine-point calibration for personalised gaze mapping |
| 🖱️ Gaze Cursor | Controls an on-screen cursor using estimated gaze |
| ⏱️ Dwell-to-Click | Activates supported elements after looking at them for a configured duration |
| 😉 Blink-to-Click | Uses a deliberate long blink to trigger a click |
| 👀 Wink Detection | Left wink for click and right wink for right-click |
| 👄 Mouth Gesture | Opening the mouth triggers downward scrolling |
| 🤨 Eyebrow Gesture | Raising eyebrows triggers upward scrolling |
| 🎙️ Voice Commands | Supports voice-based navigation and interaction commands |
| 📊 Live Dashboard | Displays tracking status, sensor health, uncertainty, and event logs |
| ♿ Accessibility Settings | High contrast, large text, and reduced motion options |
| ⚙️ Personalisation | Adjustable cursor sensitivity, responsiveness, and gesture thresholds |

## 🧠 Multimodal Interaction

NeuroVerse explores multiple interaction modalities:

- **Eye modality:** Gaze estimation, blinking, and winking.
- **Facial modality:** Mouth opening and eyebrow movements.
- **Voice modality:** Speech-based navigation and interaction commands.

Combining these interaction methods provides alternative ways to interact with the application.

## 🛠️ Technology Stack

### Frontend
- React 18
- JavaScript (ES6+)
- HTML5
- CSS3
- Tailwind CSS

### Artificial Intelligence & Computer Vision
- MediaPipe Tasks Vision
- Face Landmarker
- Facial landmark detection
- Gaze estimation
- Facial gesture recognition

### Libraries and Tools
- Vite
- Framer Motion
- Lucide React
- Web Speech API
- Browser MediaDevices API
- Local Storage

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User Interaction] --> B[Webcam and Microphone]
    B --> C[Input Processing]
    C --> D[MediaPipe Face Landmarker]
    D --> E[Facial Landmark Extraction]
    E --> F[Eye and Gaze Estimation]
    E --> G[Facial Gesture Recognition]
    B --> H[Voice Recognition]
    F --> I[Interaction Controller]
    G --> I
    H --> I
    I --> J[Cursor and Navigation]
    J --> K[NeuroVerse Dashboard]
```

## ⚙️ How NeuroVerse Works

**Step 1 – Camera Access**

The application requests permission to access the user's webcam.

**Step 2 – Facial Landmark Detection**

MediaPipe Face Landmarker analyses video frames and identifies facial landmarks and facial blendshape information.

**Step 3 – Eye Tracking**

The application extracts eye-related features and estimates gaze position.

**Step 4 – Calibration**

The user follows nine calibration points to personalise gaze-to-screen mapping.

**Step 5 – Gesture Recognition**

The system evaluates eye and facial movements to identify supported gestures.

**Step 6 – Voice Interaction**

The browser's speech recognition functionality processes supported voice commands.

**Step 7 – Digital Interaction**

The application translates recognised inputs into cursor movements, clicks, scrolling, and navigation actions.

## 🎮 Supported Interaction Commands

| Input | Action |
|---|---|
| Look at an element | Move the gaze cursor |
| Long blink | Click |
| Left wink | Click |
| Right wink | Right-click |
| Open mouth | Scroll down |
| Raise eyebrows | Scroll up |
| Voice command | Perform supported navigation or interaction action |

## 📂 Project Structure

```text
NeuroVerse/
│
├── src/
│   ├── components/
│   │   ├── Nav.jsx
│   │   └── ui.jsx
│   │
│   ├── context/
│   │   └── Tracker.jsx
│   │
│   ├── lib/
│   │   └── gaze.js
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Demo.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Calibration.jsx
│   │   ├── Features.jsx
│   │   └── About.jsx
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── Dashboard.png
├── calibration.png
├── Live demo.png
├── index.html
├── package.json
├── package-lock.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
├── README.md
└── .gitignore
```

## 💻 Installation and Setup

### Prerequisites

Install the following:

- Node.js 18 or later
- npm
- Visual Studio Code
- Google Chrome or Microsoft Edge
- Webcam and microphone

### Step 1 – Clone the Repository

```bash
git clone https://github.com/nandini78688/NeuroVerse.git
```

### Step 2 – Navigate to the Project

```bash
cd NeuroVerse
```

### Step 3 – Install Dependencies

```bash
npm install
```

### Step 4 – Start the Development Server

```bash
npm run dev
```

### Step 5 – Open the Application

Open the local URL displayed in your terminal. Usually:

```text
http://localhost:5173
```

### Build for Production

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

## 🔐 Privacy and Security

- Webcam access requires explicit browser permission.
- Video processing is performed within the browser application.
- The application does not upload webcam video frames to its own backend.
- The facial landmark model is loaded from an external model host.
- Browser speech recognition may use a cloud service depending on the browser implementation.
- Users should review browser permissions before enabling camera and microphone access.

## ⚠️ Current Limitations

- Tracking accuracy depends on lighting, camera quality, facial position, and calibration.
- Voice recognition availability depends on browser support.
- Gesture recognition may vary between users.
- The application controls interactions within its web interface; it does not provide unrestricted operating-system-level mouse or keyboard control.
- NeuroVerse is an experimental accessibility prototype, not a certified assistive technology device.

## 🔮 Future Enhancements

- [ ] Improve gaze estimation accuracy.
- [ ] Expand facial gesture recognition.
- [ ] Improve voice command recognition.
- [ ] Add more hand gesture interaction capabilities.
- [ ] Improve sensor failure detection and recovery.
- [ ] Enhance multimodal sensor fusion.
- [ ] Improve uncertainty estimation and visualisation.
- [ ] Expand browser compatibility.
- [ ] Conduct accessibility usability testing.
- [ ] Explore system-wide computer interaction through a native companion application.

## 👩‍💻 Author

**Nandini Rayianaboina**

AI Developer | Artificial Intelligence & Machine Learning

- GitHub: [@nandini78688](https://github.com/nandini78688)
- LinkedIn: [Nandini Rayianaboina](https://linkedin.com/in/nandini-rayianaboina)

## 🤝 Contributions

Suggestions, bug reports, and accessibility-focused feedback are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a pull request.

## 📄 License

No open-source licence has currently been specified. All rights are reserved by the author unless a licence is added to this repository.

---

<p align="center">
  <b>👁️ NeuroVerse – Look. Interact. Access.</b>
  <br/>
  Building a more inclusive digital future through AI.
</p>
