# aiportfolio

My AI engineering portfolio. It shows what I built, how each system works, and the numbers behind it.

**[Open the site](https://codeby-dani.github.io/aiportfolio/)**

## What is on it

| Project | What it does | Result |
|---|---|---|
| Ad reporting agent (Anagata, Tokyo, contract) | Turns a chat request into a finished ad report, using RAGFlow, an LLM and four platform APIs | Pipeline runtime from 3 minutes to under 40 seconds, delivered to two Japanese media clients |
| [berkas](https://github.com/codeby-dani/berkas) (team of two) | Prepares an application and only writes claims it can trace to your own files. Google ADK, Gemini, Cloud Run | 67 tests, run by GitHub Actions on every push |
| Rara (solo demo, dummy data) | Books property viewings by voice and WhatsApp with n8n and ElevenLabs | 8 scenarios tested in real calls, 4 bugs found and fixed |
| [EVE](https://github.com/cabbbbsss/EVE) (team of five) | iOS app that reminds you of small things at the right moment | I was project manager and built the Calendar, Locations, History and Settings screens |
| IoT energy monitoring (internship) | Collects data from 15 machines and forecasts energy use | Adopted company-wide, with an [IEEE paper](https://doi.org/10.1109/SOFTT67007.2025.11213094) |

## How the site is made

One `index.html` file with the CSS inside it. There is no framework and no build step. GitHub Pages serves it from the `main` branch, so a push to `main` updates the site. I built it with Claude Code.

It also has a `Person` schema (JSON-LD), so search engines and AI assistants can read who I am and what I work on.

## Run it locally

```sh
git clone https://github.com/codeby-dani/aiportfolio.git
cd aiportfolio
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Contact

[LinkedIn](https://www.linkedin.com/in/danimuhammad) · [GitHub](https://github.com/codeby-dani)
