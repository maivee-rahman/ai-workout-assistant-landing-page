#  AI Gym Coach — Landing Page

A modern, responsive landing page for AI Gym Coach, an AI-powered workout assistant that uses computer vision and generative AI to provide real-time exercise tracking, posture analysis, and personalized voice feedback.

The landing page showcases the application's features, interactive screenshots, and a video demonstration while providing direct access to the live application.

##  Project Links

- **Live Application:** [AI Gym Coach](https://realtime-ai-workout-assistant.streamlit.app/)
- **Main Application Repository:** [Real-Time AI Workout Assistant](https://github.com/maivee-rahman/realtime-ai-workout-assistant)
- **Landing Page Website:** [AI Workout Assistant Frontend](https://ai-workout-assistant-landing-page.vercel.app/)

##  Features

- Modern dark-themed user interface
- Responsive layout for desktop and mobile devices
- Interactive screenshot gallery with enlarged previews
- Embedded workout demonstration video
- Smooth scrolling and CSS animations
- Direct access to the live AI application
- Integrated social and contact links

##  Application Preview

![AI Gym Coach Preview](C:\Users\maive\Desktop\ai-workout-landing-page\assets\workout1.webp)

### Workout Dashboard

![Workout Dashboard](C:\Users\maive\Desktop\ai-workout-landing-page\assets\dashboard.webp)

### Real-Time Pose Detection

![Pose Detection](C:\Users\maive\Desktop\ai-workout-landing-page\assets\workout2.webp)

### Workout History

![Workout History](C:\Users\maive\Desktop\ai-workout-landing-page\assets\workout_history.webp)

##  About AI Gym Coach

AI Gym Coach is a computer vision-based fitness application designed to help users perform exercises with better form and track their workout progress.

The main application supports:

- Real-time human pose detection
- Automatic repetition counting
- Exercise-specific posture analysis
- AI-generated coaching feedback
- Text-to-speech voice assistance
- Custom workout planning
- Workout history and progress tracking

### Supported Exercises

- Squats
- Push-ups
- Biceps Curls
- Shoulder Press
- Lunges

##  Technology Stack

### Landing Page

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure and media integration |
| CSS3 | Styling, animations and responsive design |
| JavaScript | Interactive elements and image previews |
| Google Fonts | Typography |
| Git & GitHub | Version control |

### Main Application

Python, Streamlit, MediaPipe, OpenCV, Groq API, gTTS, NumPy, Pandas and SQLite.

##  Project Structure

```text
ai-workout-assistant-landing-page/
├── LandingPage/
│   ├── assets/
│   │   ├── homepage.webp
│   │   ├── dashboard.webp
│   │   ├── starting_workout.webp
│   │   ├── workout1.webp
│   │   ├── workout2.webp
│   │   └── workout_history.webp
│   ├── fonts/
│   ├── videos/
│   │   └── workout_demo.mp4
│   ├── index.html
│   └── style.css
├── .gitignore
└── README.md
```

##  Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/maivee-rahman/ai-workout-assistant-landing-page.git
```

### 2. Navigate to the project directory

```bash
cd ai-workout-assistant-landing-page/LandingPage
```

### 3. Run the landing page

Open `index.html` directly in your browser or start a local HTTP server using Python.

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

No additional dependencies or API keys are required to run the landing page.

##  Deployment

The landing page can be deployed using any static hosting platform, including:

- Vercel
- Netlify
- GitHub Pages

When deploying with Vercel or Netlify, configure `LandingPage` as the root or publish directory.

The main AI application is hosted separately on Streamlit Community Cloud.

##  Project Purpose

This landing page was created to present the AI Gym Coach project through a dedicated web interface, allowing visitors to explore its functionality, view real-world demonstrations, and try the application directly.

The project combines frontend development with an applied AI and computer vision application.

##  Acknowledgements

This project was developed as part of my AI/ML learning journey, with guidance and mentorship from Apna College.

Special thanks to the mentors and developers whose resources and guidance contributed to this project.

##  Author

**Md Maivee Rahman**

- [LinkedIn](https://www.linkedin.com/in/md-maivee-rahman-58b6a4358/)
- [GitHub](https://github.com/maivee-rahman)
- [Email](mailto:mdmaiveerahman@gmail.com)

---

⭐ If you find this project interesting, consider giving it a star!