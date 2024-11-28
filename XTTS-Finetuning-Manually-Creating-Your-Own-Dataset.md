### Step-by-Step Guide to Create Your Dataset for TTS Model Training

This guide will help you prepare and format your dataset for training a TTS model, ensuring that all files and folders are set up correctly for easy integration with the training pipeline.

#### **1. Directory Structure**

To start, create a structured directory for your TTS dataset. You will need a folder that contains all necessary files and subdirectories to properly organize your data.

**Folder Structure:**
- Create a project folder inside your main path (for example, `/alltalk_tts/finetune/`).
- Name this folder with a project name, such as `myproject`.

Inside the project folder, the structure should look like this:

```
finetune/
└── myproject/
    ├── metadata_train.csv
    ├── metadata_eval.csv
    ├── lang.txt
    └── wavs/
        ├── audio1.wav
        ├── audio2.wav
        └── ...
```

**Explanation:**
- **`metadata_train.csv`**: This is a CSV file that contains metadata information for the training set.
- **`metadata_eval.csv`**: This is another CSV file that contains metadata for evaluation purposes.
- **`lang.txt`**: A file with the two-letter language code (e.g., `en` for English).
- **`wavs/`**: A subfolder containing all the audio files (`.wav` format) used for both training and evaluation.

#### **2. Preparing `metadata_train.csv` and `metadata_eval.csv`**

The two CSV files, `metadata_train.csv` and `metadata_eval.csv`, contain the main dataset information, with details about each audio file and its transcription.

**Structure of CSV Files:**
- The CSV files should have **three columns** for each audio file. These columns are:
  1. **Audio Filename**: The name of the audio file.
  2. **Raw Transcription**: The exact text spoken in the audio.
  3. **Normalized Transcription**: A version of the text that may be normalized (for example, numbers spelled out, symbols replaced with words). If you don’t have a special normalized version, use the same transcription as the raw one.

Each row in the CSV file should follow the format:
```
<filename>|<raw transcription>|<normalized transcription>
```
Here, the **pipe (`|`)** character is used to separate each of these columns.

**Important Notes for Proper Formatting:**
- **Filename**: Only the name of the audio file, not including the full path. For example, `audio1.wav`.
- **Pipe Delimiter (`|`)**: The pipe character (`|`) is used to separate the **three columns**. It is crucial that this character is not used inside the transcription text itself. It serves only as a **column separator**.
- **Punctuation in Transcriptions**: Use natural punctuation marks like commas, periods, and question marks where needed within the **transcriptions** to accurately represent the spoken content of the audio. However, these punctuation marks should not interfere with the columns.
- **No Extra Columns**: Each row should have exactly **three columns** separated by **two pipe characters (`|`)**. No more, no less.

**Example of CSV Formatting:**
- Correctly formatted rows:
  1. `audio1.wav|The quick brown fox jumps over the lazy dog.|The quick brown fox jumps over the lazy dog.`
  2. `audio2.wav|She said, "Hello there!"|She said hello there.`
  3. `audio3.wav|It will cost $50.|It will cost fifty dollars.`

**Detailed Breakdown:**
1. **Filename**: 
   - Should exactly match the `.wav` file located in the `wavs/` folder.
   - Example: `audio1.wav`.
   
2. **Raw Transcription**:
   - Represents exactly what is said in the audio file, including pauses, emphasis, and punctuation.
   - Use **natural punctuation** (commas, periods, dollar signs, etc.) to accurately transcribe the spoken words.

3. **Normalized Transcription**:
   - Represents the text in a more simplified or normalized way.
   - For instance, numbers should be **spelled out** in words to ensure consistency.
   - Example: Instead of "$50", use "fifty dollars". Instead of "2023", use "twenty twenty-three".

**Do’s and Don’ts for Preparing the CSV:**
- **DO**:
  - Use the **pipe (`|`)** as the delimiter **between columns**.
  - Use natural punctuation (commas, periods) **inside transcriptions** as needed.
  - Ensure there are **exactly three columns** for each row.
  - Keep the filename accurate, as it is a direct reference to the audio file in the `wavs/` folder.

- **DON'T**:
  - Do not use **pipes (`|`)** inside the transcription text. This will confuse the training process.
  - Do not add any extra columns or data outside the three required columns.
  - Avoid leaving **any column empty**. If there is no specific normalized transcription, just copy the raw transcription.

#### **3. Common Formatting Mistakes to Avoid**

1. **Incorrect Number of Pipes**: There should be **exactly two pipes (`|`)** in each row—one between each of the three columns. If there are more or fewer pipes, the CSV file will not be parsed correctly.
  
