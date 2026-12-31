# Dot Bookstore: Website Overhaul Proposal

**Author:** Hadeer Mohammed · **Group:** 1 · **Date:** 31 December 2026

## 1. Today’s site: what it has, and 3 problems from the audit

The current Dot Bookstore website is a small, responsive HTML page with About, Books and Notify Me sections. The Mobile Lighthouse audit returned 100 in all four categories, with no automated audit failures. However, three areas still need attention:

1. **Performance diagnostics:** Lighthouse identified two long main-thread tasks. These could affect responsiveness as more catalogue features and JavaScript are added. The team should keep scripts lightweight and defer non-critical work.
2. **Accessibility verification:** Although the automated score is 100, Lighthouse lists 10 manual checks. Keyboard navigation, focus visibility, screen-reader support and real user interactions should be tested manually.
3. **SEO validation:** Lighthouse lists a manual structured-data validation check. The team should verify structured data and review search-result information before adding individual book pages.

These are follow-up checks and improvement opportunities, not confirmed automated failures.

## 2. Lighthouse audit

Audit URL: https://hadeer123asd.github.io/dot-bookstore-page/  
Device: Mobile (Moto G Power emulation) · Network: Slow 4G · Lighthouse 13.0.1  
Captured: 31 December 2026

| Category | Score | Top finding / observation | Recommended action |
|---|---:|---|---|
| Performance | 100 | LCP 0.9 s; TBT 10 ms; CLS 0. The diagnostics also report 2 long main-thread tasks. | Keep JavaScript lightweight, split or defer non-critical work, and re-test after adding catalogue functionality. |
| Accessibility | 100 | No automated failure is shown; Lighthouse lists 10 additional manual checks. | Manually test keyboard navigation, focus order, visible focus, labels, contrast and screen-reader names. Add meaningful alt text to real book-cover images. |
| Best Practices | 100 | No automated failure is shown; 13 audits passed. Trust-and-safety checks are listed for further review. | Keep HTTPS enabled and review security headers and safe handling of user input when a backend is introduced. |
| SEO | 100 | No automated failure is shown; Lighthouse lists a manual structured-data validation check. | Keep the page title and meta description accurate, use semantic headings, and validate structured data if product pages are added. |

![Lighthouse scores](images/lighthouse-before.png)

The screenshot above records the four category scores. The detailed report also showed First Contentful Paint 0.9 s, Largest Contentful Paint 0.9 s, Total Blocking Time 10 ms and Cumulative Layout Shift 0.

## 3. Goals

- Maintain a Mobile Lighthouse score of **95 or higher** in all four categories after new features are released.
- Keep **Largest Contentful Paint at or below 2.5 seconds** and **Cumulative Layout Shift at or below 0.1** on the tested mobile profile.
- Ensure **100% of form fields have programmatic labels** and all key journeys can be completed using a keyboard during manual testing.

## 4. Proposed site pages and features

- **About page:** static HTML/CSS is sufficient because the content changes infrequently and does not require user-specific data.
- **Book catalogue:** use a full-stack approach for searchable, filterable and up-to-date books. A front end calls an API, and the API reads book records from a database.
- **Notify Me form:** use a front-end form connected to an API and database so submissions can be validated, stored and used to notify customers when a book is available.
- **Shared requirements:** responsive layouts, accessible controls, HTTPS, clear navigation, loading/error states and input validation.

## 5. Tools

- HTML5, CSS3 and JavaScript for the initial front end.
- A REST API and a relational database for catalogue and notification data.
- Git and GitHub for version control, issues, branches and pull requests.
- GitHub Pages for the current static prototype; a suitable application host will be needed for the API and database.
- Chrome Lighthouse for performance, accessibility, best-practice and SEO checks.

## 6. Plan: phases 1, 2 and 3

1. **Phase 1 — Foundation:** confirm requirements, build the responsive About/home page and catalogue layout, and establish accessible components and navigation.
2. **Phase 2 — Catalogue:** design the book data model and API, connect the catalogue, and add search and category filters.
3. **Phase 3 — Notifications and release:** build the Notify Me API and database storage, validate submissions, test the complete user journey, and deploy the full-stack application.

## 7. How we work

Developers create focused branches from an up-to-date `main` branch, such as `feature/book-search` or `feature/notify-form`. Each change is pushed to GitHub through a pull request that describes the change and links any related issue. At least one teammate reviews the code, leaves comments or requests changes, and the author pushes a fix commit to the same branch. A designated maintainer merges the pull request only after required checks pass and review feedback is addressed.

## 8. Risks

- **Risk: catalogue or notification data becomes inconsistent.** Mitigation: validate API input, use database constraints, handle errors clearly and test create/read/update flows.
- **Risk: new features slow down mobile devices or reduce accessibility.** Mitigation: keep assets optimized, limit JavaScript, test on a mobile profile with Lighthouse, and perform keyboard and screen-reader checks before merging.

## Part A answers

### 1. Static site or full-stack application?

A static site built with HTML and CSS is suitable for the About page because its content is mostly informational and does not need to change for each visitor. The catalogue should be part of a full-stack application because customers need current book data, search and filtering, which are better supported by an API and database. The Notify Me form also needs a backend so the server can validate and store email submissions securely. The front end can still be built with standard web technologies, while the API and database handle dynamic data.

### 2. Three important problems in the old-site example

The old-site example’s low Performance score and 7.8-second LCP would hurt mobile visitors, especially people on slower connections; compressing and resizing the 2.4 MB hero image and using modern image formats would help. Low-contrast text and missing alternative text would make the site harder to use for people with low vision or screen readers; the team should improve color contrast and add meaningful alt text. Loading over HTTP puts visitors’ connections at risk and can undermine trust, so the site should use HTTPS and redirect HTTP traffic to the secure version.

### 3. Build order and Git workflow

The team should build the responsive site foundation and About page first, then implement the catalogue and its API/database, and finally add the Notify Me workflow because it depends on backend validation and storage. This order delivers the basic experience early and establishes the data layer before notification features are added. Each developer should work on a separate branch and open a pull request instead of committing feature work directly to `main`. Teammates review the changes, request fixes where needed, and a designated maintainer merges approved pull requests after checks pass.
