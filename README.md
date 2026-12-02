# Blog Website

A simple, responsive blog built with plain HTML, CSS, and JavaScript. It has a sidebar with an About section, a live search box that filters posts, and a comment form under each post.

## Features

- Post list with anchor links from the header navigation
- Live search that filters posts by title and content
- Comment form on each post
- Light fade-in animations and responsive layout

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript

No build step or dependencies are required.

## Project Structure

```
index.html  Page layout and blog posts
style.css   Layout, typography, and animations
log.js      Comment submission and display
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Ch-NikhilReddy/blog-website.git
   cd blog-website
   ```

2. Open `index.html` in a browser.

## Customizing

- **Posts:** each post is an `<article class="blog-post">` in `index.html`. Give it a unique `id`, a `data-title`, and a `data-content` value so search can find it, then add a matching link in the navigation.
- **Comments:** comments are saved to the browser's `localStorage` under each post's comments ID, so they stay on the same browser only.

## Limitations

Comments are stored in the visitor's browser, not on a server, so other visitors do not see them. Connect a backend or a service such as a database or a comments provider to share comments publicly.
