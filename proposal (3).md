# Dot Bookstore: Website Overhaul Proposal

Author: Nour · Group <n> · 2 January 2027

## 1. Today’s site

The old site is a set of hand-edited pages with a book list. The list is out of date, and customers cannot order or ask to be notified when a book is back. A Mobile Lighthouse run on the old site shows three main problems:

- **Slow loading:** Performance 38, Largest Contentful Paint 7.8 s, 2.4 MB hero photo.
- **Hard to use:** Accessibility 72, light grey text on white, book covers without alt text.
- **Not secure:** Best Practices 75, pages load over `http://`.

## 2. Lighthouse audit

This audit is of my own live page: `https://nourahmed212.github.io/dot-bookstore-page/` (Mobile, run with PageSpeed Insights).

| Category | Score | Top finding (element or file) | Fix |
|---|---|---|---|
| Performance | 100 | Fast load: Largest Contentful Paint 0.8 s, Total Blocking Time 0 ms, Layout Shift 0 | No fix needed now; keep future images small and compressed |
| Accessibility | 100 | <finding> | <fix> |
| Best Practices | 100 | <finding> | <fix> |
| SEO | 90 | Document does not have a meta description (`<head>` in `index.html`) | Add a `<meta name="description">` tag |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- Mobile Performance score of 90 or higher, with Largest Contentful Paint under 2.5 s.
- Accessibility score of 95 or higher, with alt text on every book cover.
- 100% of pages served over HTTPS and having a meta description.

## 4. Proposed site

| Page / feature | Type | Why |
|---|---|---|
| About | Static | The content rarely changes. |
| Catalogue with search | Full-stack | Books and stock change often and must be searchable. |
| “Notify me” form | Full-stack | Requests must be validated and stored. |

All pages will be designed for phones first. Online ordering is not in the first release and should be planned with the owner as a later step.

## 5. Tools

- **Front end:** HTML, CSS and JavaScript
- **Back end:** a REST API built with Node.js and Express
- **Database:** PostgreSQL for books and notification requests
- **Hosting:** GitHub Pages for the front end, and a separate host for the API and database
- **Teamwork and quality:** Git, GitHub and Lighthouse

## 6. Plan

1. **Phase 1:** fast, accessible static pages (Home and About) over HTTPS.
2. **Phase 2:** database, API and searchable catalogue.
3. **Phase 3:** “Notify me” form connected to the API, then final testing.

## 7. How we work

Each task gets its own branch from an up-to-date `main`. The developer opens a pull request, and at least one teammate reviews it. The author pushes fixes to the same branch and merges after approval. Nobody pushes directly to `main`.

## 8. Risks

| Risk | What we would do |
|---|---|
| The book list becomes out of date again. | Give the owner a simple protected admin page to update books and stock. |
| Customer contact details are exposed. | Collect only what is needed, use HTTPS, validate input and restrict database access. |

## Part A answers

### 1. Static site or full-stack app?

A static site sends ready-made files to the browser, while a full-stack app uses a front end, an API and a database to handle changing data. The About page fits a static site because its content rarely changes. The catalogue fits a full-stack app because books and stock change often and customers need to search them. The “Notify me” form also needs a back end and a database, because GitHub Pages alone cannot store the requests.

### 2. The three most important problems

The 2.4 MB hero photo likely causes much of the 7.8 s Largest Contentful Paint, which hurts phone users on slow connections; we would resize and compress it and use a modern format such as WebP. Light grey text and missing alt text hurt people with low vision and screen reader users; we would increase the contrast and describe every cover. Loading over `http://` puts all visitors at risk of having their traffic read or changed; we would serve the whole site over HTTPS and redirect old links.

### 3. Build order and teamwork

First, we would build fast and accessible static pages over HTTPS, because this fixes the main problems early. Second, we would build the database, API and catalogue, because the other dynamic features depend on the book data. Third, we would add the “Notify me” form, which links each request to a book. Developers would work on separate branches and merge into `main` only through reviewed pull requests, resolving any conflicts before merging.
