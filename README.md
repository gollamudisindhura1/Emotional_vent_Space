# Emotional Vent Space – Project Documentation
## Overview
Emotional Vent Space is a lightweight, anonymous web app designed to give users a calm, private place to express their thoughts. Messages (called vents) are stored locally in the browser, ensuring privacy and avoiding any backend storage.
The interface includes a soothing sunrise theme for daytime and a starry-night theme for dark mode. Users can create, edit, and delete thoughts directly in the interface.

The app also supports Progressive Web App (PWA) installation, enabling offline access and a native-app feel.

# Key Features
## 🌅 Dual Themes (Light/Dark)

## Light Mode: Sunrise gradient background

## Dark Mode: Starry night sky with animated twinkling stars and a glowing moon

- Theme is saved in localStorage so it persists between visits
- Smooth animated transitions

# 📝 Anonymous Venting System

- Write thoughts up to 500 characters
- Edit any existing message
- Delete individual messages
- Clear all messages (Admin only)
- All data stored in browser localStorage (never leaves the device)

# 🔐 Admin Mode

- Hidden admin panel
- Unlocked using the keyboard shortcut:
          Ctrl + Shift + A
- Requires password (muhe2025)
- Allows clearing all thoughts at once

# 📱 PWA Support

- Custom manifest with icon
- App can be installed on mobile or desktop
- Prompts user to install upon first visit
- Works offline after installation

# 🎨 Smooth & Modern UI

- Animated card entry
- Floating moon and star effects
- Hover actions for edit/delete
- Responsive layout for mobile & desktop

# Future Enhancements (Optional Ideas)

- Mood tags (sad, stressed, happy, overwhelmed, etc.)
- Search bar to filter thoughts
- Background music (calm ambient)
- Data encryption before saving to localStorage
- Export/Import vents
- Switch to a backend (Firebase or Supabase) if you ever want user accounts
- Auto day/night theme based on real local time