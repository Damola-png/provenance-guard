# Provenance Guard

A Flask API for AI-generated content detection. Built for creative platforms that need to classify submitted text, score confidence in that classification, surface a transparency label to users, and handle appeals from creators who believe they've been misclassified.

---

## Architecture Overview

A submitted piece of text travels through the following path:

1. **`POST /submit`** receives the text and a creator ID
2. **Signal 1 — Groq LLM Classifier** sends the text to `llama-3.3-70b-versatile` and gets back a score (0.0–1.0) reflecting how AI-like the writing reads semantically
3. **Signal 2 — Stylometric Heuristics** computes three statistical properties of the text (sentence length variance, type-token ratio, punctuation density) and returns a second score (0.0–1.0)
4. **Confidence Scorer** combines both scores into a single weighted confidence value
5. **Transparency Label Generator** maps the confidence value to one of three plain-language label variants
6. **Audit Logger** writes a structured entry to `audit_log.json` capturing every signal score, the final attribution, and the label
7. The response returns `content_id`, `attribution`, `confidence`, and `label` to the caller

An appeal travels a shorter path: `POST /appeal` looks up the original entry by `content_id`, updates its status to `under_review`, appends the creator's reasoning and a timestamp, and returns a confirmation.

```
POST /submit (text, creator_id)
        ↓
Signal 1: Groq LLM Classifier      → llm_score (0.0–1.0)
        ↓
Signal 2: Stylometric Heuristics   → stylo_score (0.0–1.0)
        ↓
Confidence Scorer
   final_score = (llm_score * 0.65) + (stylo_score * 0.35)
   → attribution: likely_ai / uncertain / likely_human
        ↓
Transparency Label Generator → label text (one of 3 variants)
        ↓
Audit Logger → structured JSON entry
        ↓
Response → { content_id, attribution, confidence, label }

POST /appeal (content_id, creator_reasoning)
        ↓
Look up content_id in audit log
        ↓
Update status → "under_review", append reasoning + timestamp
        ↓
Response → { content_id, status, message }
```

---

## Detection Signals

### Signal 1 — Groq LLM Classification

Sends the submitted text to `llama-3.3-70b-versatile` with a structured prompt asking it to score how likely the text is AI-generated. Returns a float 0.0–1.0.

**What it captures:** Semantic and stylistic coherence — hedging language ("it is important to note"), formulaic transitions ("furthermore"), unnaturally even information density. This is the signal that actually reads the meaning of the text.

**Why I chose it:** An LLM can detect the kind of holistic stylistic patterns that statistical measures miss. A sentence can have high variance and still read exactly like GPT output — the LLM catches that.

**What it misses:** It struggles with lightly-edited AI text, highly polished formal human writing (academic papers, legal briefs), and non-native English speakers whose careful phrasing can resemble AI patterns. It's also an AI judging AI, which introduces some circularity.

### Signal 2 — Stylometric Heuristics

Computes three statistical properties in pure Python — no external libraries:

- **Sentence length variance** — AI text tends toward uniform sentence lengths; human writing varies more. Measured as the coefficient of variation across sentence lengths.
- **Type-token ratio (TTR)** — vocabulary diversity. AI text reuses words at a predictable rate; human writing is lexically more diverse. TTR = unique words / total words.
- **Punctuation density** — ratio of punctuation characters to total characters. Human writing tends toward more irregular punctuation (dashes, ellipses, parentheticals); AI text is cleaner.

Each metric is normalized to 0–1 and averaged into a single stylometric score.

**What it captures:** Structural and statistical properties of the text that are independent of meaning. This is the signal that can't be gamed by just writing "human-sounding" sentences.

**What it misses:** It's completely meaning-blind. A haiku or any deliberately uniform, simple human writing scores as AI-like. Also unreliable on texts under ~40 words — not enough data for variance or TTR to be statistically meaningful.

---

## Confidence Scoring

```
final_score = (llm_score * 0.65) + (stylo_score * 0.35)
```

The LLM signal gets higher weight (0.65) because it captures semantic meaning, which is harder to game than surface statistics. The stylometric signal gets 0.35 — useful corroboration, but noisier on short or stylistically unusual text.

### Thresholds

| Score Range | Attribution | Label Variant |
|---|---|---|
| 0.75 – 1.00 | `likely_ai` | High-confidence AI |
| 0.40 – 0.74 | `uncertain` | Uncertain |
| 0.00 – 0.39 | `likely_human` | High-confidence Human |

