# Arabic Word & PowerPoint by Arabic AI Lab

[العربية](README.md)

An unofficial plugin by Arabic AI Lab, not made or endorsed by Microsoft.

A Claude plugin that makes Arabic Word and PowerPoint files come out right-to-left and correct the first time: tables start on the right, a sentence's final period sits where it belongs, multi-level numbers such as 1.2 read in Arabic order, and the cover page and table of contents are built for you.

Category: Documents & Academic Writing.

## Skills

| Skill | Arabic name | What it does |
|---|---|---|
| `arabic-docx` | تحويل مستندات Claude إلى ورد (عربي RTL) | Builds an Arabic right-to-left Word file in a Saudi master's-thesis house style: cover page, a table of contents Word fills on open, page numbers starting at the body, native Word tables, equations and pictures. Works from a Claude Doc or directly with no doc. |
| `arabic-pptx` | عروض بوربوينت عربية صحيحة الاتجاه | Builds Arabic PowerPoint decks with correct direction, and repairs decks whose periods or numbers landed on the wrong side, with a reference for shapes, diagrams and SmartArt. |

## Example requests

- "Turn this doc into a Word file" with a Claude Doc link.
- "Write my field training report straight to Word, with a cover and contents."
- "Make an Arabic PowerPoint about AI in education."
- "Fix the direction of this deck" with a .pptx attached.

## What the plugin runs

- The plugin holds instructions and reference text only. To make or repair a file, Claude writes a short Python program in its working folder by the references, then runs it in the same working environment. For some formal reports it uses JavaScript instead, and a headless browser to draw charts.
- The programs use libraries listed under Requirements. If one is not there, Claude says which one is needed and stops.
- To preview, it converts the file to PDF and page images locally with LibreOffice and a PDF-to-image tool when they are present.
- When converting a Claude Doc, it reads and exports the doc through the Claude Docs connector in your account.

## Privacy

The plugin has no server and collects no data. The programs Claude writes for these tasks read your files and write the result in the same environment, and send your content nowhere.

## Troubleshooting

- The table of contents is empty: answer Yes when Word asks to update fields, or right-click it and choose Update Field.
- Table columns look unmirrored in a LibreOffice preview of a deck: open it in PowerPoint, which applies the right-to-left table setting.
- Line breaks differ on another computer: use a font that computer has, such as one shipped with Office.

## Support

Report problems, including security concerns, at https://github.com/arabic-ai-lab/arabic-docx-pptx-skills/issues

## Requirements

- Python 3 with `python-docx` (Word files) and `lxml` (PowerPoint).
- For some formal reports: JavaScript with the `docx` library, and a headless browser for charts.
- Optional, for previews: LibreOffice and a PDF-to-image tool.

## License

MIT
