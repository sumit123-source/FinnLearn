# Finley - Ocean Tutor

Voice-first AI tutor for Indian children aged 3-8.
Finley the dolphin teaches phonics, numeracy, literacy, and
general awareness through voice interaction, with Hinglish support.

## Quick start

```bash
npm install
npx expo start
```

## Setup

1. Replace API keys in `src/screens/LessonScreen.js` (lines 44-47)
2. Replace API keys in `src/services/voiceService.js` (search YOUR_)
3. Run `npx expo start`

## Architecture

```
App.js
  |-- Splash (3s auto-navigate)
  |     |-- checks AsyncStorage 'finley_profile'
  |     |-- has profile? -> Levels
  |     |-- no profile?  -> Login
  |
  |-- Login (child profile creation)
  |     |-- name, age, class, gender
  |     |-- saves to AsyncStorage
  |     |-- navigates to Levels
  |
  |-- Levels (level selection map)
  |     |-- 4 gradient cards
  |     |-- locked/unlocked based on progress
  |     |-- shake animation on locked tap
  |     |-- navigates to Lesson
  |
  |-- Lesson (voice interaction)
        |-- typewriter speech bubble
        |-- flashcard with spring animation
        |-- EN/HI language toggle
        |-- mic button (record/stop/processing)
        |-- Whisper STT -> Claude -> ElevenLabs TTS
        |-- progress saved to AsyncStorage
```

## File structure

```
FinnApp/
  App.js                          # Stack navigator + fonts
  src/
    screens/
      SplashScreen.js             # Floating logo + loading dots
      LoginScreen.js              # Profile form + speech bubble
      LevelsScreen.js             # 4 level cards + lock logic
      LessonScreen.js             # Voice loop + flashcards
    components/
      FinleyDolphin.js            # SVG dolphin (4 moods)
      OceanBackground.js          # Gradient + light rays + bubbles
      BubbleEffect.js             # Rising bubble animation
    services/
      voiceService.js             # Whisper + Claude + ElevenLabs
      storage.js                  # AsyncStorage helpers
    constants/
      colors.js                   # Ocean color palette
      levels.js                   # Level definitions + content
```

## Voice pipeline

```
Child taps MIC -> expo-av records audio
  -> Whisper transcribes (transcribeAudio)
  -> Claude generates response (getFinleyResponse)
     - supports Hinglish mode
  -> ElevenLabs speaks response (textToSpeech)
  -> correct? -> update progress -> next item
  -> retry? -> re-prompt same item
```

## Tech stack

- React Native (Expo SDK 52)
- react-native-svg (hand-drawn dolphin)
- react-native-reanimated (animations)
- OpenAI Whisper (speech-to-text)
- Claude Haiku (AI tutor brain)
- ElevenLabs (text-to-speech)
- AsyncStorage (local persistence)
- Nunito font (child-friendly typography)
