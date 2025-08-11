# Nutrition Aware Meal Planner

A lightweight Flask-based web app that generates personalized meal plans via a Relay.app AI playbook, and provides a **Nutrition Analyzer** using the Nutritionix API. This README documents setup, routes, templates, integration details, and extension ideas (voice assistant, PPT link instructions, etc.).

---

## Project Overview

**Goal:** Collect user inputs (age, gender, diet type, budget) from a web form → trigger a Relay.app playbook that generates a meal plan → receive final meal JSON via a webhook → display the meal. Provide a separate Nutrition Analyzer where the user can paste a meal description and get a nutrient breakdown from Nutritionix.

**Key components:**

- Flask backend (`app.py`) handling endpoints and Relay webhook
- Frontend templates in `templates/` (index, meal\_generator, loading, display\_meal, analyze)
- `nutrition.py` module that talks to Nutritionix API
- `meal_data.json` used to store the final meal temporarily

---

## File / Folder Structure (recommended)

```
project-root/
├── app.py
├── nutrition.py
├── templates/
│   ├── index.html
│   ├── meal_generator.html
│   ├── loading.html
│   ├── display_meal.html
│   └── analyze.html
├── static/            # optional: css, js, images
├── meal_data.json     # created/updated at runtime by webhook
├── requirements.txt
└── README.md
```

---

## Requirements

Create a virtual environment and install dependencies:

```bash
python -m venv venv
source venv/bin/activate   # macOS / Linux
venv\Scripts\activate     # Windows

pip install flask requests

# optional (if you want to freeze):
pip freeze > requirements.txt
```

---

## Configuration

- **Nutritionix API:** store credentials as environment variables rather than hard-coding them. For example:

```bash
export NUTRITIONIX_APP_ID="your_app_id"
export NUTRITIONIX_APP_KEY="your_app_key"
```

In `nutrition.py` read from `os.environ`:

```py
import os
APP_ID = os.getenv('NUTRITIONIX_APP_ID')
APP_KEY = os.getenv('NUTRITIONIX_APP_KEY')
```

- **Flask secret key**: keep `app.secret_key` secure for production (use env var).
- **Relay webhook URL**: stored in `app.py` (or better, in an env var): `RELAY_WEBHOOK_URL`.

---

## Flask Routes (summary)

- `GET /` → `index()` - homepage
- `GET /meal_generator` → `meal_generator()` - form page
- `POST /generate_meal_plan` → `generate_meal_plan()` - called by client JS; triggers Relay playbook by POSTing user data to Relay webhook; clears `meal_data.json` so new result will be fresh
- `POST /receive-meal` → `receive_meal()` - Relay.app playbook POSTs final meal JSON here; saves to `meal_data.json`
- `GET /check_meal_status` → `check_meal_status()` - returns `ready` / `not_ready` so frontend can poll
- `GET /display_meal` → `display_meal()` - reads `meal_data.json` and displays the plan
- `GET, POST /analyze` → `analyze()` - page to paste meal text; POST triggers `nutrition.get_nutrition_data()` and `parse_food_nutrients()` and returns results rendered in template

> **Note:** design choice used in app: webhook receives the final meal asynchronously and writes to disk; the UI may show a loading page and poll `/check_meal_status` until `ready`.

---

## nutrition.py (summary)

This module contains: `get_nutrition_data(query)` and `parse_food_nutrients(data)`.

- `get_nutrition_data(query)` posts `{ "query": query }` to Nutritionix `natural/nutrients` endpoint with the proper headers and returns JSON result on success.
- `parse_food_nutrients(data)` converts Nutritionix `foods` list into a dictionary keyed by food name with the important nutrient fields extracted and rounded.

**Important:** Use environment variables for API keys in production.

---

## Frontend: display\_meal.html (add Analyze button)

Add a call-to-action button that links to the analyze page so users can copy/paste the generated meal and analyze it manually. Example snippet to include in `display_meal.html` after the meal is displayed:

```html
<div style="text-align: center; margin-top: 30px;">
  <a href="{{ url_for('analyze') }}">
    <button class="btn-analyze">Analyze Nutrition 🔍🔍</button>
  </a>
</div>
```

You can style `.btn-analyze` in your CSS.

---

## Analyze Page (`/analyze`) — templates/analyze.html

Page features:

- `<textarea>` where user pastes the meal text
- Submit button to POST the form to the `/analyze` route
- On server side: call `nutrition.get_nutrition_data()` and `parse_food_nutrients()`
- Render results in a clean table per food item

