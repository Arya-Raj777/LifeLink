# 🌍 LifeLink

LifeLink is a global donor–recipient platform designed to connect people in need of blood, organs, or tissues with verified donors worldwide. It combines trust, gamification, and accessibility to save lives across borders.

---

## 🚀 Features

- **Home Page**: Mission statement, quick donor search, global stats.
- **Donor Registry**: Sign‑up form with blood type, organ eligibility, location, availability.
- **Golden Donors**: Special donors who can donate multiple categories (blood, organs, tissues) as required.
- **Search & Match**: Filter donors by type, urgency, and distance.
- **Dono‑Meter Dashboard**: Personal profile showing points, badges, milestones.
- **Impact Stories**: Real stories of lives saved, motivating others.
- **Rewards & Recognition**: Certificates, badges, leaderboard.
- **Emergency Alerts**: Urgent requests visible instantly.
- **Education Hub**: Guides on safe donation, eligibility, myths vs. facts.
- **Community Forum**: Donors and recipients share experiences.
- **Privacy & Safety**: Clear policies to build trust.

### ✨ Extra Components
- **Geo‑Map of Donors**: Interactive map showing available donors worldwide.
- **Donation Scheduler**: Book appointments with hospitals directly.
- **AI Eligibility Checker**: Quick questionnaire to confirm if someone can donate.
- **Language Support**: Multilingual interface for global reach.
- **Mobile App Integration**: Push notifications for emergencies.

---

## 🧑‍💻 Tech Stack

- **Frontend**: React + Vite + TypeScript + TailwindCSS + shadcn/ui
- **Backend**: Node.js + Express
- **Database**: MongoDB / PostgreSQL
- **Authentication**: Basic just for demo authentication

---

## 🔑 Data Fields

Both **Donors** and **Golden Donors** provide:
- Full Name  
- Address  
- Blood Group  
- Age  
- Required/Offering (blood, organ, tissue)  
- Phone Number  
- Gmail  

---

## 🔐 Login System

- Login with Full Name, Gmail or Phone Number, and Password.    

---

## 📦 Setup Instructions

### Prerequisites
- [Node.js](https://nodejs.org/) version 20 or higher
- [NVM for Windows](https://github.com/coreybutler/nvm-windows) for managing Node versions
- Make sure that this folder of the website is in the :D drive and not in other drives

### Installation Steps

1. **Install NVM for Windows**:
   - Download and install `nvm-setup.exe` from [NVM for Windows releases](https://github.com/coreybutler/nvm-windows/releases).

2. **Verify NVM Installation**:
   - Open PowerShell in the project folder (shift + right-click in the folder).
   - Run:
     ```powershell
     nvm version
     ```
   - You should see `1.2.2` or similar.

3. **Install Node.js v20**:
   - In the same PowerShell window, run:
     ```powershell
     nvm install 20
     ```

4. **Use Node.js v20**:
   - Run:
     ```powershell
     nvm use 20.19.6
     ```

5. **Verify Node Installation**:
   - Run:
     ```powershell
     node -v
     ```
   - Should show `v20.19.6` 

6. **Clear Old Dependencies**:
   - Run:
     ```powershell
     Remove-Item -Recurse -Force node_modules
     Remove-Item package-lock.json
     ```

7. **Install Dependencies**:
   - Run:
     ```powershell
     npm install
     ```
   - Should show "added 387 packages" or similar.

8. **Install Missing Plugins**:
   - Run:
     ```powershell
     npm install @vitejs/plugin-react-swc --save-dev
     ```

9. **Start Development Server**:
   - Run:
     ```powershell
     npm run dev
     ```
   - Copy one of the provided links (not the localhost one) and paste into your browser at the link section (the one that is at the top not the main one).


   ### Installation :  https://github.com/Arya-Raj777/lifelink-connect


   ### ✨ Things to note

1. **This website is just for demo and is not ready to be published at any cost.**
2. **This website is no completely made by me, help of AI softwares like Microsoft Co-pilot, ChatGPT, Figma, and Replit were used**


## ❤ Credits

1. ****Website designing by Figma****
2. ****Codes that helped to run the project Microsoft Co-pilot.****
3. ****Backend of the website by Replit.****
4. ****Help in generating prompts by ChatGPT.****

## 🤝 Big thanks to all the tools and websites helped in development of this website.
