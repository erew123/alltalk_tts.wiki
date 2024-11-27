## 🚨 Important 🚨
### 🚨Please read this statement on [support & my availability](https://github.com/erew123/alltalk_tts/issues/377) before installing AllTalk🚨

## Prerequisites (Check You Have These)

<details>
<summary><b>Windows Prerequisites</b></summary>
<br>
Before installing AllTalk, ensure you have the following:<br><br>

- **Git** for cloning GitHub repositories. [Installation instructions](https://github.com/erew123/alltalk_tts/wiki/Install-%E2%80%90-WINDOWS-%E2%80%90-Git)
- **Microsoft C++ Build Tools** and **Windows SDK** for proper Python functionality. [Installation instructions](https://github.com/erew123/alltalk_tts/wiki/Install-%E2%80%90-WINDOWS-%E2%80%90-Python-C-&-SDK-Requirements)
- **Espeak-ng** for multiple TTS engines to function. [Installation instructions](https://github.com/erew123/alltalk_tts/wiki/Install-%E2%80%90-WINDOWS-%E2%80%90-Espeak%E2%80%90ng)

If you already have these installed, you can proceed directly to the Quick Setup instructions.
<br><br>
</details>

<details>
<summary><b>Linux Prerequisites</b></summary>
<br>
Depending on your Linux distribution, you'll need to install some packages for AllTalk and its TTS engines to function correctly:<br><br>

- **Debian-based systems (e.g., Ubuntu):**
  ```
  sudo apt install libaio-dev espeak-ng ffmpeg gcc g++
  ```
- **RPM-based systems (e.g., CentOS, Fedora):**
  ```
  sudo yum install libaio-devel espeak-ng ffmpeg gcc g++
  ```
<br><br>
</details>

⚠️ **Warning**: Don't use dashes or spaces in your folder path (e.g. avoid `my folder-is-this/alltalk_tts-main`<br>
⚠️ **Warning**: During installation **24GB** of free disk space is need. This will reduce to **10GB** at the end of installation.

---

**Mac/Intel/AMD** This guide provides quick setup instructions for a standalone installation of AllTalk TTS version 2 on **Windows** and **Linux** platforms. Mac I am unable to test as I don't have a mac, so the [**manual instructions can be attempted for mac**](https://github.com/erew123/alltalk_tts/wiki/Install-%E2%80%90-Manual-Installation-Guide), but they are theoretical. AMD/Intel support is limited, please see the Discussion forums for anyone's experience with this. I also don't own an AMD or Intel card, so its hard to code/test. If someone wants to work on coding/testing, I would be more than happy for this. AllTalk/TTS Engines **should** default to CPU if no acceleration is available. Thanks

---

## Quick Setup - Standalone installations

<details>
<summary><b>Windows Instructions</b></summary>
<br>

Do not install this inside another existing Python environments folder. 

1. Open Command Prompt and navigate to your preferred directory:
   ```
   cd /d C:\path\to\your\preferred\directory
   ```

2. Clone the AllTalk repository:
   ```
   git clone -b alltalkbeta https://github.com/erew123/alltalk_tts
   ```

3. Navigate to the AllTalk directory:
   ```
   cd alltalk_tts
   ```

4. Run the setup script:
   ```
   atsetup.bat
   ```

5. Follow the on-screen prompts:
   - Select Standalone Installation and then Option 1.
   - Follow any additional instructions to install required files.
   - Known installation Errors & fixes are in the [Error-Messages-List Wiki](https://github.com/erew123/alltalk_tts/wiki/Error-Messages-List)
<br><br>
</details>

<details>
<summary><b>Linux Instructions</b></summary>
<br>

1. Open a terminal and navigate to your preferred directory:
   ```
   cd /path/to/your/preferred/directory
   ```

2. Clone the AllTalk repository:
   ```
   git clone -b alltalkbeta https://github.com/erew123/alltalk_tts
   ```

3. Navigate to the AllTalk directory:
   ```
   cd alltalk_tts
   ```

4. Run the setup script:
   ```
   ./atsetup.sh
   ```

5. Follow the on-screen prompts:
   - Select Standalone Installation and then Option 1.
   - Follow any additional instructions to install required files.
   - Known installation Errors & fixes are in the [Error-Messages-List Wiki](https://github.com/erew123/alltalk_tts/wiki/Error-Messages-List)
<br><br>
</details>

## Additional Notes

- AllTalk QuickStart user guide is [Here](https://github.com/erew123/alltalk_tts/wiki/AllTalk-V2-QuickStart-Guide)
- **AllTalk V1 Users** A fresh install is required to move to AllTalk v2.
- Known installation Errors & fixes are in the [Error-Messages-List Wiki](https://github.com/erew123/alltalk_tts/wiki/Error-Messages-List)
- Some extra voices for F5-TTS & XTTS can be found [here](https://drive.google.com/file/d/1bYdZdr3L69kmzUN3vSiqZmLRD7-A3M47/view?usp=drive_link) and [here](https://drive.google.com/file/d/1CPnx1rpkuKvVj5fGr9OiUJHZ_e8DfTzP/view)
- DeepSpeed is automatically installed but will only work on Nvidia GPUs & XTTS engine.
- Always activate the appropriate Python environment before making adjustments or using features like Fine-tuning.
- For more detailed instructions on Fine-tuning and DeepSpeed, refer to the setup utility and the full documentation.
- If you're new to Python environments, consider reviewing the [Understanding Python Environments Simplified](https://github.com/erew123/alltalk_tts/wiki/Understanding-Python-Environments-Simplified) section in the Help documentation.

## Quick Setup - Video Guide

<p align="center">
  <a href="https://www.youtube.com/watch?v=AQYCccDRbaY" target="_blank">
    <img src="https://img.youtube.com/vi/AQYCccDRbaY/0.jpg" alt="Watch the video" width="500" />
  </a>
</p>

