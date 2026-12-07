# Independent lesson content

course.json contains only the lesson catalogue. Each lesson has two independent content files:

- content/lecon-N/vocabulary.json: word/phrase cards and their topic sections.
- content/lecon-N/oral.json: sentence models, drills, dialogues, scenarios and oral topic sections.

Keep item IDs stable: recordings and local student takes use lecon-N/item-id. Each section lists explicit itemIds; oral prompts use answerId. Oral sections may reference shared vocabulary IDs. To add a word, edit only vocabulary.json (items and section.itemIds); to add a spoken model or drill, edit only oral.json. audio.json remains the central recording index. Do not copy entire course files to add one lesson or category.

Existing completion keys are read as legacy completion. New completions are saved as vocabulary:section-id or oral:section-id without deleting old progress. Browser recording database and all original item IDs remain unchanged.
