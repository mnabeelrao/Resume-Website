# Muhammad Nabeel Rao - Online Resume

A responsive personal resume and portfolio website for Muhammad Nabeel Rao, a Computer Science undergraduate, Java/Python developer, and AI/NLP enthusiast.

The project includes a React + Vite implementation and a standalone HTML, CSS, and JavaScript version in `source-code/`.

## Live Demo

- GitHub Pages: https://mnabeelrao.github.io/Resume-Website/

## Features

- Responsive desktop and mobile navigation
- Light and dark themes
- Typing-role animation
- Scroll progress indicator
- Professional summary, education, and experience sections
- Filterable project portfolio
- Skill proficiency indicators
- Certifications and achievements
- WhatsApp, email, LinkedIn, phone, and print/PDF actions
- Standalone source files for simple GitHub Pages deployment
- React source with a built-in project/source explorer

## Tech Stack

### React Application

- React 19
- TypeScript
- Vite 7
- Tailwind CSS 4
- `vite-plugin-singlefile`
- `gh-pages`

### Standalone Version

- HTML5
- CSS3
- Vanilla JavaScript

## Project Structure

```text
Resume-Website/
|-- src/
|   |-- App.tsx             # Main React interface and resume sections
|   |-- data.ts             # Profile, skills, projects, and experience data
|   |-- index.css           # Application and print styles
|   |-- main.tsx            # React entry point
|   `-- SourceSection.tsx   # Source display and download interface
|-- source-code/
|   |-- index.html          # Standalone HTML resume
|   |-- styles.css          # Standalone responsive styles
|   `-- script.js           # Standalone interactions and resume data
|-- index.html              # Vite entry document
|-- vite.config.ts          # Vite plugins and build configuration
|-- package.json            # Dependencies and scripts
`-- .github/workflows/
    `-- node.js.yml         # Node.js build workflow
```

## Local Development

### Prerequisites

- Node.js 18 or newer
- npm

### Run the React App

```bash
npm install
npm run dev
```

Open the local address printed by Vite, usually `http://localhost:5173`.

### Build for Production

```bash
npm run build
```

The deployable production files are generated in `dist/`.

### Preview the Production Build

```bash
npm run preview
```

### Deploy to GitHub Pages

```bash
npm run deploy
```

The deploy script builds the project and publishes the `dist/` directory to the `gh-pages` branch.

## Standalone Version

The plain HTML/CSS/JavaScript version can be used without npm or a build step:

1. Open `source-code/index.html` directly in a browser.
2. Or upload `index.html`, `styles.css`, and `script.js` to a static host or a GitHub Pages repository.

## Customization

Update the personal information and portfolio content in:

- `src/data.ts` for the React data model
- `src/App.tsx` for React layout and presentation
- `source-code/index.html` for the standalone page content
- `source-code/script.js` for standalone skills and project data

## Resume Sections

- Professional summary
- Education
- Technical skills
- Projects
- Work experience
- Certifications and training
- Achievements
- Contact information

## Author

**Muhammad Nabeel Rao**

- LinkedIn: https://linkedin.com/in/mnabeelrao
- Email: nabeelrao2002@gmail.com
- WhatsApp: https://wa.me/923162463192
