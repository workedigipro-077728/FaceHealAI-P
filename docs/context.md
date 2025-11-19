
# FaceHeal AI — App Context & User Flow Documentation

## Overview
FaceHeal AI is an AI-powered mobile application that analyzes facial health using advanced computer vision and generative AI. The app provides skin assessments, personalized recommendations, and long-term progress tracking. This document outlines the complete user flow across all major screens, covering onboarding, scanning, analysis, personalization, and subscription features.

---

## User Flow

### **1. Welcome Screen (Face Health Splash Logo)**
- Initial splash screen displaying the app logo and branding.
- Smooth transition into onboarding.
- Optional animation or tagline.

---

### **2. Profile Setup — Name**
- User enters their name.
- Basic validation.
- Information used for personalization across the app.

---

### **3. Profile Setup — Age**
- User inputs or selects their age.
- Used to refine AI analysis and age-related skin scoring.

---

### **4. Profile Setup — Height**
- User enters their height (cm or ft).
- Supports personalization and future fitness/health insights.

---

### **5. Profile Setup — Weight**
- User enters body weight (kg or lbs).
- Helps generate more personalized recommendations.

---

### **6. Profile Setup — Gender**
- User chooses: Male / Female / Other.
- Used for facial structure prediction and skincare accuracy.

---

### **7. User Authentication**
- Email/Password login
- Sign Up screen
- Forgot Password recovery
- Optional:
  - Google Sign-In
  - Apple Sign-In (iOS)
- Handles secure user identity and account syncing with backend.

---

### **8. Face Scan Capture**
- Camera access with face alignment guide.
- ML Kit face detection to ensure proper lighting & positioning.
- Option to retake or choose from gallery.
- Preprocessing before sending image to AI model.

---

### **9. Face Scan Analyzing**
- Real-time loading/processing UI.
- Status indicators (detecting face, assessing skin, evaluating symmetry, etc).
- Gemini API + ML Kit at work behind the scenes.

---

### **10. Detailed Analysis Results**
- Full breakdown of skin and facial health metrics:
  - Acne
  - Wrinkles
  - Dark spots
  - Pores
  - Texture
  - Redness
  - Hydration
  - Symmetry scoring
  - Age estimation
  - Skin type detection
- Visual indicators and highlighted concern areas.

---

### **11. Personalized Recommendations**
- Morning and night skincare routines.
- Lifestyle improvements (sleep, diet, hydration).
- Facial exercises with animation/video.
- Product suggestions (optional).
- Prioritized action steps.

---

### **12. Progress & History**
- Scrollable history of previous scans.
- Before/after comparison.
- Improvement graphs (score trends).
- Image gallery with overlays.
- Exportable PDF reports.

---

### **13. Home Screen (Dashboard)**
- Overview of the user's latest results.
- Quick Scan button.
- Daily tips widget.
- Quick-access cards: History, Profile, Subscription.
- Progress summary chart.

---

### **14. Subscription & Monetization**
- Free Tier:
  - Limited number of scans
- Premium Tier:
  - Unlimited scans
  - Deep analysis
  - Ad-free experience
- In-app purchases (IAP)
- Referral bonuses for free premium scans.

---

### **15. App Settings**
- Notifications
- Theme (light/dark)
- Language
- Privacy control
- Logout
- App version info

---

### **16. User Profile**
- Displays:
  - Name
  - Age
  - Height
  - Weight
  - Gender
  - Profile photo
  - Subscription status
- Edit profile functionality.

---

### **17. Help & Support**
- FAQs
- Troubleshooting guide
- Contact support option
- Simple, clear information layout.

---

### **18. Referral System**
- User referral code.
- Share via social media/apps.
- Track number of referred users.
- Reward logic (free premium scans or discounts).

---

### **19. Privacy & Policy**
- Full privacy policy.
- Data usage and storage transparency.
- AI disclosure information.

---

### **20. Terms of Service**
- App terms and conditions.
- Subscription billing terms.
- User responsibilities.

---

### **21. About Us (FaceHeal AI App)**
- Background of the project.
- Mission and vision.
- Technology stack overview.
- Contact info or website.

---

## Summary
This user flow forms the full blueprint for the FaceHeal AI app. It covers onboarding, authentication, AI-driven scan analysis, personalized insights, subscription features, and essential informational sections. This flow ensures users have a seamless and intuitive experience while interacting with advanced facial health technology.

