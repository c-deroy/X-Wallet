# X Wallet

A lightweight static front-end prototype of a wallet UI built with HTML and CSS. This repository is a visual prototype and starting point for a web-based wallet interface (balance display, transaction list, simple send/receive UI). No backend or real wallet functionality is included.

## Features
- Clean static layout implemented with plain HTML and CSS
- Reusable UI components: header, balance card, transaction list, action buttons
- Mobile-first markup, but no responsive rules applied — see notes below
- No JavaScript required for the layout (easy to extend when adding behavior)

## Quick start (recommended)
1. Open the project folder in VS Code.
2. Install and enable the Live Server extension (if not installed).
3. Right-click `index.html` → "Open with Live Server" (or use the status bar Launch button).
4. The site will open in your default browser (e.g., http://127.0.0.1:5500).


Important: this prototype does not include full responsive behavior. For best viewing:
- Adjust your browser zoom or window size to align UI elements.
- Change your display resolution if elements appear misaligned.

## Typical file structure
- index.html
- css/
    - styles.css
- assets/
    - images/
    - icons/
- README.md

(Adjust paths if your files are organized differently.)

## Usage notes
- Edit `index.html` to change layout or add sections.
- Modify `css/styles.css` to change colors, spacing, fonts, and add responsiveness.
- Add JavaScript to enable interactions, client-side state, or API integration.

## Suggested improvements
- Add responsive CSS breakpoints or flex/grid improvements
- Create CSS variables (theming) and a dark mode
- Add form validation and transaction simulation with JavaScript
- Improve accessibility: semantic landmarks, ARIA attributes, keyboard focus styles
- Add tests: visual regression and accessibility audits (Lighthouse, axe)

## Contributing
- Create a branch per feature or fix.
- Keep HTML semantic and CSS modular (BEM or utility approach recommended).
- Open a PR with a short description and screenshots.

## License
MIT — include a LICENSE file if publishing publicly.


