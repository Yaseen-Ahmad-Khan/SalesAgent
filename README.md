# AI Cold Email Sales Agent

This is a simple AI sales email agent built using the OpenAI Agents SDK, Gemini through LiteLLM, and Resend for sending emails.

The agent writes a cold sales email, creates a subject line, converts the email into HTML, and sends it using Resend.

## Features

* Cold email generation
* Subject line generation
* HTML email formatting
* Email sending using Resend
* Uses Gemini API through LiteLLM
* Prompts can be changed for any business

## Tech Stack

* Python
* OpenAI Agents SDK
* LiteLLM
* Gemini API
* Resend
* dotenv

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Create a `.env` file

Create a `.env` file in the project folder:

```env
GEMINI_API_KEY=your_gemini_api_key_here
RESEND_API_KEY=your_resend_api_key_here
TO_EMAIL=your_verified_resend_email@example.com
```

### 4. Run the notebook

Open `salesagent.ipynb` and run the cells.

The final cell runs the agent:

```python
await Runner.run(Main_agent, "Write a cold email")
```

## How to Customize for Your Business

To use this agent for your own business, edit the prompt variables:

```python
instruction = """
You are a sales agent for a Property Assistance company...
"""
```

Change it according to your business.

Example for a web development agency:

```python
instruction = """
You are a sales agent for a web development agency.
Write a short and professional cold email offering website development services.
Mention that we help businesses create modern, fast, and mobile-friendly websites.
Ask if they would be interested in improving their online presence.
End with: Regards, Your Name.
"""
```

You can also change:

```python
html_instruction
subject_instruction
email_manager_instruction
main_instruction
```

## Important Notes

* Do not upload your `.env` file to GitHub.
* Use `.env.example` to show others which API keys are needed.
* Resend testing with `onboarding@resend.dev` usually only works with your verified signup email.
* If you want to send emails to anyone, verify your own domain in Resend.

## Project Flow

1. Sales Manager asks the Cold Email Writer to write an email.
2. Email Manager receives the email.
3. Subject Writer creates a subject.
4. HTML Converter converts the email into HTML.
5. Resend sends the email.

## License

This project is for learning and educational purposes.
