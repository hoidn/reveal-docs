# Reveal.js Complete API Documentation

> Comprehensive documentation for reveal.js - The HTML Presentation Framework
> Version: 4.x

## Table of Contents

1. [Initialization and Setup](#initialization-and-setup)
2. [Configuration Options](#configuration-options)
3. [Core API Methods](#core-api-methods)
4. [Events API](#events-api)
5. [Plugins System](#plugins-system)
6. [Themes](#themes)
7. [Markdown Support](#markdown-support)
8. [Auto-Animate](#auto-animate)
9. [Speaker Notes](#speaker-notes)

---

## Initialization and Setup

### Overview

Reveal.js supports multiple initialization approaches depending on your use case - single presentations, multiple presentations on one page, or ES module usage.

### 1. Global Initialization (Single Presentation)

For most common use cases with a single presentation:

```javascript
Reveal.initialize({ transition: 'none' });

// With Promise handling
Reveal.initialize().then(() => {
  // reveal.js is ready
});
```

### 2. Multiple Presentations (4.0.0+)

When you need multiple presentations on the same page:

```javascript
let deck1 = new Reveal(document.querySelector('.deck1'), {
  embedded: true,
  keyboardCondition: 'focused'
});
deck1.initialize();

let deck2 = new Reveal(document.querySelector('.deck2'), {
  embedded: true
});
deck2.initialize();
```

### 3. ES Module Initialization (4.0.0+)

For modern JavaScript applications using ES modules:

```javascript
import Reveal from 'dist/reveal.esm.js';
import Markdown from 'plugin/markdown/markdown.esm.js';

Reveal.initialize({
  plugins: [Markdown]
});
```

### Initialization Promise

The `initialize()` method returns a promise that resolves when Reveal.js is fully ready:

```javascript
Reveal.initialize().then(() => {
  // reveal.js is ready
  // Safe to call API methods or trigger events
});
```

### Uninitializing

To clean up and remove all framework changes (available in 4.3.0+):

```javascript
Reveal.destroy();
```

---

## Configuration Options

Reveal.js provides extensive configuration options to customize presentation behavior:

### Display Controls
- **`controls`** (boolean/string) - Default: `true` - Controls display of navigation arrows
- **`controlsTutorial`** (boolean) - Default: `true` - Provides control hints to users
- **`controlsLayout`** (string) - Default: `'bottom-right'` - Control placement
- **`controlsBackArrows`** (string) - Default: `'faded'` - Visibility of backwards navigation arrows

### Progress & Navigation
- **`progress`** (boolean) - Default: `true` - Display presentation progress bar
- **`slideNumber`** (boolean/string/function) - Default: `false` - Control slide number display
- **`showSlideNumber`** (string) - Default: `'all'` - Contexts for displaying slide numbers
- **`hash`** (boolean) - Default: `false` - Add current slide to URL hash
- **`navigationMode`** (string) - Default: `'default'` - Control navigation behavior

### Interaction
- **`keyboard`** (boolean) - Default: `true` - Enable keyboard navigation
- **`touch`** (boolean) - Default: `true` - Enable touch navigation
- **`loop`** (boolean) - Default: `false` - Loop presentation
- **`overview`** (boolean) - Default: `true` - Enable slide overview mode

### Layout
- **`center`** (boolean) - Default: `true` - Vertically center slides
- **`fragments`** (boolean) - Default: `true` - Enable/disable slide fragments

### Auto Features
- **`autoSlide`** (number/boolean) - Default: `0` - Control automatic slide progression
- **`autoAnimate`** (boolean) - Default: `true` - Enable auto-animation between slides

### Transitions
- **`transition`** (string) - Default: `'slide'` - Slide transition style (none/fade/slide/convex/concave/zoom)
- **`transitionSpeed`** (string) - Default: `'default'` - Speed of transition (default/fast/slow)

### Performance
- **`viewDistance`** (number) - Default: `3` - Number of slides visible around current slide

### Example Configuration

```javascript
Reveal.initialize({
  controls: true,
  progress: true,
  center: true,
  hash: false,
  transition: 'slide',
  transitionSpeed: 'default',
  backgroundTransition: 'fade',
  autoSlide: 0,
  loop: false,
  keyboard: true,
  overview: true,
  fragments: true,
  fragmentInURL: false,
  embedded: false,
  help: true,
  showNotes: false,
  autoAnimate: true,
  autoAnimateUnmatched: true,
  autoAnimateStyles: [],
  viewDistance: 3,
  plugins: []
});
```

---

## Core API Methods

### Navigation Methods

#### Slide Navigation
- **`Reveal.slide(indexh, indexv, indexf)`** - Navigate to specific slide with horizontal, vertical, and fragment indices

#### Directional Navigation
- **`Reveal.left()`** - Navigate to previous horizontal slide
- **`Reveal.right()`** - Navigate to next horizontal slide
- **`Reveal.up()`** - Navigate to previous vertical slide
- **`Reveal.down()`** - Navigate to next vertical slide
- **`Reveal.prev()`** - Navigate to previous slide in order
- **`Reveal.next()`** - Navigate to next slide in order

#### Fragment Navigation
- **`Reveal.navigateFragment(indexf)`** - Navigate to specific fragment
- **`Reveal.prevFragment()`** - Navigate to previous fragment
- **`Reveal.nextFragment()`** - Navigate to next fragment

#### Navigation State
- **`Reveal.availableRoutes()`** - Returns available navigation directions
- **`Reveal.availableFragments()`** - Returns available fragment navigation

### Slide Retrieval

#### Getting Specific Slides
- **`Reveal.getSlide(indexh, indexv)`** - Get slide element at specified indices
- **`Reveal.getPreviousSlide()`** - Get previous slide element
- **`Reveal.getCurrentSlide()`** - Get current slide element

#### Getting Slide Collections
- **`Reveal.getHorizontalSlides()`** - Get all horizontal slides
- **`Reveal.getVerticalSlides()`** - Get all vertical slides
- **`Reveal.getSlides()`** - Get all slides

#### Slide Counting
- **`Reveal.getTotalSlides()`** - Get total number of slides
- **`Reveal.getSlidePastCount()`** - Get number of slides before current

### State Checking

#### Navigation State
- **`Reveal.hasHorizontalSlides()`** - Check if horizontal slides exist
- **`Reveal.hasVerticalSlides()`** - Check if vertical slides exist
- **`Reveal.isFirstSlide()`** - Check if on first slide
- **`Reveal.isLastSlide()`** - Check if on last slide
- **`Reveal.isVerticalSlide()`** - Check if current slide is vertical
- **`Reveal.isLastVerticalSlide()`** - Check if on last vertical slide

#### Mode States
- **`Reveal.isOverview()`** - Check if in overview mode
- **`Reveal.isAutoSliding()`** - Check if auto-sliding is active
- **`Reveal.isPaused()`** - Check if presentation is paused
- **`Reveal.isReady()`** - Check if reveal.js is fully initialized

### Utility Methods

#### Layout & Display
- **`Reveal.sync()`** - Update controls and presentation
- **`Reveal.layout()`** - Update presentation scale
- **`Reveal.shuffle()`** - Randomize slide order

#### Configuration
- **`Reveal.getConfig()`** - Get current configuration
- **`Reveal.getScale()`** - Get current presentation scale
- **`Reveal.getComputedSlideSize()`** - Get computed slide dimensions
- **`Reveal.getIndices()`** - Get current slide indices
- **`Reveal.getProgress()`** - Get presentation progress (0-1)

#### Mode Toggles
- **`Reveal.toggleHelp()`** - Toggle help overlay
- **`Reveal.toggleOverview()`** - Toggle overview mode
- **`Reveal.toggleAutoSlide()`** - Toggle auto-slide
- **`Reveal.togglePause()`** - Toggle presentation pause

#### DOM Access
- **`Reveal.getRevealElement()`** - Get main reveal.js DOM element

---

## Events API

### Core Presentation Events

#### `ready` Event
**Triggered**: When reveal.js has loaded all non-async dependencies and is ready to accept API calls

```javascript
Reveal.on('ready', (event) => {
  // event.currentSlide, event.indexh, event.indexv
  console.log('Reveal.js is ready!');
});
```

#### `slidechanged` Event
**Triggered**: Each time the slide changes

```javascript
Reveal.on('slidechanged', (event) => {
  // event.previousSlide, event.currentSlide, event.indexh, event.indexv
  console.log(`Moved to slide ${event.indexh}, ${event.indexv}`);
});
```

#### `slidetransitionend` Event
**Triggered**: After slide transition animation is complete

```javascript
Reveal.on('slidetransitionend', (event) => {
  console.log('Slide transition completed:', event.currentSlide);
});
```

#### `resize` Event
**Triggered**: When the presentation scale changes

```javascript
Reveal.on('resize', (event) => {
  // event.scale, event.oldScale, event.size
  console.log(`Scale changed from ${event.oldScale} to ${event.scale}`);
});
```

### Fragment Events

#### `fragmentshown` Event
**Triggered**: When a fragment becomes visible

```javascript
Reveal.on('fragmentshown', (event) => {
  // event.fragment = the fragment DOM element
  console.log('Fragment shown:', event.fragment);
});
```

#### `fragmenthidden` Event
**Triggered**: When a fragment becomes hidden

```javascript
Reveal.on('fragmenthidden', (event) => {
  console.log('Fragment hidden:', event.fragment);
});
```

### Overview Mode Events

#### `overviewshown` Event
**Triggered**: When overview mode is activated

```javascript
Reveal.on('overviewshown', (event) => {
  console.log('Overview mode activated');
});
```

#### `overviewhidden` Event
**Triggered**: When overview mode is deactivated

```javascript
Reveal.on('overviewhidden', (event) => {
  console.log('Overview mode deactivated');
});
```

### Auto-Slide Events

#### `autoslideresumed` Event
**Triggered**: When auto-sliding is resumed

```javascript
Reveal.on('autoslideresumed', (event) => {
  console.log('Auto-slide resumed');
});
```

#### `autoslidepaused` Event
**Triggered**: When auto-sliding is paused

```javascript
Reveal.on('autoslidepaused', (event) => {
  console.log('Auto-slide paused');
});
```

### Event Management

```javascript
// Add event listener
Reveal.on('eventname', callbackFunction);

// Remove specific event listener
Reveal.off('eventname', callbackFunction);

// Remove all listeners for an event
Reveal.off('eventname');
```

---

## Plugins System

### Overview

Plugins extend Reveal.js functionality by providing additional features and capabilities. Reveal.js includes several built-in plugins and provides a comprehensive API for creating custom plugins.

### Built-in Plugins

| Plugin | Description |
|--------|-------------|
| **RevealHighlight** | Syntax highlighting for code blocks |
| **RevealMarkdown** | Markdown content support |
| **RevealSearch** | Slide content search (CTRL+Shift+F) |
| **RevealNotes** | Speaker view in separate window |
| **RevealMath** | Math equation rendering |
| **RevealZoom** | Element zooming (Alt/CTRL+click) |

### Plugin Initialization

#### Standard Script Inclusion

```javascript
<script src="plugin/markdown/markdown.js"></script>
<script>
  Reveal.initialize({
    plugins: [RevealMarkdown],
  });
</script>
```

#### ES Module Approach

```javascript
<script type="module">
  import Reveal from 'dist/reveal.esm.js';
  import Markdown from 'plugin/markdown/markdown.esm.js';
  Reveal.initialize({
    plugins: [Markdown],
  });
</script>
```

### Plugin Management API

```javascript
// Check if a plugin exists
Reveal.hasPlugin('markdown'); // Returns true/false

// Get a specific plugin instance
Reveal.getPlugin('markdown'); // Returns plugin object

// Get all registered plugins
Reveal.getPlugins(); // Returns object with all plugins

// Register a plugin at runtime
Reveal.registerPlugin(MyPlugin);
```

### Creating Custom Plugins

#### Plugin Structure

```javascript
// Basic plugin example
export default () => ({
  id: 'my-plugin',
  init: (deck) => {
    // Plugin initialization code
    console.log('Plugin initialized');
  },
  destroy: () => {
    // Optional cleanup code
    console.log('Plugin destroyed');
  }
});
```

#### Asynchronous Plugin

```javascript
let AsyncPlugin = {
  id: 'async-plugin',
  init: (deck) => {
    return new Promise((resolve) => {
      // Perform async operations
      setTimeout(() => {
        console.log('Plugin initialized asynchronously');
        resolve();
      }, 3000);
    });
  },
};
```

#### Plugin with Key Bindings

```javascript
export default () => ({
  id: 'custom-shortcuts',
  init: (deck) => {
    deck.addKeyBinding({
      keyCode: 84,
      key: 'T',
      description: 'Shuffle slides'
    }, () => {
      deck.shuffle();
      console.log('Slides shuffled!');
    });
  },
});
```

---

## Themes

### Available Themes

Reveal.js includes 12 built-in themes:

1. **black** (default) - Black background, white text, blue links
2. **white** - White background, black text, blue links
3. **league** - Gray background, white text, blue links
4. **beige** - Beige background, dark text, brown links
5. **night** - Black background, thick white text, orange links
6. **serif** - Cappuccino background, gray text, brown links
7. **simple** - White background, black text, blue links
8. **solarized** - Cream-colored background, dark green text, blue links
9. **moon** - Dark blue background, thick grey text, blue links
10. **dracula** - Dark theme with Dracula color scheme
11. **sky** - Blue background, thin dark text, blue links
12. **blood** - Dark background, thick white text, red links

### Theme Configuration

To change themes, modify the stylesheet link in your `index.html`:

```html
<link rel="stylesheet" href="dist/theme/black.css" />
```

### Theme Customization with CSS Variables

All theme variables are exposed as CSS custom properties:

#### Available CSS Variables

```css
:root {
  /* Background and Layout */
  --r-background-color: #191919;
  --r-block-margin: 20px;
  --r-overlay-element-bg-color: 0, 0, 0;
  --r-overlay-element-fg-color: 240, 240, 240;

  /* Typography - Main Text */
  --r-main-font: Source Sans Pro, Helvetica, sans-serif;
  --r-main-font-size: 42px;
  --r-main-color: #fff;

  /* Typography - Headings */
  --r-heading-margin: 0 0 20px 0;
  --r-heading-font: Source Sans Pro, Helvetica, sans-serif;
  --r-heading-color: #fff;
  --r-heading-line-height: 1.2;
  --r-heading-letter-spacing: normal;
  --r-heading-text-transform: uppercase;
  --r-heading-text-shadow: none;
  --r-heading-font-weight: 600;
  --r-heading1-text-shadow: none;
  --r-heading1-size: 2.5em;
  --r-heading2-size: 1.6em;
  --r-heading3-size: 1.3em;
  --r-heading4-size: 1em;

  /* Code Blocks */
  --r-code-font: monospace;

  /* Links */
  --r-link-color: #42affa;
  --r-link-color-dark: #068de9;
  --r-link-color-hover: #8dcffc;

  /* Text Selection */
  --r-selection-background-color: rgba(66, 175, 250, 0.75);
  --r-selection-color: #fff;
}
```

### Creating Custom Themes

#### Using Sass (Recommended)

1. **Duplicate an existing theme**
   ```bash
   cd css/theme/source
   cp white.scss mytheme.scss
   ```

2. **Edit your theme file**
   ```scss
   @import "../template/mixins";
   @import "../template/settings";

   // Override variables
   $backgroundColor: #2b2b2b;
   $mainColor: #ffffff;
   $headingColor: #ffd700;
   $linkColor: #42affa;

   @import "../template/theme";
   ```

3. **Build the theme**
   ```bash
   npm run build -- css-themes
   ```

#### Pure CSS Approach

```css
/* Custom theme CSS */
:root {
  --r-background-color: #1a1a1a;
  --r-main-font: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  --r-main-font-size: 40px;
  --r-main-color: #eee;
  --r-heading-font: 'Helvetica Neue', Helvetica, Arial, sans-serif;
  --r-heading-color: #fff;
  --r-link-color: #268bd2;
}

/* Additional custom styles */
.reveal .slides section {
  text-align: left;
}
```

---

## Markdown Support

### Overview

Reveal.js provides comprehensive Markdown support through the RevealMarkdown plugin, allowing you to write slides using familiar Markdown syntax.

### Plugin Setup

```javascript
<script src="plugin/markdown/markdown.js"></script>
<script>
  Reveal.initialize({
    plugins: [RevealMarkdown],
  });
</script>
```

### Basic Markdown Slides

#### Inline Markdown

```html
<section data-markdown>
  <textarea data-template>
    ## Slide 1
    A paragraph with some text and a [link](https://hakim.se).
    ---
    ## Slide 2
    Another slide with different content.
  </textarea>
</section>
```

#### External Markdown Files

```html
<section
  data-markdown="example.md"
  data-separator="^\n\n\n"
  data-separator-vertical="^\n\n"
  data-separator-notes="^Note:"
  data-charset="iso-8859-15"
>
</section>
```

### Separator Options
- **`data-separator`** - Pattern for horizontal slide separation (default: `^\r?\n---\r?\n$`)
- **`data-separator-vertical`** - Pattern for vertical slide separation (default: `^\r?\n--\r?\n$`)
- **`data-separator-notes`** - Pattern for speaker notes separation (default: `^Note:`)
- **`data-charset`** - Character encoding for external files

### Advanced Features

#### Element Attributes

```markdown
- Item 1 <!-- .element: class="fragment" data-fragment-index="2" -->
- Item 2 <!-- .element: class="fragment" data-fragment-index="1" -->
```

#### Slide Attributes

```markdown
<!-- .slide: data-background="#ff0000" -->
## Red Background Slide
This slide has a red background.
```

#### Syntax Highlighting with Line Numbers

```markdown
```js [1-2|3|4]
let a = 1;
let b = 2;
let c = x => 1 + 2 + x;
c(3);
```
```

#### Line Number Offset

```markdown
```js [712: 1-2|3|4]
// This code block starts line numbering at 712
function example() {
  return "Hello World";
}
```
```

### Configuration Options

```javascript
Reveal.initialize({
  markdown: {
    smartypants: true,
    // Additional marked.js options
  },
  plugins: [RevealMarkdown]
});
```

---

## Auto-Animate

### Overview

Auto-Animate automatically animates elements between adjacent slides when you add the `data-auto-animate` attribute to consecutive slide sections.

### Basic Usage

```html
<section data-auto-animate>
  <h1>Auto-Animate</h1>
</section>
<section data-auto-animate>
  <h1 style="margin-top: 100px; color: red;">Auto-Animate</h1>
</section>
```

### Element Matching

#### Automatic Matching
Elements are matched by:
1. Text content and node type
2. Source attributes (for images, videos, iframes)
3. DOM order

#### Manual Matching with data-id

```html
<section data-auto-animate>
  <div data-id="box" style="height: 50px; background: salmon;"></div>
</section>
<section data-auto-animate>
  <div data-id="box" style="height: 200px; background: blue;"></div>
</section>
```

### Animation Configuration

#### Per-Slide Settings

- **`data-auto-animate-easing`** - CSS easing function (default: "ease")
- **`data-auto-animate-duration`** - Duration in seconds (default: 1.0)
- **`data-auto-animate-delay`** - Delay in seconds (default: 0)
- **`data-auto-animate-unmatched`** - Fade unmatched elements (default: true)

```html
<section data-auto-animate data-auto-animate-easing="ease-in-out" data-auto-animate-duration="2">
  <h1>Slow Animation</h1>
</section>
```

#### Global Configuration

```javascript
Reveal.initialize({
  autoAnimateEasing: 'ease-out',
  autoAnimateDuration: 0.8,
  autoAnimateUnmatched: false
});
```

### Advanced Features

#### Animation Grouping

```html
<section data-auto-animate data-auto-animate-id="sequence-1">
  <h1>Sequence 1 - Slide 1</h1>
</section>
<section data-auto-animate data-auto-animate-id="sequence-1">
  <h1>Sequence 1 - Slide 2</h1>
</section>
```

#### Animation Restart

```html
<section data-auto-animate>
  <h1>Slide 1</h1>
</section>
<section data-auto-animate data-auto-animate-restart>
  <h1>Slide 2 - No animation from previous slide</h1>
</section>
```

#### Auto-Animate Events

```javascript
Reveal.on('autoanimate', (event) => {
  console.log('Auto-animate triggered');
  console.log('From slide:', event.fromSlide);
  console.log('To slide:', event.toSlide);
});
```

### Example Use Cases

#### Code Evolution

```html
<section data-auto-animate>
  <pre data-id="code-animation">
    <code data-trim data-line-numbers>
      let planets = [
        { name: 'mars', diameter: 6779 }
      ]
    </code>
  </pre>
</section>
<section data-auto-animate>
  <pre data-id="code-animation">
    <code data-trim data-line-numbers>
      let planets = [
        { name: 'mars', diameter: 6779 },
        { name: 'earth', diameter: 12756 },
        { name: 'jupiter', diameter: 142984 }
      ]
    </code>
  </pre>
</section>
```

---

## Speaker Notes

### Overview

Speaker Notes provide a separate window for presenters with private notes, timing information, and presentation controls.

### Accessing Speaker View

- **Keyboard Shortcut**: Press `S` key
- **Requirement**: Must run from a local web server

### Plugin Installation

```javascript
<script src="plugin/notes/notes.js"></script>
<script>
  Reveal.initialize({
    plugins: [RevealNotes],
  });
</script>
```

### Adding Speaker Notes

#### HTML Method

```html
<section>
  <h2>Some Slide</h2>
  <aside class="notes">
    Shhh, these are your private notes 📝
  </aside>
</section>
```

#### Markdown Method

```html
<section data-markdown="example.md" data-separator-notes="^Note:">
# Title
## Sub-title

Note:
This will only display in the notes window.
</section>
```

#### Data Attribute Method

```html
<section data-notes="Something important"></section>
```

### Configuration Options

#### Display Notes to Audience

```javascript
Reveal.initialize({
  showNotes: true,  // Display notes on presentation slides
  // or
  showNotes: "separate-page"  // Print notes on separate page for PDF export
});
```

### Timing Features

#### Global Timing Configuration

```javascript
Reveal.initialize({
  defaultTiming: 120,  // Default seconds per slide
  totalTime: 3600      // Total presentation length in seconds
});
```

#### Per-Slide Timing

```html
<section data-timing="90">
  <!-- Slide with custom 90-second timing -->
</section>
```

### Speaker View Features

- **Current Slide**: Main presentation view
- **Next Slide**: Preview of upcoming slide
- **Speaker Notes**: Private notes for current slide
- **Timer Information**: Elapsed time, current time, and pacing
- **Slide Navigation**: Current slide number and total slides

### Advanced Features

- **Markdown Support**: Full Markdown formatting in notes
- **Timer Controls**: Auto-starts, can be reset during presentation
- **Server-Side Notes**: Available via [notes-server](https://github.com/reveal/notes-server) for remote presenting

---

## Additional Resources

- **Official Website**: [revealjs.com](https://revealjs.com)
- **GitHub Repository**: [github.com/hakimel/reveal.js](https://github.com/hakimel/reveal.js)
- **Official Editor**: [slides.com](https://slides.com)
- **Video Course**: [revealjs.com/course](https://revealjs.com/course)
- **Community Plugins**: [github.com/rajgoel/reveal.js-plugins](https://github.com/rajgoel/reveal.js-plugins)

---

*This documentation was compiled from the official reveal.js documentation. For the most up-to-date information, please refer to the official sources.*