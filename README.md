# MeetingMind

Paste a meeting transcript and get a summary, the action items with owners, the decisions, or a wider analysis.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/harshitsahu04/MeetingMind---AI-Meeting-Intelligence/blob/main/MeetingMind_AI_Meeting_Intelligence.ipynb)

![MeetingMind with a sample sprint planning meeting loaded](docs/screenshot.png)

## What it does

| Tab | What you get |
|---|---|
| Complete Summary | Overview, topics, decisions, action items, participants and next steps |
| Action Items | Each task with its owner, deadline and priority, plus a table to copy |
| Key Decisions | What was decided, why, by whom, and what it affects |
| Strategic Insights | Themes, risks and suggestions |

Four sample meetings are included: a product launch, a quarterly review, sprint planning and a difficult client call.

## Run it

1. Open the notebook in Colab with the button above.
2. Get a free key from [console.groq.com](https://console.groq.com) and save it in Colab under the key icon as `GROQ_API_KEY`. Without that, the notebook asks for it.
3. Choose **Runtime > Run all**. The last cell shows the app and a temporary public link to it.

The install cell fixes the versions of LangChain and Gradio, because newer ones break this code.

## How it works

Each tab has its own prompt, rather than one prompt trying to do everything. Llama 3.3 70B on Groq does the reading, at temperature 0.3 to stay close to the transcript.

## Limits

- It works from text. It doesn't record or transcribe audio.
- I tried it on the four sample meetings, but its accuracy hasn't been measured. Read the action items before you send them to anyone.
- The transcript is sent to Groq, so leave out anything confidential.

Built by [Harshit Sahu](https://harshitsahuportfolio.vercel.app).
