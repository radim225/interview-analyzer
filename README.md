# Interview Answer Analyzer

Streamlit app that scores one interview answer with Azure AI Language (sentiment analysis and key-phrase extraction) plus a small set of local rules.

## What it does

The app is a single-page Streamlit UI. You paste an answer to the fixed prompt **“Why should we hire you?”** and click **Analyze**. The app then:

1. Sends the text to Azure AI Language for document-level sentiment analysis.
2. Sends the same text for key-phrase extraction.
3. Checks the answer for a short list of self-doubt phrases.
4. Combines those results into a short verdict.

Credentials come from environment variables or a local `.env` file. The app does not store answers, scores, or keys in the repository.

## Input and output

**Input**

- One free-text answer in the Streamlit text area.
- The Azure request is sent with `"language": "en"`. The prompt and UI copy are in English.

**Output**

After a successful analysis the page shows:

| Section | Source | What you see |
| --- | --- | --- |
| Sentiment | Azure sentiment API | Label (`positive`, `neutral`, `negative`, or `mixed`) |
| Confidence breakdown | Azure sentiment API | Positive, neutral, and negative scores as percentages |
| Key phrases | Azure key-phrase API | Phrases Azure extracted from the answer |
| Verdict | Local rules | One of the messages listed below |

The app also shows a note that Azure can misread negated phrases such as “not the best candidate” as positive.

### How scoring works

Azure returns three confidence scores that sum to 1: `positive`, `neutral`, and `negative`. The verdict uses those scores and a local phrase check. Rules are applied in this order; the first match wins:

1. **Self-doubt phrases** — if the lowercased answer contains any of: `not the best`, `not qualified`, `no experience`, `don't have`, `i'm unsure`, `not confident`. The verdict lists the matched phrases and asks for a more confident tone.
2. **Strong answer** — positive score above `0.65` and negative score below `0.2`.
3. **Too negative** — negative score above `0.3`.
4. **Confident tone** — positive score above `0.5` and neutral score below `0.3`. The verdict notes that clearer examples would help.
5. **Otherwise** — a warning that the answer is on the right track but could be more confident or specific.

Key phrases are displayed for review. They are not used in the verdict.

## Scope and limitations

This is a lightweight prototype for one interview question. It is a demo of calling Azure AI Language from Streamlit, not a hiring tool.

- Only the prompt “Why should we hire you?” is supported. There is no question picker and no multi-question session.
- Scoring is heuristic. Thresholds and the phrase list are hardcoded. They do not measure interview quality, job fit, or factual accuracy.
- Azure sentiment is English-oriented in this app and can miss context, sarcasm, and negation.
- The phrase check is a simple substring match on the lowercased text.
- Empty or very short answers are still sent to Azure. The UI does not validate length or language.
- Failed Azure responses are not handled in the UI; a missing document in the JSON will raise an error.
- Analysis runs only when you click **Analyze**. Nothing is saved between runs.

## Requirements

- Python 3
- An Azure AI Language (or Cognitive Services) resource with a key and endpoint
- Dependencies listed in `requirements.txt`: `streamlit`, `requests`, `python-dotenv`

## Setup

1. Create a Python virtual environment and install dependencies:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Copy the env template and fill in **your** Azure Language resource values (placeholders only — never commit real keys):

   ```bash
   cp .env.example .env
   ```

   Required variables:

   | Variable | Description |
   | --- | --- |
   | `AZURE_COGNITIVE_KEY` or `AZURE_LANGUAGE_KEY` | Subscription key from Azure Portal → your resource → Keys and Endpoint. If both are set, `AZURE_COGNITIVE_KEY` is used. |
   | `AZURE_COGNITIVE_ENDPOINT` | Endpoint URL, e.g. `https://YOUR-RESOURCE.cognitiveservices.azure.com/` |

   If a required value is missing, the app stops and names the missing variable.

3. Run the app:

   ```bash
   streamlit run sentiment_test.py
   ```

`.env` is gitignored. Do not hardcode keys in source, PRs, or screenshots.

## Security

The Azure key and endpoint are read from environment variables or a local `.env` file, which is listed in `.gitignore`, so no credentials are stored in the repository.

When you click **Analyze**, the answer text is sent to your Azure AI Language endpoint. Use a resource you control, and avoid pasting secrets or personal data you do not want processed by that service.

See [SECURITY.md](SECURITY.md) for credential handling and how to report a security issue.
