<div align="center">

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

---

# 🎲 Soc Ops

### Social Bingo — Break the ice, one square at a time.

**Find people who match the prompts. Mark the squares. Get five in a row. Win the crowd.**

A multiplayer social bingo game built for in-person mixers, developer workshops, and team events — powered by Spring Boot and GitHub Copilot.

<br>

[![▶ Run the App](#run) ](#run)&nbsp;&nbsp;
[![📚 Lab Guide](workshop/GUIDE.md)](#lab-guide)&nbsp;&nbsp;
[![🌐 Live Demo](https://copilot-dev-days.github.io/agent-lab-java/)](https://copilot-dev-days.github.io/agent-lab-java/)

</div>

---

## ✨ What Is Soc Ops?

Soc Ops is a **hands-on coding lab** wrapped in a real social game:

- 🎯 **Players** join a shared lobby and receive a unique 5×5 bingo board
- 🗣️ **Prompts** challenge you to find teammates who match — _"Has deployed on a Friday"_, _"Learned to code before age 16"_
- 🏆 **First** to get five in a row wins
- 🤖 **You** extend and redesign it using GitHub Copilot Agents — live, in the workshop

It's a playground for learning **AI-assisted development**: context engineering, agent orchestration, TDD, and UI design — all on a working app you can actually play.

---

## 🚀 Quick Start

**Prerequisites:** [Java 21 JDK](https://adoptium.net/) · [Apache Maven 3.9+](https://maven.apache.org/) (or use the included wrapper)

```bash
# Run
cd socops && ./mvnw spring-boot:run

# Build
cd socops && ./mvnw clean package

# Test
cd socops && ./mvnw test
```

Then open [http://localhost:8080](http://localhost:8080) — share the URL with teammates to play together.

> Deploys automatically to GitHub Pages on push to `main`.

---

## 📚 Lab Guide

This project is the foundation for a structured **GitHub Copilot Agent workshop**. Each part builds on the last:

| Part | Title | What you'll do |
|:----:|-------|----------------|
| [**00**](workshop/00-overview.md) | Overview & Checklist | Orient yourself, verify tooling |
| [**01**](workshop/01-setup.md) | Setup & Context Engineering | Generate workspace instructions, prime the agent |
| [**02**](workshop/02-design.md) | Design-First Frontend | Full UI redesign using Plan Mode |
| [**03**](workshop/03-quiz-master.md) | Custom Quiz Master | Generate a themed prompt set with a custom agent |
| [**04**](workshop/04-multi-agent.md) | Multi-Agent Development | Scavenger Hunt & Card Deck modes, TDD cycle |

📖 Full guide: **[workshop/GUIDE.md](workshop/GUIDE.md)**

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Spring Boot 3.4.2 · Java 21 |
| Frontend | Thymeleaf · Vanilla JS · Custom CSS |
| Build | Apache Maven (wrapper included) |
| Deploy | GitHub Actions → GitHub Pages |

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

---

<div align="center">
Made with ☕ and 🤖 for the GitHub Copilot Dev Days workshop.
</div>
