# Newsletter to Podcast Generator 🎙️📰

A powerful automation tool that transforms written newsletters into a rich multimedia experience. Using **NotebookLM** and **advanced search capabilities**, this skill processes text inputs to generate professional summaries, high-density infographics, and engaging podcast-style audio discussions.

---

## ✨ Features

- **Automated Source Enrichment**: Automatically validates URLs in your newsletter and uses web search to find relevant context for topics without links.
- **Author Context Integration**: Incorporates specific author profiles to ensure the generated content maintains the original tone and perspective.
- **Multimedia Output Suite**:
  - **Briefing Doc**: A concise, structured summary of the newsletter.
  - **Professional Infographic**: High-density, square-format visuals suitable for presentations.
  - **Deep-Dive Podcast**: An AI-generated audio oversight that explores "What does the author think?" rather than just listing news.
- **Robust Error Handling**: Automatically finds alternative sources if original URLs are broken or inaccessible.
- **Structured Local Archiving**: Organizes all original inputs, discovered sources, and generated artifacts into date-stamped directories.

---

## 🛠️ Prerequisites

To use this skill, ensure you have:
1. **[NotebookLM MCP Server](https://github.com/google-deepmind/notebooklm-mcp)**: Active and configured in your environment.
2. **Web Search Access**: `search_web` tool capability for source enrichment.
3. **Author Profile**: A `references/author_profile.md` file describing the author's tone and background.

---

## 🚀 How It Works

### 1. Setup & Extraction
The skill takes a newsletter (text or URL), loads the author's profile, and creates a workspace in `outputs/{Author_Name}_{Date}/`.

### 2. Intelligent Source Validation
It scans the content for topics. For every topic found:
- It verifies existing URLs.
- For topics without links, it searches the web for recent, relevant articles to provide context to the AI.

### 3. NotebookLM Processing
A dedicated notebook is created in NotebookLM. The skill uploads:
- The author profile (for tone context).
- The full newsletter text.
- All verified and newly discovered web sources.

### 4. Artifact Generation
The skill triggers the generation of:
- **Summary**: A "Briefing Doc" report.
- **Infographic**: A square, professional visual summary.
- **Podcast**: An Audio Overview focusing on the author's unique perspectives and predictions.

---

## 📂 Directory Structure

```text
newsletter-to-podcast/
├── SKILL_newsletter_to_podcast_generator.md  # Skill definition
├── README.md                                 # This file
├── references/
│   └── author_profile.md                     # Author context & tone guide
├── assets/                                   # Static assets and images
└── outputs/                                  # All generated runs
    └── {Author}_{Date}/
        ├── original_input.txt                # Raw newsletter text
        ├── sources.txt                       # List of all sources used
        ├── Podcast.mp3                       # Generated audio
        └── README.md                         # Links to all generated artifacts
```

---

## 🤖 Usage

This skill is designed to be run by an agentic AI assistant (like Antigravity). Simply provide the newsletter content and ask the agent to process it using the `newsletter-to-podcast` skill.

> "Process this newsletter using the newsletter-to-podcast skill: [Newsletter Text/Link]"

---

*Powered by Google DeepMind's Advanced Agentic Coding and NotebookLM.*
