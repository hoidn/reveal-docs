# Reveal.js Complete API Guide

A comprehensive guide for building presentations with reveal.js, compiled from the official codebase documentation.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Core API Methods](#core-api-methods)
3. [Configuration Options](#configuration-options)
4. [Content and Markup](#content-and-markup)
5. [Theming and Styling](#theming-and-styling)
6. [Plugin System](#plugin-system)
7. [Events and Hooks](#events-and-hooks)
8. [Advanced Features](#advanced-features)

---

## Getting Started

### Basic Setup

```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="dist/reveal.css">
    <link rel="stylesheet" href="dist/theme/black.css">
</head>
<body>
    <div class="reveal">
        <div class="slides">
            <section>Slide 1</section>
            <section>Slide 2</section>
        </div>
    </div>
    <script src="dist/reveal.js"></script>
    <script>
        Reveal.initialize({
            hash: true,
            plugins: [ RevealMarkdown, RevealHighlight, RevealNotes ]
        });
    </script>
</body>
</html>
```

---

## Core API Methods

### Initialization

#### `Reveal.initialize(options)`
Starts up the presentation and initializes reveal.js.
- **Returns**: Promise that resolves when ready
```javascript
Reveal.initialize({
    controls: true,
    progress: true,
    center: true,
    hash: true
}).then(() => {
    console.log('Reveal.js is ready!');
});
```

#### `Reveal.configure(options)`
Updates configuration after initialization.
```javascript
Reveal.configure({
    controls: false,
    progress: false
});
```

### Navigation Methods

#### Slide Navigation
- `Reveal.slide(h, v, f, origin)` - Navigate to specific slide
- `Reveal.next(options)` - Next slide/fragment
- `Reveal.prev(options)` - Previous slide/fragment
- `Reveal.left(options)` - Navigate left
- `Reveal.right(options)` - Navigate right
- `Reveal.up(options)` - Navigate up
- `Reveal.down(options)` - Navigate down

```javascript
// Navigate to specific slides
Reveal.slide(2);           // Go to slide 2
Reveal.slide(1, 2);        // Go to slide 1, sub-slide 2
Reveal.slide(0, 0, 3);     // Go to first slide, fragment 3

// Skip fragments
Reveal.next({skipFragments: true});
```

#### Fragment Navigation
- `Reveal.nextFragment()` - Next fragment
- `Reveal.prevFragment()` - Previous fragment
- `Reveal.navigateFragment(index)` - Navigate to specific fragment

### State Management

#### `Reveal.getState()`
Get current presentation state.
```javascript
const state = Reveal.getState();
// Returns: { indexh, indexv, indexf, paused, overview }
```

#### `Reveal.setState(state)`
Restore presentation to a given state.
```javascript
const savedState = JSON.parse(localStorage.getItem('presentationState'));
Reveal.setState(savedState);
```

### Slide Query Methods

- `Reveal.getCurrentSlide()` - Current slide element
- `Reveal.getPreviousSlide()` - Previous slide element
- `Reveal.getSlides()` - Array of all slides
- `Reveal.getSlide(x, y)` - Get slide at specific indices
- `Reveal.getTotalSlides()` - Total number of slides
- `Reveal.getProgress()` - Presentation progress (0-1)
- `Reveal.getSlideNotes(slide)` - Get speaker notes

### Presentation Control

- `Reveal.sync()` - Sync with current DOM state
- `Reveal.layout()` - Force layout update
- `Reveal.shuffle()` - Randomize slide order
- `Reveal.toggleOverview(override)` - Toggle overview mode
- `Reveal.togglePause(override)` - Toggle pause mode
- `Reveal.toggleAutoSlide(override)` - Toggle auto-slide

### Event Handling

```javascript
// Add event listener
Reveal.on('slidechanged', function(event) {
    console.log(`Moved to slide ${event.indexh}.${event.indexv}`);
});

// Remove event listener
Reveal.off('slidechanged', listener);
```

---

## Configuration Options

### Display & Layout

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `width` | number | 960 | Normal width of presentation |
| `height` | number | 700 | Normal height of presentation |
| `margin` | number | 0.04 | Empty space around content |
| `minScale` | number | 0.2 | Minimum scale bounds |
| `maxScale` | number | 2.0 | Maximum scale bounds |
| `center` | boolean | true | Vertical centering of slides |
| `embedded` | boolean | false | Embedded mode flag |
| `disableLayout` | boolean | false | Disable default layout |

### Navigation & Controls

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `controls` | boolean/string | true | Display control arrows |
| `controlsLayout` | string | 'bottom-right' | Control position |
| `controlsBackArrows` | string | 'faded' | Back arrow visibility |
| `keyboard` | boolean | true | Enable keyboard shortcuts |
| `touch` | boolean | true | Enable touch navigation |
| `mouseWheel` | boolean | false | Enable mouse wheel navigation |
| `loop` | boolean | false | Loop the presentation |
| `navigationMode` | string | 'default' | Navigation behavior |
| `shuffle` | boolean | false | Randomize slide order |

### Progress & Indicators

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `progress` | boolean | true | Show progress bar |
| `slideNumber` | boolean/string | false | Display slide numbers |
| `showSlideNumber` | string | 'all' | When to show slide numbers |

### URL & History

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `hash` | boolean | false | Add slide number to URL |
| `history` | boolean | false | Push changes to browser history |
| `hashOneBasedIndex` | boolean | false | Use 1-based indexing |

### Fragments

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `fragments` | boolean | true | Enable fragments globally |
| `fragmentInURL` | boolean | true | Include fragment in URL |

### Auto-Slide

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `autoSlide` | number | 0 | Auto-slide interval (ms) |
| `autoSlideStoppable` | boolean | true | Stop on user input |
| `autoSlideMethod` | function | null | Custom navigation method |

### Transitions

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `transition` | string | 'slide' | Transition style |
| `transitionSpeed` | string | 'default' | Transition speed |
| `backgroundTransition` | string | 'fade' | Background transition |

### Media

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `autoPlayMedia` | boolean/null | null | Autoplay embedded media |
| `preloadIframes` | boolean/null | null | Preload lazy-loaded iframes |

### View Modes

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `overview` | boolean | true | Enable overview mode |
| `help` | boolean | true | Show help overlay |
| `view` | string | null | Initialize in specific view |

---

## Content and Markup

### Slide Structure

#### Basic HTML Structure
```html
<div class="reveal">
    <div class="slides">
        <!-- Horizontal slide -->
        <section>
            <h1>Title</h1>
            <p>Content</p>
        </section>

        <!-- Vertical slide stack -->
        <section>
            <section>Top slide</section>
            <section>Sub-slide 1</section>
            <section>Sub-slide 2</section>
        </section>
    </div>
</div>
```

#### Data Attributes
```html
<!-- Auto-slide timing -->
<section data-autoslide="2000">
    Auto-advances after 2 seconds
</section>

<!-- Background -->
<section data-background-color="#ff0000">
    Red background
</section>

<!-- Transitions -->
<section data-transition="zoom" data-transition-speed="slow">
    Custom transition
</section>

<!-- Hidden slides -->
<section data-visibility="hidden">
    Hidden from presentation
</section>

<!-- Custom state -->
<section data-state="custom-state">
    Triggers custom event
</section>
```

### Markdown Support

#### Inline Markdown
```html
<section data-markdown>
    <script type="text/template">
        ## Markdown Slide

        - Item 1
        - Item 2

        ```javascript
        console.log('Code block');
        ```
    </script>
</section>
```

#### External Markdown
```html
<section data-markdown="slides.md"
         data-separator="^\n\n\n"
         data-separator-vertical="^\n\n">
</section>
```

### Fragments

#### Fragment Types
```html
<!-- Basic fragments -->
<p class="fragment">Appears on click</p>
<p class="fragment fade-out">Fades out</p>
<p class="fragment highlight-red">Highlights red</p>
<p class="fragment fade-in-then-out">Fades in, then out</p>

<!-- Fragment order -->
<p class="fragment" data-fragment-index="3">Third</p>
<p class="fragment" data-fragment-index="1">First</p>
<p class="fragment" data-fragment-index="2">Second</p>
```

#### Available Fragment Classes
- `fade-in`, `fade-out`, `fade-up`, `fade-down`, `fade-left`, `fade-right`
- `fade-in-then-out`, `fade-in-then-semi-out`
- `grow`, `shrink`, `strike`
- `highlight-red`, `highlight-green`, `highlight-blue`
- `highlight-current-red`, `highlight-current-green`, `highlight-current-blue`

### Code Highlighting

```html
<!-- Basic syntax highlighting -->
<pre><code class="javascript">
function hello() {
    console.log("Hello World!");
}
</code></pre>

<!-- Line numbers and highlighting -->
<pre><code class="javascript" data-line-numbers="1,3-5">
const a = 1;
const b = 2;
const c = a + b;
console.log(c);
</code></pre>

<!-- Progressive line highlighting -->
<pre><code class="javascript" data-line-numbers="1|2|3">
// First this line is highlighted
// Then this line
// Finally this line
</code></pre>
```

### Speaker Notes

```html
<!-- Inline notes -->
<section>
    <h2>Slide Title</h2>
    <aside class="notes">
        These are speaker notes.
        - Remember to mention key point
        - Ask for questions
    </aside>
</section>

<!-- Data attribute notes -->
<section data-notes="Quick note here">
    <h2>Slide Content</h2>
</section>
```

### Media Embedding

#### Images
```html
<!-- Basic image -->
<img src="image.png" alt="Description">

<!-- Stretch to fit -->
<img class="r-stretch" src="image.png">

<!-- Lazy loading -->
<img data-src="image.png">
```

#### Videos
```html
<!-- Autoplay video -->
<video data-autoplay src="video.mp4"></video>

<!-- With controls -->
<video controls src="video.mp4"></video>

<!-- Background video -->
<section data-background-video="video.mp4"
         data-background-video-loop
         data-background-video-muted>
</section>
```

#### Iframes
```html
<!-- Basic iframe -->
<iframe src="https://example.com"></iframe>

<!-- Lazy loaded -->
<iframe data-src="https://example.com"></iframe>

<!-- Preload -->
<iframe data-src="https://example.com" data-preload></iframe>
```

### Backgrounds

```html
<!-- Color background -->
<section data-background-color="#ff0000">

<!-- Gradient -->
<section data-background-gradient="linear-gradient(to bottom, #000000, #ffffff)">

<!-- Image -->
<section data-background-image="image.jpg"
         data-background-size="cover"
         data-background-position="center">

<!-- Video -->
<section data-background-video="video.mp4"
         data-background-video-loop
         data-background-video-muted>

<!-- Iframe -->
<section data-background-iframe="https://example.com">
```

### Auto-Animate

```html
<!-- Enable auto-animate between slides -->
<section data-auto-animate>
    <h1>Title</h1>
    <p>Content</p>
</section>

<section data-auto-animate>
    <h1>Title</h1>
    <p>Content</p>
    <p>New content appears</p>
</section>

<!-- Match specific elements -->
<section data-auto-animate>
    <div data-id="box" style="width: 100px; height: 100px;"></div>
</section>

<section data-auto-animate>
    <div data-id="box" style="width: 200px; height: 200px;"></div>
</section>
```

### Math Support

```html
<!-- Inline math -->
<p>The equation is $E = mc^2$</p>

<!-- Display math -->
<div class="math">
$$\frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$
</div>

<!-- LaTeX blocks -->
\[
\begin{aligned}
\nabla \times \vec{\mathbf{B}} -\, \frac1c\, \frac{\partial\vec{\mathbf{E}}}{\partial t} & = \frac{4\pi}{c}\vec{\mathbf{j}} \\
\nabla \cdot \vec{\mathbf{E}} & = 4 \pi \rho \\
\nabla \times \vec{\mathbf{E}}\, +\, \frac1c\, \frac{\partial\vec{\mathbf{B}}}{\partial t} & = \vec{\mathbf{0}} \\
\nabla \cdot \vec{\mathbf{B}} & = 0
\end{aligned}
\]
```

---

## Theming and Styling

### Built-in Themes

#### Dark Themes
- `black` - Clean dark with blue accents
- `night` - Dark with gold accents
- `blood` - Dark with red accents
- `dracula` - Based on Dracula color scheme
- `league` - Dramatic shadows and gradients
- `moon` - Dark blue theme

#### Light Themes
- `white` - Clean light theme
- `sky` - Light blue gradient
- `beige` - Warm beige
- `serif` - Classic serif typography
- `solarized` - Solarized Light colors
- `simple` - Minimal light theme

#### Applying Themes
```html
<link rel="stylesheet" href="dist/theme/black.css">
```

### CSS Variables

All themes expose CSS custom properties with `--r-` prefix:

```css
:root {
    --r-background-color: #191919;
    --r-main-font: Source Sans Pro, sans-serif;
    --r-main-font-size: 42px;
    --r-main-color: #fff;

    --r-heading-font: Source Sans Pro, sans-serif;
    --r-heading-color: #fff;
    --r-heading1-size: 2.5em;

    --r-link-color: #42affa;
    --r-selection-background-color: rgba(66, 175, 250, 0.75);
}
```

### Layout Classes

```css
.r-stack      /* Grid overlay stack */
.r-hstack     /* Horizontal flex stack */
.r-vstack     /* Vertical flex stack */
.r-stretch    /* Stretch to container */
.r-fit-text   /* Fit text sizing */
```

### Creating Custom Themes

1. Create SCSS file in `/css/theme/source/`:
```scss
// custom-theme.scss
@import "../template/mixins";
@import "../template/settings";

// Custom variables
$backgroundColor: #1a1a2e;
$mainFont: 'Inter', sans-serif;
$mainColor: #e94560;
$headingColor: #0f3460;
$linkColor: #16213e;

@import "../template/theme";

// Additional customizations
.reveal h1 {
    text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
}
```

2. Build theme: `npm run build -- css-themes`
3. Use theme: `<link rel="stylesheet" href="dist/theme/custom-theme.css">`

---

## Plugin System

### Built-in Plugins

#### Highlight
Syntax highlighting for code blocks.
```javascript
import RevealHighlight from 'reveal.js/plugin/highlight/highlight.js';
Reveal.initialize({
    plugins: [ RevealHighlight ]
});
```

#### Markdown
Write slides in Markdown.
```javascript
import RevealMarkdown from 'reveal.js/plugin/markdown/markdown.js';
Reveal.initialize({
    plugins: [ RevealMarkdown ]
});
```

#### Notes
Speaker notes and presenter view.
```javascript
import RevealNotes from 'reveal.js/plugin/notes/notes.js';
Reveal.initialize({
    plugins: [ RevealNotes ]
});
```
Press `S` to open speaker view.

#### Math
Mathematical equations with MathJax/KaTeX.
```javascript
import RevealMath from 'reveal.js/plugin/math/math.js';
Reveal.initialize({
    plugins: [ RevealMath.MathJax2 ] // or MathJax3, KaTeX
});
```

#### Search
Text search across all slides.
```javascript
import RevealSearch from 'reveal.js/plugin/search/search.js';
Reveal.initialize({
    plugins: [ RevealSearch ]
});
```
`Ctrl+Shift+F` to search.

#### Zoom
Click to zoom into slide areas.
```javascript
import RevealZoom from 'reveal.js/plugin/zoom/zoom.js';
Reveal.initialize({
    plugins: [ RevealZoom ]
});
```
`Alt+Click` to zoom.

### Creating Custom Plugins

```javascript
const MyPlugin = () => {
    let deck;

    return {
        id: 'my-plugin',

        init: function(reveal) {
            deck = reveal;

            // Plugin initialization
            console.log('Plugin initialized');

            // Listen to events
            deck.on('slidechanged', (event) => {
                console.log('Slide changed:', event.currentSlide);
            });

            // Add keyboard shortcuts
            deck.addKeyBinding({
                keyCode: 84, // 'T' key
                key: 'T',
                description: 'My Plugin Action'
            }, () => {
                console.log('T key pressed');
            });
        },

        destroy: function() {
            // Cleanup
            console.log('Plugin destroyed');
        }
    };
};

// Register plugin
Reveal.initialize({
    plugins: [ MyPlugin ]
});
```

### Plugin API Access

Plugins receive the full reveal instance with access to all methods:
- Navigation: `slide()`, `next()`, `prev()`
- State: `getState()`, `setState()`, `getCurrentSlide()`
- Configuration: `getConfig()`, `configure()`
- Events: `on()`, `off()`
- Elements: `getRevealElement()`, `getSlidesElement()`

---

## Events and Hooks

### Core Events

#### Lifecycle Events
- `ready` - Reveal.js initialized
- `resize` - Layout changed

#### Navigation Events
- `beforeslidechange` - Before slide change (cancelable)
- `slidechanged` - After slide change
- `slidetransitionend` - Transition complete

#### Fragment Events
- `fragmentshown` - Fragment(s) shown
- `fragmenthidden` - Fragment(s) hidden

#### View Events
- `overviewshown` - Overview mode activated
- `overviewhidden` - Overview mode deactivated
- `paused` - Presentation paused
- `resumed` - Presentation resumed

### Event Handling

```javascript
// Listen for slide changes
Reveal.on('slidechanged', function(event) {
    // event.previousSlide, event.currentSlide,
    // event.indexh, event.indexv
    console.log(`Moved to slide ${event.indexh}.${event.indexv}`);
});

// Listen for fragments
Reveal.on('fragmentshown', function(event) {
    // event.fragment = the fragment DOM element
    console.log('Fragment shown:', event.fragment);
});

// Custom state events
Reveal.on('custom-state', function() {
    console.log('Entered slide with custom-state');
});

// One-time listener
Reveal.on('ready', () => {
    console.log('Ready!');
}, { once: true });
```

### Custom Events

```html
<!-- Trigger custom state event -->
<section data-state="special-slide">
    Content
</section>
```

```javascript
Reveal.on('special-slide', function() {
    // Triggered when entering/leaving slide
    document.body.classList.add('special-mode');
});
```

---

## Advanced Features

### Multiplexing

Share presentation control across multiple devices.

```javascript
Reveal.initialize({
    multiplex: {
        secret: null, // null for clients
        id: 'presentation-id',
        url: 'https://reveal-multiplex.glitch.me'
    }
});
```

### Jump to Slide

Enable `G` key to jump to slide:
```javascript
Reveal.initialize({
    jumpToSlide: true
});
```

### Print/PDF Export

Add `?print-pdf` to URL, then print:
```
http://localhost:8000/?print-pdf
```

Configure PDF settings:
```javascript
Reveal.initialize({
    pdfMaxPagesPerSlide: 1,
    pdfSeparateFragments: true
});
```

### Keyboard Shortcuts

Default shortcuts:
- `→` / `SPACE` - Next slide
- `←` - Previous slide
- `↑` / `↓` - Navigate vertically
- `HOME` / `END` - First/last slide
- `ESC` / `O` - Overview mode
- `F` - Fullscreen
- `S` - Speaker notes
- `B` / `.` - Pause/blackout
- `G` - Jump to slide (if enabled)
- `?` - Show help

Custom keyboard bindings:
```javascript
Reveal.addKeyBinding({
    keyCode: 84,
    key: 'T',
    description: 'Show timer'
}, function() {
    showTimer();
});
```

### API Control from Parent Window

When embedded in iframe:
```javascript
// Parent window
const iframe = document.querySelector('iframe');
iframe.contentWindow.postMessage(
    JSON.stringify({ method: 'next' }), '*'
);
```

Enable with:
```javascript
Reveal.initialize({
    postMessage: true,
    postMessageEvents: true
});
```

### Performance Optimization

```javascript
Reveal.initialize({
    // Limit view distance on mobile
    viewDistance: 3,
    mobileViewDistance: 2,

    // Disable expensive features
    transition: 'none',
    backgroundTransition: 'none',

    // Lazy load content
    preloadIframes: false
});
```

### Accessibility

```javascript
Reveal.initialize({
    // Focus management
    focusBodyOnPageVisibilityChange: true,

    // Progress indicators
    progress: true,
    slideNumber: 'c/t',

    // Keyboard navigation
    keyboard: true,
    keyboardCondition: 'focused'
});
```

### Touch Gestures

Enable on touch devices:
```javascript
Reveal.initialize({
    touch: true
});
```

Gestures:
- Swipe left/right - Navigate horizontally
- Swipe up/down - Navigate vertically
- Pinch - Overview mode
- Double tap - Zoom

---

## Quick Reference

### Essential Methods

```javascript
// Initialize
Reveal.initialize(options);

// Navigate
Reveal.slide(h, v, f);
Reveal.next();
Reveal.prev();

// State
const state = Reveal.getState();
Reveal.setState(state);

// Query
const slide = Reveal.getCurrentSlide();
const progress = Reveal.getProgress();

// Control
Reveal.toggleOverview();
Reveal.togglePause();

// Events
Reveal.on('slidechanged', handler);
Reveal.off('slidechanged', handler);
```

### Common Patterns

#### Save/Restore Position
```javascript
// Save
localStorage.setItem('position', JSON.stringify(Reveal.getState()));

// Restore
const position = JSON.parse(localStorage.getItem('position'));
if (position) Reveal.setState(position);
```

#### Custom Controls
```javascript
document.querySelector('#custom-next').addEventListener('click', () => {
    Reveal.next();
});
```

#### Dynamic Slides
```javascript
// Add slide
const slide = document.createElement('section');
slide.innerHTML = '<h2>New Slide</h2>';
document.querySelector('.slides').appendChild(slide);
Reveal.sync();

// Remove slide
const slideToRemove = Reveal.getSlide(2, 0);
slideToRemove.parentNode.removeChild(slideToRemove);
Reveal.sync();
```

#### Progress Bar
```javascript
Reveal.on('slidechanged', () => {
    const progress = Reveal.getProgress();
    document.querySelector('#custom-progress').style.width =
        (progress * 100) + '%';
});
```

---

## Resources

- [Official Documentation](https://revealjs.com)
- [GitHub Repository](https://github.com/hakimel/reveal.js)
- [Demo Presentation](https://revealjs.com/demo)
- [Plugin Directory](https://github.com/hakimel/reveal.js/wiki/Plugins,-Tools-and-Hardware)

---

*This guide was compiled from reveal.js version 5.2.1 source code analysis.*