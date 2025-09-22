# Reveal.js Presentation Style Guide

## Visual Identity

### Color Palette
```css
/* Primary Colors */
--dark-blue: #2c3e50;     /* Main headings, body text */
--medium-blue: #34495e;    /* Subheadings */
--accent-blue: #3498db;    /* Highlights, borders */
--light-blue: #2980b9;     /* Links, code highlights */

/* Status Colors */
--success-green: #27ae60;  /* Success states, PyTorch/improvements */
--error-red: #c0392b;      /* Error states, C/limitations */
--warning-orange: #e67e22; /* Warnings, important points */

/* Backgrounds */
--subtle-gray: rgba(189, 195, 199, 0.1);  /* Subtle boxes */
--accent-bg: rgba(52, 152, 219, 0.05);    /* Highlighted boxes */
--success-bg: rgba(39, 174, 96, 0.08);    /* Success highlights */
--error-bg: rgba(192, 57, 43, 0.08);      /* Error highlights */
```

## Typography

### Headings
```css
h2 {
    font-size: 1.6em;           /* Standard slide title */
    font-size: 1.4em;           /* Compact titles when needed */
    font-size: 1.2em;           /* Very compact titles */
    color: #2c3e50;
    font-weight: 600;
    text-align: center;
    margin-bottom: 30px;
}

h4 {
    font-size: 1.1em;           /* Standard subheading */
    font-size: 1.0em;           /* Compact subheading */
    color: #34495e;
    font-weight: 500;
    margin-bottom: 15px;
}
```

### Body Text
```css
p {
    font-size: 0.95em;          /* Intro/important text */
    font-size: 0.9em;           /* Standard body text */
    font-size: 0.85em;          /* Compact text */
    font-size: 0.8em;           /* Small text/details */
    color: #2c3e50;
}
```

### Code
```css
pre code {
    font-size: 0.85em;          /* Standard code blocks */
    font-size: 0.75em;          /* Compact code blocks */
    font-size: 0.7em;           /* Very compact code */
    font-size: 0.68em;          /* Plaintext in boxes */
}
```

## Layout Patterns

### Two-Column Comparison
```html
<div class="r-hstack" style="align-items: flex-start;">
    <div style="width: 48%; margin-right: 2%;">
        <h4 style="color: #c0392b;">C: [Title]</h4>
        <!-- Content -->
    </div>
    <div style="width: 48%;">
        <h4 style="color: #27ae60;">PyTorch: [Title]</h4>
        <!-- Content -->
    </div>
</div>
```

### Key Insight Box (Gradient Border)
```html
<div style="display: inline-block; background: linear-gradient(90deg, #COLOR1, #COLOR2); padding: 2px; border-radius: 8px;">
    <div style="background: white; padding: 10px; border-radius: 6px;">
        <p style="font-size: 0.85em; margin: 0;">
            <strong>Key Insight:</strong> [Text]
        </p>
    </div>
</div>
```

### Info Box (Colored Background)
```html
<div style="padding: 10px; background: rgba(COLOR, 0.08); border-radius: 5px;">
    <p style="font-size: 0.8em; margin: 0;">
        ✓ Point 1<br>
        ✓ Point 2
    </p>
</div>
```

### Tiered List (Multi-Layer Validation Style)
```html
<div style="display: flex; align-items: center; margin-bottom: 10px; padding: 10px;
     background: linear-gradient(90deg, rgba(COLOR, 0.1), rgba(COLOR, 0.05));
     border-left: 4px solid #COLOR; border-radius: 4px;">
    <div style="width: 30%; font-weight: 600; color: #COLOR; font-size: 0.85em;">Label</div>
    <div style="width: 70%; font-size: 0.8em; color: #2c3e50;">Description</div>
</div>
```

## Code Blocks

### Standard Format
```html
<pre class="fragment" data-fragment-index="1">
    <code class="language" data-trim style="font-size: 0.85em;">
        // Code here
    </code>
</pre>
```

### Inline Code
```html
<code style="background: rgba(52, 152, 219, 0.08); padding: 2px 5px; border-radius: 3px; font-size: 0.9em;">
    code_snippet
</code>
```

## Visual Elements

