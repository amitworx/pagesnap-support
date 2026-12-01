# PageSnap support

This is the public support space for **PageSnap**, a browser extension for Chrome and Edge that saves a whole web page as one PNG, JPG, or PDF. Capture happens on your device: there is no account, no analytics, and no uploads.

Use this repository's [Issues](https://github.com/amitworx/pagesnap-support/issues) to report a bug, ask a question, or suggest a feature.

- **Install:** [Get PageSnap for Chrome](https://chromewebstore.google.com/detail/pagesnap/gcdbabdbncljhpfgfkfhlhplkacehjba) · [Get PageSnap for Edge](https://microsoftedge.microsoft.com/addons/detail/ofpbmfgddodojcioihjhpjbbbkcjlghd)
- **Project page:** <https://builtbyamit.com/projects/pagesnap/>
- **Support page:** <https://builtbyamit.com/pagesnap-support/>
- **Privacy policy:** <https://builtbyamit.com/pagesnap-privacy/>

## Report a bug

1. **Search first.** Someone may have reported the same problem already. Add a 👍 or a comment to the existing issue instead of opening a new one.
2. **Open a [bug report](https://github.com/amitworx/pagesnap-support/issues/new?template=bug_report.yml)** and include:
   - **PageSnap version:** open `chrome://extensions` (or `edge://extensions`) and look under PageSnap.
   - **Browser and version**, for example Chrome 131 or Edge 131.
   - **Operating system**, for example Windows 11 or macOS 15.
   - **Display scaling or browser zoom**, for example 100 %, 125 %, or 150 %.
   - **Page address**, only if the page is public. Otherwise describe the kind of page, for example "a long shopping search results page".
   - **Format** you chose: PNG, JPG, or PDF.
   - **Steps** to reproduce the problem.
   - **What happened**, and **what you expected** instead.
   - **Error message**, copied exactly as shown in the PageSnap popup.
   - **A screenshot**, if it helps, with any personal or private information removed.

### Please don't post

Issues here are public. Do not include personal data, passwords or login details, account pages, private or internal web addresses, or screenshots that show any of these. For anything private, email [amitworx@gmail.com](mailto:amitworx@gmail.com) instead.

## Known capture limitations

These are expected behaviour and usually not bugs:

- **Some pages can't be captured.** The browser blocks its own pages (`chrome://`, `edge://`), extension and web store pages, the built-in PDF viewer, and local files.
- **Very long or endless pages**, such as infinite feeds, are saved up to PageSnap's image size limit. The download is a partial image, and PageSnap shows a warning.
- **Panels that scroll on their own, and frames embedded from other sites**, are captured as they appear on screen. PageSnap doesn't scroll through them separately.
- **Video, canvas drawings, and animations** can change while PageSnap scrolls, which may leave small seams or differences.
- **Copy** puts the screenshot on the clipboard as a PNG image. It is available for PNG and JPG captures, not for PDF.
- **PDF** files contain an image of the page, split into A4 pages, so their text can't be selected or searched.
- **Keep the tab active** and avoid scrolling or resizing the window while PageSnap is capturing.

## Feature requests

Ideas are welcome. Open a [feature request](https://github.com/amitworx/pagesnap-support/issues/new?template=feature_request.yml) and describe what you want to do and why it would help.

## About this repository

This repository is only for support and issue tracking; there is no ticketing system. PageSnap's source code is kept in a separate repository. The developer, Amit Sharma, reviews issues here, but responses aren't guaranteed within any set time.

For private matters, email [amitworx@gmail.com](mailto:amitworx@gmail.com).
