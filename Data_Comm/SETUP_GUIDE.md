# Data Communication Assignment - Setup Guide

## 📋 How to Customize Your Web Page

Your web page has been created! Now follow these steps to add your actual links:

### 1. **Profile Picture** 📸
- Place your profile photo in the same folder as `index.html`
- Name it `profile.jpg`
- It will automatically display in the hero section

### 2. **YouTube Video Link** 🎥
- Find a relevant Data Communication tutorial on YouTube
- In `index.html`, find this line (around line 230):
  ```html
  <iframe src="https://www.youtube.com/embed/PLACEHOLDER"
  ```
- Replace `PLACEHOLDER` with the YouTube video ID
- **How to get the video ID:**
  - Go to YouTube video
  - Copy the URL like: `https://www.youtube.com/watch?v=dQw4w9WgXcQ`
  - The video ID is: `dQw4w9WgXcQ` (the part after `v=`)
  - Replace PLACEHOLDER with `dQw4w9WgXcQ`

### 3. **Turnitin Assignment Link** 📄
- Submit your assignment to Turnitin through your school portal
- Copy the Turnitin link
- In `index.html`, find the "Assignment (Turnitin)" card
- Replace the `href="#"` with your actual Turnitin link
- Change `target="_blank"` to open in new tab

### 4. **GitHub Repository Link** 🔗
- After pushing this code to GitHub (see steps below), copy your repo link
- Replace the GitHub link in the "GitHub Repository" card
- Format: `https://github.com/YOUR-USERNAME/Data-Communication-assignment`

### 5. **Course Materials Link** 📚
- Add any relevant course materials or resources
- Update the third link card with appropriate URL

---

## 🚀 How to Push to GitHub

### Step 1: Create a GitHub Repository
1. Go to [GitHub.com](https://github.com)
2. Sign in to your account
3. Click the **"+"** icon → **"New repository"**
4. Name it: `Data-Communication-assignment`
5. Add description: "Data Communication assignment portfolio"
6. Click **"Create repository"**
7. Copy the repository URL (you'll need it next)

### Step 2: Initialize Git in Your Folder
1. Open PowerShell/Command Prompt
2. Navigate to your folder:
   ```powershell
   cd "C:\Users\BabyFace\Desktop\Data_Comm"
   ```
3. Initialize Git:
   ```powershell
   git init
   git config user.name "Your Name"
   git config user.email "your.email@example.com"
   ```

### Step 3: Add Files and Commit
```powershell
git add .
git commit -m "Initial commit: Data Communication assignment portfolio"
```

### Step 4: Push to GitHub
```powershell
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/Data-Communication-assignment.git
git push -u origin main
```
(Replace the URL with your actual repository URL)

### Step 5: Copy Your GitHub Link
After pushing, your repository will be at:
```
https://github.com/YOUR-USERNAME/Data-Communication-assignment
```

---

## 📝 Navigation Structure

Your page has **5 sections** (as required):
1. **About** - Hero section with your name and ID
2. **Learning** - What you've learned (5 learning areas)
3. **Telegraph** - Historical telegraph with SVG diagram
4. **Video** - Embedded YouTube video
5. **Resources** - Links section (Assignment, GitHub, Course Materials)
6. **Inspiration** - Your inspiration quote and key takeaways

**Plus 3+ Navigation Menus:**
- About
- Learning
- Telegraph
- Resources
- Inspiration

---

## 🎯 Requirements Checklist

- ✅ Name: Porjah Francis Adotey
- ✅ ID: PUITT/2210109
- ✅ Short bio with image
- ✅ 3+ Menus (5 in navbar)
- ✅ 3+ Links (3 in resources section + more possible)
- ✅ 5 Sections (About, Learning, Telegraph, Video, Resources, Inspiration)
- ✅ Inspiration section (with your quote)
- ✅ Telegraph diagram (SVG included)
- ✅ YouTube video embed (update with actual video)
- ✅ Internal navigation links (navbar links to sections)
- ✅ Turnitin resource link (update with your link)
- ✅ Ready for GitHub push

---

## 📱 Features

- ✨ Responsive design (works on mobile, tablet, desktop)
- 🎨 Beautiful gradient design
- 📍 Smooth scrolling navigation
- 🔗 Links open in new tabs
- ⚡ Fast loading
- 🎓 Professional appearance

---

## 📞 Support Links

- **One Million Coders**: Sign up at [onemilyoncoders.com](https://www.onemillioncoders.com)
- **GitHub Help**: [docs.github.com](https://docs.github.com)
- **YouTube Embed Help**: [YouTube Embedded Player API](https://developers.google.com/youtube/iframe_api_reference)

---

**Deadline: 22nd May, 2026 6:00 AM**
