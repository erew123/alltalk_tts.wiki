This set of endpoints allows you to retrieve information about the current state of the AllTalk server and its loaded TTS engine, including available voices, settings, and server readiness.

## 1. Server Ready Status Endpoint

Check if the Text-to-Speech (TTS) engine has started and is ready to accept requests.

- **URL**: `http://{ipaddress}:{port}/api/ready`
- **Method**: `GET`

### Response

| Status | Description |
|--------|-------------|
| `Ready` | The TTS engine is ready to process requests. |
| `Unloaded` | The TTS engine is restarting or not ready. |

### Example Request

```bash
curl -X GET "http://127.0.0.1:7851/api/ready"
```

### Notes
- Useful when performing reload model/engine requests.
- You can poll this endpoint to confirm a "Ready" status.
- A "Ready" status only indicates that the engine has loaded, not that all models are correctly loaded.

## 2. Standard Voices List Endpoint

Retrieve a list of available voices for the currently loaded TTS engine and model.

- **URL**: `http://{ipaddress}:{port}/api/voices`
- **Method**: `GET`

### Response

```json
{
    "status": "success",
    "voices": ["voice1", "voice2", "voice3"]
}
```

### Example Request

```bash
curl -X GET "http://127.0.0.1:7851/api/voices"
```

### Notes
- If the currently loaded TTS engine does not load a model directly (e.g., Piper), the models themselves will be displayed as voices.

## 3. RVC Voices List Endpoint

Retrieve a list of available RVC voices for further processing your TTS with the RVC pipeline.

- **URL**: `http://{ipaddress}:{port}/api/rvcvoices`
- **Method**: `GET`

### Response

```json
{
    "status": "success",
    "voices": ["Disabled", "folder1\\voice1.pth", "folder2\\voice2.pth", "folder3\\voice3.pth"]
}
```

### Example Request

```bash
curl -X GET "http://127.0.0.1:7851/api/rvcvoices"
```

### Notes
- `Disabled` will always be included in the list.
- If the RVC pipeline is globally disabled in AllTalk, `Disabled` will be the only item in the list.
- Index files matching their RVC voices will not be displayed; if an index file exists for an RVC voice, it will be automatically selected during generation.

## 4. Current Settings Endpoint

Retrieve the current settings of the currently loaded TTS engine.

- **URL**: `http://{ipaddress}:{port}/api/currentsettings`
- **Method**: `GET`

### Response

The response is a JSON object containing various settings. Here are some key fields:

| Field | Description |
|-------|-------------|
| `engines_available` | List of available TTS engines that can be loaded |
| `current_engine_loaded` | The currently loaded TTS engine |
| `models_available` | List of available models for the current TTS engine |
| `current_model_loaded` | The currently loaded model |
| `manufacturer_name` | The manufacturer of the current TTS engine |
| `audio_format` | The primary format in which the current engine produces audio output |
| `deepspeed_capable` | Whether the current TTS engine supports DeepSpeed |
| `generationspeed_capable` | Whether the current TTS engine supports generating TTS at different speeds |
| `pitch_capable` | Whether the current TTS engine supports generating TTS at different pitches |
| `temperature_capable` | Whether the current TTS engine supports different temperature settings |
| `languages_capable` | Whether the models within the current TTS engine support multiple languages |
| `multivoice_capable` | Whether the current model supports multiple voices |
| `multimodel_capable` | Whether the current TTS engine uses models as voices |

### Example Request

```bash
curl -X GET "http://127.0.0.1:7851/api/currentsettings"
```

```
{
"engines_available": ["parler", "piper", "vits", "xtts"],
"current_engine_loaded": "xtts",
"models_available": [
    {"name": "xtts - xttsv2_2.0.2"},
    {"name": "apitts - xttsv2_2.0.2"},
    {"name": "xtts - xttsv2_2.0.3"},
    {"name": "apitts - xttsv2_2.0.3"}
],
"current_model_loaded": "xtts - xttsv2_2.0.3",
"manufacturer_name": "Coqui",
"audio_format": "wav",
"deepspeed_capable": true,
"deepspeed_available": true,
"deepspeed_enabled": true,
"generationspeed_capable": true,
"generationspeed_set": 1,
"lowvram_capable": true,
"lowvram_enabled": false,
"pitch_capable": false,
"pitch_set": 0,
"repetitionpenalty_capable": true,
"repetitionpenalty_set": 10,
"streaming_capable": true,
"temperature_capable": true,
"temperature_set": 0.75,
"ttsengines_installed": true,
"languages_capable": true,
"multivoice_capable": true,
"multimodel_capable": true
}
```



### Notes
- The response includes many more fields detailing the capabilities and current settings of the loaded TTS engine.
- Use this endpoint to dynamically adjust your application's UI based on the current capabilities of the loaded TTS engine.

## Usage Tips

1. Check the server readiness before making other API calls.
2. Use the voices and RVC voices endpoints to populate selection menus in your application.
3. Use the current settings endpoint to adjust your application's features based on the capabilities of the loaded TTS engine.
4. Regularly poll these endpoints if you need to maintain an up-to-date status of the AllTalk server in a long-running application.