The thresholds are set asymmetrically on purpose. A false positive — labeling a human's work as AI — is worse than a false negative on a creative writing platform. Requiring a score of ≥0.75 to trigger the AI label means the system needs strong evidence from both signals before accusing a creator. Scores between 0.40–0.74 land in "uncertain" rather than forcing a binary call the system isn't confident enough to make.

### Example Submissions with Different Confidence Scores

**High-confidence case — clearly AI text:**
```
Text: "Artificial intelligence represents a transformative paradigm shift in modern 
society. It is important to note that while the benefits of AI are numerous, it is 
equally essential to consider the ethical implications. Furthermore, stakeholders 
across various sectors must collaborate to ensure responsible deployment."

llm_score: 0.80
stylo_score: 0.4873
confidence: 0.6906 → uncertain
```

**Lower-confidence case — clearly human text:**
```
Text: "ok so i finally tried that new ramen place downtown and honestly? underwhelming. 
the broth was fine but they put WAY too much sodium in it and i was thirsty for like 
three hours after. my friend got the spicy version and said it was better. probably 
wont go back unless someone drags me there"

llm_score: 0.20
stylo_score: 0.4173
confidence: 0.2761 → likely_human
```

The scores move meaningfully between these two inputs (0.69 vs 0.28), and they produce different labels. The AI paragraph landing in "uncertain" rather than "likely_ai" is expected behavior — the stylometric signal partially corrects the LLM's high score because the paragraph has some actual sentence length variation. This is the weighting system working as intended: one signal alone doesn't determine the outcome.

---

## Transparency Labels

Three variants, shown to users based on the confidence score. Exact text:

**High-confidence AI** (confidence ≥ 0.75):
```
⚠️ AI-Generated Content Detected
Our system found strong indicators that this content was likely generated by an AI tool.
Confidence: [X]% · If you created this work yourself, you can submit an appeal below.
```

**Uncertain** (confidence 0.40–0.74):
```
🔍 Attribution Unclear
Our system could not confidently determine whether this content was written by a human or AI.
Confidence: [X]% · This content will remain visible. If you believe this label is incorrect, you can appeal.
```

**High-confidence Human** (confidence ≤ 0.39):
```
✅ Human-Written Content
Our system found strong indicators that this content was written by a person.
Confidence: [X]% · Attribution is based on automated analysis and may not be perfect.
```

For the human label, the displayed percentage is the system's confidence in human authorship (i.e., `1 - confidence_score`), not the raw AI probability score — so a score of 0.28 displays as "72% confident human-written," which is more intuitive to a non-technical reader.

---

## Rate Limiting

Applied to `POST /submit`:

```
10 requests per minute
100 requests per day
```

**Reasoning:** A real creator submitting their own work might send a few pieces in a session — 10 per minute is generous enough for normal use while blocking any script that tries to flood the system with submissions to probe the classifier or exhaust the Groq API quota. 100 per day reflects a realistic upper bound for even a prolific creator; anything above that is almost certainly automated abuse. Both limits are per IP address.

To verify rate limiting is working, send 12 rapid requests and watch for 429 responses after the 10th:

