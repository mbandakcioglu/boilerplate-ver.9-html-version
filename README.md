# Modern Frontend Boilerplate (Vite + Vituum + Nunjucks + Tailwind)

Base: https://github.com/danyalll1/Vite-Pug-boilerplate/tree/main

This is a modern frontend boilerplate built with Vite, Vituum, Nunjucks (HTML templating), and Tailwind CSS. It's designed for the rapid development of static websites or WordPress themes, with a focus on performance, a clean project structure, and an optimized build process.

## ✨ Features

- **Fast Development**: Leverages Vite's native ESM-based dev server for lightning-fast Hot Module Replacement (HMR).
- **Static Site Generation**: Uses Vituum for powerful file-based routing and static site generation.
- **HTML Templating**: Uses **Nunjucks** (`.njk`) for powerful HTML templating with layout inheritance and macros, using standard HTML syntax.
- **Styling**: Integrated with Tailwind CSS for a utility-first CSS workflow.
- **Pretty URLs**: The build process automatically converts `about.html` into `about/index.html` for cleaner, extension-less URLs.
- **Image Optimization**: Automatically optimizes JPG/PNG images and creates WebP versions during the build process. HTML references are updated to point to the new `.webp` files.
- **Standalone Assets**: Easily include scripts and styles that should be copied to the build output without being processed or bundled by Vite.
- **WordPress Integration**: Can be configured to build assets with paths suitable for a WordPress theme structure.

## 📂 Project Structure

```
├── dist/                  # Production build output
├── src/
│   ├── assets/            # Static assets (images, fonts, etc.)
│   ├── html/              # HTML Templates (Nunjucks)
│   │   ├── components/    # Reusable components
│   │   ├── includes/      # Partials (header, footer, head)
│   │   ├── layout/        # Base layouts
│   │   ├── pages/         # Site pages (e.g., index.njk, about.njk) & JSON data
│   │   └── ui/            # UI-related macros/partials (e.g., headline)
│   ├── scripts/
│   │   ├── app.js         # Main JS entry point (bundled)
│   │   └── standalone-example.js # Example of a standalone script
│   └── styles/
│       ├── app.css        # Main CSS entry point (bundled)
│       └── standalone-example.css  # Example of a standalone stylesheet
├── postbuild.js           # Node script for post-build optimizations
├── tailwind.config.js     # Tailwind CSS configuration
├── vite.config.js         # Vite and plugin configuration
```

## 🚀 Getting Started

### Prerequisites

- Node.js (LTS version recommended)
- npm (or pnpm/yarn)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/mbandakcioglu/boilerplate-ver.9.git
    ```
2.  Navigate to the project directory:
    ```bash
    cd <project-directory>
    ```
3.  Install dependencies:
    ```bash
    npm install
    ```

### Available Scripts

- `npm run dev`: Starts the Vite development server with HMR.
- `npm run build`: Builds the project for production. This includes asset optimization and runs the `postbuild.js` script.
- `npm run preview`: Starts a local server to preview the production build from the `dist` directory.

## ⚙️ Configuration

All main configurations are located in `vite.config.js`.

### Project Type

You can configure the build output paths for either a standard static site or a WordPress theme.

```javascript
// vite.config.js
const projectSetup = {
	projectName: "my-theme", // WordPress theme name or HTML project name
	projectType: "wordpress", // "html" or "wordpress"
};
```

- `html`: Assets will be placed in `/assets/`.
- `wordpress`: Assets will be placed in `/wp-content/themes/my-theme/assets/`.

### Standalone Scripts & Styles

If you have scripts or styles that should not be bundled with `app.js` or `app.css`, you can add them to the `standaloneScripts` or `standaloneStyles` arrays. These files will be copied directly to the `dist` folder, and the HTML links will be updated accordingly during the build.

This is useful for legacy scripts, third-party libraries that don't work well with bundlers, or page-specific assets.

```javascript
// vite.config.js

// Script files to be copied to dist without being bundled
const standaloneScripts = ["src/scripts/standalone-example.js"];

// Style files to be copied to dist without being bundled
const standaloneStyles = ["src/styles/standalone-example.css"];
```

To use them in your Nunjucks files, simply link them as you would in development:

```html
<!-- src/html/pages/index.njk -->

<link rel="stylesheet" href="/src/styles/standalone-example.css" />
<script src="/src/scripts/standalone-example.js"></script>
```

The build process will automatically rewrite these paths to their final destination in the `dist` folder.

## 📝 Templating (Nunjucks)

The project uses Nunjucks for HTML templating.

- **Pages**: Located in `src/html/pages`. Use `.njk` extension.
- **Data**: Page-specific variables (title, description, etc.) are defined in a **sidecar JSON file** with the same name.
  - Example: `index.njk` <-> `index.njk.json`
- **Layouts**: Base templates in `src/html/layout`.
- **Includes**: Partial HTML snippets in `src/html/includes`.

Example Page (`src/html/pages/about.njk`):

```html
{% extends "src/html/layout/layout.njk" %} {% block content %}
<h1>{{ title }}</h1>
<p>Welcome to the about page.</p>
{% endblock %}
```

Example Data (`src/html/pages/about.njk.json`):

```json
{
	"title": "About Us",
	"description": "Learn more about our team."
}
```
