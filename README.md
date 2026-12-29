# AVALIVE

A platform for medical representatives in Tunisia. They practice a visit with a talking avatar, get a detailed evaluation, see which products to work on, and follow the best route for the day.

![Training room: the avatar, the camera of the representative and the conversation](docs/screenshots/training.png)

**Made with** React, Three.js, Tailwind CSS, FastAPI, MySQL, Llama 3.1, Whisper, MuseTalk, MediaPipe, ChromaDB and OR-Tools.

## The app

| | |
|---|---|
| ![Evaluation of a session](docs/screenshots/evaluation.png) | ![Suggested products](docs/screenshots/products.png) |
| **Evaluation:** a score for attention, confidence, posture and fluency, with what to improve | **Products:** suggestions based on how the last sessions went |
| ![Route of the day on a map](docs/screenshots/route.png) | ![Presentation room for a doctor](docs/screenshots/presentation.png) |
| **Route:** visits in order, with traffic and weather | **Presentation room:** a doctor talks with the avatar about a product |

![Administration dashboard](docs/screenshots/admin.png)

**Administration:** representatives, doctors, pharmacies, products and statistics in one place.

*Faces and names of real people are blurred in these pictures.*

## Four parts

| Part | What it does | How |
|---|---|---|
| Training | A live conversation with an avatar, then an evaluation | Whisper for speech, Llama 3.1 for the dialogue, MuseTalk for the lips, MediaPipe and emotion models for body and face |
| Presentation | An avatar that presents the products to a doctor and answers questions | Llama 3.1 with a product knowledge base in ChromaDB |
| Recommendation | Products suited to each representative | Session results and product data |
| Visit planning | Best order of the visits, in person or online | OR-Tools for the route, TomTom for traffic, Open-Meteo for weather, a random forest for the type of visit |

## Architecture

![From microphone, camera and data to the report, the products and the visit plan](docs/screenshots/architecture.png)

## Where the code is

- **This branch** holds the first data study (`PI_main.ipynb`) and the project structure.
- **The full application** is in the team repository, on the [`avatarintegrationlive`](https://github.com/Amzilynn/ESPRIT-PI-4DS10-25-26-Co_Win/tree/avatarintegrationlive) branch. Its [`GETTING_STARTED.md`](https://github.com/Amzilynn/ESPRIT-PI-4DS10-25-26-Co_Win/blob/avatarintegrationlive/GETTING_STARTED.md) explains how to run it.

## Team

Eya Guirat, Amal El Jazi, Samar Touil, Ines Moalla, Aziz Jeribi and Rayen Kaddechi.

PIDS project, 4DS10, ESPRIT School of Engineering, 2025 to 2026.