See the project templates for a full HTML sample and styling.

---

## Client-side: trigger Relay and loading flow

- `meal_generator.html` contains JS `generateMeal()` which collects form fields and sends JSON to `/generate_meal_plan`.
- After triggering, client redirects to `/loading` which should poll `/check_meal_status` periodically (e.g., every 2s).
- When `/check_meal_status` returns `ready`, redirect client to `/display_meal`.

Example polling script in `/loading` page:

```js
const poll = setInterval(async () => {
  const r = await fetch('/check_meal_status');
  const data = await r.json();
  if (data.status === 'ready') {
    clearInterval(poll);
    window.location.href = '/display_meal';
  }
}, 2000);
```

---

## How to wire the analyze flow in Flask (example - **add only new code**)

Add this endpoint to `app.py` without changing your existing code:

```py
# app.py (append near other route definitions)
from nutrition import get_nutrition_data, parse_food_nutrients

@app.route('/analyze', methods=['GET', 'POST'])
def analyze():
    nutrition_data = None
    if request.method == 'POST':
        meal_text = request.form.get('meal_text')
        if meal_text:
            api_response = get_nutrition_data(meal_text)
            if api_response:
                nutrition_data = parse_food_nutrients(api_response)
    return render_template('analyze.html', nutrition=nutrition_data)
```

This adds a new page that posts back to itself and displays the results.

---

## Security & Rate Limits

- Nutritionix may have rate limits; handle 429 responses and backoff if necessary.
- Do not expose API keys in client-side JS or templates.
- Validate and sanitize user inputs before sending to third-party APIs.

---

## Voice Assistant — Quick Integration Notes

**Start simple with the browser's Web Speech API:**

- Add a `Start Recording` button on relevant pages (meal form or analyzer page)
- Use `SpeechRecognition` to capture user speech and populate form fields or the textarea
- Use `speechSynthesis` to read out generated meal plan or nutrition results

**Minimal example:**

```js
const recognition = new (window.SpeechRecognition || window.webkitSpeechRecognition)();
recognition.lang = 'en-IN';
recognition.onresult = e => { /* populate input */ };
recognition.start();

// TTS
window.speechSynthesis.speak(new SpeechSynthesisUtterance('Here is your meal plan...'));
```

For production-grade voice assistant, consider integrating cloud services (Google, Amazon, Microsoft) or building a turn-taking voice agent backed by your Relay agent.

---

## Add clickable link to PowerPoint slide (brief)

1. Select text or object → right-click → **Link** or press `Ctrl+K`.
2. Choose **Existing File or Web Page** (for external URL) or **Place in This Document** (to target another slide).
3. Enter the destination (e.g., `https://yourapp.com/analyze`) and click **OK**.
4. Test in Slide Show mode.

---

## Running the app locally

1. Ensure virtualenv is activated and dependencies installed.
2. Set environment variables for Nutritionix credentials and optionally Relay URL:

```bash
export NUTRITIONIX_APP_ID="..."
export NUTRITIONIX_APP_KEY="..."
export RELAY_WEBHOOK_URL="https://hook.relay.app/your-webhook"
```

3. Run Flask:

```bash
python app.py
```

4. Visit `http://127.0.0.1:5000/` in your browser.

---

## Troubleshooting

- \*\*No meal shows in \*\*\`\`: Confirm Relay playbook triggers and that your `receive-meal` endpoint is reachable from Relay (publicly accessible or via tunnel like ngrok). Check server logs.
- **Nutritionix returns error**: Check API keys and the request body. Print `response.text` for debugging.
- **CORS / network issues**: Ensure the Relay platform can reach your `/receive-meal` webhook.

---

## Future Improvements

- Pre-fill the analyzer textarea with the generated meal automatically (store in session or add a copy-to-clipboard + “Analyze” redirect with query param)
- Add authentication and user profiles to save meal history and nutrition history
- Visualize nutrition breakdown using charts (matplotlib or client-side chart libraries)
- Add asynchronous tasks (e.g., Celery/RQ) if processing becomes heavy
- Add caching and rate-limit handling for Nutritionix

---

## License & Credits

This project is free to use and modify. Credit external APIs used (Relay.app, Nutritionix).

---

If you want, I can:

- Generate a `requirements.txt` for you
- Create the `analyze.html` template file content
- Add the exact code snippets (copy-paste ready) for `app.py` and `nutrition.py` if you'd like

Tell me which of these you want next.

