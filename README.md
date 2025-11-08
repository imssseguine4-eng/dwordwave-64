
# TechLog - Static HTML/CSS Blog

This repository contains the complete source code for TechLog, a futuristic, dark-themed static blog built entirely with HTML and CSS. The project is designed to be lightweight, fast, and easily deployable on any static hosting service (e.g., Netlify, Vercel, GitHub Pages).

## Design & Thematic Choices

As per the project requirements, the following characteristics were randomly selected to define the blog's identity:

*   **Blog Name / Theme:** TechLog
*   **Language:** English
*   **Font:** Fira Code (a monospaced font from Google Fonts, fitting the tech theme)
*   **Tone of Voice:** Tech / Futuristic

## Features

*   **100% Static:** No JavaScript, frameworks, or backend dependencies. Pure HTML and CSS for maximum performance and security.
*   **Responsive Design:** Built using a mobile-first approach with CSS Grid and Flexbox to ensure a seamless experience on all devices.
*   **SEO-Optimized:** Utilizes semantic HTML tags, unique meta titles and descriptions for each page, and a logical content hierarchy.
*   **Futuristic UI/UX:** A dark-mode design with neon accents and the Fira Code font to create a unique, tech-inspired aesthetic.
*   **Cross-Browser Compatibility:** Adheres to modern web standards for consistent performance across all major browsers.

## File Structure

The project is organized into the following files:

*   `index.html`: The main homepage (data dashboard), featuring an introduction and a grid of the latest analysis reports (articles).
*   `offers.html`: A sub-page that provides direct data links to offer categories.
*   `about.html`: A sub-page detailing the blog's core mission and protocols.
*   `contact.html`: A sub-page with a secure contact form interface.
*   `article-*.html`: Individual HTML files for each of the nine supermarket analysis reports.
*   `styles.css`: A single stylesheet containing all CSS rules for the entire website's futuristic theme.

## How to Extend

To upload a new analysis report (article) to the blog:

1.  Create a new HTML file (e.g., `article-new-protocol.html`).
2.  Use an existing article file as a template by copying its structure.
3.  Update the `<title>`, meta description, and keywords in the `<head>` section with relevant data.
4.  Change the `<h1>` and replace the article content within the `<main>` section.
5.  Add a new article card to the `index.html` homepage linking to your new file.
6.  Update the "Related Transmissions" sidebar in other relevant articles to include a link to the new report.
