# Simple Metadata Finder

This is a simple, client-side web app to view file metadata using only HTML, CSS, and JavaScript. No backend or installation required.

## How to Use

1. Open `index.html` in your web browser.
2. Click the file input and select any file from your computer.
3. The file's metadata (name, type, size, and for images, dimensions and EXIF/hidden metadata) will be displayed instantly.

## Features
- Works entirely in your browser (no uploads, no server)
- Supports all file types (shows name, type, size)
- For images, also shows width, height, and hidden EXIF metadata (camera info, GPS, etc.)
- No installation needed: just open `index.html` in any modern browser

## Limitations
- Only image files (JPEG, TIFF, etc.) will show hidden EXIF metadata
- Other file types (PDF, DOCX, etc.) will only show basic info (name, type, size) due to browser security and JS limitations
