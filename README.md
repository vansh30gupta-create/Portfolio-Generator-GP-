# 🤖 AI Portfolio Generator

##  What is this?

AI Portfolio Generator is a web application that automatically creates a
professional portfolio website from a user's resume.

Instead of manually creating a portfolio, the user only needs to provide
their resume in `.txt` format.

The application uses:

- **Flask** for the backend
- **HTML, CSS and JavaScript** for the frontend
- **Gemini AI** to understand and structure the resume
- **Jinja2** to insert the generated information into the portfolio template

---

##  What does it do?

The application follows this process:


Resume.txt
    ↓
Upload Resume
    ↓
Flask reads the resume
    ↓
Resume is sent to Gemini AI
    ↓
Gemini extracts information
    ↓
Gemini returns structured JSON
    ↓
Python processes the JSON
    ↓
Data is inserted into portfolio.html
    ↓
Professional Portfolio is generated

## ⚙️ How to Use


### 1. Install Required Libraries


Open the terminal in the project folder and run:


```bash
pip install Flask python-dotenv google-genai
```
2. Configure the API Key

Create a `.env` file in the project folder.

Add your Gemini API key:
```
gemini_api_key=YOUR_GEMINI_API_KEY
```
3. Run the Application

Run the Flask application:
```bash
python app.py
```
4. Open the Localhost

After running `app.py`, Flask will show a local URL such as:
`
http://127.0.0.1:5000
`

Open this URL in your browser.

5. Upload Your Resume

On the Portfolio Generator webpage:

Select your resume.txt file.
Click Generate.
The resume is sent to Gemini AI.
Gemini extracts the resume information.
The information is converted into JSON.
The JSON data is inserted into portfolio.html.
Your portfolio is displayed in the browser.
🔄
