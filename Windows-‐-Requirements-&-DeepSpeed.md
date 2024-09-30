Before installing AllTalk, ensure you have the following prerequisites:

1. **Git** for cloning GitHub repositories. [Installation instructions](https://github.com/erew123/alltalk_tts/wiki/Install-%E2%80%90-WINDOWS-%E2%80%90-Git)

2. **Microsoft C++ Build Tools** and **Windows SDK** for proper Python functionality. [Installation instructions](https://github.com/erew123/alltalk_tts/wiki/Install-%E2%80%90-WINDOWS-%E2%80%90-Python-C-&-SDK-Requirements)

3. **Espeak-ng** for multiple TTS engines to function. [Installation instructions](https://github.com/erew123/alltalk_tts/wiki/Install-%E2%80%90-WINDOWS-%E2%80%90-Espeak%E2%80%90ng)

## DeepSpeed Installation

DeepSpeed for Windows will be installed automatically on a Standalone installation when using the `atsetup.bat` utility. Text-generation-webui users can select a version to install from within the `atsetup.bat` utility. 

Should you have a requirement to install DeepSpeed manually into a separate Python environment, you can follow the below instructions.

> **Note:** It's recommended to confirm AllTalk works without DeepSpeed before installation.

The current DeepSpeed build is compatible with:
- **PyTorch 2.2.1**
- **Python 3.11.x**

### DeepSpeed Downloads

| CUDA Version | OS | Download Link |
|--------------|----|--------------------|
| v12.1 | Windows | [Download](https://github.com/erew123/alltalk_tts/releases/download/DeepSpeed-14.0/deepspeed-0.14.0+ce78a63-cp311-cp311-win_amd64.whl) |
| v11.8 | Windows | [Download](https://github.com/erew123/alltalk_tts/releases/download/DeepSpeed-14.0/deepspeed-0.14.0+cu118-cp311-cp311-win_amd64.whl) |

For versions supporting **PyTorch 2.1.x**, please check the [main releases page](https://github.com/erew123/alltalk_tts/releases).

### Checking Your Versions

To check your CUDA version within Text-generation-webui:
1. Run `cmd_windows.bat`
2. Execute:
   - `python --version` (for Python version)
   - `pip show torch` (for CUDA version)

> **Important:** You **DO NOT** need to set Text-generation-webUI's `--deepspeed` setting for AllTalk to use DeepSpeed. These are separate functionalities, and incorrectly setting this in Text-generation-webUI may cause complications.

![DeepSpeed Setting](https://github.com/erew123/alltalk_tts/assets/35898566/7eaed15e-3b29-4eed-a40e-e92a562893b8)