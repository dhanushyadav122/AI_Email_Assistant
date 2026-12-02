AI Email Assistant

A Flask web app that uses an LLM API (OpenRouter / GPT) to write, summarize and reply to emails. Users can pick the tone and language, get suggested replies, and see their email history.

Live demo: [add your Render link here]

Features
AI-generated email drafts
Tone and language customization
Auto-reply suggestions
Email summarization
Email history (stored in a local JSON file)
Web interface built with HTML and CSS
Tech Stack
Category	Tools
Backend	Python, Flask
Frontend	HTML, CSS
AI	OpenRouter API (GPT models)
Storage	JSON (local file)
Deployment	Render (free hosting)
Version control	Git, GitHub
Screenshots
Home Page

Home Page

Output Screen

Output

Email History

History

Installation and Setup
Clone the repository
bash
git clone https://github.com/dhanushyadav122/AI_Email_Assistant.git
cd AI_Email_Assistant
Create a virtual environment and install dependencies
bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
pip install -r requirements.txt
Add your API key Copy .env.example to a new file named .env and put your own OpenRouter API key in it:
OPENROUTER_API_KEY=your_key_here

Never commit your real .env file or share your API key.

Run the app
bash
python app.py

Then open http://127.0.0.1:5000 in your browser.

How It Works
The user enters an email or a query, and chooses a tone and language.
The Flask backend sends the request to the LLM API through OpenRouter.
The response is shown on the page as a draft, summary or suggested reply.
Each result is saved to emails.json so the user can view their history.
What I Learned
I learned from this project is how to use LLMs, How it works. I learned flask that use to build web-frameworks and applications,and render i used to deploy my app with render.
Future Improvements
Store history in a database instead of a JSON file
Add user login
Add an option to choose between different LLM models

Author
Dhanush Yadav GitHub: dhanushyadav122 LinkedIn: dhanush-yadav




Dhanush Yadav GitHub: dhanushyadav122 LinkedIn: dhanush-yadav

