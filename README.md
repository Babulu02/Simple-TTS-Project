# Simple TTS Project

A Python-based Text-to-Speech (TTS) project that converts generated random text into audio files using Google's gTTS library.

## Features

- Generate random sentences using Faker
- Convert text to speech using Google Text-To-Speech (gTTS)
- Play generated audio files
- Save audio as MP3 files

## Installation

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)

### Required Libraries

Install the dependencies using pip:

```bash
%pip install gtts
%pip install playsound==1.2.2
%pip install Faker
```

Or install from requirements.txt:

```bash
pip install -r requirements.txt
```

## Usage

### Running in Jupyter Notebook

1. Open `Audio_Project.ipynb` in Jupyter Notebook or VS Code
2. Run Cell 1 to install dependencies:
   ```python
   %pip install gtts
   %pip install playsound==1.2.2
   %pip install Faker
   ```

3. Run Cell 2 to generate and play audio:
   ```python
   from gtts import gTTS
   from playsound import playsound
   from faker import Faker

   fake = Faker('en_US')
   audio = "audio.mp3"
   print("**** Starting To Play The Audio ****")
   random_text = fake.sentence()
   print(f"Generated Text: {random_text}")
   sp = gTTS(text=random_text, lang='en')
   sp.save(audio)
   playsound(audio)
   print("====== Audio Played Successfully =======")
   ```

## How It Works

1. **Faker** generates a random English sentence
2. **gTTS** converts the text to speech in English
3. Audio is saved as `audio.mp3` in the current directory
4. **playsound** plays the generated audio file

## Output

The script will:
- Display the generated random text
- Create an `audio.mp3` file in the project directory
- Play the audio automatically
- Display success message

## Dependencies

- **gTTS** - Google Text-To-Speech library
- **playsound** - Simple cross-platform audio player
- **Faker** - Generate fake/random data

## Supported Languages

gTTS supports multiple languages. Change the `lang` parameter in gTTS:

```python
sp = gTTS(text=random_text, lang='es')  # Spanish
sp = gTTS(text=random_text, lang='fr')  # French
sp = gTTS(text=random_text, lang='de')  # German
```

See [gTTS documentation](https://gtts.readthedocs.io/) for all supported languages.

## Files

- `Audio_Project.ipynb` - Main Jupyter notebook
- `audio.mp3` - Generated audio file
- `README.md` - This file

## Troubleshooting

### playsound Installation Error
If you get an error installing `playsound` on Windows, use the specific version:
```bash
%pip install playsound==1.2.2
```

### Audio File Not Playing
- Ensure your system audio is working
- Check that `audio.mp3` was created in the project directory
- Try playing the file manually with your system audio player

## License

This project is open source and available under the MIT License.

## Author

Created as a simple Text-to-Speech practice project.

---

**Happy listening! 🔊**
