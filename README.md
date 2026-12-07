# kenworthy-master-shots-vol2

Agent skill generated from *《大师镜头（第二卷）：拍出一流对话场景的100个高级技巧》* by Christopher Kenworthy (translated by 魏俊彦) with [book-to-skill](https://github.com/virgiliojr94/book-to-skill).

A camera-direction playbook for dialogue scenes: given a conversation scene description (conflict, tension, a power struggle, a group conversation, building connection, a reveal, walking and talking, strong emotion, intimacy, a phone call, a creative setup), it selects 2–3 of the book's 100 numbered techniques and outputs an executable shot plan — lens, camera position and height, movement or stillness, actor blocking and gaze direction, cut points, and reference films.

> The content of this skill is synthesized summaries and structured extraction, not the book text. Film titles are referenced for illustration only.

## Install

```
npx skills add https://github.com/cycombo/kenworthy-master-shots-vol2 --skill kenworthy-master-shots-vol2
```

Or clone into your agent's skills directory:

```
git clone https://github.com/cycombo/kenworthy-master-shots-vol2.git ~/.workbuddy/skills/kenworthy-master-shots-vol2
```

## Files

| File | Contents |
|---|---|
| `SKILL.md` | Entry point: workflow, core principles, scene → technique lookup, chapter and topic indexes |
| `techniques.md` | All 100 techniques: number → purpose → operating points |
| `chapters/ch01–ch11` | Per-technique operating steps, key concepts, anti-patterns, a worked example from the book's reference films |
| `glossary.md` | Key terms |
| `patterns.md` | 11 cross-chapter shooting patterns |
| `cheatsheet.md` | Decision tables for lens, camera height, movement vs. stillness, editing, thresholds |

## Usage

- Describe a scene: "两个人在门口争执，一方想进一方不让，设计镜头"
- Ask for a technique: `6.3`
- Ask for a chapter: `ch09`

## Scope

Dialogue-scene camera design only. The source book's stills and overhead diagrams were not read; blocking is reconstructed from the text, so rehearse complex setups before shooting.