2. **Missing or Incorrect Filenames**: Ensure the filenames in the first column match **exactly** to the names of the `.wav` files in the `wavs/` directory. They are case-sensitive, so `audio1.wav` and `Audio1.wav` would be considered different.

3. **Excel Issues**: If you are using Excel to edit the CSV, it might not support using `|` as a delimiter by default. You may need to specify this when importing or exporting the data. Alternatively, you can use a plain text editor like **Notepad** or **VS Code** to manually check the format.

#### **4. Example Walkthrough for Creating CSV Files**

- **Step 1**: Gather all `.wav` files and place them into the `wavs/` folder in your project directory.
- **Step 2**: Use a **spreadsheet editor** (like Google Sheets or Excel) or a **text editor** (like Notepad++) to create your CSV files.
- **Step 3**: Each row should contain:
  - **Column 1**: The **filename** of the audio file (e.g., `audio1.wav`).
  - **Column 2**: The **exact spoken text** from the audio (e.g., `Hello, how are you?`).
  - **Column 3**: A **normalized version** of that text (e.g., `Hello how are you` or a similar simplified version).
- **Step 4**: Save the file as a `.csv`, ensuring that each row follows the `<filename>|<raw transcription>|<normalized transcription>` pattern.
- **Step 5**: If editing manually, make sure there are no extra spaces around the pipes and each row ends correctly without trailing columns or delimiters.

**Example of How a Full Row Should Look:**
- **Correct**: `audio1.wav|This is an example sentence.|This is an example sentence`
- **Incorrect**: `audio1.wav|This is an example sentence|` (missing one column), or `audio1.wav, This is an example sentence, This is an example sentence` (incorrect use of commas instead of pipes).

Certainly! Here is an example for both the `metadata_train.csv` and `metadata_eval.csv` files that you can display for users. Each file will follow the correct format as discussed earlier. 

These examples can help demonstrate exactly what each of these files should look like when prepared properly for training and evaluation in a TTS model.

### Example: `metadata_train.csv`

The `metadata_train.csv` contains the main training dataset and should have three columns, separated by pipes (`|`). Here is a sample of what the training file might look like:

```
audio1.wav|The quick brown fox jumps over the lazy dog.|The quick brown fox jumps over the lazy dog.
audio2.wav|She said, "Good morning!" and waved.|She said good morning and waved.
audio3.wav|It's 5 o'clock somewhere.|It is five o'clock somewhere.
audio4.wav|The temperature today is 20°C.|The temperature today is twenty degrees Celsius.
audio5.wav|You'll need about $30 to buy that.|You will need about thirty dollars to buy that.
```

**Explanation of Rows**:
1. **First Column**: The filename of the audio file located in the `wavs/` folder, e.g., `audio1.wav`.
2. **Second Column**: The **raw transcription** that matches exactly what is spoken in the audio.
3. **Third Column**: The **normalized transcription**, where items like numbers, currency, symbols, etc., are converted into their spoken equivalents.

### Example: `metadata_eval.csv`

The `metadata_eval.csv` contains data that will be used for evaluating the model’s performance. It should have the same format as the training CSV file, with three columns separated by pipes (`|`). Below is an example:

```
audio6.wav|How much is 5 plus 10?|How much is five plus ten.
audio7.wav|It's 3 PM now.|It is three PM now.
audio8.wav|They'll arrive at 7 o'clock.|They will arrive at seven o'clock.
audio9.wav|My favorite year was 1995.|My favorite year was nineteen ninety-five.
audio10.wav|The cat chased the mouse.|The cat chased the mouse.
```

**Explanation of Rows**:
1. **First Column**: The filename of the audio file, e.g., `audio6.wav`.
2. **Second Column**: The **raw transcription**, exactly as it is spoken in the audio file.
3. **Third Column**: The **normalized transcription**, where numerical values and other non-standard speech elements are spelled out clearly.

### Notes for Displaying the Examples:

1. **Display Context**:
   - You can share these examples with users to help them understand how to properly structure their training and evaluation data.
   - Emphasize the importance of **using the pipe character (`|`) as the delimiter** between the filename, raw transcription, and normalized transcription.

2. **Important Rules to Note**:
   - Ensure that **every row** has exactly **two pipe characters** to separate the **three columns**.
   - Avoid using the pipe (`|`) character within the text itself, as it is a delimiter.
   - The filenames must match exactly with those of the `.wav` files in the `wavs/` folder.

3. **How to Use These Examples**:
   - Users can copy this template to understand the format requirements and replace the given example content with their own dataset information.
   - The **audio files** (`audio1.wav`, `audio2.wav`, etc.) should be placed in the `/wavs` subfolder of their project directory.

With these two examples, users should be able to clearly visualize how to create their `metadata_train.csv` and `metadata_eval.csv` files in the correct format for their TTS model training and evaluation needs.






