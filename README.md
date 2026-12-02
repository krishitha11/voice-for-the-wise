# Voice for the Wise

**Live app:** [Open Voice for the Wise](https://krishitha11.github.io/voice-for-the-wise/)

> A friendly, voice-first companion prototype for older adults, with warm conversation, stories, music, reminders, daily check-ins, and family connection features.

**SDG 3: Good Health and Well-Being** · Atria Institute of Technology, Bengaluru  
**Faculty guide:** A Vijay Swaroop (Computer Science Engineering)

![Market Detective Challenge: product survey poster](assets/market-detective-challenge.png)

## The problem

Many older adults, especially those living in care homes, can feel lonely or bored when conversation and entertainment are hard to access. Mainstream smartphones and voice assistants can be difficult to use because of small text, fast voices, unfamiliar menus, and limited regional-language support.

## The app

**Voice for the Wise** is the main project: a warm, accessible browser companion designed around a cream-and-sage visual style, large controls, and spoken prompts. The interactive web demo brings the core experience and supporting family features together in one place.

### Companion features

- **Chat with Wise:** speak or type and receive simple sample replies in English, Hindi, or Kannada.
- **Talk:** hear a friendly spoken response with one tap.
- **Reminders:** select everyday prompts such as taking medicine, drinking water, or calling family, then hear them aloud.
- **Music and stories:** play original sample tunes, hear a short story, and stop playback.
- **Daily check-in:** choose a mood and receive a kind, non-medical response.
- **Daily routine:** follow a simple sequence of activities and mark progress.
- **Memory game:** answer familiar, gentle questions and replay the game.
- **Voice diary:** dictate or type a private sample entry.
- **Events and memories:** revisit family-added memories and upcoming birthdays or festivals.
- **Accessibility settings:** adjust text size and contrast, and try an inactivity check demonstration.
- **Family view:** review demo activity and check-ins, manage trusted-contact access in the prototype, and send a sample text, photo, or recorded voice note to Wise.
- **Help flow:** practice an SOS countdown and cancellation flow.

Language and spoken-output controls are available in the demo. Browser speech recognition and installed voices vary by device. Hindi and Kannada copy is an early draft and should be reviewed by native speakers.

## Try the web demo

1. Clone or download this repository.
2. Open [`web-demo/index.html`](web-demo/index.html) in Chrome or Edge.
3. For microphone features, serve the page from localhost (for example, with VS Code Live Server) and allow microphone access.

The browser demo uses HTML, CSS, and JavaScript. Chat replies are sample, rule-based responses, not generative AI. The interface can fall back to simple local replies when the optional API is unavailable.

## Demo data, privacy, and safety

This is a student prototype. Family view, trusted contacts, alerts, SOS, and inactivity checks are demonstrations; they do not contact real people, call emergency services, or share a user's location. Data is stored in the browser on the device and is not synced to a service. Voice input depends on browser permissions and may use speech services provided by the browser.

Wise is not a medical device or emergency service and does not replace support from family, caregivers, or health professionals. In an emergency, use the local emergency number or ask someone nearby for help.

## Repository contents

| Folder | Contents |
|---|---|
| [`web-demo/`](web-demo/) | Interactive browser prototype |
| [`docs/`](docs/) | Project reports, product survey, presentation, and one-pager |
| [`assets/`](assets/) | Images used in project materials |

## Product survey

The team reviewed 10 products and approaches. Full details are in [`docs/product-survey/`](docs/product-survey/).

| What worked | Where existing options fell short |
|---|---|
| Lively Mobile Plus, CarePredict Tempo, Paro Therapeutic Robot, MedMinder, Intuition Robotics ElliQ | Emergency-only or wearable-only experiences, limited everyday help, or high cost |
| Simple voice interaction and familiar prompts | Confusing menus, robotic replies, limited regional-language support, or little emotional connection |

**Key takeaways:** keep the experience simple, make conversation feel warm, support easy voice interaction, and use technology to make everyday life easier.

## Technology

- **Web demo:** HTML, CSS, and JavaScript, using browser speech recognition, speech synthesis, and audio features where available.
- **Optional chat API:** the project includes a small Python API for rule-based sample replies. The prototype does not connect to an AI provider.
- **Future direction:** continue refining the voice-first companion for accessible devices such as a tablet or smart speaker.

## Roadmap

- [x] Validate the problem and complete product research
- [x] Build an interactive voice companion web demo
- [x] Add English, Hindi, and Kannada sample conversation flows
- [x] Add check-ins, reminders, stories, music, routine, and family-view demonstrations
- [ ] Review Hindi and Kannada wording with native speakers
- [ ] Test usability with older adults and caregivers
- [ ] Improve browser and device support for speech features
- [ ] Explore a wearable only as a secondary backup idea to the app

## Team

| Name | Department |
|---|---|
| Krishitha J (team lead) | CSD |
| K Mahalakshmi | CSD |
| Khushi R | ECM |
| Manya P Gowda | ECE |
| Lokrannjan N D | AIML |
| Nagashree M | ISE |

## License

Released under the [MIT License](LICENSE).
