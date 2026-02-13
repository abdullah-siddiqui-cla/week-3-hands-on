# CSS Exercises

This document contains three exercises to help you practice CSS fundamentals.

## Exercise 1: CSS Selectors Game

**Objective:** Learn and practice CSS selectors through an interactive game.

**Instructions:**
1. Visit [CSS Diner](https://flukeout.github.io/) - an interactive game for learning CSS selectors
2. Complete all levels of the game
3. For each level, write down the selector you used in a text file or document

**Topics Covered:**
- Basic selectors (element, class, ID)
- Descendant selectors
- Child selectors (>)
- Adjacent sibling selectors (+)
- General sibling selectors (~)
- Attribute selectors
- Pseudo-classes (:first-child, :last-child, etc.)

---

## Exercise 2: Styling a Profile Card

**Objective:** Create a simple profile card using external stylesheets, basic CSS properties, and measurement units.

**Sample Image:**
profile.png

**Instructions:**
1. Create an HTML file named `profile-card.html`
2. Create a CSS file named `styles.css` and link it to your HTML file using an **external stylesheet** (using `<link>` tag)
3. Build a profile card with the following structure:
   - A container div with class `profile-card`
   - An image element (you can use a placeholder image from [picsum.com](https://picsum.photos/200))
   - A heading with the person's name
   - A paragraph with a short bio
   - A list of skills or interests

**Requirements:**
- Use **external stylesheet** linking method
- Apply the following CSS properties:
  - **Width**: Use `px` (pixels) for the card width (e.g., 300px)
  - **Padding**: Use `rem` units (e.g., 1.5rem) for internal spacing
  - **Margin**: Use `em` units (e.g., 2em) for external spacing
  - **Border**: Add a solid border with a color of your choice, use `px` for border width
  - **Border-radius**: Use `px` or `%` to round the corners (e.g., 10px or 5%)
  - **Background**: Apply a background color to the card
- Center the card on the page using margin auto
- Style the text with appropriate font sizes using `rem` or `em` units

**Topics Covered:**
- External stylesheet linking (`<link>` tag)
- CSS measurement units (px, em, rem, %)
- Margin and padding
- Border and border-radius
- Background colors

**Final Target:**
- `profile-card.html`
- `styles.css`

---

## Exercise 3: Building a Complete Landing Page

**Objective:** Build a beautiful landing page that incorporates all CSS concepts, including multiple stylesheet linking methods, advanced styling, backgrounds, images, and typography.

**Sample Image:**
landing-page.png

**Instructions:**
1. Create an HTML file named `landing-page.html`
2. Create **three CSS files**:
   - `reset.css` - A CSS reset file (link this first)
   - `typography.css` - For all font and text styling
   - `styles.css` - For layout, colors, backgrounds, and other styles
3. Link all three stylesheets to your HTML in the correct order using `<link>` tags

**Page Structure:**
- **Header Section:**
  - Navigation bar with logo
  - Hero section with a large heading, subheading, and call-to-action button
  - Use a background image, color, or gradient

- **Features Section:**
  - Three feature cards displayed side by side in a row
  - Use `display: inline-block;` with `width: 32%` or `width: 33.333%` for each card
  - Add `margin-right` to create spacing between cards (e.g., `margin-right: 1.5%`)
  - Use `:last-child` selector to remove margin from the last card
  - Each card should have an icon/image, title, and description
  - Use appropriate spacing with margins and padding

- **About Section:**
  - Text content with proper typography
  - Use `display: inline-block;` with `width: 48%` for both text and image to place them side by side
  - Use `vertical-align: middle;` to align them vertically
  - Include an image that's properly styled with border-radius and borders

- **Footer:**
  - Simple footer with copyright information

**Requirements:**
- **Multiple Stylesheet Linking:**
  - Link `reset.css` first (in the `<head>` section)
  - Then `typography.css`
  - Finally `styles.css`
  - All using external `<link>` tags in the `<head>` section
  - Example:
    ```html
    <link rel="stylesheet" href="reset.css">
    <link rel="stylesheet" href="typography.css">
    <link rel="stylesheet" href="styles.css">
    ```
  - The order matters! Styles in later files will override earlier ones if there are conflicts

- **CSS Measurement Units:**
  - Use `rem` (root em) for font sizes and vertical spacing - relative to root font size (usually 16px)
    - Example: `font-size: 1.5rem;` = 24px (if root is 16px)
  - Use `%` (percentage) for widths and responsive layouts - relative to parent element
    - Example: `width: 50%;` = half of parent's width
  - Use `px` (pixels) for borders, shadows, and fixed-size elements - absolute units
    - Example: `border: 2px solid #000;`
  - Use `em` for component-specific spacing - relative to parent's font size
    - Example: `padding: 1em;` = same as parent's font size

- **Spacing:**
  - Apply consistent margins between sections using `rem` (e.g., `margin-bottom: 4rem;`)
  - Use padding inside containers using `rem` or `em` (e.g., `padding: 2rem;`)
  - Create proper spacing between elements
  - Use `margin: 0 auto;` to center block-level elements horizontally
  - Remember: margin is space outside an element, padding is space inside an element

- **Borders & Border-radius:**
  - Add borders using: `border: 2px solid #color;` (width, style, color)
  - Border styles: `solid`, `dashed`, `dotted`, `double`
  - Use `border-radius` for rounded corners (e.g., `border-radius: 10px;` or `border-radius: 50%;` for circles)
  - Apply borders to buttons, cards, and images
  - You can set individual sides: `border-top`, `border-bottom`, `border-left`, `border-right`

- **Backgrounds:**
  - Use `background-color` for different sections (e.g., `background-color: #f8f9fa;`)
  - Apply a background image to the hero section using `background-image: url('image-url');`
    - Or use a CSS gradient as alternative: `background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);`
  - Use `background-size: cover;` to make the image cover the entire area
  - Use `background-position: center;` to center the background image
  - You can combine multiple background properties: `background: linear-gradient(...) center/cover;`

- **Images:**
  - Include at least 2 images
  - You can use placeholder images from:
    - [Picsum Photos](https://picsum.photos/) - Example: `https://picsum.photos/400` (random images)
  - Style images with `border-radius` to round corners
  - Use `width` with `%` or `px` for sizing (e.g., `width: 100%` or `width: 400px`)
  - Use `display: block` to remove default inline spacing
  - Set `height: auto` to maintain aspect ratio
  - Add hover effects using `:hover` pseudo-class if possible

- **Fonts & Text:**
  - Import a Google Font using `@import` in your CSS file
    - Visit [Google Fonts](https://fonts.google.com/)
    - Choose a font (e.g., 'Roboto', 'Open Sans', 'Poppins', 'Lato', 'Montserrat')
    - Click on the font, then click "Select this style" for the weights you want
    - Click the "Get embed code" button and copy the `@import` code
    - Paste it at the top of your `typography.css` file (before any other CSS rules)
    - Example: `@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap');`
    - Then use `font-family: 'Poppins', sans-serif;` in your CSS
  - Use different font weights (300, 400, 600, 700) - make sure you selected these weights in Google Fonts
  - Apply `text-align` (left, center, right, justify)
  - Use `line-height` for better readability (e.g., 1.5, 1.6, 1.7)
  - Use `letter-spacing` to adjust spacing between letters (e.g., 0.02em, -0.01em)
  - Use `text-transform` (uppercase, lowercase, capitalize, none)
  - Use `text-decoration` (underline, none) for links
  - Set proper font sizes using `rem` units

- **Additional Styling:**
  - Add hover effects using `:hover` pseudo-class (e.g., `.button:hover { background-color: #newcolor; }`)
  - Use `box-shadow` for depth: `box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);`
  - Create a cohesive color scheme (choose 2-3 main colors and use them consistently)
  - Use `text-align: center;` to center text
  - Use `display: inline-block;` with `width: 33.333%` or `width: 50%` to create side-by-side layouts
  - Use `vertical-align: top;` or `vertical-align: middle;` with inline-block elements
  - Make it visually appealing and modern

**Topics Covered:**
- Multiple external stylesheet linking
- CSS reset files
- Advanced use of measurement units
- Comprehensive spacing (margin, padding)
- Border and border-radius styling
- Background colors, images, and gradients
- Image styling and positioning
- Google Fonts integration
- Typography (font-weight, line-height, letter-spacing, etc.)
- Hover effects and interactivity

**Final Target:**
- `landing-page.html`
- `reset.css`
- `typography.css`
- `styles.css`

---

## Guidelines

- Place all Exercise 2 files in the root directory
- Place all Exercise 3 files in the root directory
- Ensure all HTML files are properly linked to their CSS files
- Test that all pages display correctly when opened in a browser

## Tips

- Use browser developer tools (F12) to inspect and debug your CSS
- Follow best practices for CSS organization and naming

Good luck and have fun learning CSS! 🎨
