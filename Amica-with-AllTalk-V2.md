# Using Amica with AllTalk V2

## Background
Amica's [official documentation](https://docs.heyamica.com/connecting-speech-options-tts/using-alltalk) is written for AllTalk V1. To ensure compatibility with AllTalk V2, you'll need to make a configuration adjustment.

## Configuration Steps

1. Navigate to the Gradio interface
2. Go to Global Settings
3. Select AllTalk API Defaults
4. Change `AllTalk API version` to `AllTalk v1 API (Legacy)`

## Visual Reference
![AllTalk Settings Interface](https://github.com/user-attachments/assets/b10825f7-279e-4f95-ae09-cb096b74fbf3)

## API Response Differences

### AllTalk V2 Response Format
```json
{
    "output_file_url": "/audio/tts_173109742477b95.wav",
    "output_cache_url": "/audiocache/tts_173109742477b95.wav"
}
```

### AllTalk V1 Response Format
```json
{
    "output_file_url": "http://127.0.0.1:7851/audio/tts_173109742477b95.wav",
    "output_cache_url": "http://127.0.0.1:7851//audiocache/tts_173109742477b95.wav"
}
```

## Important Notes
- This change affects all AllTalk V2 responses
- It may impact compatibility with AllTalk V2-specific integrations
- You can revert to V2 mode by changing `AllTalk API version` back to `AllTalk v2 API`