---
blogpost: true
date: 2026-12-21 08:00:00
tags: Office, HTML, Presentation, Slide Deck, Single-File HTML, Microsoft PowerPoint, Automation, AI, Presentation-as-Code, Reporting-as-Code
category: Web Development, Tutorials
---

# Building a Presentation in HTML

Traditional presentation software often struggles with inconsistent rendering, poor version control, and rigid layout constraints. For engineers and technical speakers, building a presentation as a single, self-contained HTML file offers a reliable alternative: full CSS layout precision, Git-friendly diffs, offline portability, and zero external dependencies.

## Set Up the Semantic HTML Skeleton

Create a new file named presentation.html. The document structure uses a `<main>` container to hold a sequence of `<section>` elements, each representing an individual slide.

Placing an empty **Overview / Index** slide directly after the title slide gives you a dedicated Slide 2 that JavaScript will populate with links to every topic slide in between—automatically excluding the title slide, the index itself, and the closing summary slide.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Technical Presentation Template</title>
  <style>
    /* CSS styles will go here */
  </style>
</head>
<body>
  <main id="deck" aria-live="polite">
    <!-- Slide 1: Title Slide -->
    <section class="slide active">
      <h1>System Architecture Overview</h1>
      <p class="subtitle">A Modern Approach to Scalable Infrastructure</p>
    </section>

    <!-- Slide 2: Auto-Generated Index / Overview Slide -->
    <section class="slide" id="index-slide">
      <h2>Overview</h2>
      <ul id="index-list"></ul>
    </section>

    <!-- Topic Slides (included in the index) -->
    <section class="slide">
      <h2>Key Objectives</h2>
      <ul>
        <li>Standardize deployment pipelines across teams</li>
        <li>Reduce operational overhead through automation</li>
        <li>Improve observability and incident response times</li>
      </ul>
    </section>

    <section class="slide">
      <h2>Architecture Principles</h2>
      <ul>
        <li>Decouple services with clear API contracts</li>
        <li>Automate testing and security gates in CI/CD</li>
        <li>Design for graceful degradation</li>
      </ul>
    </section>

    <!-- Last Slide: Excluded from the index -->
    <section class="slide">
      <h2>Summary &amp; Next Steps</h2>
      <p>Questions and technical discussion.</p>
    </section>
  </main>

  <a href="#2" id="home-link" class="nav-link" title="Jump to Slide 2 (Overview)">Overview</a>
  <div id="progress-bar" aria-hidden="true"></div>
  <div id="slide-counter" aria-hidden="true"></div>

  <script>
    /* JavaScript logic will go here */
  </script>
</body>
</html>
```

## Implement Responsive Styling and Persistent UI

Add the following CSS inside the `<style>` tags. Using CSS custom properties (`:root` variables) simplifies theming, while `clamp()` ensures typography scales smoothly across both laptop screens and large conference projectors. This block also styles the index links and the persistent UI chrome (progress bar, slide counter, and **Overview** button).

```css
:root {
  --bg-color: #0f172a;
  --text-color: #f8fafc;
  --accent-color: #38bdf8;
  --muted-color: #94a3b8;
  --font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: var(--font-family);
  background-color: var(--bg-color);
  color: var(--text-color);
  overflow: hidden;
}

.slide {
  display: none;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
  width: 100vw;
  height: 100vh;
  padding: clamp(2rem, 8vw, 6rem);
}

.slide.active {
  display: flex;
}

h1 {
  font-size: clamp(2.5rem, 6vw, 4.5rem);
  line-height: 1.1;
  margin-bottom: 1rem;
  color: var(--accent-color);
}

h2 {
  font-size: clamp(2rem, 4vw, 3rem);
  margin-bottom: 2rem;
  border-bottom: 3px solid var(--accent-color);
  padding-bottom: 0.5rem;
}

p, li {
  font-size: clamp(1.25rem, 2.5vw, 1.85rem);
  line-height: 1.6;
}

.subtitle {
  color: var(--muted-color);
}

ul {
  margin-left: 2rem;
}

li {
  margin-bottom: 0.75rem;
}

/* Index Slide Links */
#index-list a {
  color: var(--text-color);
  text-decoration: none;
  border-bottom: 1px dashed var(--muted-color);
  transition: color 0.2s, border-color 0.2s;
}

#index-list a:hover {
  color: var(--accent-color);
  border-color: var(--accent-color);
}

/* Persistent UI: Progress Bar, Counter, and Overview Link */
#progress-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  height: 5px;
  background-color: var(--accent-color);
  width: 0%;
  transition: width 0.25s ease-out;
}

#slide-counter {
  position: fixed;
  bottom: 1rem;
  right: 1.5rem;
  font-size: 1rem;
  color: var(--muted-color);
  font-variant-numeric: tabular-nums;
}

.nav-link {
  position: fixed;
  bottom: 1rem;
  left: 1.5rem;
  font-size: 1rem;
  color: var(--muted-color);
  text-decoration: none;
  border: 1px solid var(--muted-color);
  padding: 0.25rem 0.65rem;
  border-radius: 4px;
  transition: color 0.2s, border-color 0.2s;
}

