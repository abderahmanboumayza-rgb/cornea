# Cornea — Take Control of Your YouTube Experience

## About the Project

Cornea is a personal learning and content organization platform designed to help you take control of your YouTube experience.

Instead of getting lost in endless recommendations and algorithm-driven distractions, Cornea gives you a structured space to organize your interests, discover content through focused searches, manage your learning resources, and stay committed to your goals.

The idea is simple: **You choose what to watch, what to learn, and what to focus on — not the algorithm.**

## Key Features

### 📁 Content Organization
Organize your favorite YouTube channels into custom categories and collections. Keep your content structured and easy to access.

### 🔎 Advanced Search
Explore YouTube content through focused search with filters for:
- Video duration.
- Upload date.
- Language.
- Captions and subtitles.
- Content type, including videos, channels, and playlists.

### 📚 Watch Later
Save videos into personalized lists and organize them by topic or interest instead of leaving them buried in your watch history.

### 🎓 Lesson Creation
Create your own lessons, organize them into folders and playlists, and track your learning progress. Build a personal educational library tailored to your needs.

### 🎯 Goals & Focus
Set personal goals, monitor your activity, track your progress, and become more intentional about how you spend your time on YouTube.

### 📊 Activity Tracking
Keep track of your watch history, search history, and time statistics to better understand and manage your viewing habits.

---

## ⚙️ YouTube API Requirements

**Important:** Cornea relies on the YouTube Data API v3 to retrieve YouTube content and information.

To use the platform, you must provide your own YouTube API key. A step-by-step guide explaining how to create, configure, restrict, and add your API key is already included inside the website.

The API key is stored locally in your browser and is used to communicate with Google's YouTube API services.

## ⚠️ Important: Data Storage & Backup

**Cornea does not have a backend server or cloud database.**

All your personal data, including subscriptions, saved lists, lessons, progress, history, goals, statistics, settings, and API key, is stored locally in your browser on your device.

This means:

- Clearing your browser data or website storage will permanently delete your Cornea data.
- Switching to another browser or device will not automatically transfer your data.
- There is no online account or cloud synchronization.

**Please export a backup regularly from the Settings section to protect your data.** You can use the available export and import options to restore your information when needed.

## ⚠️ YouTube API Usage Limits

Cornea operates within the usage quotas and restrictions imposed by the YouTube Data API.

API requests consume quota allocated to your Google Cloud project. Therefore, the availability and frequency of certain features depend on your API quota.

When your allocated quota is exhausted, some features may temporarily stop working until the quota becomes available again or its limits are adjusted through Google.

These limits are imposed by YouTube and Google, not by Cornea.

---

## 🔐 Privacy & Data Ownership

Your data stays on your device rather than being stored on a Cornea server.

However, requests made through the YouTube API are sent to Google and YouTube, and the embedded YouTube player may collect data according to Google's privacy policies.

By using Cornea, you agree to comply with the applicable YouTube Terms of Service and YouTube API Services Terms of Service.
