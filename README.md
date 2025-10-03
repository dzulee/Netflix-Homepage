# Netflix Homepage Clone

A simple, responsive Netflix landing page clone built with HTML, CSS, and Bootstrap 5. This project recreates the look and feel of the Netflix homepage for educational and practice purposes.

Live functionality (authentication, streaming, etc.) is not implemented.

## Preview

- Open `index.html` in your browser to view the page locally.
- Optional: Use a local server (e.g., VS Code Live Server) for best results.

## Features

- Responsive header with Netflix logo, language selector, and “Sign In” button
- Hero section with bold headline, subtext, and email capture UI
- "Popular on Netflix" grid using Bootstrap cards
- FAQ section powered by Bootstrap 5 accordion
- Dark theme styling with custom hero background image
- Fully responsive layout via Bootstrap’s grid and utility classes

## Tech Stack

- HTML5
- CSS3
- Bootstrap 5 (via CDN)

## Project Structure

```
Netflix-Homepage/
├── index.html
├── style.css
└── README.md
```

## Getting Started

1) Clone the repository

```bash
git clone https://github.com/<your-username>/Netflix-Homepage.git
cd Netflix-Homepage
```

2) Open locally

- Double-click `index.html`, or
- Start a dev server (recommended):
  - VS Code: Install the Live Server extension, then "Open with Live Server" on `index.html`.

## Customization

- Text: Edit headings, paragraphs, and FAQ content in `index.html`.
- Images:
  - Hero background: update the `background` URL inside `.hero` in `style.css`.
  - Card images: replace the `img` `src` values in the "Popular on Netflix" section of `index.html`.
- Colors/Theme: Adjust colors in `style.css`. You can also add custom CSS variables to refine styling.
- Components: Extend or modify Bootstrap components (e.g., add more rows, carousels, or sections).

## Deployment (GitHub Pages)

1) Push your code to GitHub.
2) In your GitHub repository, go to: Settings → Pages.
3) Source: Select `main` branch and `/ (root)` folder → Save.
4) After a minute, your site will be available at `https://<your-username>.github.io/<repo-name>/`.

## Accessibility & Best Practices

- Add descriptive `alt` text for images where appropriate.
- Ensure sufficient color contrast against the dark background.
- Use semantic HTML for headings and sections to improve screen reader support.

## Roadmap Ideas

- Add more content rows (Trending Now, Top 10, Continue Watching)
- Implement a carousel/slider for categories
- Hook up the email field with basic validation and a mock signup flow
- Internationalization: wire the language selector to change UI text
- Lazy-load and optimize images for performance
- Improve keyboard navigation and ARIA attributes for accordion

## Acknowledgements

- Bootstrap 5: https://getbootstrap.com/
- Images: Unsplash (used via direct CDN links in the demo)
- Netflix is a registered trademark of Netflix, Inc. This project is not affiliated with or endorsed by Netflix.

## License

This project is intended for educational purposes. Choose and add a license (e.g., MIT) before publishing or distributing.
