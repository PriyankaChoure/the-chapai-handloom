# Design System

## The Chapai Handloom — Version 1

| Field            | Value                           |
| ---------------- | ------------------------------- |
| Design Direction | Earthy Handloom                 |
| Style            | Premium, Warm, Minimal, Crafted |
| Target           | Boutique + E-commerce           |
| Languages        | English + Hindi                 |
| Responsive       | Mobile-first                    |
| Status           | Approved                        |
| Last Updated     | August 2026                     |

---

# 1. Design Philosophy

The Chapai Handloom is a handloom clothing store and boutique.

The website should communicate:

* Craftsmanship
* Authenticity
* Heritage
* Warmth
* Elegance
* Exclusivity
* Personal service

The design should feel like a premium digital boutique rather than a large marketplace.

---

# 2. Visual Personality

The visual personality should be:

```text
Premium
Warm
Earthy
Elegant
Minimal
Authentic
Indian
Modern
```

---

# 3. Design Principles

## 3.1 Simplicity

Every page should have a clear purpose.

Avoid unnecessary UI elements.

---

## 3.2 Visual Storytelling

Handloom products should be presented through:

* High-quality photography
* Fabric details
* Craft descriptions
* Product stories
* Boutique imagery
* Design process

---

## 3.3 Whitespace

Use generous spacing.

Do not overcrowd product pages.

---

## 3.4 Product First

Product photography should be the visual focus.

UI elements should support the product rather than compete with it.

---

## 3.5 Boutique Feel

The site should feel curated.

Avoid displaying excessive numbers of products at once.

---

# 4. Color System

Use semantic color tokens.

Primary palette:

```text
Primary
Earth / Terracotta

Secondary
Muted Handloom Green

Background
Natural Cream

Surface
Warm White

Text
Deep Brown

Muted Text
Warm Gray

Accent
Subtle Antique Gold
```

The exact HEX values should be maintained centrally as design tokens.

Components should never contain random hard-coded colors.

---

# 5. Color Usage

Recommended usage:

```text
Background
70–80%

Primary / Text
10–20%

Accent
5% or less
```

Accent colors should be used sparingly.

---

# 6. Typography

Typography should support both:

```text
English
Hindi / Devanagari
```

The selected font must have reliable Hindi glyph support.

Typography hierarchy:

```text
Display
H1
H2
H3
Body
Small
Caption
```

---

# 7. Typography Guidelines

## H1

Used for major page headings.

Should be visually strong but elegant.

---

## H2

Used for major sections.

---

## H3

Used for subsection headings.

---

## Body

Used for:

* Product descriptions
* Blog content
* Forms
* Information

---

## Small Text

Used for:

* Metadata
* Product information
* Helper text

---

# 8. Spacing System

Use a consistent spacing scale.

Recommended base:

```text
4px
8px
12px
16px
24px
32px
48px
64px
80px
96px
```

Avoid arbitrary spacing values.

---

# 9. Layout

Use a centered content container.

Desktop:

```text
Maximum width
approximately 1200–1400px
```

Mobile:

```text
Fluid width
with comfortable horizontal padding
```

---

# 10. Border Radius

Use restrained rounding.

Recommended:

```text
Small
4–6px

Medium
8–12px

Large
16px
```

Avoid excessive pill-shaped UI.

---

# 11. Shadows

Shadows should be subtle.

Avoid heavy card shadows.

Preferred approach:

```text
Border
+
Soft shadow where required
```

---

# 12. Product Cards

Product cards should emphasize:

```text
Image
Product Name
Price
Availability
```

Optional:

```text
New Arrival
Wishlist
Discount
```

Avoid excessive information inside cards.

---

# 13. Sold-Out Product

Sold-out products should remain visible.

Display:

```text
SOLD OUT
```

Provide:

```text
Contact
```

and where applicable:

```text
Notify Me
```

Sold-out products should not look like broken or unavailable pages.

---

# 14. Buttons

Primary button:

Used for the most important action.

Examples:

```text
Shop Now
Add to Cart
Book Appointment
Submit Request
```

Secondary button:

Used for supporting actions.

Examples:

```text
View Details
Learn More
Contact Us
```

---

# 15. Button Rules

Buttons should:

* Have clear labels
* Have sufficient touch area
* Have visible hover/focus states
* Work correctly on mobile
* Support disabled states

Avoid vague labels such as:

```text
Click Here
Submit
Go
```

where a more descriptive label is possible.

---

# 16. Forms

Forms should:

* Clearly label fields
* Show required fields
* Display validation errors
* Preserve user input where appropriate
* Be mobile friendly

---

# 17. Navigation

Primary navigation should remain simple.

Recommended:

```text
Home
Women
Men
Custom Designs
Boutique
Stories
About
Contact
```

The exact navigation may evolve with content.

---

# 18. Mobile Navigation

Mobile navigation should use a simple menu.

Important actions should remain easy to access:

