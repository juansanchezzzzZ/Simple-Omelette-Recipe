# Frontend Mentor - Recipe Page Solution

<div align="center">

![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![NEWBIE](https://img.shields.io/badge/Frontend_Mentor-NEWBIE-3DB8FF?style=for-the-badge)

</div>

A clean and responsive recipe page built as part of a Frontend Mentor challenge.  
This project focuses on semantic HTML structure, responsive layouts, typography, spacing consistency, and modern CSS techniques without using JavaScript frameworks.

---

## Preview

![Design preview for the Recipe page coding challenge](./preview.jpg)

---

## Live Demo

- Live Site: https://juansanchezzzzz.github.io/Simple-Omelette-Recipe/
- Frontend Mentor Challenge: https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm

---

# Overview

This project recreates a modern recipe page design with attention to detail and responsiveness across multiple screen sizes.

The goal was to practice:

- Semantic HTML5
- Clean CSS architecture
- Responsive spacing
- Typography hierarchy
- Table styling
- Mobile-first workflow

---

# Built With

- HTML5
- CSS3
- Flexbox
- CSS Custom Properties
- Mobile-First Workflow

---

# Responsive Design Approach

One of the most useful techniques implemented in this project was using `clamp()` for adaptive spacing.

```css
main {
  margin: clamp(0rem, (100vw - 42rem) / 2, 5rem) auto;
}