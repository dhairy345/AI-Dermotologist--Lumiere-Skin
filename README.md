# Lumière Skin AI ✨

An advanced AI-powered virtual dermatologist that analyzes your skin health and provides personalized, healing-focused skincare routines. Lumière uses Gemini's multimodal capabilities to scan your skin, identify concerns, and offer clinically backed advice.

## 🚀 Features

- **Skin Scanning**: Upload or capture a photo for an instant, deep-dive clinical report.
- **Dr. Lumière Chat**: A specialized AI dermatologist available 24/7 to answer your skincare questions.
- **Skin Journey**: Track your progress over time with historical scan analysis.
- **Healing Visualization**: See a realistic "healed" version of your skin to stay motivated.
- **Smart Shelf**: Scan your existing products to check for compatibility and potential irritation.
- **Environmental Monitoring**: Real-time skin advice based on your local UV index and humidity.

## 🛠️ Setup Instructions

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- [npm](https://www.npmjs.com/)
- A [Google AI Studio](https://aistudio.google.com/) account for a Gemini API Key.
- A [Firebase](https://console.firebase.google.com/) project.

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/lumiere-skin-ai.git
cd lumiere-skin-ai
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory and add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

### 4. Setup Firebase

Lumière uses Firebase for Authentication and Firestore for saving your skin journey.

1. Create a new project in the [Firebase Console](https://console.firebase.google.com/).
2. Enable **Firestore Database** and **Firebase Authentication** (Google Provider).
3. Create a Web App in your Firebase project and copy the configuration.
4. Replace the contents of `firebase-applet-config.json` with your real Firebase config:

```json
{
  "apiKey": "...",
  "authDomain": "...",
  "projectId": "...",
  "storageBucket": "...",
  "messagingSenderId": "...",
  "appId": "..."
}
```

### 5. Start Development Server

```bash
npm run dev
```

Visit `http://localhost:3000` to see your app in action.

## 🔑 How to Get a Gemini API Key

1. Go to [Google AI Studio](https://aistudio.google.com/).
2. Click on **"Get API key"** in the sidebar.
3. Create a new API key in a new or existing project.
4. Copy the key and paste it into your `.env` file (or your Vercel/deployment environment variables).

## 🌍 Deployment (Vercel)

1. Push your code to GitHub.
2. Link your repository to a new project on [Vercel](https://vercel.com).
3. Add `GEMINI_API_KEY` to the **Environment Variables** section in the Vercel project settings.
4. Deploy!

## 🧪 Tech Stack

- **React 18** + **Vite**
- **Tailwind CSS** (Styling)
- **Framer Motion** (Animations)
- **Firebase** (Auth & Database)
- **Google Gemini API** (Multimodal AI analysis)
- **Lucide React** (Icons)

---

*Disclaimer: This app is powered by AI and should be used for informational purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment.*
