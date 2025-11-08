# Integration Plan for Voice Commands and Cursor Narration

## Tasks
- [x] Modify AI_Agent.py to use Flask TTS server instead of pyttsx3
- [x] Integrate cursor narration from desktop_hover_reader.py into AI_Agent.py as a separate thread
- [x] Ensure no voice overlap using Flask server's cooldown
- [x] Test voice commands (e.g., open notepad) work
- [x] Test cursor narration works without interfering
- [x] Run locally: Start flask_speak.py, then AI_Agent.py
