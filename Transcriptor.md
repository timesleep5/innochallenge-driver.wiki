### Transcriptor Process

#### Purpose
The `Transcriptor` handles the transcription of audio files by sending the file path to a transcription service and returning the transcribed text.

---

#### Workflow
1. **Initialization**:
   - The `Transcriptor` is initialized with the URL of the transcription service.

2. **Transcription**:
   - The `transcribe(file_path: str)` method:
     - Constructs the request URL using the provided file path.
     - Sends a POST request to the transcription service.
     - Processes the JSON response and extracts the transcription.

3. **Error Handling**:
   - **`FileNotFoundError`**: Raised if the specified file cannot be found.
   - **`HTTPError`**: Raised if the request to the transcription service fails.

---

#### Example
```python
transcriptor = Transcriptor("http://127.0.0.1:8000/v1/speech/transcribe")
transcription = transcriptor.transcribe("./path/to/audio.wav")
print(transcription)