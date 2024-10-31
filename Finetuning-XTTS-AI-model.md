# XTTS Model Finetuning Guide

## 🚀 Quick Start (TL;DR)
1. **Prerequisites**:
   - Nvidia GPU (12GB+ VRAM on Windows, 16GB+ on Linux)
   - 18GB free disk space
   - At least 2 minutes of clear voice samples (MP3, WAV, or FLAC)
   - CUDA 11.8 toolkit installed

2. **Basic Steps**:
   - Place audio files in `/finetune/put-voice-samples-in-here/`
   - Run finetuning script
   - Follow the 4-step interface process
   - Compact and save your model
   - Delete training data if desired

## 🎯 Understanding Finetuning

### What is Finetuning?
Finetuning is the process of further training an existing model on specific voice data to improve its ability to replicate that voice or adapt to new speech patterns. Think of it as teaching the model to better understand and reproduce specific vocal characteristics that it might not handle perfectly with its base training.

### When Should You Finetune?
Consider finetuning when:
- The base model doesn't accurately capture a specific voice's characteristics
- You want to improve the model's performance for a particular accent or speaking style
- You're working with a voice that has unique qualities or mannerisms
- You want to adapt the model for a specific use case or domain

## 🎤 Preparing Your Audio Data

### Quality Requirements
- **Minimum Length**: 2 minutes total
- **Recommended Length**: 5-10 minutes for better results
- **Maximum Tested**: Successfully tested with up to 20 minutes

### Audio Preparation Tips
1. **Content Quality**:
   - Clear, noise-free recordings
   - Consistent volume levels
   - No background music or effects
   - Limited room reverb or echo

2. **Format Requirements**:
   - Supported formats: MP3, WAV, or FLAC
   - Any sample rate is acceptable (will be automatically processed)
   - Single-channel or stereo both work

3. **Content Selection**:
   - Varied sentence lengths
   - Mix of emotional tones
   - Different speaking speeds
   - Coverage of various phonemes

### Pre-processing Recommendations
- Remove interviewer voices if using interview content
- Clean up background noise if present (tools like Audioenhancer can help)
- Split long files if desired (though Step 1 will handle this automatically)
- Remove sections with background music or effects

## 🔧 Technical Deep Dive

### Training Parameters Explained

#### Epochs
- **Default**: 10
- **Range**: 1-100
- **Guidelines**:
  - Standard human voice: 10-20 epochs usually sufficient
  - Cartoon/stylized voices: May need 40+ epochs
  - New language adaptation: Can require 1000+ epochs
  - Increase if model isn't capturing voice characteristics adequately

#### Batch Size
- **Default**: 4
- **Purpose**: Controls how many samples are processed simultaneously
- **Considerations**:
  - Larger batch sizes can improve training efficiency
  - Limited by available VRAM
  - Reduce if experiencing memory issues

#### Evaluation Split
- **Default**: 15%
- **Range**: 5-30%
- **Purpose**: Portion of data reserved for testing model performance
- **Guidelines**:
  - Smaller datasets: Consider 5-10%
  - Larger datasets: Can use up to 30%
  - Always maintain enough evaluation data for meaningful testing

### Memory Management

#### Windows Systems
- Can utilize system RAM as extended VRAM
- 12GB VRAM cards may need 2GB system RAM
- 8GB VRAM cards may need 6GB system RAM
- 6GB VRAM cards may need 8GB system RAM

#### Linux Systems
- Limited to physical VRAM
- Requires minimum 16GB VRAM for reliable operation
- Cannot utilize system RAM for VRAM extension

### Learning Rate and Optimization

#### Learning Rate Options
- **Range**: 1e-6 to 1e-3
- **Default**: 5e-6
- **Guidelines**:
  - Lower rates (1e-6 to 5e-6): More stable, slower learning
  - Medium rates (1e-5): Good balance for most cases
  - Higher rates (5e-5 to 1e-3): Faster but potentially unstable

#### Optimizers
- **AdamW** (Default): Best for most cases
- **SGD**: Good for specific cases needing momentum
- **RMSprop**: Adaptive learning rate adjustment
- **Adam**: Similar to AdamW without weight decay
- **Adagrad**: Good for sparse data

## 📊 Training Process Understanding

### Step 1: Dataset Generation
- Uses Whisper model to transcribe audio
- Automatically segments audio into training samples
- Creates training and evaluation datasets
- Generates necessary metadata files

### Step 2: Model Training
- Trains the model on your voice data
- Monitors loss and accuracy
- Applies chosen optimization strategies
- Creates checkpoints during training

### Step 3: Testing
- Allows testing the trained model
- Compare different speaker references
- Verify voice reproduction quality
- Make adjustments if needed

### Step 4: Model Export
- Compacts the model for practical use
- Saves reference audio files
- Cleans up temporary training data
- Prepares model for deployment

## 🔍 Advanced Topics

### Multiple Voice Training
- Can train on multiple voices sequentially
- Each training session builds on previous learning
- Use "Existing finetuned model" option for subsequent training
- Consider impact on model generalization

### Custom Tokenizer
- Optional BPE tokenizer training
- Helpful for unique speech patterns
- Can improve handling of specific languages
- Particularly useful for non-standard speech

### Memory Optimization
- Gradient accumulation for limited VRAM
- Batch size adjustments
- Worker thread optimization
- Audio length limitations

## 🚨 Common Issues and Solutions

### Memory Problems
- Reduce batch size
- Increase gradient accumulation steps
- Decrease number of worker threads
- Enable shared memory limitation

### Training Quality Issues
- Increase number of epochs
- Try different speaker reference files
- Clean up training data
- Adjust learning rate and optimizer

### Dataset Problems
- Verify audio quality
- Check transcription accuracy
- Ensure sufficient data variety
- Validate evaluation split

## 📚 Further Resources

- [Coqui XTTS Documentation](https://docs.coqui.ai/en/latest/models/xtts.html)
- [TTS Repository](https://github.com/coqui-ai/TTS)
- [Dataset Quality Guide](https://docs.coqui.ai/en/latest/what_makes_a_good_dataset.html)
- [Manual Dataset Creation](https://docs.coqui.ai/en/latest/formatting_your_dataset.html)