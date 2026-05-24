# AI Story Weaver — Multi-Agent Interactive Fiction Engine

An AI-powered interactive fiction engine that uses a **4-agent pipeline** to generate branching narrative stories in real-time.

## Architecture

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│    🎯 Plot    │ →  │   🌍 World   │ →  │  👤 Character │ →  │  💬 Dialogue │ →  │   📖 Final   │
│   Architect   │    │   Builder    │    │    Forge     │    │   Crafter    │    │   Chapter    │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
```

### Agent Roles

| Agent | Role | Responsibility |
|-------|------|---------------|
| **Plot Architect** | Story Structure | Designs conflict arcs, plot twists, pacing, and narrative tension |
| **World Builder** | Environment | Creates settings, atmosphere, rules of the world, and sensory details |
| **Character Forge** | Characters | Develops protagonist traits, motivations, relationships, and character growth |
| **Dialogue Crafter** | Conversation | Writes natural dialogue, internal monologue, and character voice |

## Features

- 🎭 **6 Genres**: Fantasy, Sci-Fi, Mystery, Horror, Romance, Cyberpunk
- 🔀 **Branching Choices**: 3 choices per chapter, shaping the narrative
- 📊 **Live Stats**: Word count, chapters, choices tracking
- 🏗️ **Pipeline Visualization**: See each agent's role in real-time
- 📱 **Mobile Responsive**: Works on any device
- 🎨 **Light Theme**: Clean, accessible design

## Tech Stack

- **Frontend**: Vanilla HTML/CSS/JS (zero dependencies)
- **AI Model**: MiMo V2.5 (multi-agent pipeline concept)
- **Hosting**: GitHub Pages (static)
- **Architecture**: Client-side narrative engine with procedural generation

## How It Works

1. User selects genre, enters setting and protagonist name
2. **Plot Architect** analyzes the genre and designs the conflict structure
3. **World Builder** creates the environment and atmospheric details
4. **Character Forge** develops the protagonist's traits and arc
5. **Dialogue Crafter** weaves everything into compelling prose
6. User makes a choice → pipeline runs again for the next chapter
7. Story continues for 5 chapters with branching paths

## Why Multi-Agent?

Single-model generation often produces flat, one-dimensional stories. By decomposing the creative process into specialized agents:

- **Plot consistency** improves (dedicated structure agent)
- **World details** are richer (focused environment agent)
- **Characters** feel more real (specialized character agent)
- **Dialogue** is more natural (voice-focused agent)

This mirrors how professional writing teams work — separate roles for plot, setting, character, and dialogue.

## Live Demo

🔗 [ryzen404.github.io/ai-story-weaver](https://ryzen404.github.io/ai-story-weaver)

## License

MIT
