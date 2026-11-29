# Downloads Organizer (Python)

A Python script that tidies your Downloads folder by moving each file into a subfolder for its type.

## What it does

`downloads_organizer.py` looks at the files directly inside your Downloads folder (`~/Downloads`) and moves each one into a category folder based on its extension:

| Folder | Extensions |
| --- | --- |
| Images | .jpg .jpeg .png .gif .bmp .tiff .webp .heic |
| Documents | .pdf .doc .docx .txt .rtf .ppt .pptx .xls .xlsx .csv .md |
| Videos | .mp4 .mov .avi .mkv .wmv .flv |
| Audio | .mp3 .wav .aac .flac .ogg .m4a |
| Archives | .zip .rar .7z .tar .gz |
| Code | .py .js .ts .html .css .json .yml .yaml .java .c .cpp .cs .go .rs .rb .php |
| Installers | .exe .msi .dmg .pkg .deb |
| Other | anything else |

Details worth knowing:

- Category folders are created only when needed.
- Existing subfolders are left alone, and files inside them aren't touched.
- If a file with the same name is already in the destination, the moved file gets a number added (`report_1.pdf`, `report_2.pdf`) so nothing is overwritten.
- Each move is printed to the terminal.

## Before you run it

The script moves files as soon as it starts. It doesn't ask for confirmation and has no undo, so look through your Downloads folder first.

## Tech used

- Python 3 standard library only (`pathlib`, `shutil`), so there's nothing to install

## Running it

Works on Windows, macOS and Linux.

```bash
git clone https://github.com/JonD-33/downloads-organizer.git
cd downloads-organizer

python downloads_organizer.py
```

On some macOS and Linux systems the command is `python3`.

## Customizing

To add a category or an extension, edit the `FILE_CATEGORIES` dictionary at the top of `downloads_organizer.py`.

## Project structure

```
.
├── downloads_organizer.py   # the script
├── LICENSE.txt
└── README.md
```

## What this project demonstrates

- Working with files and folders using `pathlib`
- Moving files safely without overwriting existing ones
- Keeping configuration in one place so the script is easy to extend

## License

MIT. See [LICENSE.txt](LICENSE.txt).
