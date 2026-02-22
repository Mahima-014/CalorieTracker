# CalorieTracker

> Smart, simple calorie estimation from food images — built with Python and OpenAI Vision.

**Why this repo**: A minimal app that loads a food image, sends it to an LLM-vision model, and returns a food identification and nutritional summary useful for calorie tracking.

**Features**
- **Image -> Insight**: Uses an OpenAI vision-capable model to identify foods.
- **Easy setup**: Minimal Python script in `CalorieTracker.py` for quick experimentation.
- **Extensible**: Replace the model, tweak prompts, or add local ML inference.

**Quick Start**

1. Ensure you have Python 3.11+ and a virtual environment. Create one if needed:

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Install required packages:

```bash
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install python-dotenv openai pillow
```

3. Add your OpenAI key to a `.env` file in the project root:

```
OPENAI_API_KEY=sk-xxxx...
```

4. Place an image named `food_image.jpeg` in the project root (or update the filename in `CalorieTracker.py`).

5. Run the script:

```bash
.venv/bin/python CalorieTracker.py
```

**Files**
- `CalorieTracker.py`: Main script that loads the image, encodes it, and queries the OpenAI client. See [CalorieTracker.py](CalorieTracker.py).

**Environment & Troubleshooting**
- If you see `ModuleNotFoundError: No module named 'dotenv'` install `python-dotenv` into the venv as shown above.
- Make sure you run the script with the `.venv` Python so installed packages and `.env` are available: `.venv/bin/python CalorieTracker.py`.

**Making it cooler**
- Add `requirements.txt` and a GitHub Action for CI.
- Add a small web UI (Flask/FastAPI) to upload images and display results.

**License & Contact**
- This repo is yours — add a license file if you want to share it publicly.
- Questions? Open an issue or ping the repo owner.

---
Happy tracking 🍽️ — tweak the prompt in `CalorieTracker.py` to get different output styles.
# CalorieTracker

