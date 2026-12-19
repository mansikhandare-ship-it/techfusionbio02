
```
Event (elder message / overdue task / helper declines)
        │
        ▼
   Coordinator ──► Permission Guard ──► Specialist agent
        │                                    │
        │                                    ▼
        └────────────── Audit log ◄── Action / Escalation
```

### Escalation ladder

1. Ask the best-matched helper
2. Send a reminder
3. Ask the next best helper
4. Ask the whole circle
5. Contact the professional / emergency contact

**Red-flag messages** (for example chest pain or a fall) skip the ladder and alert the emergency contact immediately, with no medical advice given.

## Demo scenarios

1. **Ignored task:** The elder asks for medicine. The first helper sees it but does nothing. After the simulated clock moves forward, the task becomes overdue, the helper's reliability drops, and the next helper is asked.
2. **Helper travelling:** An unavailable helper is skipped automatically and the log explains why, with remote-help suggestions.
3. **Emergency:** The elder reports chest pain. The emergency contact is alerted at once and the dashboard shows a red alert.

The sidebar includes a **simulated clock** (+1 hour / +6 hours), a **Reset Demo** button and a **Mock Mode** toggle so the demo works even without internet or API access.

## Tech stack

- Frontend: React
- Backend: Node.js
- AI: Google Gemini API (language understanding and message writing only)
- Built with: Google AI Studio (Build mode)

## Run locally (Windows)

**Prerequisite:** [Node.js](https://nodejs.org/) (LTS version).

1. Clone the repository and open the folder:
   ```
   git clone https://github.com/YOUR-USERNAME/care-circle.git
   cd care-circle
   ```
2. Install dependencies:
   ```
   npm install
   ```
3. Create a file named `.env.local` in the project folder and add your free Gemini key from [Google AI Studio](https://aistudio.google.com/):
   ```
   GEMINI_API_KEY=your_key_here
   ```
4. Start the app:
   ```
   npm run dev
   ```
5. Open the address shown in the terminal (usually `http://localhost:3000`).

> If the commands differ, check the `scripts` section of `package.json`.
> **Never commit your API key.** `.env.local` is already listed in `.gitignore`.

No key? Turn on **Mock Mode** in the sidebar to run the full demo with ready-made replies.

## Safety and privacy notes

- Care Circle is a **coordination tool, not a medical device**. It does not diagnose or advise.
- All messaging and alerts in# Care Circle

**A calm multi-agent care coordination system for older adults living alone.**

Built for the **Agentic Arena, TECHNEX'26** hackathon.

🔗 **Live demo:** https://care-circle-2.ai.studio/

---

## The problem

Many older adults live independently with nobody checking on them regularly. Their relatives and friends *want* to help, but in practice:

- messages get marked **"seen"** and then forgotten,
- helpers are **travelling** or otherwise unavailable,
- some people **don't have permission** to visit the elder or see private health details,
- and when everyone assumes someone else will act, **nobody does**.

A family WhatsApp group can send messages. It cannot track who actually accepted a task, notice when a helper goes silent, or decide who to ask next.

## Our solution

Care Circle is a team of specialised AI agents that coordinate care between an older adult and a small circle of family, neighbours and professionals.

The key principle: **AI is used for understanding and writing messages. All safety, consent and escalation rules are plain, deterministic code.** The system never gives medical advice. It only coordinates and escalates.

## Key ideas

- **"Seen" is not "accepted".** A task counts only when a helper explicitly accepts it.
- **Route around unavailable people.** Helpers who are away are skipped and remote help is suggested instead.
- **Respect consent.** A helper may be allowed to *visit* but not to *see health details*. The permission guard enforces this before every action.
- **Reliability-aware.** Helpers who repeatedly ignore tasks are asked later in the order. Nobody is shamed, work is simply redistributed.
- **Never fail silently.** If the whole circle fails, the system escalates to a professional or emergency contact and logs why.
- **Explainable.** Every action appears in an audit log with a plain-language reason.

## The agents

| Agent | Responsibility |
|---|---|
| **Coordinator** | Receives every event, routes it to the right agent, and logs it. |
| **Check-in Agent** | Talks to the elder in simple, warm language. Classifies messages as normal, needs help, or red flag. Always states it is not a doctor. |
| **Circle Agent** | Picks the best helper: available, permitted, most reliable, not already tried. Suggests remote help when someone is away. |
| **Accountability Agent** | Tracks tasks (pending, accepted, done, failed). Marks overdue tasks and adjusts reliability scores. |
| **Escalation Agent** | Runs the escalation ladder and immediately alerts the emergency contact on red-flag messages. |
| **Consent & Permission Guard** | Plain-code gate that blocks messages to unavailable or unpermitted people and hides private details. Every block is logged. |

## How it works
 this demo are **simulated**. A real deployment would connect to SMS, calls or WhatsApp.
- The elder controls who can be informed and who can visit. Private details are shared on a need-to-know basis.
- The demo uses fictional people and data only.

## Limitations

- Notifications are simulated, not sent to real phones.
- Data is demo data and is not stored permanently.
- Free Gemini API keys have request limits, so Mock Mode is available as a fallback.

## Future work

- Real SMS, call and WhatsApp integration
- Voice interface and more regional languages for the elder
- Elder-controlled consent dashboard
- Pattern detection across weeks (for example missed check-ins)
- Support for NGOs and community care workers managing many elders
- Fairness balancing so one relative does not carry all the load

## Team

- Gauri Dudhe
- *(add teammate names)*

Jagadambha College of Engineering and Technology, Yavatmal

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
