<div align="center">

# Cultural Chronicles — A Virtual Reality Journey Through History and Heritage

**Explore the Past. Experience the Culture. Discover History Beyond Textbooks.**

![Unity](https://img.shields.io/badge/Unity-3D-000000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Scripting-512BD4?style=for-the-badge)
![Virtual Reality](https://img.shields.io/badge/Virtual%20Reality-Immersive-0A7EA4?style=for-the-badge)
![Unity UI](https://img.shields.io/badge/Unity%20UI-Spatial%20Interface-4B5563?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Education%20%26%20Heritage-B45309?style=for-the-badge)

</div>

## Prototype / Demo Video

<div align="center">

[![Watch Demo](https://img.shields.io/badge/%E2%96%B6%20Watch%20Demo-Prototype%20Video-DC2626?style=for-the-badge)](https://drive.google.com/drive/folders/1Ua_u4x4zVEwcYezAOE5kjdw1m0TqAJWl?usp=sharing)

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Proposed Solution](#proposed-solution)
- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [Functional Modules](#functional-modules)
- [System Architecture](#system-architecture)
- [Application Workflow](#application-workflow)
- [Technology Stack](#technology-stack)
- [Technical Implementation](#technical-implementation)
- [Innovation and Uniqueness](#innovation-and-uniqueness)
- [Traditional Learning vs Cultural Chronicles](#traditional-learning-vs-cultural-chronicles)
- [Screenshots and Interface Preview](#screenshots-and-interface-preview)
- [Getting Started](#getting-started)
- [Real-World Applications](#real-world-applications)
- [Advantages and Limitations](#advantages-and-limitations)
- [Future Enhancements](#future-enhancements)
- [Skills Demonstrated](#skills-demonstrated)
- [Developer Information](#developer-information)
- [Acknowledgements](#acknowledgements)

---

## Project Overview

**Cultural Chronicles** is an immersive Virtual Reality application that turns historical and cultural education into an interactive digital experience. It brings together an interactive globe, a map of India, century-based navigation, 3D environments and audio narration, so that learners can explore heritage instead of only reading about it.

## Problem Statement

Conventional history and culture education has several limitations:

- It depends heavily on textbooks and static images.
- Historical periods and cultural change are difficult to visualise.
- Learners have few opportunities for immersive, interactive study.
- Distance and cost restrict visits to heritage locations.
- Passive formats can limit engagement, especially among younger learners.

## Proposed Solution

A VR-based learning platform built around a structured exploration journey:

**Globe Exploration → Geographical Selection → Century Selection → Cultural Exploration → Audio-Assisted Learning**

The goal is to bridge theoretical historical knowledge and experiential learning.

## Project Objectives

- Develop an immersive educational VR application.
- Improve engagement in historical and cultural learning.
- Enable interactive geographical exploration.
- Introduce century-based historical navigation.
- Present cultural information through audio narration.
- Design intuitive, user-friendly spatial interfaces.
- Demonstrate the potential of VR in education and digital heritage preservation.

---

## Key Features

### Interactive 3D Globe
The starting point of the journey. The globe gives a geographical view of the world and acts as the entry point for regional exploration.

### Indian Map Exploration
Users move from the globe to a map of India, which forms the foundation for discovering the country's historical and cultural heritage.

### Century Selection System
A dedicated **Select Century** interface adds a time dimension, offering options from the **15th to the 28th century**.

> **Note:** A century appearing in the menu does not mean that a complete environment exists for it. Options beyond the present century are not verified historical content.

### Immersive Cultural Exploration
The application aims to present cultural and historical information spatially, within a virtual environment.

### Audio Narration
Narration gives context while users interact with the environment and supports digital storytelling.

### VR-Based User Interface
The interface is designed around intuitive navigation, readable elements, clear visual hierarchy, interactive selection and a simple exploration flow. Users make choices and steer their own path, which encourages active learning.

## Functional Modules

| Module | Responsibility |
|---|---|
| Globe Exploration | Provides the initial geographical interface |
| Map Navigation | Supports navigation to the Indian map |
| Century Selection | Provides time-period selection options |
| Cultural Exploration | Presents the intended immersive learning experience |
| Audio Narration | Communicates contextual information |
| UI and Navigation | Supports movement between application stages |

---

## System Architecture

This is a conceptual view of the major components, not a script-level dependency diagram.

```mermaid
flowchart TD
    User[User] --> Interaction[VR Interaction Layer]
    Interaction --> UI[User Interface and Navigation]

    subgraph Unity[Unity Application Environment]
        UI --> Geo[Geographical Navigation]
        Geo --> Globe[Interactive Globe]
        Geo --> Map[Indian Map Interface]
        UI --> Century[Century Selection]
        Century --> Explore[Cultural Exploration Environment]
        Explore --> Audio[Audio Narration]
    end
```

## Application Workflow

```mermaid
flowchart TD
    A[Launch Cultural Chronicles] --> B[Interactive 3D Globe]
    B --> C[Indian Map]
    C --> D[Century Selection Interface]
    D --> E[Select a Century]
    E -.-> F[Associated Exploration Experience]
    F -.-> G[Contextual Narration]
    G -.-> H[Continue Learning]
```

**Legend:** Solid arrows show the core navigation flow. Dashed arrows show the intended learning experience, whose content coverage may vary or be incomplete for some selections.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Unity 3D | Virtual environment and application development |
| C# | Application logic and interaction scripting |
| Virtual Reality | Immersive educational experience |
| Unity UI | Navigation and selection interfaces |
| 3D Assets | Globe, geographical representation and virtual environments |
| Audio System | Narration and contextual information |

## Technical Implementation

| Concept | Application in Cultural Chronicles |
|---|---|
| Component-based development | Unity's component architecture provides the basis for organising interactive objects, UI elements and environments |
| Interaction management | User selections move the application between stages |
| Geographical navigation | A structured progression from global to regional exploration |
| Time-based navigation | Century selection adds a temporal dimension |
| Spatial UI/UX | Interfaces are designed for use inside a virtual environment, not a flat desktop screen |
| Audio integration | Narration supports contextual learning and storytelling |
| Modular design | Exploration, century selection, presentation, narration and navigation can be treated as separate modules |

## Innovation and Uniqueness

- **Geography and time together:** location-based navigation and century selection in one experience.
- **Experiential learning:** a VR alternative to relying only on textbooks.
- **Immersive storytelling:** virtual environments combined with narration.
- **Active discovery:** users navigate heritage content themselves.
- **Extensible concept:** it could grow to cover more countries, regions, monuments and periods.

## Traditional Learning vs Cultural Chronicles

| Traditional Approach | Cultural Chronicles |
|---|---|
| Textbook-based learning | VR-based exploration |
| Static images | Interactive 3D representation |
| Conventional geographical maps | Virtual geographical navigation |
| Linear historical chapters | Century-based selection |
| Passive information consumption | User-driven exploration |
| Written explanations | Audio-assisted learning |
| Physical heritage visits | Potential virtual heritage experiences |

---

## Screenshots and Interface Preview

| Interface | Preview |
|---|---|
| Interactive 3D Globe | _Screenshot to be added_ |
| Indian Map | _Screenshot to be added_ |
| Select Century | _Screenshot to be added_ |
| Cultural Exploration | _Screenshot to be added_ |

<!--
To add screenshots, save them in docs/screenshots/ and replace each placeholder, for example:
![Interactive 3D Globe](docs/screenshots/globe.png)
-->

## Getting Started

### Prerequisites

- Unity Editor: `ADD_UNITY_VERSION`
- VR headset: `ADD_SUPPORTED_HEADSET`
- XR packages or SDKs: `ADD_REQUIRED_PACKAGES`

### Installation

1. Clone the repository:
   ```bash
   git clone YOUR_REPOSITORY_URL
   ```
2. Add the project folder in Unity Hub.
3. Open it with the Unity version listed above.
4. Open the starting scene: `ADD_SCENE_PATH`
5. Configure the headset: `ADD_DEVICE_SETUP_STEPS`
6. Press **Play**, or build for the target platform: `ADD_BUILD_STEPS`

---

## Real-World Applications

Potential applications include:

- History and cultural studies in schools and colleges
- Virtual museums and digital heritage exhibitions
- Educational tourism and remote heritage exploration
- Cultural awareness and heritage preservation programmes
- Interactive educational laboratories

## Advantages and Limitations

### Advantages

- Offers an interactive, participatory approach to history.
- Combines geographical and time-based exploration.
- Uses both visual and auditory learning.
- Demonstrates a practical use of immersive technology in education.
- Provides a foundation for scalable virtual learning experiences.

### Limitations

- A complete VR experience requires compatible hardware.
- Historical accuracy depends on the quality of the educational content.
- Detailed historical environments take significant development effort.
- Cultural content is limited to the implemented locations and periods.
- Learning effectiveness has not been formally validated.
- The application should complement, not replace, verified historical resources.

## Future Enhancements

The following are **proposed** and not yet implemented.

| Area | Proposed Enhancements |
|---|---|
| Content | More countries and regions, detailed monument reconstruction, interactive timelines, verified historical database integration |
| Interaction | AI-powered virtual tour guide, voice interaction, interactive historical characters, multilingual narration |
| Learning | Gamified quizzes and assessments, personalised learning pathways, student progress tracking |
| Platform | Virtual museum exhibitions, multiplayer exploration, Augmented Reality heritage exploration, standalone headset deployment |

---

## Skills Demonstrated

| Category | Skills |
|---|---|
| Development | Unity development, Virtual Reality development, C# programming, application navigation |
| Design | Interactive application design, spatial UI/UX, geographical interface design |
| Integration | 3D environment integration, audio integration |
| Professional | Educational technology development, creative problem-solving, immersive digital storytelling |

## Developer Information

**Shamira Shaheen S**<br>
B.E. Computer Science and Design<br>
Sona College of Technology

[![GitHub](https://img.shields.io/badge/GitHub-Shamira2102-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Shamira2102)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-shamirashaheen-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/shamirashaheen/)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shamirarahim05@gmail.com)

## Acknowledgements

- `ADD_MENTORS_OR_FACULTY`
- `ADD_3D_ASSET_SOURCES_AND_LICENCES`
- `ADD_AUDIO_AND_HISTORICAL_CONTENT_SOURCES`

---

<div align="center">

**Cultural Chronicles** — Discover History Beyond Textbooks.

</div>
