# AVALIVE

A platform for medical representatives in Tunisia, with four objectives: analyse their training with a talking avatar, find how to present the products better, recommend medical products, and schedule their visits.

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

## Four objectives

| Objective | What it does | How |
|---|---|---|
| 1. Avatar training analysis | A live conversation with an avatar, then data on how the representative performs and how effective the training is | Whisper for speech, Llama 3.1 for the dialogue, MuseTalk for the lips, MediaPipe and emotion models for body and face |
| 2. Product presentation optimization | Statistics that identify treatment lines and product complexity, for better marketing. An avatar also presents the products to a doctor and answers questions | Data study of the medicines, Llama 3.1 with a product knowledge base in ChromaDB |
| 3. Recommendation engine | Medical products recommended from historical data | Session results and product data |
| 4. Visit scheduling optimization | Geospatial and temporal analysis, to make the most of each day of visits, in person or online | OR-Tools for the route, TomTom for traffic, Open-Meteo for weather, a random forest for the type of visit |

## Architecture

![From microphone, camera and data to the report, the products and the visit plan](docs/screenshots/architecture.png)

## Where the code is

- **This branch** holds the first data study (`PI_main.ipynb`) and the project structure.
- **The full application** is in the team repository, on the [`avatarintegrationlive`](https://github.com/Amzilynn/ESPRIT-PI-4DS10-25-26-Co_Win/tree/avatarintegrationlive) branch. Its [`GETTING_STARTED.md`](https://github.com/Amzilynn/ESPRIT-PI-4DS10-25-26-Co_Win/blob/avatarintegrationlive/GETTING_STARTED.md) explains how to run it.

## Team

Eya Guirat, Amal El Jazi, Samar Touil, Ines Moalla, Aziz Jeribi and Rayen Kaddechi.

PIDS project, 4DS10, ESPRIT School of Engineering, 2025 to 2026.
