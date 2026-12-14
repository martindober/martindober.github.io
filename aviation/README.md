# AI governance: lessons from aviation

Live page: https://martindober.github.io/aviation/

Aviation did not become safe by chance. Over decades, and often through tragedy, it learned how to govern a complex, automated, life-critical system: shared international rules, independent investigation, open reporting, and a culture that treats every incident as a lesson. AI now carries similar stakes. It does not have decades to learn the same lessons the hard way.

This is a living list of aviation safety concepts, each translated for people who build, deploy and oversee AI. It opens with the Chicago Convention of 1944, where aviation governance began, and then follows in order of relevance to AI.

## How the folder works

| File | Purpose |
|---|---|
| `index.html` | The page design. It rarely needs changing. |
| `lessons.json` | All lessons. Edit this file to add, change or reorder lessons. |
| `CHANGELOG.md` | A record of what changed and when. |
| `CONTRIBUTING.md` | How to suggest a new lesson. |

The order of entries in `lessons.json` is the order on the page, and the numbers are assigned automatically.

## Format of a lesson

```json
{
  "title": "Black box",
  "theme": "Testing and monitoring",
  "description": "Makes every AI decision reconstructable through logging.",
  "context": "What happened or what was introduced in aviation.",
  "rationale": "Why it matters for AI governance.",
  "question": "The question a leader or board should ask.",
  "ai_case": "Optional: a real AI incident that illustrates the lesson.",
  "sources": "Investigation reports, regulations or peer-reviewed papers.",
  "status": "draft"
}
```

Themes: Human and machine, People and culture, Learning from incidents, Design and safeguards, Testing and monitoring, Accountability, Standards and regulation.

Status is `draft` until every fact and source in the entry has been checked against the primary document, then `verified`.

## Principles

- Sources are official investigation reports, regulations and peer-reviewed research.
- AI cases still before the courts are described as allegations.
- EU AI Act references reflect the Act as amended by the Digital Omnibus on AI (2026).
- For education and discussion. Not legal advice.

## Licence

CC BY 4.0. Free to share and adapt with attribution to Martin Dober.
