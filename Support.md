# BookBatcher Support

_Last updated: 2 August 2025_

Welcome! This page collects everything you might need to install, use, and troubleshoot **BookBatcher**.


## 1. Quick Links
| Task | Link |
| --- | --- |
| Email support | [bookbatcher@icloud.com](mailto:bookbatcher@icloud.com) |


## 2. Getting Started
1. **Install:** Drag `BookBatcher.app` into **/Applications**.  
2. **Add audio:** Drop a folder of MP3s (or a single M4B) onto the window.  
3. **Edit metadata:** Click **Metadata Editor** → enter title/author (optional) → _Search_.  
4. **Choose output:** Default is **M4B** with smart chapters. Adjust bitrate, mono/stereo, or keep originals in **Settings**.  
5. **Batch:** Hit **Convert**. Progress appears in the queue; output files land in the original folder.

### Minimum requirements
* macOS 12 Monterey or newer  
* ≈ 1 GB free disk space per hour of audio being converted  
* Internet connection **only** for metadata lookup (OpenLibrary) — conversion works offline


## 3. Frequently Asked Questions

| Question | Answer |
| --- | --- |
| **Does BookBatcher upload my audiobooks anywhere?** | No. All processing happens locally on your Mac. |
| **Can I merge multiple CDs into one book?** | Yes. Drop all disc folders at once; each original track becomes a chapter. |
| **Why is my cover art missing?** | Either the OpenLibrary entry lacks a cover or the lookup didn’t match. Drag a JPEG/PNG onto the cover box to add your own. |
| **Does it work for podcasts?** | Absolutely — any MP3 or M4A files will convert. |
| **Is there a Windows version?** | Not yet. |


## 4. Troubleshooting

| Symptom | Fix |
| --- | --- |
| **“Search failed” message** | Check your internet connection; OpenLibrary may be down. |
| **App won’t open / “damaged” on first run** | Gatekeeper may flag unsigned builds. Right-click → **Open** once to trust. |
| **Conversion stalls at 0 %** | Ensure the input files are writable and there’s enough disk space. |


## 5. Known Issues
* Large books (> 2 GB) may take longer to save the final M4B on older SSDs.  


## 6. Version History
| Date | Version | Notes |
| --- | --- | --- |
| 2025-08-02 | 1.0 | Initial Mac App Store release. |


## 8. Acknowledgements
BookBatcher bundles:

* **FFmpeg** (LGPL 2.1) – <https://ffmpeg.org>  
* **AtomicParsley** (GPL 2) – <https://github.com/wez/atomicparsley>  
* **OpenLibrary API** (Public Domain) – <https://openlibrary.org/developers/api>  

Icons by Trevor M. © 2025.  
BookBatcher is © 2025 WetSadTearStudios. All rights reserved.