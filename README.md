# DeafBytes Vision — Echo for Uganda

**A echo-inspired assistive communication ecosystem for Deaf and hard-of-hearing people in Uganda — wearable sign capture, smart-glasses display, and a companion layer for real-time two-way conversation.**

[![Status: vision & code-in-development](https://img.shields.io/badge/status-vision%20%2B%20code--in--development-orange)](#current-development-status)
[![Language: Python (planned)](https://img.shields.io/badge/language-Python%20(planned)-3776AB)](#technology-stack)
[![UgSL recognition: research phase](https://img.shields.io/badge/UgSL%20recognition-research%20phase-red)](#project-roadmap)
[![Wearable ecosystem: Echo for Uganda](https://img.shields.io/badge/wearable%20ecosystem-Dari%20for%20Uganda-lightgrey)](#hardware-direction)

> **Code status — please read first.**
> The previous prototype code has been removed. DeafBytes is now writing **new Echo-based code** for Uganda. This repository currently contains **no working Echo application**. Everything described below — sign capture, UgSL recognition, smart-glasses display, and companion layer — is the **planned Echo ecosystem vision** for Deaf and hard-of-hearing people in Uganda. It is not yet implemented.

> **Inspiration.** DeafBytes Vision is inspired by the wearable communication technology depicted in the Fisk and Maya scene in Marvel's *Echo*, and by **Dari** (Sejoon Kim, Core77) — an assistive communication ecosystem that pairs wearable capture and display devices with a companion layer to enable real-time, two-way Deaf–hearing conversation. DeafBytes is building a Ugandan Echo for Ugandan Sign Language (UgSL) and people with disabilities in Uganda. DeafBytes is independent and is not affiliated with Marvel Studios, Dari, Sejoon Kim, Core77, Meta, Ray-Ban, or any other hardware vendor.

**Jump to:** [Overview](#product-overview) · [Problem](#the-problem-we-are-solving) [Solution](#our-proposed-solution) · [How it works](#how-the-technology-is-intended-to-work) · [Features](#key-features) · [Architecture](#system-architecture) · [Tech stack](#technology-stack) · [Hardware](#hardware-direction) · [Demo](#screenshots-and-product-demonstration) · [Setup](#installation-and-setup) · [Run](#how-to-run-the-prototype) · [Roadmap](#project-roadmap) · [Accessibility](#accessibility-and-inclusive-design) · [Responsible AI](#privacy-and-responsible-ai) · [Status](#current-development-status) · [About](#about-deafbytes) · [Contribute](#contribution-guidelines) · [Contact](#contact-and-links)

---

## Product Overview

DeafBytes is an early-stage Ugandan assistive technology initiative. **DeafBytes Vision — Echo for Uganda** is its proposed **assistive communication ecosystem** for Deaf and hard-of-hearing people in Uganda. Like Dari, DeafBytes Vision is conceived as interconnected pieces rather than a single app:

- a **wearable sign-capture piece** that recognises UgSL signing,
- a **smart-glasses / wearable display piece** that presents captions and sign representation to the conversation partner,
- a **companion device layer** for settings, customisation, and fallback output.

Our long-term goal is an ecosystem that helps a Deaf UgSL signer and a hearing person understand one another in real time — in a classroom, a clinic, a public office, a shop, or a family conversation — without requiring either person to adapt to the other's language.

The product we intend to build is **bidirectional**:

- **UgSL → hearing person:** a wearable captures signing, computer vision recognises the signs, AI interprets meaning and context, and the result is presented as text and/or synthesised speech to the hearing person.
- **Spoken language → Deaf signer:** speech is recognised, processed, and represented back to the Deaf user through a wearable visual interface in a form that respects UgSL rather than treating it as word-for-word English.

This is deliberately **not a captioning-only application**. Captions transcribe spoken language; they do not convey a visual-spatial language such as UgSL. DeafBytes Vision is being designed around sign language as the primary language, with captions as one supporting output rather than the product itself.

### Proposed Echo ecosystem components (vision — code being written)

| Component | Intended role | Status |
|---|---|---|
| **Sign capture** | Wearable or camera surface that sees the signer's hands, face, and upper body | **Planned — code in development** |
| **Interpretation layer** | UgSL recognition and meaning-level translation between UgSL and spoken language | **Planned — code in development** |
| **Wearable display** | Glasses or compatible display showing captions and/or sign representation | **Planned — code in development** |
| **Companion layer** | Phone or device for settings, history, customisation, and fallback output | **Planned — code in development** |

| | |
|---|---|
| **Vision** | Real-time, bidirectional communication between Deaf UgSL users and hearing people through wearable AI. |
| **Today** | No working code. New Echo-based code is being written for Uganda. |
| **Next** | A consent-based UgSL data and recognition programme, followed by a bidirectional interpretation prototype. |
| **Long term** | A wearable Echo ecosystem and companion compute layer that work in low-connectivity, low-cost African settings. |

> **Explicit non-claims.** No smart glasses, AR headset application, EMG armband, contact-lens technology, Meta SDK integration, UgSL recognition model, UgSL dataset, companion mobile app, or field deployment exists in this repository today. The hardware and recognition sections below describe the Echo product direction and research intent, not shipped capability. DeafBytes is not affiliated with Dari, Sejoon Kim, or Core77.

---

## The Problem We Are Solving

For many Deaf people in Uganda, everyday communication depends on the availability of a skilled Ugandan Sign Language interpreter. That availability is uneven — particularly in classrooms, health facilities, police stations, local-government offices, and rural areas. The result is more than inconvenience: it can affect access to education, health information, employment, justice, and personal safety.

Captioning alone does not close this gap. It:

- represents spoken language in written form, which may not be the Deaf person's first or strongest language;
- cannot express UgSL grammar, facial expression, spatial reference, or non-manual features;
- assumes literacy and reading speed that not every user has;
- does little for a Deaf person who signs but does not speak, or for a hearing person who does not sign.

There is also a shortage of tools designed **for UgSL and for Uganda**, rather than adapted from American Sign Language (ASL) or another high-resource sign language. UgSL has its own vocabulary, grammar, regional variation, and community of signers. A credible solution must be built with that community, not merely translated into it.

> We do not claim specific prevalence statistics in this README. Establishing a verified evidence base with Deaf organisations, schools, and UgSL educators is part of the work ahead.

---

## Our Proposed Solution

DeafBytes Vision — Echo for Uganda proposes an **assistive communication ecosystem** that combines computer vision, sign-language recognition, language interpretation, speech technology, and an accessible visual interface — built around UgSL and the Ugandan context.

### Design pillars

| Pillar | What it means |
|---|---|
| **See** | A forward-facing camera or wearable sensor captures the signer's hands, face, and upper body — the full signing space, not just a crop of the hands. |
| **Understand** | Computer vision and a UgSL recognition model interpret continuous signing, including fingerspelling and non-manual features. |
| **Interpret** | AI converts recognised UgSL into meaning in spoken/written language, using context rather than a one-word-to-one-word gloss. |
| **Express** | The system communicates outward through text and speech, and communicates back through a visual sign representation on a wearable or companion display. |
| **Wear** | The experience is designed for glasses or a compatible wearable, with a phone as a possible compute and fallback display layer. |

### What makes the Echo-for-Uganda approach different

- **UgSL-first, not English-first.** UgSL is treated as a language with its own grammar, not as a signed encoding of English.
- **Bidirectional by design.** Most assistive tools stop at captioning. DeafBytes Vision is intended to support both sides of a conversation.
- **Wearable by design.** The target interface is something a person can use in daily life, not a laptop or a tripod-mounted camera.
- **Community-led.** Deaf UgSL users, interpreters, educators, and Deaf-led organisations must shape the data, evaluation, and product decisions.
- **Built for local realities.** Offline-capable inference, low-bandwidth operation, affordable hardware, and repairability are design requirements — not afterthoughts.
- **Augments, does not replace, interpreters.** The goal is to expand access where a human interpreter is unavailable, not to remove human judgement from high-stakes conversations.

### What DeafBytes Vision — Echo for Uganda is — and is not

| DeafBytes Vision **is** | DeafBytes Vision **is not** |
|---|---|
| A proposed assistive communication ecosystem for Deaf and hard-of-hearing people in Uganda | A captioning-only app |
| A UgSL-focused interpretation research and product programme | A finished UgSL recogniser |
| A tool to augment access to education, services, and everyday conversation | A replacement for qualified human interpreters |
| A community-centred African assistive technology initiative | Dari, Sejoon Kim, or a Core77 project |
| A Meta, Marvel, or Ray-Ban product | Dari, Sejoon Kim, or a Core77 product |
| A vision with code being written | A medical device or a certified accessibility product |

---

## How the Technology Is Intended to Work

The target ecosystem has **two complementary communication pathways**. Both are proposed architectures for the Echo code being written. Nothing is yet implemented in this repository.

### Pathway A — Sign language to spoken language

```text
UGSL SIGN LANGUAGE INPUT
        ↓
CAMERA / VISUAL CAPTURE
        ↓
COMPUTER VISION
        ↓
UGSL SIGN LANGUAGE RECOGNITION
        ↓
AI INTERPRETATION
        ↓
WEARABLE DISPLAY / COMMUNICATION INTERFACE
```

```mermaid
flowchart LR
    A[UgSL signing] --> B[Camera / visual capture]
    B --> C[Computer vision<br/>hands · pose · face]
    C --> D[UgSL recognition]
    D --> E[AI interpretation<br/>meaning · context]
    E --> F[Text + synthesised speech]
    F --> G[Hearing conversation partner]

    classDef planned fill:#eef6ff,stroke:#2f6feb,stroke-width:1.5px,color:#0b2a5b;
    classDef research fill:#fff4e5,stroke:#c77700,stroke-width:1.5px,color:#5c3600;
    class A,B,C,D,E,F,G planned;
    class D,E research;
```

| Stage | Intended function | Status |
|---|---|---|
| Sign language input | A Deaf user signs naturally in UgSL | **Planned** |
| Camera / visual capture | Wide-enough capture of hands, torso, and face | **Planned** |
| Computer vision | Hand/pose/face landmark extraction and temporal modelling | **Planned** |
| Sign language recognition | Continuous UgSL recognition, including fingerspelling and non-manual features | **Planned — no model or dataset yet** |
| AI interpretation | Meaning-level translation from UgSL into spoken/written language | **Planned** |
| Wearable display / communication interface | Text, speech, and visual output in a usable form factor | **Planned** |

### Pathway B — Spoken language to sign language representation

```text
SPOKEN LANGUAGE
        ↓
SPEECH RECOGNITION
        ↓
LANGUAGE PROCESSING
        ↓
SIGN LANGUAGE REPRESENTATION
        ↓
WEARABLE VISUAL INTERFACE
```

```mermaid
flowchart LR
    A[Hearing speaker] --> B[Speech recognition]
    B --> C[Language processing<br/>intent · context · simplification]
    C --> D[UgSL representation<br/>grammar · space · non-manual features]
    D --> E[Wearable visual interface<br/>avatar · signing video · structured gloss]
    E --> F[Deaf user]

    classDef planned fill:#eef6ff,stroke:#2f6feb,stroke-width:1.5px,color:#0b2a5b;
    classDef research fill:#fff4e5,stroke:#c77700,stroke-width:1.5px,color:#5c3600;
    class A,B,C planned;
    class D,E planned;
    class D research;
```

| Stage | Intended function | Status |
|---|---|---|
| Spoken language | A hearing person speaks naturally | **Planned** |
| Speech recognition | Convert speech to text | **Planned** |
| Language processing | Understand intent, simplify, and prepare for sign representation | **Planned** |
| Sign language representation | Produce a linguistically meaningful UgSL representation | **Planned** |
| Wearable visual interface | Display the representation to the Deaf user | **Planned** |

### The technically hard parts

We are explicit about these because they are central to the Echo research:

- **UgSL is not English in sign form.** Word order, use of space, classifiers, directionality, repetition, and non-manual features all carry meaning. A word-for-word gloss is not an interpretation.
- **Continuous signing is hard.** Real conversations include co-articulation, fingerspelling, name signs, regional variation, and rapid transitions between signs.
- **Signer-independent generalisation is hard.** A model trained on a small set of signers can fail for different body types, skin tones, clothing, lighting, camera angles, and signing styles.
- **The reverse pathway is harder than captioning.** Generating a valid, understandable UgSL representation is a language-generation problem, not just a text-display problem.
- **Latency matters.** A conversation feels broken if the interpretation lags by several seconds. On-device or edge inference will be important.
- **Evaluation must involve Deaf signers.** Accuracy on a held-out dataset is not enough; comprehension, trust, and usability must be tested with the community.

---

## Key Features

All features below are **planned for the new Echo-based code**. None are implemented in this repository yet.

**Legend:** `Planned` = designed for the Echo code being written · `Research` = long-term investigation with no implementation.

### Planned features

| Capability | Intended outcome | Status |
|---|---|---|
| UgSL data programme | A consent-based, community-governed UgSL dataset with documented licensing and signer diversity. | **Planned** |
| UgSL recognition | A signer-independent baseline for isolated signs, then continuous signing. | **Planned** |
| UgSL interpretation | Meaning-level conversion between UgSL and English, with context and clarification strategies. | **Planned** |
| Reverse pathway | Spoken English → language processing → a valid UgSL representation (avatar, curated signing video, or structured visual form). | **Planned** |
| Wearable interface | A glasses-first or companion-display experience, with a phone fallback. | **Planned** |
| On-device / offline mode | Local inference and offline operation for low-connectivity settings. | **Planned** |
| Conversation UI | Turn-taking, interruption handling, "I didn't understand" repair, and confidence indicators. | **Planned** |
| Accessibility testing | Structured evaluation with Deaf UgSL users, interpreters, and educators. | **Planned** |
| Privacy controls | Consent flows, recording indicators, ephemeral processing, and data-deletion options. | **Planned** |

### Long-term research ambitions

- Real-time, bidirectional UgSL ↔ spoken-language interpretation.
- Smart glasses with an appropriate display and camera field of view for the signing space.
- Custom-built, repairable wearable hardware designed for African price points and conditions.
- On-device multimodal models that can run without reliable cloud connectivity.
- Personalisation for individual signing styles without compromising privacy.
- Rigorous, community-led evaluation of comprehension, trust, and educational outcomes.

> **Not claimed:** contact-lens technology, neural implants, a working Meta integration, a production AR application, or a completed UgSL recognition system. None of these exists in this repository.

---

## System Architecture

### Proposed Echo ecosystem architecture (vision)

This is the architecture we intend to build — a Echo-style ecosystem of wearable capture, interpretation, and display — with companion fallback. All stages are **planned, not implemented**.

```mermaid
flowchart TB
    subgraph INPUT["1 · Sign & speech capture"]
        CAM[Wide-FOV camera<br/>hands · face · torso]
        MIC[Microphone array]
    end

    subgraph PERCEPTION["2 · Perception"]
        CV[Computer vision<br/>pose · hand landmarks · facial expression]
        ASR[Speech recognition]
    end

    subgraph LANGUAGE["3 · Language intelligence"]
        REC[UgSL recognition<br/>temporal model]
        INT[Interpretation layer<br/>UgSL ↔ spoken language]
        NLP[Language processing<br/>intent · context · simplification]
    end

    subgraph OUTPUT["4 · Communication output"]
        TXT[Text / captions]
        TTS[Speech synthesis]
        SIGN[UgSL representation<br/>avatar · signing video · structured visual]
    end

    subgraph WEAR["5 · Wearable experience"]
        GLASS[Smart glasses / AR display]
        PHONE[Phone companion / fallback]
        HAPTIC[Haptic or audio cues]
    end

    CAM --> CV --> REC --> INT
    MIC --> ASR --> NLP --> INT
    INT --> TXT
    INT --> TTS
    INT --> SIGN
    TXT --> GLASS
    SIGN --> GLASS
    TXT --> PHONE
    SIGN --> PHONE
    TTS --> HAPTIC
    GLASS -.->|"feedback, consent, repair"| INT

    classDef planned fill:#eef6ff,stroke:#2f6feb,stroke-width:1.5px,color:#0b2a5b;
    classDef research fill:#fff4e5,stroke:#c77700,stroke-width:1.5px,color:#5c3600;
    class CAM,MIC,CV,ASR,REC,INT,NLP,TXT,TTS,SIGN,GLASS,PHONE,HAPTIC planned;
    class REC,INT,SIGN research;
```

### Proposed deployment model

| Layer | Intended approach | Status |
|---|---|---|
| Capture device | Wearable sign capture or glasses camera, or a phone camera as an interim capture device | Planned |
| Compute | On-device or phone/edge inference first; optional cloud only with explicit consent | Planned |
| Recognition | UgSL model with signer-independent evaluation and confidence reporting | Research |
| Interpretation | Context-aware language model with human-in-the-loop repair | Research |
| Display | In-lens display where available; phone screen as a fallback | Planned |
| Storage | Minimal retention, encrypted where storage is necessary, community-approved data agreements | Planned |

### Current architectural bounEchoes

| Area | Present today? | Notes |
|---|---|---|
| Backend API | No | No server, database, or API layer exists. |
| Mobile app | No | No Android, iOS, Flutter, or React Native code. |
| Web app | No | No frontend. |
| ML training pipeline | No | No model, dataset, training script, or evaluation harness. |
| AR / XR project | No | No Unity, Unreal, OpenXR, WebXR, or Meta SDK project. |
| Hardware abstraction | No | No hardware integration code exists. |
| Tests / CI | No | No test suite, linter configuration, or workflow files. |

---

## Technology Stack

The Echo code being written will use a yet-to-be-finalised stack. **Nothing is implemented yet.**

| Layer | Planned technology | Role | Status |
|---|---|---|---|
| Language | Python 3 | Runs the prototype and Echo components. | Planned |
| Computer vision | OpenCV | Camera capture, face/pose detection, image display. | Planned |
| Speech input | SpeechRecognition | Microphone capture and API client. | Planned |
| Speech-to-text | Google Web Speech API | Converts English audio to text (internet required). | Planned |
| Microphone backend | PyAudio | Required by SpeechRecognition for microphone access. | Planned |
| NLP | NLTK | Tokenisation, stop-word removal, frequency distribution, POS tagging, named-entity recognition. | Planned |
| Sign-language ML | TensorFlow / PyTorch / MediaPipe (candidates) | UgSL recognition model training and inference. | Research — not selected |
| Mobile | Flutter / React Native (candidates) | Companion app for settings, history, fallback. | Research — not selected |
| AR / XR | Unity / OpenXR / Meta SDK (candidates) | Smart-glasses display and spatial interface. | Research — not selected |

> No technology decision is final. The deafbytes code team will select libraries and frameworks based on Ugandan hardware availability, cost, and Deaf-community feedback.

---

## Hardware Direction

DeafBytes Vision — Echo for Uganda is hardware-aware but **not yet hardware-integrated**. No device integration code exists in this repository. The table below distinguishes device classes accurately so that the roadmap does not assume that a headset and a pair of smart glasses are interchangeable.

| Hardware class | What it actually is | Potential role in Echo for Uganda | Current integration |
|---|---|---|---|
| **Meta Quest** (Quest 2 / 3 / Pro class) | A standalone mixed-reality **headset** with passthrough cameras, displays, spatial tracking, and hand tracking. It is a development and spatial-computing environment, not everyday eyewear. | Prototype spatial interfaces, signing avatars, and mixed-reality communication scenes. Useful for research and demos, not for all-day wear. | **None.** No Unity/OpenXR project exists. |
| **Ray-Ban Meta smart glasses** (standard camera/audio line) | Lightweight **camera-and-audio glasses**. The standard Ray-Ban Meta line is not a mixed-reality headset and does not provide a general-purpose AR display or a full 6DoF spatial development environment. | Possible future camera/audio capture surface and spoken-output device, with visual output on a paired phone. Subject to platform access, regional availability, and privacy constraints. | **None.** No SDK integration and no assumption of display capability. |
| **Display-equipped AR glasses** (including future Meta models and compatible devices) | A separate product class with in-lens displays, varying fields of view, sensors, SDKs, and regional availability. Capabilities differ by model and generation. | The intended long-term visual interface for sign representation, captions, and conversation cues. | **None.** Each device must be evaluated individually against its actual SDK and hardware capabilities. |
| **Smartphone companion** | A device most users already own, with camera, microphone, display, connectivity, and compute. | Near-term capture, compute, and fallback display. A realistic bridge while glasses mature. | **None.** No mobile app exists. |
| **Custom wearable** | Future DeafBytes hardware designed around the signing space, battery life, repairability, and African price points. | Long-term product direction. | **None.** No custom hardware design, build, or integration is present in this repository. |

### Compatibility principles

1. **A Quest headset is not a pair of glasses.** Quest offers displays, spatial tracking, and a mature XR development path, but it is bulky and not designed for all-day social use. Ray-Ban Meta glasses are lightweight and socially acceptable but, in the standard line, lack a general-purpose AR display. They solve different problems.
2. **Do not assume camera access.** Third-party access to glasses cameras and sensors is platform- and region-dependent. Any integration must be validated against the current official SDK and terms.
3. **Design for the signing space.** A camera that only sees the hands is insufficient. The capture system must see the face, torso, arms, and hands, and must work at conversational distance.
4. **Keep a fallback path.** A phone companion or audio/haptic cue should keep the user informed when the wearable cannot display or compute.
5. **Evaluate accessibility fit.** Glasses must coexist with hearing aids, cochlear-implant processors, head coverings, prescription lenses, and different signing handedness.
6. **No vendor lock-in by design.** The long-term architecture should abstract capture, inference, and display so that DeafBytes can support multiple compatible devices.

### Hardware constraints we are designing around

- Battery life and thermal limits for continuous camera and model inference.
- Weight and comfort for all-day wear.
- Display legibility outdoors and in low light.
- Camera field of view, frame rate, and low-light performance.
- On-device compute versus privacy and connectivity trade-offs.
- Cost, repairability, spare parts, and local serviceability in Uganda.
- Clear recording indicators and bystander consent.
- Latency low enough for natural turn-taking.

> **No hardware claim:** this repository contains no smart-glasses, AR-glasses, Quest, EMG armband, or custom-wearable build. The section above is a hardware evaluation framework and product direction, not evidence of a shipped device.

---

## Screenshots and Product Demonstration

### Current media status — important

There are **no verified product screenshots or demonstration videos in this repository today**. The previous code has been removed and new Echo-based code is being written.

| Asset | Status |
|---|---|
| `images/images.docx` | **0-byte placeholder.** It contains no images or documentation. |
| Demo screenshots | **None committed.** |
| Demo video | **None committed.** |
| UI mockups | **None committed.** |

To keep this README honest, we do not present mockups as screenshots of a working product.

### External reference examples — Dari ecosystem (Core77 / Sejoon Kim)

The images below are **not** DeafBytes screenshots and are **not** committed to this repository. They are external reference examples from **Dari*, a student assistive-communication concept by Sejoon Kim featured on Core77, shared here only as visual inspiration for the DeafBytes Vision — Echo for Uganda direction. All credit belongs to Sejoon Kim and Core77; DeafBytes has no affiliation with this project.

| | |
|---|---|
| ![Dari title image](https://s3files.core77.com/blog/images/lead_n_spotlight/1838187_title__144469_3UiYBmcF2.jpg) | ![Dari body 1](https://s3files.core77.com/blog/images/body1_1838195.png) |
| ![Dari body 2](https://s3files.core77.com/blog/images/body2_1838216.png) | ![Dari body 3](https://s3files.core77.com/blog/images/body3_1838206.png) |
| ![Dari body 4](https://s3files.core77.com/blog/images/body4_1838205.png) | ![Dari body 5](https://s3files.core77.com/blog/images/body5_1838214.png) |
| ![Dari body 6](https://s3files.core77.com/blog/images/body6_1838193.png) | ![Dari body 7](https://s3files.core77.com/blog/images/body7_1838201.png) |
| ![Dari body 8](https://s3files.core77.com/blog/images/body8_1838200.png) | ![Dari body 9](https://s3files.core77.com/blog/images/body9_1838199.png) |

**Source:** [An Assistive Communication Ecosystem Enabling Real-Time Deaf-Hearing Conversation — Core77](https://www.core77.com/projects/144469/An-Assistive-Communication-Ecosystem-Enabling-Real-Time-Deaf-Hearing-Conversation) · [Project site](https://www.designedbysejoonkim.com/Dari)

### Planned demonstration assets

| Planned asset | What it should show | Status |
|---|---|---|
| `docs/screenshots/Dari-prototype-overlay.png` | The Dari prototype window with a real, licensed gesture image above a consenting participant's face | To be captured |
| `docs/screenshots/console-analysis.png` | Transcript and NLTK analysis in the terminal | To be captured |
| `docs/screenshots/ugsl-recognition.png` | A future UgSL recognition prototype with confidence and landmark overlays | Not yet possible |
| `docs/screenshots/quest-spatial-prototype.png` | A future Quest mixed-reality signing-avatar scene | Not yet possible |
| `docs/demo/Dari-prototype-demo.mp4` | A short, captioned walkthrough of the Dari prototype | To be recorded |

### Media contribution rules

- Obtain written consent from anyone identifiable in a screenshot or video.
- Do not publish recordings of Deaf participants without explicit, revocable consent.
- Do not include bystanders, children, medical information, or location metadata without consent.
- Strip EXIF metadata before committing media.
- Provide descriptive alt text and captions.
- Use only images and sign assets that the project has the right to redistribute.

---

## Project Roadmap

The roadmap is evidence-led. We do not attach dates or performance targets until the underlying data and evaluation agreements exist.

| Phase | Focus | Key outputs | Status |
|---|---|---|---|
| **0 · Code reset** | Remove old prototype; prepare repository for Echo code | Clean repository, this README | **Current** |
| **1 · UgSL foundation** | Community data and recognition research | Consent framework, UgSL lexicon, signer-diverse dataset, isolated-sign baseline, documented evaluation protocol | **Next** |
| **2 · Echo bidirectional prototype** | UgSL → English and English → UgSL representation | Recognition-to-interpretation pipeline, reverse-pathway representation, repair/clarification UI, Deaf-user testing | Planned |
| **3 · Echo wearable and spatial prototype** | Hardware-appropriate experience | Phone companion prototype; Quest mixed-reality signing-avatar scene; evaluation of display-equipped glasses against current SDKs | Planned |
| **4 · Field pilots** | Real-world access | Classroom, health, and public-service pilots with interpreters in the loop; accessibility and privacy audits | Planned |
| **5 · Custom hardware and scale** | Productisation | Purpose-built wearable, local manufacturing/servicing strategy, affordability and repairability work | Long-term |

### Near-term technical priorities

1. **Write the new Echo-based code.** Build the Python prototype for UgSL capture and interpretation, with clear modular structure for wearable, companion, and display layers.
2. **Build the UgSL data and recognition foundation.** Establish a consent-based partnership with Deaf UgSL educators and interpreters, define a lexicon and annotation protocol, and train a signer-independent isolated-sign baseline before attempting continuous interpretation.
3. **Prototype the wearable-agnostic communication loop.** Build a phone-based two-way interface and a Quest spatial scene for sign representation and turn-taking, while treating glasses integration as a separate, SDK-dependent evaluation.

### Open research questions

- How should UgSL grammar, spatial reference, and non-manual features be represented in a wearable interface?
- How can a model generalise across signers, skin tones, lighting, clothing, and regional UgSL variation?
- How should the system signal uncertainty and ask for clarification without disrupting conversation?
- What does "good enough" mean for comprehension, trust, and educational access — and who decides?
- Can inference run on low-power, affordable hardware without sending sensitive camera data to the cloud?
- How can the system avoid surveillance, coercion, and misuse while remaining useful in public spaces?

---

## Accessibility and Inclusive Design

Accessibility is a design requirement, not a compliance checkbox at the end.

### Principles

- **Deaf-led co-design.** Deaf UgSL users, Deaf-led organisations, interpreters, and educators should participate in requirements, data governance, testing, and evaluation.
- **UgSL as a first-class language.** Do not treat English as the default and UgSL as a translation afterthought. Sign order, use of space, classifiers, repetition, and facial expression carry meaning.
- **Non-manual features matter.** Facial expression, mouth morphemes, head movement, and eyebrow position are part of UgSL grammar. A hand-only model is not sufficient.
- **Multiple output modes.** Provide sign representation, text, speech, and non-visual cues such as vibration where appropriate. Never make audio the only fallback.
- **Low-bandwidth and offline-first.** Design for intermittent connectivity and affordable data.
- **Low-cost and repairable.** Accessibility is also economic accessibility. A solution that only works on flagship hardware does not serve most potential users.
- **Compatible with lived reality.** Consider hearing aids, cochlear-implant processors, prescription lenses, head coverings, left- and right-handed signers, low vision, and motor differences.
- **Interpreter augmentation, not replacement.** In high-stakes settings, a qualified human interpreter should remain the preferred option. DeafBytes should make that limitation clear.
- **Accessible documentation and UI.** Target WCAG 2.2 AA for any future companion app, provide captions and transcripts for demo media, and test with assistive technology users.

---

## Privacy and Responsible AI

DeafBytes Vision — Echo for Uganda will handle some of the most sensitive data a person can generate: their face, hands, voice, language, location, and conversations. Privacy and responsible AI are therefore core engineering concerns.

### Current privacy reality

- **No code exists.** There is no audio, video, or data processing in this repository today.
- **No dataset or model is present.** There is no UgSL data collection in this repository, and no trained model that could encode or leak biometric data.
- **No consent flow exists.** When the new Echo code is written, consent flows must be built in from day one.

### Responsible AI commitments for the Echo product we intend to build

| Principle | Intended practice |
|---|---|
| **Consent** | Explicit, informed, revocable consent for participation, recording, and data use. Separate consent for research, product improvement, and public demonstration. |
| **Data minimisation** | Process only what is needed. Prefer ephemeral, on-device inference over uploading raw camera or audio streams. |
| **On-device first** | Default to local processing; use cloud services only with a clear, user-visible choice. |
| **Community data governance** | Data agreements shaped with Deaf organisations, including ownership, licensing, access, and benefit-sharing terms. |
| **Protection of minors** | Guardian consent plus participant assent for any work involving children; strict limits on retention and publication. |
| **Ugandan law and norms** | Design toward Uganda's Data Protection and Privacy Act, 2019 and applicable institutional research-ethics requirements. Do not claim certification or compliance before it has been independently assessed. |
| **Bias evaluation** | Test across signers, skin tones, ages, genders, body types, clothing, lighting, camera angles, and regional UgSL variation. Report disaggregated results where possible. |
| **Human oversight** | Make uncertainty visible, support clarification, and avoid autonomous use in medical, legal, disciplinary, or safety-critical decisions. |
| **Transparency** | Clearly tell conversation partners when interpretation is AI-mediated. Do not covertly record or translate. |
| **Security** | Encrypt stored data, limit retention, restrict access, and provide deletion. Threat-model the wearable and companion app. |
| **No surveillance** | Do not build always-on recording, face identification, emotion inference, or covert monitoring. Recording indicators must be meaningful. |
| **Synthetic signing** | Clearly label generated sign output and avoid using a person's likeness or signing style without consent. |
| **Open evaluation** | Publish evaluation methods and limitations, including failure modes, not only headline accuracy. |

### Non-claims

This repository does not demonstrate regulatory compliance, ethical approval, dataset consent, security certification, or a completed privacy impact assessment. Those must be established before any field deployment or data collection.

---

## Current Development Status

**Stage:** vision and code-in-development. The previous prototype code has been removed. New Echo-based code for Uganda is being written.

**Documentation status:** this README was verified against the repository contents on **4 December 2026**. The repository contains no application code; all features described are planned for the Echo code being written.

| Area | Status |
|---|---|
| English speech recognition | **Planned** (not in repository) |
| UgSL text analysis | **Planned** (not in repository) |
| Webcam face detection | **Planned** (not in repository) |
| UgSL recognition | **Planned — no model or dataset** |
| UgSL dataset | **None in this repository** |
| Trained model | **None** |
| UgSL → English interpretation | **Planned** |
| English → UgSL representation | **Planned** |
| Wearable / smart glasses | **Planned** |
| Quest / OpenXR / Unity project | **None** |
| Mobile or web application | **None** |
| Backend / API | **None** |
| Automated tests / CI | **None** |
| `requirements.txt` / packaging | **Not present** |
| Screenshots / demo video | **None** |
| License file | **Not present** |
| Deaf-user testing / field trial | **None documented** |

---

## About DeafBytes

DeafBytes is an early-stage, African-led assistive technology initiative focused on communication access for Deaf and hard-of-hearing people. Our starting point is Uganda and Ugandan Sign Language. Our ambition is to build technology that is designed with, not merely for, the communities it serves.

**Vision:** To create a future powered by innovative, intelligent, and inclusive technologies that transform lives, industries, and communities.

**Mission:** To research, design, and develop innovative technology solutions that solve real-world challenges, enhance human experiences, drive efficiency, and make technology accessible to everyone.

**Approach:** At DeafBytes, we believe technology should be driven by real-world challenges, human needs, and the desire to make life better. Our approach is centred on identifying problems, exploring possibilities, and engineering practical, intelligent, and scalable solutions that create meaningful impact.

**Fellowship context:** this repository accompanies DeafBytes' application to the **Mastercard Foundation EdTech Fellowship — Uganda Cohort 2**. It is intended to show both the scale of the Echo vision and the discipline of an early technical team that documents its gaps rather than hiding them.

**What we are looking for:** partnerships with Deaf-led organisations, UgSL educators and interpreters, accessibility researchers, schools for Deaf learners, and hardware or edge-AI collaborators who can help build and evaluate the next stage.

---

## Contribution Guidelines

Contributions are welcome, especially from Deaf UgSL users, interpreters, educators, accessibility researchers, and engineers working on low-resource computer vision or on-device AI.

### Before you contribute

- Open an issue to describe the change, especially for new features, dependencies, or data.
- For bug reports, include your operating system, Python version, package versions, steps to reproduce, expected behaviour, actual behaviour, and relevant logs. Remove personal data, audio, images, and secrets.
- For accessibility feedback, describe the barrier and the context in which it occurs. Lived experience is a valid and important form of expertise.
- Do not upload sign-language recordings, biometric data, personal information, or assets you do not have permission to share.
- Do not add a new dependency without explaining why it is necessary and how it will be maintained.

### Community expectations

- Respect Deaf-led decision-making and UgSL expertise.
- Do not present a demo as a finished interpreter.
- Do not make claims about accuracy, deployment, or partnerships without evidence.
- Credit contributors, interpreters, participants, and data partners appropriately.
- Follow the project's privacy and consent rules in every public contribution.

There is not yet a formal `CONTRIBUTING.md` or `CODE_OF_CONDUCT.md`; this section is the interim guide. Adding those documents is a recommended repository improvement.

---

## Contact and Links

| Resource | Link |
|---|---|
| GitHub repository | [timoteewo404/AugmentedRealitySL](https://github.com/timoteewo404/AugmentedRealitySL) |
| Issues and bug reports | [GitHub Issues](https://github.com/timoteewo404/AugmentedRealitySL/issues) |
| Repository maintainer | [@timoteewo404](https://github.com/timoteewo404) |

For partnership enquiries, UgSL data collaboration, accessibility research, or fellowship questions, please open a GitHub issue with a clear subject line. This repository does not currently list a public email address or project website; those should be added when available.

Please do **not** post biometric data, sign-language recordings, personal information, or security-sensitive details in a public issue. If you need to report a security or privacy concern, contact the maintainer through GitHub first and request a private channel.

### Acknowledgements

DeafBytes Vision — Echo for Uganda is inspired by the communication technology depicted in Marvel's *Echo*, and by assistive-ecosystem concepts such as Echo (Sejoon Kim, Core77). We are grateful to Deaf communities, UgSL users, interpreters, and educators whose language and expertise must shape this work. Product and company names mentioned in this README are the property of their respective owners; their mention does not imply affiliation or endorsement.

---

## License

This project is licensed under the [Apache License 2.0 License](LICENSE).


---

<p align="center">
  <strong>DeafBytes Vision — Echo for Uganda</strong><br/>
  Communication without barriers. Built with the Deaf community, from Uganda.<br/>
  <em>Vision · Code-in-development · Community-centred</em>
</p>
