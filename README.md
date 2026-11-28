# Bob Campana — AI Storytelling Reels Pipeline

An end-to-end AI video production project transforming real-life stories from **Bob Campana's** life into **9:16 vertical short-form reels** (\~65 seconds each), focused on narrative pacing, character consistency across scenes, and a repeatable production workflow.

## Watch the Final Reels (Google Drive)

| \# | Story Title | Duration | Format | Watch Link | 
| ----- | ----- | ----- | ----- | ----- | 
| 1 | **Story 1 — The 1975 Hippie Trail & Beirut War Zone Escape** | 67s | 9:16 Vertical MP4 | [Watch Story 1](https://drive.google.com/file/d/1mFFkenkubOHIZSAPD_uLe6r6GYpUzosG/view?usp=drivesdk) | 
| 2 | **Story 4 — Surviving the 1990 Recession & 800-Degree Firewalk** | 67s | 9:16 Vertical MP4 | [Watch Story 4](https://drive.google.com/file/d/18mKAEXHTUtIK_BQ-r3JxUIRNQFAI1aiu/view?usp=drivesdk) | 
| 3 | **Story 9 — The Restaurant Rollercoaster (Vintage Gardens to Redwood Café)** | 64s | 9:16 Vertical MP4 | [Watch Story 9](https://drive.google.com/file/d/1OMy1fdWsW84mYGLl3qvq5WB-Pe1AtU5D/view?usp=drivesdk) | 

**Full Project Drive Folder:** [Bob_Campana_AI_Reels](https://drive.google.com/drive/folders/1d9lxrRbRiLCU-KEOcyOnH5iR9mN_Zw1Z)

## Story Summaries

* **Story 1 — Beirut War Zone Escape:** A 21-year-old Bob Campana travels the 1975 Hippie Trail across Indonesia, India, and Nepal before his rerouted Pan Am flight lands in civil-war Beirut, forcing a tense tarmac evacuation to Paris and a life-changing return to San Francisco.

* **Story 4 — Surviving the Recession & 800-Degree Firewalk:** Facing a \$8,000 Monday payroll shortfall during the 1990 recession, Bob closes three swimming pool deposits over a single weekend and later walks across 800-degree coals at a Tony Robbins seminar to turn fear into fuel.

* **Story 9 — The Restaurant Rollercoaster:** After his first restaurant (*Vintage Gardens*) fails due to thin margins and staff theft, Bob returns years later with humility and a hospitality-first philosophy to build *Redwood Café* into a thriving fine-dining destination.

## Production Workflow

```
Story Selection → Scene Breakdown (6–7 scenes) → Character Consistency (Reference Portrait)
    → AI Scene Image Generation → Scene-Level AI Video Animation → Crossfade & Audio Assembly → Vertical Export

```

1. **Story Selection:** Selected high-emotion, visually distinct narratives suited for \~60-second vertical reels.

2. **Scene Breakdown:** Divided each story into 7 structured visual beats with clear narrative progression.

3. **Character Consistency:** Anchored every scene illustration to a single reference portrait (`IMG_5950-edited.jpg`) to preserve facial structure, glasses, hair, and wardrobe continuity across 3D/stylized generations.

4. **Image-First Generation:** Generated all scene illustrations prior to video animation for tighter composition, lighting, and visual consistency.

5. **Scene-Level Video Generation:** Animated each scene into a 10-second clip; for scenes requiring subtle still-frame focus (Story 9, Scene 5), applied smooth Ken Burns motion.

6. **Assembly & Export:** Normalized aspect ratio (9:16 vertical), applied 0.5s video/audio crossfades across scenes, and exported web-ready MP4 reels.

## Challenges & Agentic Pipeline Recommendations

* **Key Challenges:** Maintaining character consistency across varied environments (1970s airports, Varanasi ghats, war-torn Beirut, 1990s offices, firewalk), working within free-tier AI video generation limits, and blending still-image motion with AI-animated clips.

* **Agentic Workflow Opportunity:** The pipeline is designed to scale into modular specialized agents:

  1. Story Analysis Agent

  2. Scene Planning Agent

  3. Prompt Generation Agent

  4. Character Consistency Agent

  5. Image Generation Agent

  6. Video Generation Agent

  7. Voiceover Creation Agent

  8. Editing & Quality Assurance Agent

## Suggested Repository Structure

```
bob-campana-ai-reels/
├── README.md
├── docs/
│   ├── Workflow_and_Recommendations.pdf
│   ├── Story1_Beirut_War_Zone_Escape.docx
│   ├── Story4_Firewalk_with_Tony_Robbins.docx
│   └── Story9_Restaurant_Rollercoaster.docx
└── assets/
    ├── reference/
    │   └── IMG_5950-edited.jpg
    └── scenes/
        ├── story1/
        ├── story4/
        └── story9/

```

## Author

**Lavanya**

* Portfolio: [lavu-create.github.io/Portfolio_Lavanya](https://lavu-create.github.io/Portfolio_Lavanya/)

* GitHub: [@lavu-create](https://github.com/lavu-create)