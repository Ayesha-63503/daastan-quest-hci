# Daastan Quest

UI/UX design project for **Daastan Quest**, a mobile and web AR museum guide with interactive storytelling, built around Pakistan's heritage (Gandhara, Taxila, Mohenjo-daro). HCI course project.

Visitors scan artefacts and plaques, see them restored through the ages, follow AR directions through the galleries, listen to stories, and play quests, quizzes and riddles along the way. This repository holds all design and documentation deliverables: research, flows, wireframes and final UI screens for both the mobile app and the website.

## Features

| Area | What it covers |
|---|---|
| Onboarding and account | Splash and welcome, guest mode, sign up and login (Google OAuth), cloud sync, profile and preferences, permission requests (camera, location, notifications) |
| Scan and AR | Scan an artefact or plaque, manual plaque code entry, "code not found" handling, AR artefact viewer, 3D viewer with hotspots, X-ray inspector |
| Time Machine | Multi-era restoration slider that overlays how an artefact or site looked in the past |
| Navigation | Indoor AR wayfinding, interactive floor plan and heatmap, crowd-aware routes, proximity alerts, facilities finder |
| Tours | Personalised tour recommender, themed and guided tours, group tours and team quests |
| Learn and explore | Exhibit catalogue and artefact details, historical timeline, artefact comparison and swap, glossary, audio guide with transcript and sign-language video, AI heritage storyteller (3D historical character guide) |
| Games and rewards | Scavenger-hunt quests, riddles with hints, trivia quiz, points, levels, collectible badges and leaderboard, kids and family mode |
| Immersive and take-home | Immersive site reconstruction (Taxila, Mohenjo-daro), take-home AR viewer, visit recap and digital souvenir |
| Planning and events | Plan your visit, digital ticket, events calendar and reminders, notification centre |
| Offline and history | Offline journal, downloads and storage manager, visit history |
| Accessibility and help | Accessibility suite setup, inclusive settings, voice-command hands-free mode, help centre, emergency and staff assistance, feedback and visit rating |
| Web extras | Urdu home screen and dark theme variants |

## Where everything is

```
01-discovery/            Research
  affinity-mapping.png
  use-case.png
  personas/              10 user personas
  journey-maps/          3 journey maps

02-srs/
  Final Report.docx      Final project report

03-ia-and-user-flows/    Structure and flows
  information-architecture.png
  user-flows/            Header & Key + 24 user flows (UF-01 to UF-24)

04-wireframes/
  mobile/                41 Balsamiq wireframes (incl. one full-board overview)
  web/                   45 web wireframes (41 screens, some with alternate versions)

05-validation/           Reserved for usability testing and validation material

06-ui/                   High-fidelity designs
  mobile/                App screens PDF, design kit, style guide
  web/                   Website screens PDF

extras/
  brochures/             Promotional brochures
  Dasttan quest  promo ad.mp4   Promo video
```

## Personas

Ten personas cover the main visitor types: gamified social visitor, interactive family planner, heritage researcher / student, heritage educator / curator, accessibility and comfort planner, visual restoration enthusiast, quiz and riddle guide, account and archive organiser, exhibition and event regular, and app and AR companion explorer. Three of them have full journey maps.

## Design assets

The brand design kit and style guide in `06-ui/mobile/` define the logo, colour palette, typography and UI components used across the app and website screens.

## Notes

- Wireframes in `04-wireframes/` are low fidelity; `06-ui/` holds the final designs.
- Some file names keep their original spelling ("Daastan" / "Dastaan") from the source files.
