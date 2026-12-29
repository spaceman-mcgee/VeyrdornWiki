# Veyrdorn Wiki

**[Browse the game index](INDEX.md)** · [Evidence and open questions](Sources.md)

The current build follows Valedorn3D’s development branch. Entries cite a specific revision so later code changes leave a traceable record.

## Start here

**[Central narrative](Entries/LOR-004.md)** · [House Cassova](Entries/LOR-005.md) · [Imperial timeline](Entries/LOR-008.md) · [Outstanding questions](Entries/LOR-009.md)

Follow [the Great Works](Entries/LOR-006.md) through [the Nine Altars and Nine Seals](Entries/LOR-003.md) to [the choice at Winter’s Vigil](Entries/LOR-007.md). These pages contain story spoilers. [Canon and implementation status](Sources.md#narrative-authority) are tracked separately.

[Quest concepts by Chronicle category](QuestConcepts.md) · Unapproved brainstorming only. The index shows these as Absent and Idea.

- **Player** · [Character creation](Entries/FEA-001.md) · [Starter sword](Entries/ITM-001.md) · [Training Bow](Entries/ITM-003.md)
- **World** · [Greenmere](Entries/LOC-001.md) · [Store](Entries/FEA-004.md) · [Wisps](Entries/FEA-002.md)
- **Story** · [Velastra](Entries/LOR-001.md) · [Votaries](Entries/FAC-001.md) · [Arduin](Entries/NPC-001.md)
- **Playtest route** · [Training grounds](Entries/LOC-003.md) · [Ranger](Entries/MEC-007.md) · [Treasure](Entries/MEC-014.md)

## Reading status

Prototype means a documented 3D feature. Debug means a training tool. Demo indicates isolated example data. Partial and Building indicate unfinished work. Present confirms an asset. Stand-in marks a temporary substitute. Absent marks a missing component. Idea indicates future work. Reference preserves lore without assigning it a production stage. Legacy identifies older 2D material.

Playtest labels describe available instructions. Documented refers to the prototype and Training to debug controls. No gameplay was independently tested for this inventory. Unknown means the evidence does not settle that field, including formal design approval.

## Contribute

Open this repository as an Obsidian vault. Run `python3 wiki.py NPC "Name"` to create a draft. Edit its properties and cite a source under the relevant heading. Link neighboring entries with relative Markdown links such as `[Velastra](LOR-001.md)` inside Entries. Cite the ID and heading in issues. Keep IDs stable and archive retired pages.

Run `python3 wiki.py` after edits to validate and refresh the index. Approved designs with Planned implementation enter the queue. Commit the notes and index together.
