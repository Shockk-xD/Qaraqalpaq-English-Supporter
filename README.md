# Qaraqalpaq English Supporter (AI-Powered Language Learning App)

**Qaraqalpaq English Supporter** is an AI-driven mobile educational application designed to help native speakers of Karakalpak (as well as Uzbek and Russian) learn English through interactive lessons, conversational practice, and speech synthesis.

> **Awarded 94/100** as a Bachelor's Graduation Qualification Work in Software Engineering at Nukus State Technical University (2026).

---

## 🎯 Problem & Motivation
Low-resource languages like **Karakalpak** lack modern, interactive digital tools for language acquisition. Furthermore, general-purpose Large Language Models (LLMs) frequently hallucinate or confuse Karakalpak with closely related Turkic languages (such as Kazakh), resulting in grammatically inaccurate explanations for learners.

## 🏗️ System Architecture & AI Pipeline
To overcome LLM limitations for low-resource languages, I designed and implemented a **two-stage decoupled AI pipeline**:

```mermaid
graph LR
    A[User Input / Query] --> B[Unity Client C#]
    B --> C[Gemini API<br/>Logic & English Generation]
    C --> D[Tilmoch Translation API<br/>English → Karakalpak]
    D --> E[Muxlisa AI TTS / Google TTS<br/>Audio Synthesis]
    E --> B
```

1. **Reasoning & Content Generation (Gemini API):** The prompt is processed in English to leverage the LLM's strongest reasoning and pedagogical capabilities.
2. **Accurate Localization (Tilmoch API):** The generated English output is routed through a specialized neural translation model tailored for Karakalpak/Uzbek, eliminating cross-language hallucinations.
3. **Multimodal Voice Feedback (Muxlisa AI & Google TTS):** Synthesizes natural pronunciation for both English target phrases and native-language explanations.

## 🛠️ Tech Stack
* **Client & Engine:** Unity, C#
* **Asynchronous Programming:** UniTask (non-blocking API orchestration)
* **AI & External Services:** Google Gemini API, Tilmoch API, Muxlisa AI TTS, Google Text-to-Speech
* **Data & Serialization:** RESTful JSON APIs

## 💡 Key Engineering Challenges Solved
* **Mitigating Low-Resource LLM Hallucinations:** Replaced direct Karakalpak prompting with an intermediate English-generation + specialized machine-translation pipeline, drastically improving grammatical accuracy.
* **Latency Optimization:** Implemented asynchronous request chaining (`UniTask`) with local caching of repeated audio/text responses to keep mobile UX responsive on unstable networks.
* **Multi-Language State Management:** Built a clean localization layer supporting seamless switching between Karakalpak, Uzbek, and Russian interfaces.

## 📸 Screenshots

| Home & AI Tutor | Vocabulary | Flashcards |
| :---: | :---: | :---: |
| ![AI Tutor](screenshots/screen1.jpg) | ![Vocabulary](screenshots/screen5.jpg) | ![Flashcards](screenshots/screen9.jpg) |

| Settings | Translator | Tasks |
| :---: | :---: | :---: |
| ![Settings](screenshots/screen6.jpg) | ![Translator](screenshots/screen2.jpg) | ![Tasks](screenshots/screen7.jpg) |

| | | |
| :---: | :---: | :---: |
| ![Screen 3](screenshots/screen3.jpg) | ![Screen 4](screenshots/screen4.jpg) | ![Screen 8](screenshots/screen8.jpg) |

![](screenshots/screen10.jpg)

---

## 🔒 Source Code Notice
*Note: The full source code is kept private due to intellectual property and deployment restrictions. This repository serves as an architectural overview and visual showcase of the project.*
