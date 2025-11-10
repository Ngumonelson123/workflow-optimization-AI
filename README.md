# Pricing Card Component

A responsive, reusable pricing card component built with vanilla HTML, CSS, and JavaScript.

## Files

- `broken-pricing-card.html` - Original broken code
- `fixed-pricing-card.html` - Fixed version with basic functionality
- `reusable-pricing-component.html` - Advanced reusable component

## Issues Fixed

- CSS typo: `box-shdow` → `box-shadow`
- HTML syntax: Unclosed `<h2>` tag
- Added responsive design
- Enhanced styling and animations
- Made component reusable
![Product Gallery](Screenshot%20from%202025-11-10%2021-15-12.png)
![Product Gallery](Screenshot%20from%202025-11-10%2021-15-21.png)
![Product Gallery](Screenshot%20from%202025-11-10%2021-15-27.png)
## Usage

```javascript
const card = new PricingCard({
    title: 'Basic Plan',
    price: '$9.99',
    features: ['Feature 1', 'Feature 2'],
    featured: true,
    onButtonClick: (card) => console.log(`Selected ${card.title}`)
});

document.body.appendChild(card.render());
```

## Features

- Responsive design
- Hover animations
- Featured card highlighting
- Customizable content
- Click handlers
- Mobile optimized