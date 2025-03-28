# Pixel Plunger Wiki

## 📌 Introduction

Welcome to the **Pixel Plunger Wiki**! 🎉  
Pixel Plunger is a **rendering automation tool** designed to simplify and optimize your Blender workflow, especially for long-duration animations.

* ⏰It allows you to schedule render start and stop times
* 🔁Runs the render repeatedly every day until it’s complete
* 🚀The entire process runs in the background without the need to open Blender manually.
* 🛑Stops the app and cleans up schedules after rendering.

 This guide will help you install, set up, and use the application efficiently.

---

## 🛠 Installation Guide

### Step 1: Download the Installer  
- Go to the [GitHub Releases](https://github.com/YOUR-USERNAME/YOUR-REPO/releases) page.
- Download the latest `setup.exe` file.

### Step 2: Run the Installer  
- Open the `setup.exe` file.
- Follow the installation prompts.

### Step 3: Getting Past the Windows Warning  
When installing, Windows might show a **SmartScreen warning** about an unknown publisher. This happens because the installer needs a certificate that requires a purchase.

🔹 **To proceed:**  
- Click **"More info"**  
- Click **"Run anyway"**  

---

## 🚀 How to Use

### 1️⃣ Launch the Application  
- Open **Pixel Plunger** after installation.
- On the first launch, you'll need to set the **Blender executable path**.

### 2️⃣ Set Up Blender Executable Path  
- The app will prompt you to provide the **Blender executable path** (where Blender is installed).  
- **Default location:** `C:\Program Files\Blender Foundation\Blender`

![Screenshot (38)](https://github.com/user-attachments/assets/bef11ad2-0efb-4612-8a28-15ed50f3ee7a)
⚠ **Important:**  
- Select **blender.exe**, *not* blender-launcher.exe.  
- The path must end with **blender.exe**.

Once the path is set, you’re ready to go! 🎉

![Screenshot (39)](https://github.com/user-attachments/assets/859e11db-d2b3-44d7-9299-d2b8647ab014)
---

## 🎬 Choose Render Mode

Pixel Plunger offers **two main rendering modes**:

### A. **Direct Render** 🎥 *(Instant Rendering)*
This mode starts rendering your project **immediately**, without opening Blender manually.

**How to Use:**
- Enter your **.blend** file path and hit **Enter**.
- Rendering will start in the **background** *(Blender’s UI won’t open)*.
- Rendered frames will be **saved in your project’s output folder**.

✅ **Advantages:**
- Saves memory by running **Blender in the background**.
- No need to manually open Blender.

---

### B. **Scheduled Render** ⏳ *(Automated Rendering for Long Animations)*
Useful when rendering long animations. Instead of running Blender all day, **schedule rendering at a convenient time** *(e.g., overnight, while traveling, or working)*.

🔹 **Example Use Case:**  
A **30-second animation** with **2 minutes per frame** would take **10 hours**. Instead of keeping your PC occupied all day, **schedule it for overnight rendering**!

### 🕒 Scheduling Options

#### 1️⃣ **Start Time Only** ⏰ → *One-Time Scheduled Render*  
- Set a **Start Time**, and the render will begin at that time.  
- It will continue rendering **until all frames are complete** *(or until you stop it manually)*.  

**_Ideal for: Small projects that don’t take too long to render._**

#### 2️⃣ **Start & End Time** ⏳ → *Time-Limited Render*  
- Set a **Start Time** and an **End Time**.
- The render will **automatically stop** at the **End Time**, even if it’s not complete.
- When restarted, it **continues from where it left off** *(it won’t start from frame 1)*.

**_Ideal for: Situations where you only want rendering to happen within a specific time frame (e.g., overnight rendering)._**

#### 3️⃣ **Start, End Time & Repeat** 🔄 → *Automated Daily Rendering*  
- Set a **Start Time** and **End Time**, then enable **Repeat Mode**.
- The render **pauses at the End Time** and **resumes the next day** at the same time.
- It continues this cycle until **every frame is rendered**.
- It **picks up from the last rendered frame** of the previous session.

**_Ideal for: Long projects where rendering everything in one go isn’t practical._**

---

## 🕒 How to Schedule a Render

1️⃣ **Enter your .blend file path.**  
2️⃣ **Select Start Time.**  
3️⃣ **Choose Render Type:**  
   - **Full Render** → Renders everything in one go.  
   - **Time-Based Render** → Stops at a set time.  
4️⃣ *(Optional)* **Select End Time** if you want rendering to stop at a specific time.  
5️⃣ **Enable Repeat Option (Y/N)** if you want daily rendering at the same time.  
6️⃣ **Save the Schedule** *(or edit before saving).*  
7️⃣ **Close & Reopen the App** to view the scheduled render.  


![Screenshot (54)](https://github.com/user-attachments/assets/617f71c6-f574-4435-80e7-1f99212d5af0)


---

## 📂 Where Are Renders Saved?  
A **new folder** will be created **next to your `.blend` file**, and all rendered frames will be stored there.  

---

## ✅ Advantages
✔️ **Efficient use of PC resources** – Render while you're away.  
✔️ **Prevents long continuous PC usage** – Reduces overheating risks.  
✔️ **Automated workflow** – Set once and forget!  

---

## ⚙️ Other Settings

### 🔄 A. Change Blender Executable Path  
If you installed a **new version of Blender** or need to **update the path**, use this option to change it.  

### 🗑️ B. Clear App Data  
- **Resets stored schedules and settings.**  
- Useful for **troubleshooting** if schedules or settings become incorrect.  

---

## 🔔 Final Notes
- Your **scheduled renders** will start automatically at the set time.  
- Ensure your PC is **powered on and not in sleep mode** during the scheduled time.  
- Check your **output folder** to see completed renders.  

---

## ❓ FAQ & Troubleshooting

### Q: **Windows is blocking the installation. What should I do?**
➡ Follow the **Windows Warning** steps above to install safely.

### Q: **Having issues with scheduling or unexpected behavior?**  
➡ Go to **Other Settings > Clear App Data** to reset schedules and settings. This can help fix incorrect configurations.

### Q: **Can I suggest a feature?**
➡ Absolutely! Open a new **Issue** on **GitHub**.

---

## 🌍 Links
- 🌐 **Website:** [pixelplunger.com](https://pixelplunger.com/)  
- 📂 **GitHub Repo:** [GitHub](https://github.com/Ijazbtw/pixel-plunger-cli/)  

