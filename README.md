# Islamic Know-How: Stories & Duas of the Prophets

A kids' learning site. The page (`index.html`) never needs changing.
All content lives in three files in the `data` folder:

| File | What it holds |
|---|---|
| `data/stories.json` | Animated stories (shown step by step) |
| `data/duas.json` | Dua cards (Arabic, transliteration, meaning) |
| `data/quiz.json` | Quiz questions |

When you save a change on GitHub, Render updates the website by itself in a minute or two.

## How to add new content

1. Open the file on GitHub, click the pencil (Edit) icon.
2. Copy one whole block from `{` to `}`, paste it after the last block, and put a **comma** between blocks.
3. Change the text. Click **Commit changes**.

Use the **same `book` name** for everything from one PDF volume. When there are two or more
book names, the site shows book buttons so kids can choose.

### Story template
```json
{
  "book": "Tafsir Ibn Kathir — Vol. 6",
  "scene": "ship",
  "color": "#2ba3c9",
  "prophet": "Prophet Nuh",
  "title": "The Great Ark",
  "source": "Tafsir Ibn Kathir, page 120",
  "steps": [
    "First part of the story.",
    "Second part.",
    "Third part."
  ],
  "lesson": "What the child should learn.",
  "ask": "A question to ask your child."
}
```

**Scenes you can use:** `adam` (garden), `sea` (sea opening), `clouds` (clouds & manna),
`springs` (water from rock), `cow`, `zamzam` (Safa & Marwah), `kaaba` (building),
`yaqub` (tent & 12 stars), `ship` (ark in storm), `fire` (fire turning to flowers),
`whale` (under the sea), `well` (desert well), `night` (starry night, the default).

### Dua template
```json
{
  "book": "Tafsir Ibn Kathir — Vol. 6",
  "color": "#2ba3c9",
  "prophet": "Prophet Yunus",
  "title": "Dua in times of difficulty",
  "arabic": "لَا إِلَٰهَ إِلَّا أَنتَ سُبْحَانَكَ إِنِّي كُنتُ مِنَ الظَّالِمِينَ",
  "transliteration": "La ilaha illa anta subhanaka inni kuntu minaz-zalimin",
  "meaning": "There is no god but You. Glory be to You. I have been one of the wrongdoers.",
  "when": "When feeling worried or in trouble.",
  "source": "Qur'an 21:87 · page 000"
}
```

### Quiz template
`answer` is the position of the right option, counting from **0** (first option = 0).
```json
{
  "book": "Tafsir Ibn Kathir — Vol. 6",
  "question": "What did Nuh build?",
  "options": ["A house", "An ark", "A tower"],
  "answer": 1
}
```

## If the site shows "Could not load the content"
A comma or quote is missing in one of the `.json` files. Paste the file into
jsonlint.com to find the line, fix it, and commit again.

## Colours
Any colour code works. Ones that match the site: `#5bb36a` green, `#2ba3c9` blue,
`#ff9f45` orange, `#4fc3e8` sky, `#f2c12e` yellow, `#ff7a59` coral, `#d7a437` gold, `#b07ad0` purple.
