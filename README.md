# Smart AI Cover Letter Generator

*Empowering career progression with tailored cover letters.*

A Streamlit web app that writes a personalised cover letter for a specific job using Google's Gemini model. You can type in your details yourself, or upload your resume as a PDF and let the AI pull your background from it. Pick a tone, generate, and download the letter as a text file.

## Why this exists

Writing a good cover letter for every application is slow, and most people end up reusing a generic one. This app takes the job description plus either your details or your resume and produces a letter aimed at that one role, written around solving the employer's goals rather than just asking for the job.

## Two ways to use it

### 1. Form-based
Best when you want full control. You fill in:

| Field | Notes |
|---|---|
| Your name | |
| Job title | |
| Primary skills | comma-separated, e.g. `Python, Django, REST APIs` |
| Years of experience | slider, 0 to 30 |
| Client's job post description | paste the posting |
| Relevant projects | comma-separated |
| Client name | who the letter is addressed to |
| Start date and deadline | |
| Tone | Formal, Friendly, Persuasive or Confident |

### 2. Resume-based
Best when you want the fastest route. You upload your resume (PDF), paste the job description and pick a tone. The app reads the text from your PDF and uses it as the source of your experience.

Only the first 3,000 characters of the resume are sent to the model, to keep the prompt a sensible size. If your most important experience is further down, put it near the top.

### Both modes
- Gemini writes the letter and it shows in an editable-looking text box
- One click downloads it as `cover_letter.txt`
- Friendly errors for a missing API key, an empty resume or job description, and failed API calls

## Tech stack

| Part | Tool |
|---|---|
| Web app and UI | Streamlit |
| AI model | Google Gemini 1.5 Flash (`google-generativeai`) |
| PDF reading | PyPDF2 |
| Config | python-dotenv |

## Run it

You need Python 3.9+ and a free Gemini API key from [Google AI Studio](https://aistudio.google.com/).

```bash
git clone https://github.com/KhwaishAg/Tailored-CoverLetter-Generator.git
cd Tailored-CoverLetter-Generator/FinalDeliverables/CodeFiles

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements.txt
echo "GEMINI_KEY=your_api_key_here" > .env

streamlit run app.py
```

It opens at http://localhost:8501. Use the sidebar to switch between Home, Form-Based and Resume-Based.

Never commit your `.env` file. It holds your API key.

## How it works

1. `app.py` sets up the page and sidebar and keeps track of which page you're on.
2. The chosen page collects your input.
3. The input is put into a prompt that tells Gemini to act as an experienced freelancer who writes cover letters that win work, and to focus on results for the client.
4. Gemini's reply is shown on screen and offered as a download.

There is no database, and nothing is saved between sessions. Your resume and details are only sent to the Gemini API when you click generate.

## Project layout

```
FinalDeliverables/
  CodeFiles/
    app.py             main app: page setup, sidebar navigation
    homepage.py        home page with the two option cards
    form_based.py      form mode: inputs, prompt, generation, download
    resume_based.py    resume mode: PDF upload, text extraction, prompt, download
    requirements.txt
  Documents/           full project documentation (Word files)
```

### Project documents

The `Documents` folder has the write-up from each phase of the project:

- Brainstorming and ideation
- Requirement analysis (data flow, functional and non-functional requirements, user stories)
- Project planning (work breakdown in phases)
- Project design document (architecture)
- Development (stack, directory structure, how to run)
- Testing (scope, test cases, error handling)

## Limitations and ideas

- Output is plain text, so there is no Word or PDF export yet
- Resume text is cut off at 3,000 characters
- Scanned or image-only PDFs won't work, because the app reads the text layer only
- Some packages in `requirements.txt` (LangChain, LangGraph, Tavily and others) are not used by the current code. They were included while exploring ideas such as researching the company, and can be removed or put to use
- Possible next steps: research the company automatically, save multiple versions, export to `.docx`
