## Day 5 Lab 5B — Hugging Face Pulls

### Models tested
- `facebook/bart-large-mnli` — zero-shot classification
- `distilbert-base-uncased-finetuned-sst-2-english` — sentiment

### Timing comparison

| | min | avg | Notes |
|---|-----|-----|-------|
| HF Inference API | N/A | N/A | DNS blocked on network — skipped |
| Zero-shot local (Colab) | 1.04s | 1.11s | Download: 22s on first run |
| Sentiment local (Colab) | 0.05s | 0.06s | Download: 5s on first run |

### When to use each (3-line reflection)

1. **API:** for low-volume occasional calls — avoids download. Cold-start risk; blocked on some networks.
2. **Local:** for batch processing 100+ items with predictable latency. Faster after warm-up (sentiment: 0.05s).
3. **Production rule:** if usage exceeds HF free tier (~30K requests/month), self-host. Otherwise use API.