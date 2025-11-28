# Travel Recommendation App

A comprehensive React Native travel recommendation app that provides personalized travel suggestions using AI-powered recommendations.

## Features

- Multi-step onboarding with beautiful imagery
- Comprehensive input form for travel preferences
- AI-powered recommendations using Google Gemini API
- Interactive budget slider with real-time updates
- Save favorites and share functionality
- Currency conversion support
- Smooth animations and modern UI design

## Setup Instructions (macOS)

### Prerequisites

1. **Node.js** (v16 or later)
   ```bash
   # Install using Homebrew
   brew install node
   ```

2. **Expo CLI**
   ```bash
   npm install -g @expo/cli
   ```

3. **iOS Development** (optional)
   - Install Xcode from the Mac App Store
   - Install Xcode Command Line Tools:
     ```bash
     xcode-select --install
     ```

4. **Android Development** (optional)
   - Install Android Studio
   - Set up Android SDK and emulator

### Installation

1. **Clone and install dependencies**
   ```bash
   git clone <repository-url>
   cd travel-recommendation-app
   npm install
   ```

2. **Environment Configuration**
   ```bash
   # Copy the example environment file
   cp .env.example .env
   
   # Edit .env and add your API keys
   # Get your Gemini API key from: https://makersuite.google.com/app/apikey
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Run on device/simulator**
   - **iOS**: Press `i` in the terminal or scan QR code with Expo Go app
   - **Android**: Press `a` in the terminal or scan QR code with Expo Go app
   - **Web**: Press `w` in the terminal

### API Keys Required

- **Google Gemini API Key**: Required for AI-powered travel recommendations
  - Get it from: https://makersuite.google.com/app/apikey
  - Add to `.env` file as `GEMINI_API_KEY=your_key_here`

### Development Tools

- **VS Code Extensions** (recommended):
  - React Native Tools
  - ES7+ React/Redux/React-Native snippets
  - Prettier - Code formatter
  - Auto Rename Tag

## Project Structure

```
src/
├── screens/          # Screen components
├── components/       # Reusable UI components
├── services/         # API and storage services
├── constants/        # Colors, typography, categories
└── config/          # Environment configuration
```

## Tech Stack

- React Native with Expo
- React Navigation for navigation
- React Native Reanimated for animations
- Google Gemini AI for recommendations
- AsyncStorage for local data persistence
- Axios for API calls

## Development Status

This project is currently in development. See the implementation plan in `.kiro/specs/travel-recommendation-app/tasks.md` for current progress and upcoming features.# TravelApp
