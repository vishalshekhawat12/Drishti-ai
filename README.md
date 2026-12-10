# Drishti

<p align="center">
	<strong>Prepare with purpose. Walk into your placement drive ready.</strong><br>
	A browser-based placement preparation studio for college students.
</p>

<p align="center">
	<a href="https://vishalshekhawat12.github.io/Drishti-ai/">Live Demo</a>
	&nbsp;·&nbsp;
	<a href="https://github.com/vishalshekhawat12/Drishti-ai">Source Code</a>
</p>

<p align="center">
	<img src="https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white" alt="HTML5">
	<img src="https://img.shields.io/badge/CSS-3-1572B6?logo=css3&logoColor=white" alt="CSS3">
	<img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=111" alt="Vanilla JavaScript">
	<img src="https://img.shields.io/badge/Build%20Step-None-526b55" alt="No build step">
</p>

Drishti helps students practise the moments that matter: aptitude questions, core CS concepts, coding problems, and interview answers. Configure a placement drive or open the interview studio for focused voice practice, then review your progress in one place.

## What You Can Do

| Area | Includes |
| --- | --- |
| **Placement Drive** | Four configurable rounds: Aptitude, CS Core Subjects, DSA Coding, and AI Interview. Set difficulty and question count, or skip a round. |
| **Aptitude & CS Core** | Randomized, difficulty-tagged multiple-choice questions, a countdown timer, answer navigation, and scored results. |
| **DSA Coding** | Practice problems, a code editor, sample solutions, explanations, and self-assessment. |
| **Interview Studio** | Resume-aware prompts, speech synthesis, browser speech recognition, typed-answer fallback, and a session timer. |
| **Room Check** | Check camera and microphone permissions before starting an interview. Devices are not left active after the check. |
| **Profile & Results** | Review round-wise scores, local practice feedback, a Chart.js scorecard, and attempt history. Print the scorecard from your browser. |

> Interview prompts and feedback run locally. They are practice aids, not a live AI interview service or an automated evaluation of your code.

## Run Locally

No package installation, backend, or build step is required.

```bash
git clone https://github.com/vishalshekhawat12/Drishti-ai.git
cd Drishti-ai
```

Open `index.html` in a modern browser. You can also download the repository and open that file directly.

For camera and microphone access, use HTTPS or `localhost` and grant the browser permission when prompted.

## Project Structure

| File | Purpose |
| --- | --- |
| [`index.html`](index.html) | Page structure and links to the stylesheet and application script. |
| [`style.css`](style.css) | Design tokens, component styling, and responsive layouts. |
| [`script.js`](script.js) | Navigation, question banks, timers, scoring, interview prompts, device checks, and local data storage. |
| [`README.md`](README.md) | Project overview and setup guide. |

## Data & Browser Support

- Profile details, preferences, resume text, and attempt history are stored in this browser's `localStorage`; there is no backend account or cloud sync.
- Resume text is used on-device to choose relevant prompts. PDF text extraction is best-effort; pasted text is the reliable fallback.
- Speech features depend on browser support. When speech recognition is unavailable, you can type answers instead.
- Camera and microphone checks require browser permission and a secure context, such as HTTPS or `localhost`.
- Google Fonts, Chart.js, and hero images load from external services and need an internet connection.

## Roadmap

- Optional online storage and account sync for profiles and results.
- More adaptive interview practice and richer feedback.
- Additional coding problems and practice question sets.

## Author

**Vishal Shekhawat** · [@vishalshekhawat12](https://github.com/vishalshekhawat12)
