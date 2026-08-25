# Soc Ops Agent Guide

## Mandatory checklist

Before declaring development complete:

- [ ] **Lint:** check for a configured linter; none is currently defined, so report this explicitly.
- [ ] **Build:** run `cd socops && ./mvnw clean package`.
- [ ] **Test:** run `cd socops && ./mvnw test`.

## Project map

The application is Spring Boot 3.4.2 / Java 21 with Thymeleaf and vanilla JavaScript/CSS.

- `SocOpsApplication`: application entry point.
- `web/BingoRestController`: lobby and bingo REST endpoints.
- `service/BoardAssembler`: static, pure board creation/toggling/victory logic.
- `model/`: immutable records and enums; `data/IcebreakerPrompts`: 24 prompts.
- `src/main/resources/templates/game.html`: Thymeleaf UI and JavaScript.
- `src/main/resources/static/css/app.css`: project utility classes; no Bootstrap/Tailwind dependency.
- `src/test/java`: JUnit 5 tests.

## Rules

- Preserve the 5x5 contract: 25 cells, center index 12 as selected free cell, and 24 regular prompts.
- Keep board operations immutable: return new lists and preserve unchanged cell objects.
- Keep business logic in `service`/`model`; keep HTTP and template concerns in `web` and resources.
- Use Thymeleaf URL expressions such as `th:href="@{...}"` for assets and routes.
- Add focused tests for board changes, especially free-cell, immutability, and winning-line behavior.
- For frontend work, follow [`frontend-design.instructions.md`](.github/instructions/frontend-design.instructions.md) and [`css-utilities.instructions.md`](.github/instructions/css-utilities.instructions.md).
- Avoid unrelated formatting, dependency, or documentation changes. Do not commit unless requested.

See the [README](README.md), [workshop guide](workshop/GUIDE.md), and existing [agents](.github/agents) and [prompts](.github/prompts) for more detail.
