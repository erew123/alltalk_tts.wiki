## 1. Starting AllTalk

**To start using AllTalk, you’ll use various `start_xxx` files:**

> - **`start_alltalk`** - Launches the main AllTalk TTS application.
> - **`start_environment`** - Activates the AllTalk [Python environment](https://github.com/erew123/alltalk_tts/wiki/Understanding-Python-Environments-Simplified).
> - **`start_finetune`** - Starts the Coqui [XTTS finetuning process](https://github.com/erew123/alltalk_tts/wiki/XTTS-Model-Finetuning-Guide-(Simple-Version)).
> - **`start_diagnostics`** - Generates a [diagnostics file for troubleshooting](https://github.com/erew123/alltalk_tts/wiki/AllTalk-Diagnostics-Tool).

---

## 2. Console/Terminal Information & API

After running `start_alltalk`, the application will display key details in the console, including Github update status, the API address that external applications can use to talk to AllTalk, and the Gradio links to open up the main AllTalk web user interface.

### Key Console/Terminal Details:

> - **GitHub Updated**: Shows the last time an update was made on Github to AllTalk.
>   - Pull new changes by running `git pull` in the `alltalk_tts` folder & then `atsetup` to update the installation requirements.

> - **API Address**: `127.0.0.1:7851` - the API endpoint for TTS calls and a basic web interface.
> - **Gradio Interface**: The main web interface for AllTalk 
>   - **Light Mode**: [127.0.0.1:7852](http://127.0.0.1:7852)
>   - **Dark Mode**: [127.0.0.1:7852?__theme=dark](http://127.0.0.1:7852?__theme=dark)

<p align="center">
  <img src="https://github.com/user-attachments/assets/41cd223e-5c07-4388-bb9f-bd0d3b91d3ad" alt="image" width="1000">
</p>

> 💡 **Tip**: Open the Gradio links by holding `CTRL` then `Left Click` with your mouse<br>
> 💡 **Tip**: Errors/Issues will be displayed at the terminal/console screen. The [Known Errors page is here on the Wiki](https://github.com/erew123/alltalk_tts/wiki/Error-Messages-List)

---

## 3. Using the Gradio Interface

There are multiple areas to AllTalks Gradio web user interface. The primary areas of interest are:

<p align="center">
  <img src="https://github.com/user-attachments/assets/a43b600c-424d-4521-ba5c-cd5d5b0aec2f" alt="image" width="1000">
</p>

> - **Generation Tab** - In here you can generate TTS and choose which TTS Engine is loaded/Set along with the model its using
>   - Some TTS Engines do **not** have multiple model files, as their actual voice files are the models.

> - **Global Settings** - In here you can configure/manage many features that are core to AllTalk. 
>   - Some feature/settings will be only for advanced users or specific use cases.
>   - You can tweak lots of settings to change the behaviour or AllTalk.
>   - If you wish to use RVC voices, you need to Enable it in the `RVC Settings Tab`.

> - **TTS Engine Settings** - In here you can make changes to each TTS engine, download its model files & find help about that TTS engine.
>   - Typically you will want to download/setup your chosen TTS engine when you have freshly installed AllTalk.
>   - If you wish to install your own models/voices for a TTS engine, you can read that engines documentation here.
>   - An overview page for each TTS engine can also be found here, along with links to the Developer of that TTS engine.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b4bf7aa8-a8ad-4610-acb5-a141f5fadb4b" alt="image" width="1000">
</p>

> - **Help Accordions** - Throughout the AllTalk interface are expandable help accordions with information about the page you are on and its settings.
>   - Some help/information isn't in the interface but on the [GitHub Wiki](https://github.com/erew123/alltalk_tts/wiki/) which you are on right now.
>   - A Known errors and issues list is maintained on the GitHub Wiki [here](https://github.com/erew123/alltalk_tts/wiki/Error-Messages-List)

### Generate TTS Tab

This is where you control which TTS engine AllTalk has loaded for generating TTS & can generate basic TTS.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6f6c74f8-2c41-46ff-84d8-f335b0e00ee4" alt="image" width="1000">
</p>

> - **Change TTS Engine**: To switch between different TTS engines, go to "Generate TTS" > "Generate" tab.
>   - **Swap TTS Engine**: Use the "Swap TTS Engine" button to select different TTS engines (e.g. XTTS, Piper, VITS).
>   - **Load Different Model**: Click "Load Different Model" to change the model for the chosen TTS engine.

> 💡 **Tip**: To download models for each TTS Engine and manage each TTS Engines settings, go to the TTS Engine Settings tab/<br>
> 💡 **Tip**: Voice cloning TTS engines store wav/mp3 files to be used for cloning in the `alltalk_tts/voices/` folder.<br>
> 💡 **Tip**: RVC will not be enabled until you Enable it in the `Global Settings > RVC Settings` area.<br>

> - **Advanced Engine/Model settings**: This is where you can control/change other settings like TTS speed, language etc.
>   - The settings here will change depending on what the currently loaded TTS engine supports. Some features may be greyed out.

> 💡 **Tip**: Click the **Refresh Server Settings** button to update all the voice lists etc.

---

## 4. Global Settings

Adjust global settings here. Examples include:

- **Enable/Disable** audio transcoding to different file formats e.g MP3.
- **Delete Old WAVs**: Automatically delete output TTS files older than a specified period on start-up.
- **Adjust API settings**: Globally change the behaviour of how AllTalk responds to TTS generation requests.
- **RVC Pipeline**: Enable in the "RVC Settings" tab if you need this feature and it will download the required models and set up the folders.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3befc9a9-bb0f-4fc4-93c5-c4a022d77b75" alt="image" width="1000">
</p>

---

## 5. TTS Engine Settings

This section lets you configure each TTS engine individually:

1. **Engine Information**: Detailed descriptions of each engine (F5-TTS, Piper, XTTS, Parler, etc.) and links to developer sites.
2. **Models/Voices Download**: Download models or voices specific to each TTS engine.
3. **Default Settings**: Set default parameters, including temperature, pitch, and repetition.
4. **Engine Help**: Instructions on using each engine, managing models, and troubleshooting.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6a882894-6cd1-4cb2-a614-191a35e6c285" alt="image" width="1000">
</p>

| Model                                     | DeepSpeed | Pitch | Speed | RepPen | MultiLang | Streaming | Low VRAM | Temp | Multi Model | Notes |
|-------------------------------------------|-----------|-------|-------|--------|-----------|-----------|----------|------|-------------|-------|
| [F5-TTS](https://github.com/SWivid/F5-TTS) | No        | No    | Yes   | No     | *Yes       | No        | Yes      | No   | Yes         | *     |
| [Parler-TTS](https://github.com/huggingface/parler-tts) | No        | No    | No    | No     | No        | No        | Yes      | No   | Yes         | **    |
| [Piper](https://github.com/rhasspy/piper) | No        | No    | Yes   | No     | *No        | No        | No       | No   | Yes         | ***   |
| [Coqui VITS](https://github.com/coqui-ai/TTS) | No        | No    | No    | No     | *No        | No        | Yes      | No   | Yes         | ***   |
| [Coqui XTTS](https://github.com/coqui-ai/TTS) | Yes       | No    | Yes   | Yes    | Yes       | Yes       | Yes      | Yes  | Yes         | ****  |

#### Notes
* **F5-TTS**: Supports only Chinese and English voice cloning.
* **Parler-TTS**: Likely English TTS generation only.
* **Piper** and **Coqui VITS**: Language support depends on the model file loaded.
* **Coqui XTTS**: Multi-language and voice cloning capability.

---

## 6. Folder Structure

AllTalk organizes files in the following structure:

```
alltalk_tts/
    ├── .GitHub/                 # Git's version management tracking
    ├── alltalk_environment/     # Python packages for AllTalk
    ├── finetune/                # XTTS finetuning dataset files
    ├── models/                  # Engines model files are stored in here
    │   ├── f5tts/               # F5-TTS's model files/folders
    │   ├── xtts/                # XTTS's model files/folders
    │   └── etc.../
    ├── system/                  # System components and config
    │   ├── espeak-ng/           # Windows installer for espeak-ng
    │   ├── gradio_pages/        # Gradio interface pages
    │   ├── requirements/        # Requirement files
    │   ├── TGWUI Extension/     # TGWUI remote extension
    │   └── tts_engines/         # TTS engines setup scripts
    │       ├── tts_engines.json # TTS engine configuration file
    │       ├── new_engines.json # New TTS engine configuration file
    │       ├── f5tts/
    │       ├── parler/
    │       ├── piper/
    │       ├── rvc/
    │       ├── template-tts-engine/
    │       ├── vits/
    │       └── xtts/
    ├── voices/                  # WAV samples for voice cloning
    ├── outputs/                 # TTS output files
    ├── confignew.json           # Main configuration file
    ├── atsetup.bat              # Windows setup file
    ├── atsetup.sh               # Linux setup file
    ├── Other Files...
    ├── script.py                # Main start-up script
    └── tts_server.py            # Engine management script

```

---

## 7. Additional Information

- **Auto-Delete WAVs**: Set in Global Settings; controls automatic deletion of old output files.

For detailed help refer to the relevant tabs in the Gradio interface or the [AllTalk Wiki](https://github.com/erew123/alltalk_tts/wiki).

---
