# Lesson Deck

Lesson Deck turns a topic or assigned reading into one interactive HTML file you can open offline. Work through the slides at your own pace, try a prediction, then check your reasoning. Lessons based on reading include page or section citations.

## Installation

Open a terminal in the root of this checkout and run the block for your operating system and agent.

### macOS, Linux, and WSL

These commands link the skill to your checkout, so keep the checkout at the same path. If you run your agent inside WSL, run these commands inside WSL too.

**Codex**

```sh
codex plugin marketplace add raskolnikov64/lesson-deck
codex plugin add lesson-deck@lesson-deck
```

**Claude Code**

```sh
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/lesson-deck" ~/.claude/skills/
```

### Windows PowerShell

These commands copy the skill into your Windows user profile and work without administrator privileges. Run the same block again after updating the checkout to refresh the installed copy.

**Codex**

```powershell
$skills = Join-Path $HOME '.agents\skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
Copy-Item -LiteralPath '.\skills\lesson-deck' -Destination $skills -Recurse -Force
```

**Claude Code**

```powershell
$skills = Join-Path $HOME '.claude\skills'
New-Item -ItemType Directory -Force -Path $skills | Out-Null
Copy-Item -LiteralPath '.\skills\lesson-deck' -Destination $skills -Recurse -Force
```

Start a new session to check the installation. Look for `lesson-deck` in Codex with `/skills`, or type `/lesson-deck` in Claude Code.

For another Agent Skills-compatible tool, place the [lesson-deck folder](skills/lesson-deck/) in its skills directory. For more installation options, see the [Codex skills guide](https://developers.openai.com/codex/skills/) and [Claude Code skills guide](https://code.claude.com/docs/en/skills).

## Usage

Start a new agent session and give it a topic, or attach a reading and specify the pages. For example:

- In Codex: `$lesson-deck Teach me SQL LEFT JOIN. I know SELECT and want to predict what happens to customers with no orders.`
- In Claude Code: `/lesson-deck Turn printed pages 42–48 of the attached textbook into an interactive lesson. Give me a new case to solve at the end.`

Open the resulting HTML file in your browser. Use Previous and Next or the arrow keys to move between slides.