```powershell
1..12 | ForEach-Object {
  $r = Invoke-WebRequest -Uri http://localhost:5000/submit -Method POST `
    -ContentType "application/json" `
    -Body '{"text": "Rate limit test submission.", "creator_id": "ratelimit-test"}' `
    -UseBasicParsing -ErrorAction SilentlyContinue
  Write-Host $r.StatusCode
}
```

Expected output: ten `200` responses followed by two `429` responses.

---

## Appeals Workflow

Any creator can contest a classification by submitting a `POST /appeal` with their `content_id` and a plain-text explanation. The system:

1. Looks up the original entry in the audit log
2. Updates the entry's `status` from `"classified"` to `"under_review"`
3. Appends the creator's reasoning and an appeal timestamp to the log entry
4. Returns a confirmation

Automated re-classification is not implemented — appeals are flagged for human review. A reviewer opening the audit log sees the original attribution, both signal scores, and the creator's reasoning side by side, giving them enough context to make a judgment.

---

## Audit Log

Every submission and appeal is written to `audit_log.json`. Sample entries:

```json
[
  {
    "content_id": "9f37f97e-49b5-4fa5-9b71-9c36feac6948",
    "creator_id": "test-ai",
    "timestamp": "2026-06-30T20:37:03.482011+00:00",
    "attribution": "uncertain",
    "confidence": 0.6906,
    "llm_score": 0.8,
    "stylo_score": 0.4873,
    "label": "🔍 Attribution Unclear\nOur system could not confidently determine whether this content was written by a human or AI.\nConfidence: 69% · This content will remain visible. If you believe this label is incorrect, you can appeal.",
    "status": "under_review",
    "appeal_reasoning": "I wrote this myself for a college essay. I am a non-native English speaker and my writing tends to be formal.",
    "appeal_timestamp": "2026-06-30T20:38:14.322011+00:00"
  },
  {
    "content_id": "29e2268c-ae32-4f5f-9ad2-efa09d819e51",
    "creator_id": "test-human",
    "timestamp": "2026-06-30T20:37:18.508166+00:00",
    "attribution": "likely_human",
    "confidence": 0.2761,
    "llm_score": 0.2,
    "stylo_score": 0.4173,
    "label": "✅ Human-Written Content\nOur system found strong indicators that this content was written by a person.\nConfidence: 72% · Attribution is based on automated analysis and may not be perfect.",
    "status": "classified",
    "appeal_reasoning": null,
    "appeal_timestamp": null
  }
]
```

The full log is accessible via `GET /log`.

---

## Known Limitations

**Non-native English speakers writing formally** are the highest-risk false positive case. Careful, grammatically conservative prose — avoiding contractions, using formal connectives, maintaining consistent sentence length — pattern-matches to AI text on both signals simultaneously. This is the primary reason the "likely_ai" threshold is set at 0.75 rather than 0.5. Even so, a non-native speaker submitting a formal essay could land in "uncertain" when they should be "likely_human." The appeals workflow exists specifically to give these creators a path to contest the label.

**Short texts under ~40 words** produce unreliable stylometric scores. With fewer than 4–5 sentences, sentence length variance and TTR don't have enough data to mean anything. The system handles this gracefully (defaults to 0.5 for single-sentence inputs) but the stylometric signal is essentially noise at that length.

---

## Spec Reflection

**One way the spec helped:** Writing out the three label variants in `planning.md` before touching any code forced me to think through the confidence-to-label mapping as a design problem first. When I went to implement `generate_label()`, I already knew exactly what thresholds I needed and what text to display — there were no implementation surprises because I'd already resolved the UX decisions.

**One way implementation diverged:** The spec assumed the "likely_ai" label would be the most commonly triggered variant. In practice, the stylometric signal consistently pulls scores down from what the LLM alone would produce — the ramen text scored 0.42 on stylometrics even though it's clearly human, because casual writing still has relatively low punctuation density. This means the system trends toward "uncertain" more than I expected, and the thresholds I set in planning.md ended up working well for this reason — a more aggressive threshold would have over-flagged content.

---

## AI Usage

**Instance 1 — Flask app skeleton and Groq signal:** I directed Claude to generate the initial Flask app structure and the `groq_classify()` function, providing my architecture diagram and detection signals spec as context. The generated prompt structure was solid but returned the score embedded in prose rather than clean JSON. I revised the prompt to explicitly require `{"score": 0.0}` format and added `temperature=0.0` to reduce response variance.

**Instance 2 — Stylometric function and confidence scoring:** I provided my Signal 2 spec (three specific metrics, normalization approach, 0.65/0.35 weighting) and asked Claude to implement it. The generated TTR normalization multiplied by 1.5 before clamping, which I kept after verifying it produced better separation between AI and human text on test inputs. The sentence variance normalization used standard deviation directly rather than coefficient of variation — I changed this to CV (std / mean) so that longer sentences with naturally higher absolute variance don't get unfairly penalized.

---

## Setup

```bash
git clone https://github.com/YOUR-USERNAME/provenance-guard.git
cd provenance-guard
python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # Mac/Linux
pip install -r requirements.txt
```

Create a `.env` file in the repo root:
```
GROQ_API_KEY=your_key_here
```

Run the server:
```bash
python app.py
```

---

## API Reference

**`POST /submit`**
```json
{ "text": "string", "creator_id": "string" }
```
Returns: `content_id`, `attribution`, `confidence`, `label`

**`POST /appeal`**
```json
{ "content_id": "string", "creator_reasoning": "string" }
```
Returns: `content_id`, `status`, `message`

**`GET /log`**
Returns: full audit log as JSON array