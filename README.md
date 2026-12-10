# PlainPDF v1.0

**100% Offline · No Account · No Subscription**

A fast, lightweight, privacy-first PDF utility for Windows (WPF GUI + Cross-Platform .NET 8 CLI).

🌐 **Website:** https://jinzema.github.io/PlainPDF/  
🔒 **Privacy Policy:** https://jinzema.github.io/PlainPDF/privacy.html

## Features

- **Merge PDFs** — Combine multiple PDF files into one document.
- **Split / Extract** — Extract specific page ranges (e.g. `1-3,5`).
- **Rotate Pages** — Rotate all or selected pages by `90°`, `180°`, or `270°`.
- **Images to PDF** — Convert PNG, JPG, BMP, GIF, TIFF, and WebP images into a single PDF.
- **Compress PDF** — Optimize and reduce PDF file size 100% offline.
- **Multilingual UI & CLI** — Built-in support for 10 languages: English, 简体中文, 繁體中文, 日本語, 한국어, Español, Français, Deutsch, Português, and Русский.

## License & Commercial Use

- **Free for personal and non-commercial use** under the [PolyForm Noncommercial License 1.0.0](LICENSE) (Source-Available).
- **Commercial use is prohibited** without a separate commercial license from the author (e.g., reselling, bundling into paid products, or commercial/enterprise redistribution).
- For commercial licensing or custom software inquiries: [LinkedIn](https://www.linkedin.com/in/majinze) · [GitHub](https://github.com/jinzema/).

## CLI Usage

```bash
plainpdf info input.pdf
plainpdf merge a.pdf b.pdf -o merged.pdf
plainpdf split input.pdf --pages 1-3,5 -o split.pdf
plainpdf rotate input.pdf --degrees 90 --pages 1,3 -o rotated.pdf
plainpdf images-to-pdf img1.png img2.webp -o photos.pdf
plainpdf compress input.pdf -o compressed.pdf
plainpdf --version
```

## Build & Test

```bash
dotnet test LocalPDF.sln
```
