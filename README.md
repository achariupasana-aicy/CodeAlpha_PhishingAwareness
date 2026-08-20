# CodeAlpha Task 2 — Phishing Awareness Training

An interactive, single-page training module built with plain HTML/CSS/JS
(no build step, no dependencies) for the **CodeAlpha Cybersecurity Internship**.
It teaches people to recognize phishing emails and fake websites through
hands-on interaction rather than a static slide deck.

**[Open `index.html` in any browser to run it — no server needed.]**

## ✨ What's inside

1. **Anatomy of a Phishing Email** — a realistic mock email with six clickable
   "red flag" tags (spoofed domain, urgency, generic greeting, mismatched link,
   fear-based call to action, unverifiable signature). Clicking each one reveals
   a short explanation of *why* it's suspicious.
2. **Social Engineering Tactics** — a reference grid covering the five levers
   attackers rely on: urgency, authority, fear, curiosity, and trust exploitation.
3. **Inbox Simulator** — five realistic scenarios (payroll fraud, GitHub alert,
   CEO gift-card scam, bank e-statement, fake delivery fee). The learner marks
   each as *Phishing* or *Legitimate* and gets instant, explained feedback plus
   a running score.
4. **Best Practices Checklist** — seven concrete, actionable habits (hovering
   links, verifying senders, using MFA, reporting instead of deleting, etc.).
5. **Final Quiz** — five multiple-choice questions with immediate feedback,
   explanations, and an end score, so the training doubles as an assessment.

## 📂 Project Structure

```
CodeAlpha_PhishingAwareness/
├── index.html     # The entire training module (HTML + CSS + JS, self-contained)
└── README.md
```

## 🚀 Usage

No installation required.

```bash
git clone https://github.com/<your-username>/CodeAlpha_PhishingAwareness.git
cd CodeAlpha_PhishingAwareness
open index.html      # macOS
# or just double-click index.html / drag it into a browser tab
```

To host it (e.g. for the LinkedIn video walkthrough required by the internship),
you can serve it with any static host:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

or deploy it for free with **GitHub Pages**: Settings → Pages → deploy from
the `main` branch, root folder.

## 🧠 Why an interactive module instead of a slide deck

The task asks for content that helps people *recognize* phishing emails and
fake websites, not just read about them. Active recall (marking a message as
phishing/legitimate and immediately learning why you were right or wrong)
retains far better than passive reading, which is why this project is built
as a small interactive tool rather than a static presentation.

## 🎨 Design notes

The visual language is intentionally "security console"-coded — a dark navy
background, monospace headers, and a red/amber/green flagging system — so the
*act of flagging something suspicious* is reinforced visually, not just
described in text.

## 🗺️ Possible Extensions

- Add a "build your own phishing email" exercise so learners spot flags from
  the attacker's side too
- Track scores in `localStorage` (or a small backend) for a training cohort
- Add a printable one-page cheat sheet export
- Localize the content for multiple languages

## ⚖️ Disclaimer

All email addresses, names, and scenarios in this module are fictional and
created for training purposes only. This project is for educational use as
part of the CodeAlpha Cybersecurity Internship.

## 📄 License

MIT License — see [LICENSE](LICENSE).