```text
Search
Wishlist
Cart
Account
WhatsApp
```

---

# 19. Header

Header should contain:

```text
Logo
Navigation
Search
Account
Wishlist
Cart
```

On mobile:

```text
Logo
Search
Cart
Menu
```

---

# 20. Footer

Footer should include:

```text
Brand information
Quick links
Customer support
Contact
WhatsApp
Social media
Policies
Language selector
```

---

# 21. Hero Section

The homepage hero should communicate:

* Brand identity
* Current collection
* Primary action

Example:

```text
Handwoven stories,
made for today.

[Explore New Arrivals]
```

Avoid overly large text that pushes useful content below the fold.

---

# 22. Homepage Sections

Recommended order:

```text
Hero
 ↓
New Arrivals
 ↓
Handloom Story
 ↓
Featured / Custom Designs
 ↓
Boutique Experience
 ↓
Customer Trust
 ↓
Stories / Blogs
 ↓
WhatsApp CTA
```

---

# 23. Product Detail Page

Recommended structure:

```text
Product Images
Product Information
Price
Variant Selection
Availability
Add to Cart
Wishlist
Product Story
Fabric Details
Handloom Details
Care Instructions
Shipping Information
Reviews
Related Products
```

---

# 24. Custom Design Page

The page should explain:

```text
How customization works
        ↓
Examples of previous designs
        ↓
Discuss your design
        ↓
WhatsApp / Call
        ↓
Custom order form
```

The user should understand that customization is a consultation process.

---

# 25. Boutique Page

Show:

* Boutique experience
* Services
* Design examples
* Appointment option
* Contact information

The page should communicate personal service.

---

# 26. Blog / Stories

Blog pages should prioritize readability.

Use:

* Comfortable line length
* Clear headings
* Large readable body text
* Good image spacing
* Proper Hindi support

---

# 27. Accessibility

The application should follow basic WCAG principles.

Requirements include:

* Keyboard navigation
* Visible focus states
* Sufficient contrast
* Semantic HTML
* Image alt text
* Accessible form labels
* Accessible buttons

---

# 28. Animation

Animations should be subtle.

Use animation for:

* Hover states
* Page transitions
* Image interactions
* Menu transitions

Avoid:

* Excessive motion
* Continuous animation
* Distracting effects

Respect reduced-motion preferences.

---

# 29. Image Guidelines

Product images should:

* Have consistent aspect ratios
* Be high quality
* Use descriptive alt text
* Support responsive loading
* Avoid unnecessary huge file sizes

---

# 30. Photography Direction

Photography should emphasize:

* Fabric texture
* Handloom details
* Natural lighting
* Human craftsmanship
* Product drape
* Boutique atmosphere

Avoid excessive stock photography.

---

# 31. Icons

Use one consistent icon system.

Do not mix unrelated icon libraries without a reason.

Icons should support understanding rather than replace text unnecessarily.

---

# 32. Responsive Breakpoints

Use framework-standard breakpoints.

Design for:

```text
Mobile
Tablet
Desktop
Large Desktop
```

Do not design desktop first and simply shrink it.

---

# 33. Loading States

Use appropriate loading states for:

* Product lists
* Product details
* Forms
* Checkout
* Admin tables

Prefer skeleton loading where it improves perceived performance.

---

# 34. Empty States

Empty states should explain what happened and provide a useful action.

Example:

```text
Your wishlist is empty.

Discover our latest handloom arrivals.

[Explore Collection]
```

---

# 35. Error States

Errors should be:

* Clear
* Friendly
* Actionable

Avoid technical messages such as:

```text
MongoServerError
```

---

# 36. Toasts

Toast messages should be used for short-lived feedback.

Examples:

```text
Added to wishlist
Added to cart
Profile updated
```

Important errors should also have persistent inline feedback where appropriate.

---

# 37. Internationalization

V1 supports:

```text
English
Hindi
```

UI text should not be hard-coded throughout components.

Translation content should be centralized.

---

# 38. SEO

UI components should support:

* Semantic headings
* Descriptive links
* Image alt text
* Metadata
* Structured content

SEO requirements should be considered while creating pages.

---

# 39. Design Token Rule

Colors, typography, spacing, radii and other design constants should be centralized.

Do not create random values inside individual components.

---

# 40. Component Rule

Create reusable components when:

* The component is used multiple times
* It represents a clear UI concept
* Reuse improves consistency

Do not create abstractions only to reduce file length.

---

# 41. Premium Rule

The website should feel premium through:

```text
Photography
Typography
Whitespace
Craft storytelling
Consistency
```

not through:

```text
Gradients
Heavy shadows
Animations
Excessive decoration
```

---

# 42. Final Design Direction

The final V1 design should feel like:

```text
A modern digital boutique
inspired by Indian handloom heritage.
```

It should be:

```text
Earthy
Elegant
Warm
Minimal
Premium
Authentic
Accessible
Responsive
```

This is the approved V1 design direction.
