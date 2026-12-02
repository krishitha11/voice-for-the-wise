# Voice for the Wise

> A friendly voice companion for older adults: warm conversation, gentle check-ins, stories, music and everyday reminders, all through simple voice interaction.

**SDG 3: Good Health and Well-Being** · Atria Institute of Technology, Bengaluru
**Faculty guide:** A Vijay Swaroop (Computer Science Engineering)

![Market Detective Challenge: product survey poster](assets/market-detective-challenge.png)

## The problem

Many elderly people, especially those living in old age homes, feel lonely, bored and emotionally neglected because they don't always have someone to talk to or easy access to entertainment. Smartphones and mainstream voice assistants are too complicated for them (small text, fast voices, language and accent issues, fear of making mistakes), so they end up depending on caretakers even for simple activities.

## Our solution

**Wise** is a simple, voice-first companion that:

- talks to elderly users in a friendly, comforting tone
- offers entertainment (music and short stories)
- gives emotional support through daily check-ins
- reads out reminders (medicine, water, calling family)
- works in **English, Hindi and Kannada**
- uses large text and large buttons, and every button speaks its name aloud

This helps elderly people feel less lonely, more independent and mentally engaged, and eases the workload on caregivers.

## Core MVP

1. Simple voice interaction, with no typing or app navigation needed
2. Emotional companion responses (comforting, encouraging, friendly)
3. Basic entertainment by voice: songs and short stories

Features such as health tracking, caregiver dashboards, mood analytics, news and smart-home integration were deliberately cut from the MVP, because the main value is reducing loneliness through conversation and basic entertainment.

## What's in this repo

| Folder | What it contains |
|---|---|
| [`web-demo/`](web-demo/) | Working web demo of Wise (single HTML page, no install needed) |
| `web-demo/` | The current interactive browser prototype |
| [`docs/`](docs/) | Reports, product survey, presentation and one-pager |
| [`assets/`](assets/) | Images used in this README |

## Try the web demo

1. Download or clone this repo.
2. Open `web-demo/index.html` in **Chrome or Edge**.
3. For voice input (microphone), serve it from localhost, for example with the *Live Server* extension in VS Code, then allow microphone access.

The demo includes **Chat**, **Talk**, **Reminders**, **Music & Stories**, **Daily check-in**, and a **Family view**. It also includes additional prototype screens for emergency help, medicines, family messages, memories, daily routine, a memory game, voice diary, events, and accessibility settings. Language and spoken prompts can be changed from the phone's top bar.

> This is a student demo. Replies are simple samples and do not replace help from family, caregivers or health professionals. Hindi and Kannada text is a first draft and should be checked by a native speaker.

## Product survey (market research)

We studied 10 existing products to see what works and what doesn't. Full details are in [`docs/product-survey/`](docs/product-survey/).

| Worked well | Why it fell short for our users |
|---|---|
| Lively Mobile Plus, CarePredict Tempo, Paro Therapeutic Robot, MedMinder, Intuition Robotics ElliQ | Emergency-only, wearable-only, no practical help, or expensive |

| Failed or less effective | Why it failed |
|---|---|
| Old IVR calling systems, complicated smart-home systems, early rule-based chatbots, expensive companion robots, English-only voice assistants | Confusing menus, no emotional connection, boring or robotic replies, high cost, no regional language support |

**Key takeaways:** keep it simple, emotion connects people, easy voice interaction is the key, and technology should make life easier.

## Tech approach

- **Built so far:** an interactive browser prototype with voice interaction, reminders, stories, check-ins, family-view demonstrations and accessibility settings
- **Planned approach:** voice-first AI companion using speech recognition + text-to-speech, deployed on a tablet or smart speaker
- **Web demo uses:** plain HTML, CSS and JavaScript, with the browser's built-in speech features

## Roadmap

- [x] Problem validation with residents of an old age home
- [x] Product survey and competitor analysis
- [x] Four-screen app prototype and working web demo
- [ ] Refine the unified app experience and test each screen
- [ ] Let people talk to Wise by voice, not only taps
- [ ] Add more languages, checked by native speakers
- [ ] Test with real users and improve

**Version 2 ideas:** multilingual expansion, better emotion detection, caregiver dashboard, personalised memory features, offline voice capability.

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
