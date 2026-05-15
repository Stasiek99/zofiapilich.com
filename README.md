# zofiapilich.com

**Portfolio website for Warsaw-based sculptor Zofia Pilich — public monuments, statuettes, medals, and competition projects.**

![Angular](https://img.shields.io/badge/Angular-18-dd0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178c6?logo=typescript&logoColor=white)
![SSR](https://img.shields.io/badge/SSR-Angular%20Universal-dd0031?logo=angular&logoColor=white)

**Live site:** [zofiapilich.com](https://zofiapilich.com)

🇬🇧 English | [🇵🇱 Polski](README.pl.md)

> Source code is private. This repository serves as project documentation.

---

## What it is

A production portfolio website for **Zofia Pilich**, a sculptor born in Warsaw in 1999 and a graduate of the Faculty of Sculpture at the Academy of Fine Arts (ASP) in Warsaw. The site presents her complete body of work in a scroll-driven single-page layout — from large-scale public monuments to bronze statuettes and medals — with a full-screen lightbox viewer for each piece.

---

## Screenshots

### Main Page

![Home](images/home.png)

### Image Lightbox

![Modal](images/modal.png)

---

## Sections

| Section | Content |
|---|---|
| Hero slider | Auto-advancing carousel of featured works |
| Works (Prace) | Finished artworks — monuments, statuettes, medals |
| Projects (Projekty) | Competition entries and conceptual designs |
| Bio | Artist statement, awards, exhibitions, and contact |

---

## Features

- **Hero slider** — infinite scroll carousel of featured images
- **Works gallery** — masonry-style grid of artworks, click any piece to open lightbox
- **Image lightbox** — full-screen modal with multi-image carousel, title, materials, dimensions, and date
- **BlurFade animation** — scroll-triggered blur + fade-in on every section as it enters the viewport
- **Lazy injection** — Works and Projects sections are injected into the DOM on demand for faster initial load
- **SSR with hydration** — server-side rendering for SEO and fast first paint
- **WebP images** — all artwork images served as WebP

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Angular 18.2 (SSR with `@angular/ssr`) |
| Language | TypeScript 5.5 |
| Styling | SCSS |
| Reactive layer | RxJS 7 |
| Server | Express (SSR host) |
| Image formats | WebP |
| Build | Angular CLI / esbuild |
