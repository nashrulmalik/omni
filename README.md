# Multimodal Moderation

A content moderation service for text, images, audio and video, with a chat app where people practise customer service. You play the support agent, an AI plays an unhappy customer, and every message is checked before it reaches the customer.

Built with Pydantic AI and Gemini as a project for Udacity's Generative AI Nanodegree.

## How it works

1. You send a message, a file or a voice recording in the Gradio chat.
2. The FastAPI service sends it to the moderation agent for that content type.
3. The agent returns a structured result: a written rationale and a set of flags.
4. If any flag is raised, the message is blocked and you see why. Otherwise, the AI customer replies.

Each conversation is traced with OpenTelemetry and can be inspected in Phoenix.

| Content | Flags |
|---|---|
| Text | personal information, unfriendly, unprofessional |
| Audio | personal information, unfriendly, unprofessional (plus a transcription) |
| Image | people or personal information, disturbing, low quality |
| Video | people or personal information, disturbing, low quality |

## Evaluation

Unit tests check that the code works. The evals check whether the moderation decisions are right, using:

- **Rule-based checks** that compare the flags with the expected values
- **LLM-as-judge** checks that the rationale makes sense
- **Repeated runs** of each case, because model output varies

In the recorded run, the text agent passed 57 of 60 checks (95%) across three cases, each run five times. This is a small test set, so treat it as a sanity check, not a benchmark. The full output is in [RUN_EVIDENCE.pdf](RUN_EVIDENCE.pdf). There are also evals for images, audio and video, but no recorded results for them yet.

## Run it

You need Python 3.12 or later, [uv](https://docs.astral.sh/uv/) and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/nashrulmalik/omni.git
cd omni
uv sync
cp env.example .env
```

In `.env`:

- Set `GEMINI_API_KEY` to your key.
- Set `USER_API_KEY` to any non-empty value. The chat app uses it to call the moderation API.
- Remove `GOOGLE_GEMINI_BASE_URL`, unless you use a Udacity key.

Then start everything:

```bash
uv run multimodal-moderation
```

| Service | Address |
|---|---|
| Chat app | http://localhost:7860 |
| Moderation API docs | http://localhost:8000/docs |
| Phoenix traces | http://localhost:6006 |

## Tests and evals

Some tests and all evals call the Gemini API.

```bash
uv run pytest
uv run python evals/text/test_cases.py
```

Replace `text` with `image`, `audio` or `video` to run the other evals.

## Limitations

- Files are moderated, but files that pass are not yet forwarded to the AI customer, so it only responds to text.
- The API uses a single static key, which is not suitable for production.

## Credits

Based on starter code from Udacity by Giacomo Vianello. I completed the parts left open in the starter, including agents, tracing, the chat interface and evals.
