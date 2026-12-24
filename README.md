# EduPulse

EduPulse is a React-based educational website prototype for discovering career-oriented courses in areas such as web development, UI/UX, AI and data science.

## Features

- Course discovery with category filtering and course-detail dialogs.
- Landing-page sections for instructors, testimonials, community, articles and FAQs.
- Sign-in/sign-up and video modal interfaces.
- Shared theme context and animated UI components.

The inspected application is a frontend prototype. Authentication, enrollment, payment processing and persistent learner records are not verified backend capabilities. Article selection currently displays an alert.

## Technology

React 19, Vite 8, Tailwind CSS 4, Framer Motion and Lucide React. The HTML entry point loads Inter and Sora from Google Fonts.

## Local development

Use a Node.js version supported by Vite 8 (20.19+ or 22.12+) and npm.

```bash
git clone https://github.com/Jatinjain1802/Edtech.git
cd Edtech
npm install
npm run dev
```

Open the local URL printed by Vite.

```bash
npm run build   # production bundle
npm run preview # preview the production build locally
```

## Source layout

- `index.html` — HTML entry point and page metadata.
- `src/main.jsx` — React mounting and theme provider.
- `src/App.jsx` — page composition, category selection and modal state.
- `src/components/layout/` — navigation and footer.
- `src/components/sections/` — landing-page sections.
- `src/components/modals/` — course, video and authentication dialogs.
- `src/theme/ThemeContext.jsx` — shared theme context.

## Development notes

The package manifest defines development, build and preview scripts, but no automated test script. Before deploying, verify the course filters, dialogs, keyboard navigation and responsive layout. Do not collect real credentials through prototype forms without implementing and reviewing secure authentication.
