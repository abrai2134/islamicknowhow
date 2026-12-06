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

Every item also has `"surah"` (e.g. `"Al-Baqarah"`) and `"ayah"` (e.g. `"246–248"`). These show as a
badge "Surah Al-Baqarah (2) · Ayah 246–248" (the surah number is added automatically) so kids know which part of the Qur'an each lesson comes from.

Use the **same `book` name** for everything from one PDF volume, and start it with the surah number,
e.g. `"Surah 5 · Al-Maidah (Ayah 1–120)"`, so the books stay in Qur'an order. When there are two or more
book names, the site shows book buttons so kids can choose.

### Story template
```json
{
  "book": "Al-Baqarah Part 2 (Ayah 186–286)",
  "surah": "Al-Baqarah",
  "ayah": "249",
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
`whale` (under the sea), `well` (desert well), `near` (night hills with dhikr rising),
`tabut` (glowing box), `river` (river & one handful), `sling` (stone & giant armour),
`sun` (sunrise east/west), `ruins` (town rebuilt), `birds` (four birds on hills),
`nest` (bird feeding chick), `mihrab` (fruits in prayer niche), `lantern` (quiet night dua),
`kun` ("Be!" glowing), `claybird` (clay bird flying), `raise` (light rising to clouds),
`angels` (light coming down at Badr), `hill` (Mount Uhud & archers' hill),
`hasbun` (Hasbunallah at night), `stars` (night sky),
`roots` (colourful family tree), `sheep` (fat & thin sheep), `garden` (Paradise garden),
`salam` (10-20-30), `hijrah` (Makkah to Madinah), `khalil` (footsteps to the sun),
`prophets25` (25 numbered lights),
`night` (starry night, the default).

### Dua template
```json
{
  "book": "Surah Al-Anbiya",
  "surah": "Al-Anbiya",
  "ayah": "87",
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
  "book": "Al-Baqarah Part 2 (Ayah 186–286)",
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
