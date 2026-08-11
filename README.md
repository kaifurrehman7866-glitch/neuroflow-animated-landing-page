# NeuroFlow — Animated Landing Page

A polished single-page startup landing page created for the **Animations & Transitions** internship task. The project combines responsive frontend design with purposeful CSS motion and JavaScript-powered scroll reveals.

## Overview

NeuroFlow is a fictional productivity workspace designed around one idea: making project progress easier to see and manage. The page includes a hero section, product preview, feature cards, workflow section, and final call-to-action.

## Features

- Responsive startup/product landing page
- Hero section with primary and secondary CTAs
- Product dashboard mockup built with HTML/CSS
- Hover transitions on buttons, navigation, and feature cards
- CSS `@keyframes` animations
- Floating dashboard and notification animations
- Animated progress indicator and chart bars
- Scroll-triggered reveal effects
- Intersection Observer API implementation
- Smooth scrolling
- Mobile, tablet, and desktop layouts
- `prefers-reduced-motion` accessibility support

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- CSS Transitions
- CSS `@keyframes`
- Intersection Observer API

## Project Structure

```text
NeuroFlow-Animated-Landing-Page/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Animation Implementation

### 1. Hover Transitions

Interactive buttons and feature cards use CSS transitions to provide subtle movement, border, shadow, and background changes. These effects give users immediate visual feedback without distracting them from the content.

### 2. Keyframe Animations

The page uses multiple `@keyframes` animations:

- `fadeUp` — introduces hero content smoothly
- `float` — gently moves the dashboard preview
- `grow` — animates the dashboard progress bar
- `noteOne` / `noteTwo` — adds subtle motion to floating status cards
- `barUp` — animates the workflow chart

### 3. Scroll Reveal

Feature cards, the workflow section, and the CTA begin with reduced opacity and a small vertical offset. The Intersection Observer API adds the `visible` class when each element enters the viewport, triggering a CSS transition.

## Animation Design Rationale

Animation was used only where it improves hierarchy, feedback, or visual continuity. Hover transitions make interactive elements feel responsive, while the hero motion adds personality without competing with the main headline. Scroll reveals help guide attention as new sections enter the viewport rather than animating everything at once. Durations and movement distances were kept subtle so the page remains professional and easy to scan.

## How to Run

1. Download or clone the repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` directly in a browser, or use the Live Server extension for a local development server.

No external libraries or build tools are required.

## Internship Task Requirements

| Requirement | Implementation |
|---|---|
| Hero, features, CTA | Included |
| CSS hover transitions | Buttons, navigation, feature cards |
| `@keyframes` animation | Multiple keyframe animations |
| Intersection Observer | Scroll reveal system in `script.js` |
| Animation rationale | Included in this README |
| 1–2 minute walkthrough video | To be recorded after reviewing the page |

## Author

**Kaif Ur Rehman**

Frontend Internship — Animations & Transitions Task
