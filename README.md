# Lesson Deck

Lesson Deck turns a topic or assigned reading into one interactive HTML file you can open offline. Work through the slides at your own pace, try a prediction, then check your reasoning. Lessons based on reading include page or section citations.

## Installation

From the root of this checkout on macOS or Linux, run the block for your local agent. Each command links the agent to the same skill folder, so edits here become available wherever you use it. Keep the checkout at the linked location.

**Codex**

```sh
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/lesson-deck" ~/.agents/skills/
```

**Claude Code**

```sh
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/lesson-deck" ~/.claude/skills/
```

For another Agent Skills-compatible tool, place the [lesson-deck folder](skills/lesson-deck/) in its skills directory. For more installation options, see the [Codex skills guide](https://developers.openai.com/codex/skills/) and [Claude Code skills guide](https://code.claude.com/docs/en/skills).

## Usage

Start a new agent session and give it a topic, or attach a reading and specify the pages. For example:

- In Codex: `$lesson-deck Teach me SQL LEFT JOIN. I know SELECT and want to predict what happens to customers with no orders.`
- In Claude Code: `/lesson-deck Turn printed pages 42–48 of the attached textbook into an interactive lesson. Give me a new case to solve at the end.`

Open the resulting HTML file in your browser. Use Previous and Next or the arrow keys to move between slides.
