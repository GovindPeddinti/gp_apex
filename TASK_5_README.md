# Task 5 — Finalization, Deployment, and Presentation

> **ApexPlanet Software Pvt. Ltd. | Android App Development Internship**
> **Timeline:** Days 37–45 (9 Days)

---

## 📋 Description

This is the final task of your 45-day internship. You will polish the complete application, write professional documentation, prepare the app for deployment on the Google Play Store, and present your work to your mentors and team. This phase is about delivering a production-ready product and communicating your journey effectively.

---

## 🎯 Objectives

- Finalize all UI/UX and ensure every feature works as expected
- Write comprehensive project documentation (README, user guide)
- Prepare and submit the app to the Google Play Store
- Set up a CI/CD pipeline (optional but recommended)
- Deliver a final presentation summarizing your project, learnings, and challenges

---

## 📅 Day-by-Day Breakdown

### Days 37–39: Final Touches and Documentation

**UI/UX Polish**
- Review every screen against your original mockups
- Fix any layout inconsistencies, edge cases, or visual bugs
- Ensure smooth navigation and transitions between screens
- Verify the app works on different Android versions (API 21+)

**Documentation**
- Update your repository `README.md` with:
  - Project overview and features
  - Setup and installation instructions
  - Screenshots or a demo GIF
  - Tech stack and architecture
- Write a **User Guide** (Markdown or PDF) covering:
  - How to install and launch the app
  - How to use each feature with screenshots
- Add code comments and KDoc/Javadoc where needed

### Days 40–42: Deployment Preparation

**Google Play Store Submission**
1. Create a **Google Play Developer** account at [play.google.com/console](https://play.google.com/console) (one-time $25 fee)
2. Generate a signed release APK or AAB:
   - In Android Studio: **Build → Generate Signed Bundle/APK**
   - Create a keystore file (store it safely — you'll need it for future updates)
3. Prepare store listing assets:
   - App icon (512×512 px PNG)
   - Feature graphic (1024×500 px)
   - At least 2 screenshots per screen type
   - Short description (80 chars) and full description
4. Set content rating and target audience
5. Submit for review

**CI/CD (Optional)**
- Set up **GitHub Actions** to automatically build and test your app on each push:
  ```yaml
  # .github/workflows/android.yml
  name: Android CI
  on: [push]
  jobs:
    build:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v3
        - uses: actions/setup-java@v3
          with:
            java-version: '17'
        - run: ./gradlew build
        - run: ./gradlew test
  ```

### Days 43–45: Presentation and Submission

**Prepare Your Presentation**
- Create a slide deck (PowerPoint, Google Slides, or Canva) covering:
  1. Project introduction — what problem does the app solve?
  2. Feature walkthrough with screenshots or a live demo
  3. Architecture overview (MVVM, API integration, etc.)
  4. Challenges faced and how you solved them
  5. Key learnings from the 45-day program
  6. Future improvements you would make

**Present**
- Walk your mentors and team through the presentation and a live demo of the app
- Be prepared to answer questions about your implementation choices

**Final Submission**
- Record a screen recording demo of the full app
- Upload the video to LinkedIn under your **Featured** section
- Ensure your GitHub repository is clean, public, and fully documented
- Submit both links through the ApexPlanet Internship Portal

---

## ✅ Prerequisites

- **Tasks 1–4 completed** — fully functional app with UI, backend, advanced features, and tests
- A Google Play Developer account (if submitting to the Play Store)
- A keystore file for signing the release build
- Presentation software (Google Slides, PowerPoint, or Canva)
- Screen recording software (OBS Studio, or built-in tools on Windows/macOS)

---

## 📁 Final Repository Structure

Your GitHub repository should be organized as follows:
```
apexplanet-android-internship/
├── app/
│   ├── src/
│   │   ├── main/
│   │   └── test/
│   └── build.gradle
├── .github/
│   └── workflows/
│       └── android.yml        # CI/CD pipeline (optional)
├── docs/
│   └── user-guide.md          # User guide
├── screenshots/               # App screenshots
├── README.md                  # Main project README
└── build.gradle
```

---

## 📦 Deliverables

| Deliverable | Description |
|---|---|
| **GitHub Repository** | Final app code, full documentation, test files, CI/CD config, and Play Store deployment links |
| **LinkedIn Post** | Detailed post summarizing your 45-day internship journey, key learnings, project features, and a link to your GitHub/Play Store |

---

## 🔗 Useful References

- [Publish Your App — Google Play Console Help](https://support.google.com/googleplay/android-developer/answer/9859152)
- [Sign Your App — Android Studio](https://developer.android.com/studio/publish/app-signing)
- [GitHub Actions for Android](https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-android)
- [Writing a Good README](https://www.makeareadme.com/)
- [OBS Studio (Free Screen Recorder)](https://obsproject.com)
- [Canva Presentation Templates](https://www.canva.com/presentations/)

---

## 📤 Final Submission Steps

1. Record a demo screen recording of your complete app
2. Upload the recording to your **LinkedIn profile → Featured section**; copy the post link
3. Ensure your GitHub repository is public with a complete README
4. Log in at [apexplanet.in](https://www.apexplanet.in)
5. Go to **Manage Task** → verify with your offer letter ID and email
6. Click **Task 5**, fill in all details, paste your **LinkedIn post link** and **GitHub repository link**
7. Hit **Submit** — congratulations on completing the internship! 🎉

---

*ApexPlanet Software Pvt. Ltd. | contact: info@apexplanet.in | +91 9905879870*
