# Privacy Policy — AiScanBar

**Publisher:** YAF Studio  
**Last updated:** December 2026

AiScanBar is designed with a **privacy-first, local-first** architecture. We do not operate tracking servers, display ads, sell user data, or collect telemetry/analytics.

---

## 1. Features Processed 100% Locally on Your PC
The following features run **completely offline** on your device and never leave your computer:

1. **Floating Pill Bar, Hotkeys & Screen Capture Overlay**
   - Multi-monitor floating pill (`Top Screen`, `Above Taskbar`, `Bottom Edge`, or `Free Hand` drag-anywhere with Horizontal/Vertical orientation & custom sizing), custom keyboard / keyboard+mouse global hotkeys, and instant screen freeze.
2. **Screenshots, MP4 Screen Video Recording & Productivity Suite**
   - **Screenshots:** Full Screen, Rectangle, and anti-aliased transparent PNG Freeform captures saved locally to your chosen folder (default `Downloads\AiScanBar`) or clipboard.
   - **MP4 Screen Video Recording:** Full Screen, Rectangle, and Freeform polygon-masked video recording with PC Audio, Microphone, or Mute, multiple quality presets, and **Live Privacy Blur** (pixelates sensitive areas locally before saving).
   - **Productivity Tools:** **Pin-to-Screen** (floating zoomable/opacity-adjustable reference images), **Quick Annotate** (Pen, Arrow, Highlighter, Box, Pixelate Blur), and **Color Picker** (9×9 pixel magnifier for HEX/RGB).
3. **Offline Auto-Target Subject Cutout**
   - Local U2-Net-P ONNX neural model stored in `%LocalAppData%\AiScanBar\Models` with interactive `+ Add`, `− Remove`, brush sizing, `✎ Freeform` isolation, and multi-step Undo.
4. **Offline OCR Text Extraction (Copy Text)**
   - Local PaddleOCR neural engine and Windows Native Multi-Language OCR for extracting text from images, videos, and unselectable windows (including RTL Arabic and multi-script text).
5. **Offline Speech-to-Text (Whisper AI)**
   - Local Whisper.net models (`Base`, `Large-v3-Turbo`, `Large-v3 Full`) stored in `%LocalAppData%\AiScanBar\Models` for transcribing PC Audio or Microphone completely offline, plus local `.txt` export.
6. **Offline QR & Barcode Tools**
   - Offline QR/Barcode scanning (with strict `http://`/`https://` URL safety checks) and offline static **Link/Text** and **Wi-Fi** QR code generation.
7. **Local Settings & Encrypted BYOK Keys**
   - All app preferences are stored locally in `%LocalAppData%\AiScanBar\settings.json`.
   - Optional Bring-Your-Own-Key (BYOK) music recognition keys are encrypted at rest using **Windows DPAPI** scoped to your Windows user account and are never sent to YAF Studio.

---

## 2. Optional Online Features (Triggered Only by You)
Data is sent over HTTPS **only** when you explicitly invoke an online feature:

1. **Visual Search & AI Mode (Google Lens / Microsoft Bing)**
   - Uploads your selected screen region or search query directly to Google or Microsoft Bing inside your embedded WebView2 session.
2. **Live Screen Translation, Speech Translation & Neural Listen TTS**
   - Sends extracted or transcribed text to translation / neural text-to-speech endpoints when you click **Translate** or **Listen** (and optional cloud OCR fallback only when local OCR cannot read non-Latin scripts).
3. **Find Music (BYOK) & Full Lyrics Lookup**
   - Sends a short audio clip directly to the music recognition provider you configure (**ACRCloud**, **AudD**, or **Shazam RapidAPI**) using **your own API key**. Optional full lyrics lookup queries public lyrics APIs (`lrclib.net` / `lyrics.ovh`).
4. **Public Image QR Sharing (Optional)**
   - Only when you explicitly click *"Upload & Create QR"* on the **Image** tab in the QR Generator, the selected image is uploaded to a temporary auto-expiring host (`litterbox.catbox.moe` / `tmpfiles.org`) and automatically deleted after your chosen timer (`1h`, `12h`, `24h`, or `72h`).
5. **Microsoft Store Licensing**
   - License verification and Pro plan purchases (`Monthly`, `Yearly`, `Lifetime`) are handled securely by the **Microsoft Store** (`Windows.Services.Store`). YAF Studio never sees or stores your payment details.

---

## 3. Data Storage & Deletion
- **Clear Offline AI Models:** Open **Settings → Storage & Offline AI Cache → Clear AI Cache** anytime.
- **Delete All Local Data:** Remove `%LocalAppData%\AiScanBar` from your PC at any time.

---

## 4. Contact
For privacy or support inquiries, contact **YAF Studio** via the publisher support details listed on the Microsoft Store page for **AiScanBar**.
