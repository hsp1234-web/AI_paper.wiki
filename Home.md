Welcome to the AI_paper wiki!
feat: Package application for easy download and execution

This commit introduces changes to make the application easily runnable
after downloading and extracting a ZIP archive.

Key changes:
- Modified `app.py` to use relative paths for temporary audio storage
  (`./temp_audio`) and generated reports (`./generated_reports`). These
  directories will be created automatically if they don't exist.
- Created `requirements.txt` listing all necessary Python dependencies
  for easy installation via `pip install -r requirements.txt`.
- Added a comprehensive `README.md` file with instructions for:
    - Prerequisites
    - Setup (downloading, extracting, installing dependencies)
    - Running the application (including setting the GOOGLE_API_KEY)
    - Basic usage guide
    - Expected file structure for the package.
- Reorganized files into the correct structure:
    - `index.html` moved to `templates/`
    - `main.js` and `style.css` moved to `static/`
- Removed unused files (`local_audio_uploader.py`, `youtube_audio_tool.py`,
  and `app.cpython-311.pyc`) from the repository root to ensure a clean package.

The application can now be started with `python app.py` after installing
dependencies, and it will serve the web interface on `http://localhost:8000`.
This addresses your request for a runnable package that works across
platforms, especially in environments like Colab (when run as a web server).