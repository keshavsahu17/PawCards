# Case Study No. 22 – PawCards
## Reusable Card Component System for a Pet-Adoption Portal

**Name:** Keshav Sahu  
**Roll No:** 55  
**Subject:** Full Stack Development – I

## Project Overview

PawCards is a responsive pet-adoption portal that demonstrates
a reusable CSS card component system using BEM naming,
modifier classes and CSS custom properties.

Volunteers can add new pet cards by writing HTML without
creating additional CSS for each card.

## Technologies Used

- HTML5
- CSS3
- CSS Grid
- Flexbox
- BEM Naming Convention
- CSS Custom Properties
- Media Queries

## Features

- Eight pet adoption cards
- Five reusable card variants
- Responsive grid layout
- Customizable colour themes
- Accessible adopted card
- Hover effects
- No inline CSS
- No duplicated base card styles

## Screenshots

### Green Theme

![Green Theme](screenshots/green-theme.png)

### Blue Theme

![Blue Theme](screenshots/blue-theme.png)

## Task 1: Base Card and Modifier Classes

The base class `.pet-card` defines the common structure,
spacing, layout and appearance of every card.

| Modifier | Purpose |
|---|---|
| pet-card--default | Standard available pet |
| pet-card--urgent | Pet requiring urgent adoption |
| pet-card--adopted | Greyed-out card with disabled button |
| pet-card--featured | Card spanning two grid columns |
| pet-card--senior | Special variant for older pets |

## Task 2: CSS Custom Properties and Theming

All theme colours and spacing tokens are defined in `:root`.

Original theme:

```css
--color-primary: #166534;
--color-background: #f0fdf4;
```

Alternative theme:

```css
--color-primary: #1e40af;
--color-background: #eff6ff;
```

Changing only these two properties updates the theme
without modifying the HTML or component styles.

## Task 3: Adding a New Pet Card

Volunteers can copy the following HTML snippet and update
the pet information and image path.

```html
<article class="pet-card pet-card--default">
    <img class="pet-card__image"
         src="images/luna.jpg"
         alt="Luna the cat">

    <div class="pet-card__body">
        <span class="pet-card__status">Available</span>
        <h2 class="pet-card__name">Luna</h2>
        <p class="pet-card__details">
            1 Year | Female | Vaccinated
        </p>
        <p class="pet-card__description">
            A gentle cat who loves cuddles.
        </p>
        <button class="pet-card__button" type="button">
            Adopt me
        </button>
    </div>
</article>
```

No additional CSS is required for an existing variant.

## Task 4: Senior Variant

The senior variant was implemented using only three
lines of component CSS, including braces.

```css
.pet-card--senior {
    --card-accent: var(--color-senior);
}
```

The colour token is defined separately in `:root`.
This demonstrates the reusability of the base component.

## Analytical Questions

### Q1. Explain how BEM naming helps avoid specificity conflicts.

BEM stands for Block, Element and Modifier.

It provides unique and descriptive class names that reduce
the need for deeply nested CSS selectors.

For example:

- Block: pet-card
- Element: pet-card__image
- Modifier: pet-card--urgent

This makes CSS easier to maintain and reduces unwanted
style conflicts between components.

### Q2. What is the difference between a CSS custom property
and a Sass variable?

CSS custom properties exist at runtime in the browser.
They participate in the CSS cascade, support inheritance
and can be updated dynamically.

Sass variables are processed at compile time and are
replaced with their values when Sass generates CSS.

CSS custom properties are therefore useful for dynamic
theming without recompiling the stylesheet.

### Q3. How would you make the adopted card accessible
so that its status is not conveyed by colour alone?

The adopted card includes:

- A visible "Already Adopted" status label.
- An "Adopted" button label.
- The native HTML disabled attribute.
- Descriptive alternative text for the image.

These features communicate the adoption status without
depending only on grey colouring.

## Testing

- Eight pet cards and their images: Verified
- All five card variants: Verified visually
- Featured card spanning two columns: Verified
- Green and blue themes: Verified
- Responsive layout: Manual test required
- Disabled adoption button: Manual test required

## How to Run

1. Download or clone the repository.
2. Open index.html in a web browser.
3. No additional installation is required.

## Outcome

Successfully developed a reusable and maintainable card
component system with five documented variants, responsive
layouts and customizable themes.

The system reduces CSS duplication and allows volunteers
to add new pet profiles easily.

## Limitations

This project is a front-end component demonstration.
It does not include a backend or actual adoption booking.

## Image Credits

Sample pet photographs sourced from Pexels.

## Author

Keshav Sahu | Roll No. 55