.nav-link:hover {
  color: var(--accent-color);
  border-color: var(--accent-color);
}
```

## Add Navigation, State Management, and Dynamic Index Generation

Insert the following JavaScript inside the `<script>` tags. Keeping all navigation logic in one place makes the deck easier to maintain. This script handles:

* **Dynamic index generation** by scanning every slide between Slide 2 and the last slide (slides.length \- 1), pulling each slide's `<h2>` title to build clickable links—automatically excluding Slide 1, Slide 2, and the final slide  
* **Keyboard navigation** (Arrow keys, Spacebar, PageUp/PageDown, Home/End)  
* **UI updates** (progress bar width and slide counter)  
* **URL hash syncing** so refreshing the browser keeps you on the same slide  
* **The persistent Overview link** that jumps directly to Slide 2 (index 1) and automatically hides itself on both the title slide (Slide 1\) and the overview slide (Slide 2\)

```js
(() => {
  const slides = Array.from(document.querySelectorAll('.slide'));
  const progressBar = document.getElementById('progress-bar');
  const slideCounter = document.getElementById('slide-counter');
  const homeLink = document.getElementById('home-link');
  const indexList = document.getElementById('index-list');
  let currentIndex = 0;

  function renderSlide(index) {
    currentIndex = Math.max(0, Math.min(index, slides.length - 1));

    slides.forEach((slide, i) => {
      slide.classList.toggle('active', i === currentIndex);
    });

    const progress = ((currentIndex + 1) / slides.length) * 100;
    progressBar.style.width = `${progress}%`;
    slideCounter.textContent = `${currentIndex + 1} / ${slides.length}`;
    homeLink.style.display = currentIndex <= 1 ? 'none' : 'block';
    window.history.replaceState(null, '', `#${currentIndex + 1}`);
  }

  // Build Slide 2 Index (excludes Slide 1, Slide 2 itself, and the last slide)
  if (indexList) {
    for (let i = 2; i < slides.length - 1; i++) {
      const heading = slides[i].querySelector('h2, h1');
      if (!heading) continue;

      const listItem = document.createElement('li');
      const link = document.createElement('a');
      link.href = `#${i + 1}`;
      link.textContent = heading.textContent.trim();
      link.addEventListener('click', (event) => {
        event.preventDefault();
        renderSlide(i);
      });

      listItem.appendChild(link);
      indexList.appendChild(listItem);
    }
  }

  // Keyboard navigation
  document.addEventListener('keydown', (event) => {
    switch (event.key) {
      case 'ArrowRight':
      case 'ArrowDown':
      case ' ':
      case 'PageDown':
        renderSlide(currentIndex + 1);
        break;
      case 'ArrowLeft':
      case 'ArrowUp':
      case 'PageUp':
        renderSlide(currentIndex - 1);
        break;
      case 'Home':
        renderSlide(0);
        break;
      case 'End':
        renderSlide(slides.length - 1);
        break;
    }
  });

  // Persistent link back to Slide 2 (Overview)
  homeLink.addEventListener('click', (event) => {
    event.preventDefault();
    renderSlide(1); // Index 1 corresponds to Slide 2
  });

  // Restore slide state from URL hash on load
  const hashIndex = parseInt(window.location.hash.replace('#', ''), 10);
  renderSlide(Number.isNaN(hashIndex) ? 0 : hashIndex - 1);
})();
```

## Enable Clean Print-to-PDF Exports

Stakeholders frequently request a static PDF copy of a deck after a presentation. Append a `@media print` block to the end of your `<style>` section so the browser prints every slide onto its own page while stripping out all interactive UI chrome—including the progress bar, slide counter, and navigation link.

```css
@media print {
  @page {
    size: landscape;
    margin: 0;
  }

  body {
    overflow: visible;
    background-color: #ffffff;
    color: #000000;
  }

  .slide {
    display: flex !important;
    width: 100vw;
    height: 100vh;
    page-break-after: always;
    break-after: page;
  }

  #progress-bar,
  #slide-counter,
  .nav-link {
    display: none !important;
  }
}
```

## Keep Assets Self-Contained

To ensure the presentation remains strictly a single portable file that works reliably without an internet connection:

* **Diagrams & Icons:** Embed inline `<svg>` markup directly within your slides rather than linking to external image files.  
* **Raster Images:** Convert necessary PNG or JPEG files to Base64 data URIs (`src="data:image/png;base64,..."`) if external hosting is unavailable.  
* **Fonts:** Rely on the native `system-ui` font stack to guarantee instant rendering and eliminate font-loading failures on locked-down presentation machines.

## Run Your Pre-Presentation Checklist

Before delivering the talk, open presentation.html in a modern browser and verify the following:

1. **Fullscreen Mode:** Press F11 (Windows/Linux) or Ctrl+Cmd+F (macOS) to hide browser toolbars.  
2. **Contrast Check:** Verify that text remains legible on high-brightness projectors—adjusting `--bg-color` and `--text-color` in `:root` allows quick theme switches.  
3. **Navigation & Index Check:** Confirm Slide 2 lists only the middle topic slides (excluding the title slide and the last slide), clicking each link jumps to the correct slide, and the **Overview** button stays hidden on Slides 1 and 2 before appearing from Slide 3 onward.  
4. **PDF Export:** Press Ctrl+P / Cmd+P, select **Save as PDF**, ensure **Background graphics** is enabled if you want dark slides preserved, and confirm each slide occupies exactly one page without the navigation link showing.

## Conclusion about Single-File HTML Presentations

By combining semantic HTML, CSS custom properties, and concise vanilla JavaScript, you obtain a lightweight, maintainable presentation template with zero external dependencies. This foundation scales easily—whether you keep it minimal for rapid internal updates or extend it with code-highlighting blocks, speaker-note drawers, and interactive demos.

Presentations-as-Code not only improves version control and collaboration but also empowers technical speakers to deliver consistent, high-quality talks without relying on proprietary software. It also opens the door to automation, AI-assisted slide generation, and integration with reporting pipelines, making it a forward-looking approach for modern technical communication like for Reports-as-Code and Presentation-as-Code workflows.
