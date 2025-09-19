# Reveal.js Complete API Reference

> The definitive guide to reveal.js - The HTML Presentation Framework
> Version: 5.x (with notes for 4.x compatibility)

## Table of Contents

1. [Initialization and Setup](#initialization-and-setup)
2. [Configuration Options](#configuration-options)
3. [Core API Methods](#core-api-methods)
4. [Events System](#events-system)
5. [Content and Markup](#content-and-markup)
6. [Theming and Styling](#theming-and-styling)
7. [Plugin System](#plugin-system)
8. [Markdown Support](#markdown-support)
9. [Auto-Animate](#auto-animate)
10. [Speaker Notes](#speaker-notes)
11. [Advanced Features](#advanced-features)
12. [Keyboard Shortcuts](#keyboard-shortcuts)
13. [Additional Resources](#additional-resources)

---

## Initialization and Setup

### Overview

Reveal.js supports multiple initialization approaches depending on your use case - single presentations, multiple presentations on one page, or ES module usage.

### 1. Global Initialization (Single Presentation)

The most common approach for a single presentation:

```javascript
// Simple initialization
Reveal.initialize({ transition: 'none' });

// With Promise handling
Reveal.initialize({
  hash: true,
  plugins: [ RevealMarkdown, RevealHighlight, RevealNotes ]
}).then(() => {
  // reveal.js is ready
  console.log('Presentation ready!');
});
```

### 2. Multiple Presentations (4.0.0+)

When you need multiple independent presentations on the same page:

```javascript
// First presentation
let deck1 = new Reveal(document.querySelector('.deck1'), {
  embedded: true,
  keyboardCondition: 'focused'
});
deck1.initialize();

// Second presentation
let deck2 = new Reveal(document.querySelector('.deck2'), {
  embedded: true,
  keyboardCondition: 'focused'
});
deck2.initialize();

// Access individual deck APIs
deck1.slide(1, 0);
deck2.slide(2, 0);
```

### 3. ES Module Initialization (4.0.0+)

For modern JavaScript applications:

```javascript
import Reveal from 'dist/reveal.esm.js';
import Markdown from 'plugin/markdown/markdown.esm.js';
import Highlight from 'plugin/highlight/highlight.esm.js';

Reveal.initialize({
  plugins: [Markdown, Highlight]
});
```

### Basic HTML Structure

```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="dist/reveal.css">
    <link rel="stylesheet" href="dist/theme/black.css">
    <!-- Optional: Code syntax highlighting theme -->
    <link rel="stylesheet" href="plugin/highlight/monokai.css">
</head>
<body>
    <div class="reveal">
        <div class="slides">
            <section>Slide 1</section>
            <section>
                <section>Vertical Stack - Slide 1</section>
                <section>Vertical Stack - Slide 2</section>
            </section>
            <section>Slide 3</section>
        </div>
    </div>

    <script src="dist/reveal.js"></script>
    <script src="plugin/notes/notes.js"></script>
    <script src="plugin/markdown/markdown.js"></script>
    <script src="plugin/highlight/highlight.js"></script>
    <script>
        Reveal.initialize({
            hash: true,
            plugins: [ RevealMarkdown, RevealHighlight, RevealNotes ]
        });
    </script>
</body>
</html>
```

### Initialization Promise

The `initialize()` method returns a promise that resolves when Reveal.js is fully ready:

```javascript
Reveal.initialize({
  // Configuration options
}).then(() => {
  // Safe to call API methods
  console.log('Current slide:', Reveal.getCurrentSlide());

  // Add custom event listeners
  Reveal.on('slidechanged', handleSlideChange);

  // Trigger custom initialization
  initCustomFeatures();
});
```

### Uninitializing (4.3.0+)

To completely remove reveal.js and restore the DOM to its pre-initialization state:

```javascript
// Cleanup and remove all framework changes
Reveal.destroy();
```

---

## Configuration Options

Reveal.js provides 89+ configuration options to customize presentation behavior. Here's the complete reference:

### Display & Layout

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `width` | number | `960` | Normal width of the presentation in pixels |
| `height` | number | `700` | Normal height of the presentation in pixels |
| `margin` | number | `0.04` | Factor of display size to remain empty around content |
| `minScale` | number | `0.2` | Minimum scale bounds |
| `maxScale` | number | `2.0` | Maximum scale bounds |
| `display` | string | `'block'` | Display mode for slides |
| `center` | boolean | `true` | Vertically center slides |
| `embedded` | boolean | `false` | Flags if running in embedded mode |
| `disableLayout` | boolean | `false` | Disable default reveal.js slide layout |

### Navigation & Controls

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `controls` | boolean/string | `true` | Display control arrows (`true`, `false`, `"speaker-only"`) |
| `controlsTutorial` | boolean | `true` | Help users learn controls with hints |
| `controlsLayout` | string | `'bottom-right'` | Control position (`"edges"`, `"bottom-right"`) |
| `controlsBackArrows` | string | `'faded'` | Backwards arrow visibility (`"faded"`, `"hidden"`, `"visible"`) |
| `navigationMode` | string | `'default'` | Navigation behavior (`"default"`, `"linear"`, `"grid"`) |
| `loop` | boolean | `false` | Loop the presentation |
| `rtl` | boolean | `false` | Right-to-left presentation direction |
| `shuffle` | boolean | `false` | Randomize slide order on load |
| `mouseWheel` | boolean | `false` | Enable mouse wheel navigation |

### Input Methods

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `keyboard` | boolean | `true` | Enable keyboard shortcuts |
| `keyboardCondition` | function/string | `null` | When to capture keyboard events |
| `touch` | boolean | `true` | Enable touch navigation |
| `disableLayout` | boolean | `false` | Disable default reveal.js layout |

### Progress & Indicators

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `progress` | boolean | `true` | Display progress bar |
| `slideNumber` | boolean/string/function | `false` | Display slide numbers |
| `showSlideNumber` | string | `'all'` | When to show numbers (`"all"`, `"print"`, `"speaker"`) |

#### Slide Number Formats
- `true` - Show slide number
- `false` - Hide slide number
- `"h.v"` - Horizontal.vertical (default)
- `"h/v"` - Horizontal/vertical
- `"c"` - Flattened slide number
- `"c/t"` - Current/total

### URL & History

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `hash` | boolean | `false` | Add slide number to URL |
| `hashOneBasedIndex` | boolean | `false` | Use 1-based indexing in URL |
| `respondToHashChanges` | boolean | `true` | Monitor hash changes |
| `history` | boolean | `false` | Push changes to browser history |
| `fragmentInURL` | boolean | `true` | Include fragment in URL |

### Fragments

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `fragments` | boolean | `true` | Enable fragments globally |
| `fragmentInURL` | boolean | `true` | Include fragment index in URL |
| `sortFragmentsOnSync` | boolean | `true` | Auto-sort fragment indices |

### View Modes

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `overview` | boolean | `true` | Enable overview mode |
| `help` | boolean | `true` | Show help overlay |
| `pause` | boolean | `true` | Enable pause/blackout |
| `showNotes` | boolean | `false` | Show speaker notes to all |
| `showHiddenSlides` | boolean | `false` | Show hidden slides |
| `view` | string | `null` | Initialize in specific view (`"print"`, `"scroll"`) |

### Scroll View Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `scrollLayout` | string | `'full'` | Scroll layout (`"full"`, `"compact"`) |
| `scrollSnap` | string/boolean | `'mandatory'` | Scroll snapping behavior |
| `scrollProgress` | string/boolean | `'auto'` | Scroll progress bar visibility |
| `scrollActivationWidth` | number | `435` | Auto-activate scroll below width |

### Auto-Slide

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `autoSlide` | number/boolean | `0` | Auto-slide interval in ms |
| `autoSlideStoppable` | boolean | `true` | Stop auto-slide on user input |
| `autoSlideMethod` | function | `null` | Custom navigation for auto-slide |
| `defaultTiming` | number | `null` | Default seconds per slide |

### Transitions

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `transition` | string | `'slide'` | Transition style |
| `transitionSpeed` | string | `'default'` | Transition speed |
| `backgroundTransition` | string | `'fade'` | Background transition |

#### Transition Types
- `none` - No transition
- `fade` - Fade in/out
- `slide` - Slide horizontally
- `convex` - 3D convex effect
- `concave` - 3D concave effect
- `zoom` - Zoom in/out

### Auto-Animate

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `autoAnimate` | boolean | `true` | Enable auto-animation |
| `autoAnimateMatcher` | function | `null` | Custom element matcher |
| `autoAnimateEasing` | string | `'ease'` | Animation easing |
| `autoAnimateDuration` | number | `1.0` | Animation duration |
| `autoAnimateUnmatched` | boolean | `true` | Animate unmatched elements |
| `autoAnimateStyles` | array | *[see below]* | Animatable CSS properties |

Default `autoAnimateStyles`:
```javascript
['opacity', 'color', 'background-color', 'padding', 'font-size',
 'line-height', 'letter-spacing', 'border-width', 'border-color',
 'border-radius', 'outline', 'outline-offset']
```

### Media

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `autoPlayMedia` | boolean/null | `null` | Autoplay embedded media |
| `preloadIframes` | boolean/null | `null` | Preload lazy-loaded iframes |
| `preventIframeAutoFocus` | boolean | `true` | Prevent iframe auto-focus |
| `previewLinks` | boolean | `false` | Open links in preview overlay |

### Parallax Background

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `parallaxBackgroundImage` | string | `''` | Parallax image URL |
| `parallaxBackgroundSize` | string | `''` | Background size (CSS) |
| `parallaxBackgroundRepeat` | string | `''` | Background repeat |
| `parallaxBackgroundPosition` | string | `''` | Background position |
| `parallaxBackgroundHorizontal` | number | `null` | Horizontal movement |
| `parallaxBackgroundVertical` | number | `null` | Vertical movement |

### Performance

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `viewDistance` | number | `3` | Slides visible around current |
| `mobileViewDistance` | number | `2` | Mobile view distance |

### PDF Export

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `pdfMaxPagesPerSlide` | number | `Infinity` | Max pages per slide in PDF |
| `pdfSeparateFragments` | boolean | `true` | Separate fragments in PDF |
| `pdfPageHeightOffset` | number | `-1` | Height offset for PDF pages |

### Advanced

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `jumpToSlide` | boolean | `true` | Enable jump-to-slide shortcuts |
| `focusBodyOnPageVisibilityChange` | boolean | `true` | Focus body on visibility change |
| `postMessage` | boolean | `true` | Enable postMessage API |
| `postMessageEvents` | boolean | `false` | Forward events via postMessage |
| `hideInactiveCursor` | boolean | `true` | Hide inactive cursor |
| `hideCursorTime` | number | `5000` | Cursor hide delay (ms) |

### Plugins & Dependencies

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `plugins` | array | `[]` | Plugin objects to register |
| `dependencies` | array | `[]` | Script dependencies (legacy) |

### Complete Configuration Example

```javascript
Reveal.initialize({
  // Display
  width: 960,
  height: 700,
  margin: 0.1,
  minScale: 0.2,
  maxScale: 1.5,

  // Navigation
  controls: true,
  controlsLayout: 'bottom-right',
  controlsTutorial: true,
  progress: true,
  slideNumber: 'c/t',
  hash: true,
  history: false,
  keyboard: true,
  overview: true,
  center: true,
  touch: true,
  loop: false,
  rtl: false,
  navigationMode: 'default',
  shuffle: false,

  // Fragments
  fragments: true,
  fragmentInURL: true,

  // Auto-slide
  autoSlide: 0,
  autoSlideStoppable: true,
  defaultTiming: 120,

  // Transitions
  transition: 'slide',
  transitionSpeed: 'default',
  backgroundTransition: 'fade',

  // Auto-animate
  autoAnimate: true,
  autoAnimateEasing: 'ease',
  autoAnimateDuration: 1.0,
  autoAnimateUnmatched: true,

  // Media
  autoPlayMedia: null,
  preloadIframes: null,

  // View modes
  embedded: false,
  help: true,
  showNotes: false,

  // Performance
  viewDistance: 3,
  mobileViewDistance: 2,

  // PDF Export
  pdfMaxPagesPerSlide: Number.POSITIVE_INFINITY,
  pdfSeparateFragments: true,
  pdfPageHeightOffset: -1,

  // Plugins
  plugins: [ RevealMarkdown, RevealHighlight, RevealNotes, RevealMath, RevealSearch, RevealZoom ]
});
```

---

## Core API Methods

### Navigation Methods

#### Slide Navigation

##### `Reveal.slide(h, v, f, origin)`
Navigate to specific slide.
- **Parameters**:
  - `h` (number): Horizontal index
  - `v` (number, optional): Vertical index
  - `f` (number, optional): Fragment index
  - `origin` (string, optional): Origin identifier for multiplex
- **Returns**: undefined

```javascript
Reveal.slide(2);           // Go to slide 2
Reveal.slide(1, 2);        // Go to slide 1, sub-slide 2
Reveal.slide(0, 0, 3);     // Go to first slide, fragment 3
```

#### Directional Navigation

All directional methods accept optional `{skipFragments: boolean}` parameter:

- **`Reveal.next(options)`** - Navigate to next slide/fragment
- **`Reveal.prev(options)`** - Navigate to previous slide/fragment
- **`Reveal.left(options)`** - Navigate left
- **`Reveal.right(options)`** - Navigate right
- **`Reveal.up(options)`** - Navigate up
- **`Reveal.down(options)`** - Navigate down

Alternative method names (aliases):
- `navigateNext()`, `navigatePrev()`, `navigateLeft()`, `navigateRight()`, `navigateUp()`, `navigateDown()`

```javascript
// Include fragments
Reveal.next();

// Skip fragments
Reveal.next({skipFragments: true});
```

#### Fragment Navigation

- **`Reveal.nextFragment()`** - Navigate to next fragment
- **`Reveal.prevFragment()`** - Navigate to previous fragment
- **`Reveal.navigateFragment(index)`** - Navigate to specific fragment

### State Management

#### `Reveal.getState()`
Get current presentation state.
- **Returns**: Object
```javascript
{
  indexh: 2,        // Horizontal slide index
  indexv: 1,        // Vertical slide index
  indexf: 0,        // Fragment index
  paused: false,    // Is paused
  overview: false   // Is in overview mode
}
```

#### `Reveal.setState(state)`
Restore presentation to a given state.
```javascript
// Save state
const savedState = Reveal.getState();
localStorage.setItem('presentationState', JSON.stringify(savedState));

// Restore state
const state = JSON.parse(localStorage.getItem('presentationState'));
Reveal.setState(state);
```

### Slide Retrieval

#### Getting Slides
- **`Reveal.getCurrentSlide()`** - Returns current slide element
- **`Reveal.getPreviousSlide()`** - Returns previous slide element
- **`Reveal.getSlides()`** - Returns array of all slides
- **`Reveal.getHorizontalSlides()`** - Returns horizontal slides
- **`Reveal.getVerticalSlides()`** - Returns vertical slides
- **`Reveal.getSlide(x, y)`** - Get slide at specific indices

#### Slide Information
- **`Reveal.getTotalSlides()`** - Total number of slides
- **`Reveal.getSlidePastCount(slide)`** - Slides before current/specified
- **`Reveal.getProgress()`** - Presentation progress (0-1)
- **`Reveal.getIndices(slide)`** - Get indices for slide
- **`Reveal.getSlidesAttributes()`** - Get attributes for all slides

#### Slide Metadata
- **`Reveal.getSlideBackground(x, y)`** - Get background element
- **`Reveal.getSlideNotes(slide)`** - Get speaker notes

### State Checking

#### Navigation State
- **`Reveal.hasHorizontalSlides()`** - Check for horizontal slides
- **`Reveal.hasVerticalSlides()`** - Check for vertical slides
- **`Reveal.isFirstSlide()`** - Check if on first slide
- **`Reveal.isLastSlide()`** - Check if on last slide
- **`Reveal.isLastVerticalSlide()`** - Check if on last vertical
- **`Reveal.isVerticalSlide(slide)`** - Check if slide is vertical
- **`Reveal.isVerticalStack(slide)`** - Check if slide is a stack

#### Mode States
- **`Reveal.isPaused()`** - Check if paused
- **`Reveal.isReady()`** - Check if initialized
- **`Reveal.isOverview()`** - Check if in overview
- **`Reveal.isScrollView()`** - Check if in scroll view
- **`Reveal.isPrintView()`** - Check if in print view
- **`Reveal.isFocused()`** - Check if focused
- **`Reveal.isAutoSliding()`** - Check if auto-sliding

#### Navigation Availability
- **`Reveal.availableRoutes()`** - Available navigation directions
```javascript
// Returns: { left: true, right: true, up: false, down: false }
```
- **`Reveal.availableFragments()`** - Available fragment navigation
```javascript
// Returns: { prev: false, next: true }
```

### Presentation Control

#### Layout & Display
- **`Reveal.sync()`** - Sync with current DOM state
- **`Reveal.layout()`** - Force layout update
- **`Reveal.shuffle()`** - Randomize slide order
- **`Reveal.getScale()`** - Get current scale
- **`Reveal.getComputedSlideSize()`** - Get computed dimensions

#### Mode Toggles
- **`Reveal.toggleOverview(override)`** - Toggle overview mode
- **`Reveal.toggleScrollView(override)`** - Toggle scroll view
- **`Reveal.togglePause(override)`** - Toggle pause/blackout
- **`Reveal.toggleAutoSlide(override)`** - Toggle auto-slide
- **`Reveal.toggleJumpToSlide(override)`** - Toggle jump UI
- **`Reveal.toggleHelp(override)`** - Toggle help overlay

#### Auto-slide Control
- **`Reveal.pauseAutoSlide()`** - Pause auto-sliding
- **`Reveal.resumeAutoSlide()`** - Resume auto-sliding

### Configuration

- **`Reveal.configure(options)`** - Update configuration
- **`Reveal.getConfig()`** - Get current configuration

```javascript
// Update configuration after initialization
Reveal.configure({
  controls: false,
  progress: false,
  transition: 'zoom'
});
```

### DOM Access

- **`Reveal.getRevealElement()`** - Get main container
- **`Reveal.getSlidesElement()`** - Get slides container
- **`Reveal.getViewportElement()`** - Get viewport element
- **`Reveal.getBackgroundsElement()`** - Get backgrounds container

### Media Control

- **`Reveal.startEmbeddedContent()`** - Start media in current slide
- **`Reveal.stopEmbeddedContent()`** - Stop media in current slide
- **`Reveal.loadSlide(slide)`** - Load slide content
- **`Reveal.unloadSlide(slide)`** - Unload slide content

### Utility Methods

- **`Reveal.getSlidePath()`** - Get current URL hash path
- **`Reveal.destroy()`** - Uninitialize reveal.js (4.3.0+)

### Plugin Management

- **`Reveal.registerPlugin(plugin)`** - Register a plugin
- **`Reveal.hasPlugin(name)`** - Check if plugin exists
- **`Reveal.getPlugin(name)`** - Get plugin instance
- **`Reveal.getPlugins()`** - Get all plugins

### Keyboard Management

- **`Reveal.addKeyBinding(binding, callback)`** - Add key binding
- **`Reveal.removeKeyBinding(keyCode)`** - Remove key binding
- **`Reveal.triggerKey(keyCode)`** - Trigger key press
- **`Reveal.registerKeyboardShortcut(key, description)`** - Register shortcut

```javascript
// Add custom key binding
Reveal.addKeyBinding({
  keyCode: 84,
  key: 'T',
  description: 'Show timer'
}, () => {
  console.log('Timer activated');
});
```

---

## Events System

### Core Lifecycle Events

#### `ready`
Triggered when reveal.js has loaded all non-async dependencies and is ready.

```javascript
Reveal.on('ready', (event) => {
  // event.currentSlide, event.indexh, event.indexv
  console.log('Reveal.js is ready!');
});
```

#### `resize`
Triggered when presentation scale changes.

```javascript
Reveal.on('resize', (event) => {
  // event.scale, event.oldScale, event.size
  console.log(`Scale changed from ${event.oldScale} to ${event.scale}`);
});
```

### Navigation Events

#### `beforeslidechange`
Triggered before a slide change. **Cancelable**.

```javascript
Reveal.on('beforeslidechange', (event) => {
  // event.indexh, event.indexv
  if (shouldPreventChange) {
    event.preventDefault(); // Cancel slide change
  }
});
```

#### `slidechanged`
Triggered after slide change.

```javascript
Reveal.on('slidechanged', (event) => {
  // event.previousSlide, event.currentSlide, event.indexh, event.indexv
  console.log(`Moved to slide ${event.indexh}.${event.indexv}`);
});
```

#### `slidetransitionend`
Triggered when slide transition animation completes.

```javascript
Reveal.on('slidetransitionend', (event) => {
  // event.currentSlide, event.indexh, event.indexv
  console.log('Transition complete');
});
```

### Fragment Events

#### `fragmentshown`
Triggered when fragment(s) become visible.

```javascript
Reveal.on('fragmentshown', (event) => {
  // event.fragment - first fragment
  // event.fragments - all fragments shown
  console.log('Fragments shown:', event.fragments);
});
```

#### `fragmenthidden`
Triggered when fragment(s) become hidden.

```javascript
Reveal.on('fragmenthidden', (event) => {
  // event.fragment - first fragment
  // event.fragments - all fragments hidden
  console.log('Fragments hidden:', event.fragments);
});
```

### Visibility Events

#### `visible`
Triggered on elements when they become visible.

```javascript
Reveal.on('visible', (event) => {
  // event.target - element that became visible
  console.log('Element visible:', event.target);
});
```

#### `hidden`
Triggered on fragments when they become hidden.

```javascript
Reveal.on('hidden', (event) => {
  // event.target - fragment that was hidden
  console.log('Fragment hidden:', event.target);
});
```

### View Mode Events

#### Overview Mode
- **`overviewshown`** - Overview mode activated
- **`overviewhidden`** - Overview mode deactivated

```javascript
Reveal.on('overviewshown', (event) => {
  console.log('Overview mode activated');
});
```

#### Pause Events
- **`paused`** - Presentation paused
- **`resumed`** - Presentation resumed

### Auto-slide Events
- **`autoslideresumed`** - Auto-sliding resumed
- **`autoslidepaused`** - Auto-sliding paused

### Auto-Animate Events

#### `autoanimate`
Triggered when auto-animation runs.

```javascript
Reveal.on('autoanimate', (event) => {
  // event.fromSlide - source slide
  // event.toSlide - target slide
  // event.sheet - animation stylesheet
  console.log('Auto-animating between slides');
});
```

### Custom State Events

Slides with `data-state` attributes trigger custom events:

```html
<section data-state="special-state">
  <h2>Special Slide</h2>
</section>
```

```javascript
Reveal.on('special-state', () => {
  console.log('Entered special state slide');
  document.body.classList.add('special-mode');
});
```

### PDF Events

#### `pdf-ready`
Triggered when PDF layout is ready for printing.

```javascript
Reveal.on('pdf-ready', () => {
  console.log('Ready for PDF export');
});
```

### Event Management

#### Adding Event Listeners

```javascript
// Standard method
Reveal.on('eventname', callback);

// With options
Reveal.on('slidechanged', callback, {
  once: true,      // Remove after first trigger
  passive: true    // Never calls preventDefault()
});

// Legacy method (still supported)
Reveal.addEventListener('eventname', callback);
```

#### Removing Event Listeners

```javascript
// Remove specific listener
Reveal.off('eventname', callback);

// Remove all listeners for event
Reveal.off('eventname');

// Legacy method
Reveal.removeEventListener('eventname', callback);
```

#### Dispatching Custom Events

```javascript
// Dispatch custom event
Reveal.dispatchEvent({
  type: 'custom-event',
  data: { custom: 'data' }
});
```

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

        <!-- Nested content -->
        <section>
            <section>
                <h2>Main Point</h2>
            </section>
            <section>
                <h3>Sub-point 1</h3>
                <p>Details</p>
            </section>
        </section>
    </div>
</div>
```

### Data Attributes

#### Slide-Level Attributes

```html
<!-- Auto-slide timing (milliseconds) -->
<section data-autoslide="2000">
    Auto-advances after 2 seconds
</section>

<!-- Custom timing for speaker notes (seconds) -->
<section data-timing="90">
    90-second timing for this slide
</section>

<!-- Background color -->
<section data-background-color="#ff0000">
    Red background
</section>

<!-- Background gradient -->
<section data-background-gradient="linear-gradient(to bottom, #283b95, #17b2c3)">
    Gradient background
</section>

<!-- Background image -->
<section data-background-image="image.jpg"
         data-background-size="cover"
         data-background-position="center"
         data-background-repeat="no-repeat"
         data-background-opacity="0.5">
    Image background
</section>

<!-- Background video -->
<section data-background-video="video.mp4"
         data-background-video-loop
         data-background-video-muted>
    Video background
</section>

<!-- Background iframe -->
<section data-background-iframe="https://example.com"
         data-background-interactive>
    Interactive iframe background
</section>

<!-- Transitions -->
<section data-transition="zoom"
         data-transition-speed="slow">
    Custom transition
</section>

<!-- Separate transitions for in/out -->
<section data-transition="slide-in fade-out">
    Different in and out transitions
</section>

<!-- Hidden slides -->
<section data-visibility="hidden">
    Not shown in presentation
</section>

<!-- Custom state -->
<section data-state="special-state">
    Triggers custom state event
</section>

<!-- Notes -->
<section data-notes="Speaker notes here">
    Slide with notes
</section>
```

### Fragments

#### Basic Fragments

```html
<!-- Simple fragments -->
<p class="fragment">Appears first</p>
<p class="fragment">Appears second</p>
<p class="fragment">Appears third</p>

<!-- Fragment with custom order -->
<p class="fragment" data-fragment-index="3">Third</p>
<p class="fragment" data-fragment-index="1">First</p>
<p class="fragment" data-fragment-index="2">Second</p>
```

#### Fragment Animation Classes

```html
<!-- Fade animations -->
<p class="fragment fade-in">Fades in</p>
<p class="fragment fade-out">Fades out</p>
<p class="fragment fade-up">Fades up</p>
<p class="fragment fade-down">Fades down</p>
<p class="fragment fade-left">Fades from left</p>
<p class="fragment fade-right">Fades from right</p>
<p class="fragment fade-in-then-out">Fades in, then out</p>
<p class="fragment fade-in-then-semi-out">Fades in, then partially out</p>

<!-- Grow/Shrink -->
<p class="fragment grow">Grows</p>
<p class="fragment semi-fade-out">Semi-fades out</p>
<p class="fragment shrink">Shrinks</p>
<p class="fragment strike">Strike through</p>

<!-- Highlight -->
<p class="fragment highlight-red">Highlights red</p>
<p class="fragment highlight-green">Highlights green</p>
<p class="fragment highlight-blue">Highlights blue</p>
<p class="fragment highlight-current-red">Current red</p>
<p class="fragment highlight-current-green">Current green</p>
<p class="fragment highlight-current-blue">Current blue</p>

<!-- Custom fragments -->
<p class="fragment custom">Custom animation</p>
```

#### Nested Fragments

```html
<div class="fragment">
    <p>Parent appears first</p>
    <ul>
        <li class="fragment">Child 1 appears second</li>
        <li class="fragment">Child 2 appears third</li>
    </ul>
</div>
```

### Code Highlighting

#### Basic Syntax Highlighting

```html
<!-- Simple code block -->
<pre><code class="javascript">
function hello() {
    console.log("Hello World!");
}
</code></pre>

<!-- With data-trim to remove extra whitespace -->
<pre><code class="javascript" data-trim>
    function hello() {
        console.log("Hello World!");
    }
</code></pre>
```

#### Line Numbers and Highlighting

```html
<!-- Line numbers -->
<pre><code class="javascript" data-line-numbers>
const a = 1;
const b = 2;
const c = a + b;
console.log(c);
</code></pre>

<!-- Specific line highlighting -->
<pre><code class="javascript" data-line-numbers="1,3-5">
const a = 1;      // Not highlighted
const b = 2;      // Highlighted
const c = a + b;  // Highlighted
console.log(c);   // Highlighted
const d = 5;      // Highlighted
</code></pre>

<!-- Progressive line highlighting (fragments) -->
<pre><code class="javascript" data-line-numbers="1|2|3-4">
const a = 1;      // Highlighted first
const b = 2;      // Highlighted second
const c = a + b;  // Highlighted third
console.log(c);   // Highlighted third
</code></pre>

<!-- Line number offset -->
<pre><code class="javascript" data-line-numbers data-ln-start-from="712">
// Line numbers start at 712
function example() {
    return "Hello";
}
</code></pre>
```

#### Code Animation

```html
<!-- Animate code changes between slides -->
<section data-auto-animate>
    <pre data-id="code-animation"><code class="javascript" data-trim>
    let planets = [
        { name: 'mars', diameter: 6779 }
    ]
    </code></pre>
</section>

<section data-auto-animate>
    <pre data-id="code-animation"><code class="javascript" data-trim>
    let planets = [
        { name: 'mars', diameter: 6779 },
        { name: 'earth', diameter: 12756 },
        { name: 'jupiter', diameter: 142984 }
    ]
    </code></pre>
</section>
```

### Speaker Notes

#### HTML Method

```html
<section>
    <h2>Slide Title</h2>
    <aside class="notes">
        These are speaker notes.
        - Remember key points
        - Ask for questions
        - Check timing
    </aside>
</section>
```

#### Data Attribute Method

```html
<section data-notes="Quick notes here">
    <h2>Content</h2>
</section>
```

#### Fragment-Specific Notes

```html
<section>
    <p>Base content</p>
    <p class="fragment" data-notes="Explain this point">Fragment with notes</p>
</section>
```

### Media Embedding

#### Images

```html
<!-- Basic image -->
<img src="image.png" alt="Description">

<!-- Stretch to fit slide -->
<img class="r-stretch" src="image.png">

<!-- Lazy loading -->
<img data-src="image.png">

<!-- With fragments -->
<img class="fragment" src="image.png">
```

#### Videos

```html
<!-- Basic video -->
<video src="video.mp4"></video>

<!-- With controls -->
<video controls src="video.mp4"></video>

<!-- Autoplay -->
<video data-autoplay src="video.mp4"></video>

<!-- Lazy loaded -->
<video data-src="video.mp4"></video>

<!-- Full options -->
<video data-autoplay
       data-src="video.mp4"
       loop
       muted
       controls>
</video>
```

#### Audio

```html
<!-- Basic audio -->
<audio src="audio.mp3" controls></audio>

<!-- Autoplay -->
<audio data-autoplay src="audio.mp3"></audio>
```

#### Iframes

```html
<!-- Basic iframe -->
<iframe src="https://example.com"></iframe>

<!-- Lazy loaded -->
<iframe data-src="https://example.com"></iframe>

<!-- Preload when within view distance -->
<iframe data-src="https://example.com" data-preload></iframe>

<!-- Stretch to fill -->
<iframe class="r-stretch" data-src="https://example.com"></iframe>

<!-- Interactive background iframe -->
<section data-background-iframe="https://example.com"
         data-background-interactive>
</section>
```

### Layout Utilities

#### Stack Layouts

```html
<!-- Horizontal stack -->
<div class="r-hstack">
    <div>Item 1</div>
    <div>Item 2</div>
    <div>Item 3</div>
</div>

<!-- Vertical stack -->
<div class="r-vstack">
    <div>Item 1</div>
    <div>Item 2</div>
    <div>Item 3</div>
</div>

<!-- Grid overlay stack -->
<div class="r-stack">
    <img class="fragment" src="image1.png">
    <img class="fragment" src="image2.png">
    <img class="fragment" src="image3.png">
</div>
```

#### Stretch and Fit

```html
<!-- Stretch element to available space -->
<img class="r-stretch" src="image.png">

<!-- Fit text to container -->
<h2 class="r-fit-text">FITS TO CONTAINER</h2>
```

#### Alignment Classes

```html
<!-- Item alignment -->
<div class="r-hstack items-start">...</div>
<div class="r-hstack items-center">...</div>
<div class="r-hstack items-end">...</div>
<div class="r-hstack items-stretch">...</div>

<!-- Justify content -->
<div class="r-hstack justify-start">...</div>
<div class="r-hstack justify-center">...</div>
<div class="r-hstack justify-end">...</div>
<div class="r-hstack justify-between">...</div>
<div class="r-hstack justify-around">...</div>
```

### Math Support

```html
<!-- Inline math with MathJax/KaTeX -->
<p>The equation is $E = mc^2$</p>
<p>Probability: \(P(E) = {n \choose k} p^k (1-p)^{n-k}\)</p>

<!-- Display math -->
<div class="math">
$$\frac{1}{\sqrt{2\pi\sigma^2}} e^{-\frac{(x-\mu)^2}{2\sigma^2}}$$
</div>

<!-- LaTeX blocks -->
\[
\begin{aligned}
\nabla \times \vec{\mathbf{B}} -\, \frac1c\, \frac{\partial\vec{\mathbf{E}}}{\partial t} & = \frac{4\pi}{c}\vec{\mathbf{j}} \\
\nabla \cdot \vec{\mathbf{E}} & = 4 \pi \rho
\end{aligned}
\]
```

---

## Theming and Styling

### Built-in Themes

Reveal.js includes 16 built-in themes:

#### Dark Themes
- **black** - Clean dark with blue accents (#42affa)
- **night** - Dark with gold accents (#e7ad52)
- **blood** - Dark with red accents (#a23)
- **dracula** - Based on Dracula color scheme
- **league** - Original theme with dramatic shadows
- **moon** - Dark blue theme

#### Light Themes
- **white** - Clean light theme
- **sky** - Light blue gradient background
- **beige** - Warm beige theme
- **serif** - Classic serif typography
- **solarized** - Solarized Light colors
- **simple** - Minimal light theme

#### High Contrast Variants
- **black-contrast** - High contrast black
- **white-contrast** - High contrast white

### Applying Themes

```html
<!-- In HTML -->
<link rel="stylesheet" href="dist/theme/black.css">

<!-- Dynamic theme switching -->
<script>
document.getElementById('theme-selector').addEventListener('change', (e) => {
    document.getElementById('theme').setAttribute('href',
        `dist/theme/${e.target.value}.css`);
});
</script>
```

### CSS Variables

All themes expose CSS custom properties with `--r-` prefix:

```css
:root {
  /* Background and Layout */
  --r-background-color: #191919;
  --r-block-margin: 20px;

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

  /* Heading Sizes */
  --r-heading1-size: 2.5em;
  --r-heading2-size: 1.6em;
  --r-heading3-size: 1.3em;
  --r-heading4-size: 1em;

  /* Code Blocks */
  --r-code-font: monospace;

  /* Links */
  --r-link-color: #42affa;
  --r-link-color-hover: #8dcffc;

  /* Text Selection */
  --r-selection-background-color: rgba(66, 175, 250, 0.75);
  --r-selection-color: #fff;

  /* Controls */
  --r-controls-color: #42affa;
  --r-progress-color: #42affa;
}
```

### Creating Custom Themes

#### Using Sass (Recommended)

1. **Create theme file** (`css/theme/source/custom.scss`):

```scss
@import "../template/mixins";
@import "../template/settings";

// Custom fonts
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap');

// Override theme variables
$backgroundColor: #1a1a2e;
$mainFont: 'Inter', sans-serif;
$mainFontSize: 40px;
$mainColor: #e94560;

$headingFont: 'Inter', sans-serif;
$headingColor: #0f3460;
$headingTextTransform: none;
$headingFontWeight: 700;

$linkColor: #16213e;
$linkColorHover: lighten($linkColor, 20%);

$selectionBackgroundColor: #e94560;
$selectionColor: #fff;

// Include base theme
@import "../template/theme";

// Additional customizations
.reveal {
  // Custom styles
  h1, h2, h3 {
    text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
  }

  blockquote {
    border-left: 5px solid var(--r-link-color);
    padding-left: 20px;
  }

  pre code {
    border-radius: 8px;
  }
}
```

2. **Build theme**:
```bash
npm run build -- css-themes
```

3. **Use theme**:
```html
<link rel="stylesheet" href="dist/theme/custom.css">
```

#### Pure CSS Approach

```css
/* custom-theme.css */
:root {
  /* Override CSS variables */
  --r-background-color: #1a1a2e;
  --r-main-font: 'Inter', sans-serif;
  --r-main-font-size: 40px;
  --r-main-color: #e94560;
  --r-heading-font: 'Inter', sans-serif;
  --r-heading-color: #0f3460;
  --r-link-color: #16213e;
}

/* Additional styles */
.reveal h1 {
  border-bottom: 3px solid var(--r-link-color);
  padding-bottom: 10px;
}

.reveal .slides section {
  text-align: left;
}
```

### Transition Styles

Available transition types for slides and backgrounds:

```javascript
Reveal.initialize({
  transition: 'slide',        // none/fade/slide/convex/concave/zoom
  transitionSpeed: 'default', // default/fast/slow
  backgroundTransition: 'fade'
});
```

Per-slide transitions:

```html
<section data-transition="zoom">
  <h2>Zoom transition</h2>
</section>

<section data-transition="slide-in fade-out">
  <h2>Different in/out transitions</h2>
</section>
```

---

## Plugin System

### Overview

Plugins extend Reveal.js functionality. The framework includes 6 built-in plugins and provides a comprehensive API for custom plugins.

### Built-in Plugins

| Plugin | Description | Activation |
|--------|-------------|------------|
| **RevealHighlight** | Syntax highlighting for code blocks | Automatic |
| **RevealMarkdown** | Markdown content support | Automatic |
| **RevealNotes** | Speaker view with notes | Press `S` |
| **RevealMath** | Math equations (MathJax/KaTeX) | Automatic |
| **RevealSearch** | Search across slides | `Ctrl+Shift+F` |
| **RevealZoom** | Zoom into slide elements | `Alt+Click` |

### Plugin Installation

#### Standard Script Inclusion

```html
<script src="plugin/highlight/highlight.js"></script>
<script src="plugin/markdown/markdown.js"></script>
<script src="plugin/notes/notes.js"></script>
<script src="plugin/math/math.js"></script>
<script src="plugin/search/search.js"></script>
<script src="plugin/zoom/zoom.js"></script>

<script>
  Reveal.initialize({
    plugins: [
      RevealHighlight,
      RevealMarkdown,
      RevealNotes,
      RevealMath.MathJax2, // or MathJax3, KaTeX
      RevealSearch,
      RevealZoom
    ]
  });
</script>
```

#### ES Module Approach

```javascript
import Reveal from 'dist/reveal.esm.js';
import Highlight from 'plugin/highlight/highlight.esm.js';
import Markdown from 'plugin/markdown/markdown.esm.js';
import Notes from 'plugin/notes/notes.esm.js';

Reveal.initialize({
  plugins: [ Highlight, Markdown, Notes ]
});
```

### Plugin Management API

```javascript
// Check if plugin exists
Reveal.hasPlugin('markdown'); // Returns boolean

// Get plugin instance
const markdownPlugin = Reveal.getPlugin('markdown');

// Get all plugins
const allPlugins = Reveal.getPlugins();

// Register plugin at runtime
Reveal.registerPlugin(MyCustomPlugin);
```

### Plugin Configuration

#### Highlight Plugin

```javascript
Reveal.initialize({
  highlight: {
    highlightOnLoad: true,
    escapeHTML: true
  }
});
```

#### Math Plugin

```javascript
// MathJax 2
Reveal.initialize({
  mathjax2: {
    config: 'TeX-AMS_HTML-full',
    tex2jax: {
      inlineMath: [['$','$'], ['\\(','\\)']],
      displayMath: [['$$','$$'], ['\\[','\\]']]
    }
  },
  plugins: [RevealMath.MathJax2]
});

// MathJax 3
Reveal.initialize({
  mathjax3: {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']]
    }
  },
  plugins: [RevealMath.MathJax3]
});

// KaTeX
Reveal.initialize({
  katex: {
    version: 'latest',
    delimiters: [
      {left: '$$', right: '$$', display: true},
      {left: '$', right: '$', display: false}
    ]
  },
  plugins: [RevealMath.KaTeX]
});
```

#### Markdown Plugin

```javascript
Reveal.initialize({
  markdown: {
    smartypants: true,
    animateLists: true
  }
});
```

#### Zoom Plugin

```javascript
Reveal.initialize({
  zoomKey: 'alt',  // or 'ctrl'
  zoomLevel: 2      // Zoom multiplier
});
```

### Creating Custom Plugins

#### Basic Plugin Structure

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
      deck.on('slidechanged', handleSlideChange);

      // Add keyboard shortcuts
      deck.addKeyBinding({
        keyCode: 84,
        key: 'T',
        description: 'Toggle timer'
      }, toggleTimer);
    },

    destroy: function() {
      // Cleanup
      deck.off('slidechanged', handleSlideChange);
      console.log('Plugin destroyed');
    }
  };
};

// Register plugin
Reveal.initialize({
  plugins: [MyPlugin]
});
```

#### Asynchronous Plugin

```javascript
const AsyncPlugin = () => {
  return {
    id: 'async-plugin',

    init: function(deck) {
      return new Promise((resolve) => {
        // Load resources asynchronously
        fetch('/api/data')
          .then(response => response.json())
          .then(data => {
            // Process data
            console.log('Plugin loaded with data:', data);
            resolve();
          });
      });
    }
  };
};
```

#### Plugin with API Methods

```javascript
const AdvancedPlugin = () => {
  let deck;
  let customState = {};

  return {
    id: 'advanced-plugin',

    init: function(reveal) {
      deck = reveal;
      // Initialization
    },

    // Public API methods
    getState: function() {
      return customState;
    },

    setState: function(newState) {
      customState = { ...customState, ...newState };
    },

    doSomething: function() {
      console.log('Doing something');
    }
  };
};

// Usage
Reveal.initialize({ plugins: [AdvancedPlugin] });
const plugin = Reveal.getPlugin('advanced-plugin');
plugin.doSomething();
```

---

## Markdown Support

### Plugin Setup

```javascript
Reveal.initialize({
  plugins: [RevealMarkdown],
  markdown: {
    smartypants: true,
    animateLists: true
  }
});
```

### Inline Markdown

```html
<section data-markdown>
  <textarea data-template>
    ## Slide Title

    - Item 1
    - Item 2
    - Item 3

    ```javascript
    console.log('Code block');
    ```

    ---

    ## Next Slide

    Another slide with **bold** and *italic* text.
  </textarea>
</section>
```

### External Markdown Files

```html
<section data-markdown="slides.md"
         data-separator="^\n\n\n"
         data-separator-vertical="^\n\n"
         data-separator-notes="^Note:"
         data-charset="utf-8">
</section>
```

### Separator Options

- **`data-separator`** - Horizontal slide separator (default: `^\r?\n---\r?\n$`)
- **`data-separator-vertical`** - Vertical slide separator (default: `^\r?\n--\r?\n$`)
- **`data-separator-notes`** - Speaker notes separator (default: `^Note:`)
- **`data-charset`** - Character encoding for external files

### Element and Slide Attributes

#### Element Attributes

```markdown
- Item 1 <!-- .element: class="fragment" data-fragment-index="2" -->
- Item 2 <!-- .element: class="fragment" data-fragment-index="1" -->
```

#### Slide Attributes

```markdown
<!-- .slide: data-background="#ff0000" data-transition="zoom" -->
## Red Background Slide

This slide has a red background and zoom transition.
```

### Code Blocks with Line Highlighting

````markdown
```javascript [1-2|3|4]
let a = 1;
let b = 2;
let c = x => 1 + 2 + x;
c(3);
```
````

### Line Number Offset

````markdown
```javascript [712: 1-2|3|4]
// Line numbering starts at 712
function example() {
  return "Hello World";
}
```
````

---

## Auto-Animate

### Overview

Auto-Animate automatically animates elements between slides when you add `data-auto-animate` to consecutive sections.

### Basic Usage

```html
<section data-auto-animate>
  <h1>Title</h1>
</section>
<section data-auto-animate>
  <h1 style="color: red;">Title</h1>
  <p>Additional content appears</p>
</section>
```

### Element Matching

#### Automatic Matching

Elements are matched by:
1. Text content and node type
2. Source attributes (images, videos, iframes)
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

### Configuration

#### Per-Slide Settings

```html
<section data-auto-animate
         data-auto-animate-easing="ease-in-out"
         data-auto-animate-duration="2"
         data-auto-animate-delay="0.5">
  <h1>Slow Animation</h1>
</section>
```

Attributes:
- `data-auto-animate-easing` - CSS easing function
- `data-auto-animate-duration` - Duration in seconds
- `data-auto-animate-delay` - Delay in seconds
- `data-auto-animate-unmatched` - Fade unmatched elements

#### Per-Element Settings

```html
<section data-auto-animate>
  <h1 data-id="title"
      data-auto-animate-delay="0.2">Delayed Animation</h1>
</section>
```

#### Global Configuration

```javascript
Reveal.initialize({
  autoAnimate: true,
  autoAnimateEasing: 'ease-out',
  autoAnimateDuration: 0.8,
  autoAnimateUnmatched: false
});
```

### Advanced Features

#### Animation Groups

```html
<section data-auto-animate data-auto-animate-id="group-1">
  <h1>Group 1 - Slide 1</h1>
</section>
<section data-auto-animate data-auto-animate-id="group-1">
  <h1>Group 1 - Slide 2</h1>
</section>
```

#### Animation Restart

```html
<section data-auto-animate>
  <h1>Slide 1</h1>
</section>
<section data-auto-animate data-auto-animate-restart>
  <h1>Slide 2 - No animation from previous</h1>
</section>
```

### Code Animation Example

```html
<section data-auto-animate>
  <pre data-id="code"><code data-trim data-line-numbers>
    let planets = [
      { name: 'mars', diameter: 6779 }
    ]
  </code></pre>
</section>

<section data-auto-animate>
  <pre data-id="code"><code data-trim data-line-numbers>
    let planets = [
      { name: 'mars', diameter: 6779 },
      { name: 'earth', diameter: 12756 },
      { name: 'jupiter', diameter: 142984 }
    ]
  </code></pre>
</section>
```

---

## Speaker Notes

### Overview

Speaker Notes provide a presenter view with notes, timing, and controls.

### Accessing Speaker View

- **Keyboard**: Press `S` key
- **URL**: Add `?notes` to presentation URL
- **Requirement**: Must run from web server (not file://)

### Plugin Setup

```javascript
Reveal.initialize({
  plugins: [RevealNotes],
  // Optional: Show notes on slides
  showNotes: false, // or true, or "separate-page"
});
```

### Adding Notes

#### HTML Method

```html
<section>
  <h2>Slide Title</h2>
  <aside class="notes">
    These are speaker notes.
    - Key point 1
    - Key point 2

    **Bold** and *italic* work here.
  </aside>
</section>
```

#### Markdown Method

```markdown
## Slide Title

Content here

Note:
These are speaker notes.
They support Markdown formatting.
```

#### Data Attribute Method

```html
<section data-notes="Quick notes here">
  <h2>Slide</h2>
</section>
```

### Timing Configuration

#### Global Timing

```javascript
Reveal.initialize({
  defaultTiming: 120,  // Default seconds per slide
  totalTime: 3600      // Total presentation time in seconds
});
```

#### Per-Slide Timing

```html
<section data-timing="90">
  <!-- This slide has 90 seconds allocated -->
</section>
```

### Speaker View Features

1. **Current Slide** - Main presentation view
2. **Next Slide** - Preview of upcoming slide
3. **Speaker Notes** - Private notes for current slide
4. **Timer** - Elapsed time and pacing information
5. **Navigation** - Slide number and controls
6. **Clock** - Current time

### Display Notes to Audience

```javascript
Reveal.initialize({
  showNotes: true,           // Show inline with slides
  // or
  showNotes: "separate-page" // Separate page for PDF export
});
```

---

## Advanced Features

### Multiplexing

Share presentation control across devices.

```javascript
// Master presentation
Reveal.initialize({
  multiplex: {
    secret: 'secret-key-123', // Obtained from server
    id: 'presentation-id',
    url: 'https://reveal-multiplex.glitch.me'
  }
});

// Client presentations
Reveal.initialize({
  multiplex: {
    secret: null, // Clients don't have secret
    id: 'presentation-id',
    url: 'https://reveal-multiplex.glitch.me'
  }
});
```

### PDF Export

1. Add `?print-pdf` to URL: `http://localhost:8000/?print-pdf`
2. Open print dialog (Ctrl/Cmd+P)
3. Set margins to none, enable background graphics

Configuration:

```javascript
Reveal.initialize({
  pdfMaxPagesPerSlide: 1,       // Max pages per slide
  pdfSeparateFragments: true,   // Separate fragments
  pdfPageHeightOffset: -1,       // Height offset
  showNotes: "separate-page"     // Notes on separate pages
});
```

### Scroll View

Enable continuous scrolling mode:

```javascript
Reveal.initialize({
  view: 'scroll',
  scrollLayout: 'full',       // 'full' or 'compact'
  scrollSnap: 'mandatory',    // Snap behavior
  scrollProgress: true,       // Show progress bar
  scrollActivationWidth: 435  // Auto-activate below width
});
```

### Jump to Slide

Enable `G` key to jump to any slide:

```javascript
Reveal.initialize({
  jumpToSlide: true
});
```

Press `G`, enter slide number, press Enter.

### API Control from Parent Window

When embedded in iframe:

```javascript
// Parent window
const iframe = document.querySelector('iframe');

// Send commands
iframe.contentWindow.postMessage(
  JSON.stringify({ method: 'next' }), '*'
);

// Listen for events
window.addEventListener('message', (event) => {
  const data = JSON.parse(event.data);
  if (data.namespace === 'reveal' && data.eventName === 'slidechanged') {
    console.log('Slide changed to:', data.state);
  }
});
```

Enable in presentation:

```javascript
Reveal.initialize({
  postMessage: true,      // Enable API
  postMessageEvents: true // Forward events
});
```

### Performance Optimization

```javascript
Reveal.initialize({
  // Reduce view distance
  viewDistance: 3,
  mobileViewDistance: 2,

  // Disable expensive features
  transition: 'none',
  backgroundTransition: 'none',

  // Lazy load content
  preloadIframes: false,
  autoPlayMedia: false,

  // Disable features
  fragments: false,
  autoAnimate: false
});
```

### Accessibility

```javascript
Reveal.initialize({
  // Focus management
  focusBodyOnPageVisibilityChange: true,

  // Navigation aids
  progress: true,
  slideNumber: 'c/t',

  // Keyboard navigation
  keyboard: true,
  keyboardCondition: 'focused',

  // Help overlay
  help: true
});
```

Add ARIA labels:

```html
<section aria-label="Introduction">
  <h2>Welcome</h2>
</section>
```

### Touch Gestures

Enabled by default on touch devices:

```javascript
Reveal.initialize({
  touch: true
});
```

Gestures:
- **Swipe left/right** - Navigate horizontally
- **Swipe up/down** - Navigate vertically
- **Pinch** - Toggle overview
- **Double tap** - Zoom

### Custom Keyboard Shortcuts

```javascript
// Add custom binding
Reveal.addKeyBinding({
  keyCode: 84,
  key: 'T',
  description: 'Start timer'
}, () => {
  console.log('Timer started');
});

// Remove binding
Reveal.removeKeyBinding(84);

// Trigger key programmatically
Reveal.triggerKey(84);

// Register for help overlay
Reveal.registerKeyboardShortcut('T', 'Start timer');
```

---

## Keyboard Shortcuts

### Default Shortcuts

| Key | Action |
|-----|--------|
| **→**, **SPACE** | Next slide |
| **←** | Previous slide |
| **↑** | Navigate up |
| **↓** | Navigate down |
| **HOME** | First slide |
| **END** | Last slide |
| **B**, **.** | Pause/blackout |
| **F** | Fullscreen |
| **ESC**, **O** | Overview mode |
| **S** | Speaker notes |
| **?** | Help |
| **G** | Jump to slide (if enabled) |
| **Alt + Click** | Zoom (with zoom plugin) |
| **Ctrl + Shift + F** | Search (with search plugin) |

### Navigation Shortcuts

| Key | Action |
|-----|--------|
| **N**, **SPACE** | Next slide |
| **P** | Previous slide |
| **H** | Navigate left |
| **L** | Navigate right |
| **K** | Navigate up |
| **J** | Navigate down |

### Custom Shortcuts

Define custom keyboard shortcuts:

```javascript
Reveal.addKeyBinding({
  keyCode: 84,  // T key
  key: 'T',
  description: 'Toggle timer'
}, function() {
  toggleTimer();
});
```

---

## Additional Resources

### Official Resources
- **Website**: [revealjs.com](https://revealjs.com)
- **GitHub**: [github.com/hakimel/reveal.js](https://github.com/hakimel/reveal.js)
- **Demo**: [revealjs.com/demo](https://revealjs.com/demo)
- **Examples**: [github.com/hakimel/reveal.js/wiki/Example-Presentations](https://github.com/hakimel/reveal.js/wiki/Example-Presentations)

### Tools & Services
- **Slides.com**: [slides.com](https://slides.com) - Visual editor for reveal.js
- **Video Course**: [revealjs.com/course](https://revealjs.com/course)
- **Multiplex Server**: [github.com/reveal/multiplex](https://github.com/reveal/multiplex)

### Community Resources
- **Plugins**: [github.com/hakimel/reveal.js/wiki/Plugins,-Tools-and-Hardware](https://github.com/hakimel/reveal.js/wiki/Plugins,-Tools-and-Hardware)
- **Themes**: [github.com/hakimel/reveal.js/wiki/Themes](https://github.com/hakimel/reveal.js/wiki/Themes)
- **Stack Overflow**: [stackoverflow.com/questions/tagged/reveal.js](https://stackoverflow.com/questions/tagged/reveal.js)

### Migration Guides
- **3.x to 4.x**: [revealjs.com/upgrade/](https://revealjs.com/upgrade/)
- **4.x to 5.x**: Check release notes on GitHub

---

*This comprehensive reference combines official documentation with detailed API analysis from reveal.js version 5.x source code. For the most current information, refer to the official sources.*