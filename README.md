# Benarji Babu — Advanced Developer Portfolio

## Run
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run `python3 -m http.server 8000`.
4. Open `http://localhost:8000` in Chrome or Edge.

The portfolio now uses separate navigation pages: `about.html`, `skills.html`, `experience.html`, `projects.html`, `education.html`, and `certificates.html`. Open `index.html` as the home page; browser Back and Forward navigation work normally.

A local server is recommended because browser microphone and speech features require a secure context (`localhost` is supported).

## Advanced features
- Original preferred avatar portrait retained, with animated perspective presentation.
- Three.js ambient 3D particle field and rotating orbit geometry (requires internet for the Three.js CDN).
- Responsive dark portfolio with sections for profile, skills, internships, projects, education, certifications, résumé, and contact.
- Voice recognition and speech output where supported by the browser.
- Text-command assistant: type commands such as:
  - `Tell me about yourself`
  - `Show my projects`
  - `Show my skills`
  - `Show my internships`
  - `Show my education`
  - `Open my resume`
  - `Show contact`
- Project detail pop-ups with technologies and GitHub profile link.
- Resume PDF included in `assets/`.

## Accuracy notes
- The résumé lists a GitHub profile, not separate repository URLs. Project buttons therefore open the supplied GitHub profile; replace these with exact repository URLs when available.
- The 3D scene is an animated Three.js visual environment around the selected portrait. It is not a fully rigged 3D human model or lip-synced talking avatar.
- Voice input depends on browser support and microphone permission. Chrome/Edge are recommended.
- Confirm contact details before publishing publicly.