### SVG Diagrams
- Width: 200px for inline diagrams
- Height: 150px standard
- Border: 1px solid #ddd
- Border-radius: 4px

### Status Indicators
- ✓ Success/positive (green: #27ae60)
- ❌ Failure/negative (red: #c0392b)
- ▸ Neutral point (no color)
- ⚠️ Warning (use sparingly)

## Fragment Animation

### Progressive Reveal
```html
<div class="fragment" data-fragment-index="1">First appears</div>
<div class="fragment" data-fragment-index="2">Second appears</div>
```

### Synchronized Reveal
```html
<h4 class="fragment" data-fragment-index="1">Title</h4>
<pre class="fragment" data-fragment-index="1">Code</pre>
```

## Presentation Dimensions

### Canvas
- **Size**: 1280x720 pixels
- **Margins**: 4% (approximately 50px horizontal, 30px vertical)
- **Usable height**: ~600px after title
- **Usable width**: ~1180px

## Quantitative Content Limits

### Code Blocks
**Maximum Lines:**
- 0.85em font: ~10 lines max
- 0.75em font: ~12 lines max
- 0.7em font: ~15 lines max

**Line Length:**
- 0.85em font: ~65 characters max
- 0.75em font: ~75 characters max
- 0.7em font: ~80 characters max

### Two-Column Layouts
- **Bullet points**: 4-5 items max per column
- **Code in columns**: 8 lines max at 0.85em
- **Mixed content**: 3-4 bullet points + small code snippet

### Key Insight Boxes
- **Character limit**: ~150 characters total
- **Line limit**: 1-2 lines at 0.85em
- **Width**: 80-85% of slide width for centered boxes

### Lists and Items
- **Tiered validation lists**: 5-6 items max
- **Fragment reveals**: 3-4 max per slide
- **List item height**: ~40-50px each
- **Numbered lists**: 5 items max at 0.75em

### Safe Content Formulas
These combinations fit without overflow:
- Title + 2 columns (48% each) + 1 insight box
- Title + 4-5 list items + insight box
- Title + code block (10 lines) + explanation paragraph
- Title + 6 tiered items (no insight box)
- Title + SVG diagram (150px) + 2 columns

### Vertical Space Budget
Starting with ~600px after title:
- Subheading (h4): ~35px
- Paragraph (0.85em): ~25px per line
- List item: ~40-50px
- Code block: ~20px per line + 20px padding
- Insight box: ~60-80px
- Fragment spacing: ~10px between

## Content Guidelines

### Slide Structure
1. **Title**: Clear, concise (avoid cutoff - test different font sizes)
2. **Introduction**: Brief context if needed (0.9em, centered)
3. **Main content**: Two-column comparisons or tiered lists
4. **Key insight**: Bottom callout box summarizing the point
5. **Speaker notes**: Detailed explanation in `<aside class="notes">`

### Text Principles
- **Concise**: Remove unnecessary words
- **Precise**: Use domain-specific terms correctly
- **Active voice**: "LLMs iterate" not "iteration is performed"
- **No robotic language**: Avoid "enables", "facilitates", "objective"

### Code Examples
- Show minimal working examples
- Highlight the key difference
- Use comments sparingly (only for critical context)
- Ensure code fits without horizontal scrolling

### Visual Hierarchy
1. Slide title (largest, centered)
2. Section headers (h4, colored)
3. Body text (consistent size within sections)
4. Details/annotations (smaller, muted color)

## Common Pitfalls to Avoid
- Text cutoff at slide bottom (stay within 600px height budget)
- Overly verbose key insights (keep under 150 characters)
- Inconsistent color usage (C=red, PyTorch=green)
- Too many fragments (limit to 3-4 per slide)
- Long code blocks (10 lines at 0.85em, 12 at 0.75em max)
- Code line overflow (65 chars at 0.85em, 75 at 0.75em max)
- Overcrowded columns (4-5 bullet points max)
- Missing vertical space budget (sum all elements)

## Testing Checklist
- [ ] All text visible without cutoff
- [ ] Code blocks fit within width
- [ ] Fragments reveal in logical order
- [ ] Key insight is concise and clear
- [ ] Speaker notes provide additional context
- [ ] Consistent color coding throughout