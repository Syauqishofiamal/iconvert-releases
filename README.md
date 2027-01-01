# Iconvert

Iconvert edits and converts PDF files on your own computer, on Mac, Windows and Linux. Your files are never uploaded: the app works without an internet connection and has no accounts, ads or tracking.

**What it does:** merge, split, reorder and rotate pages, compress, add page numbers or a watermark, crop, lock with a password, unlock, black out text for real, inspect and repair broken files, compare two PDFs, and convert between PDF and images, text, Markdown and Word, Excel and PowerPoint files.

Your original file is never changed. Every tool saves a new file next to it.

## Download

**This is a preview.** The Mac version has had the most use. The Windows and Linux versions pass automated tests, but people haven't tried them yet. If something doesn't work, please [open an issue](../../issues).

Open the [latest release](../../releases/latest) and pick the file for your computer:

| Your computer | File |
| --- | --- |
| Mac with an Apple chip (M1 or newer) | `Iconvert-macos-arm64.dmg` |
| Windows 10 or 11 (64-bit) | `Iconvert-windows-x86_64.zip` |
| Linux (64-bit) | `iconvert-linux-x86_64.tar.gz` |

Iconvert is free, and it isn't signed with a paid Apple or Microsoft certificate, so your computer warns you the first time you open it. The steps below get past that warning once.

### Mac

1. Open the `.dmg` file and drag Iconvert into Applications.
2. Open Iconvert. macOS says it can't check the app, and offers only Done or Move to Trash. Choose **Done**.
3. Open **System Settings**, then **Privacy & Security**. Scroll down to the message about Iconvert and click **Open Anyway**. Enter your password if asked.
4. Click **Open Anyway** again. From now on Iconvert opens like any other app.

### Windows

1. Right-click the `.zip` file, choose **Extract All**, and keep the files together in one folder.
2. Double-click `iconvert.exe`.
3. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**.

### Linux

1. Extract the archive: `tar -xzf iconvert-linux-x86_64.tar.gz`
2. Run `./iconvert-linux-x86_64/install.sh` to add Iconvert to your app menu, or run `./iconvert-linux-x86_64/iconvert` straight from the folder.

### Check your download (optional)

Each release lists the SHA-256 checksum of every file in `SHA256SUMS.txt`. On Mac or Linux, run `shasum -a 256 <file>`. On Windows, run `Get-FileHash <file>` in PowerShell. The result should match the line for that file.

## Good to know

- **Scanned pages have no text yet.** Text recognition (OCR) isn't there, so searching, redacting or extracting text skips pages that are only pictures. The app tells you how many there were.
- **Office files:** with [LibreOffice](https://www.libreoffice.org) installed, conversions are exact. Without it, a built-in converter keeps the text, formatting, tables and pictures, and names anything it left out.
- **PDF to Word** keeps the text only, for now.
- **Screen readers** can't read the desktop app yet. The command-line tool (`iconvert-cli`, in the Windows and Linux downloads) works with any terminal screen reader.

## Problems or ideas

[Open an issue](../../issues) and say which system you use, what you did, and what happened. Please don't attach private documents.

## Licences

Iconvert is built with PDFium (BSD-3-Clause), the Unbounded and Hanken Grotesk fonts (SIL Open Font License 1.1) and open-source Rust libraries. Their licence texts come with every download, in the `licenses` folder. In the app, open settings and choose **Show licenses**.
