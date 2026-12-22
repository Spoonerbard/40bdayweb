# The Birthday Briefing

A mobile-first, static guest-information site for a Taskmaster-themed 40th birthday celebration. It uses plain HTML, CSS and JavaScript and has no build step or third-party dependencies.

## Personalise the briefing

Edit `index.html` and replace its remaining bracketed values before sharing the site. The event date and calendar time are set to 20 March 2027, 2:00–10:00 pm GMT; the countdown targets the 2:00 pm start. The calendar links use Board & Bean, 21 South Street, Chesterfield, S40 1QX as the event location.

### Information still needed

- [ ] **The Logistics (`index.html`):** Confirm the arrival window and curfew.
- [ ] **The venue (`index.html`):** Add transport/parking advice and confirm the map pin for Board & Bean, 21 South Street, Chesterfield, S40 1QX.
- [ ] **Food and drink (`index.html`):** Review the linked [Board & Bean menu](https://boardandbean.co.uk/menu) and confirm serving time, dietary options, and bar/payment details.
- [ ] **Dietary requirements (`index.html`):** Confirm whether a dietary contact name, working email address, and notification deadline are needed.
- [ ] **The Final Judgement (`index.html`):** Set the RSVP deadline and provide separate RSVP instructions or a response method; downloading the calendar invitation does not submit an RSVP.
- [ ] **Organiser contact (`index.html`):** Add the organiser's name and contact details.
- [ ] **Task deadlines (`rules.html`, `tasks/index.html`, `tasks/suggest-a-new-task.html`, and `tasks/list_tasks.md`):** Confirm the final task-submission cutoff and keep all copies consistent.

The downloadable invitation is `assets/calendar/taskmaster-40th.ics`. Update it and the Google Calendar link in `index.html` if the event's title, time, or location changes. The task envelopes use native `<details>` elements, so they remain usable without JavaScript.

## Tasks and rules

- The task catalogue is at `tasks/index.html` (visit `/tasks/`). It starts empty until task briefings are added.
- To add a task, copy `tasks/task-template.html` to a new file in `tasks/` (for example, `task-01.html`), replace its bracketed content and page title, and add a link for it in `tasks/index.html`.
- Keep new task pages beside the template so their `../assets/css/style.css` and links back to `./` continue to resolve.
- When the first task is ready, remove the catalogue's empty-state section and add links inside a `<div class="task-index">`, using the existing card classes. For example:

  ```html
  <a class="task-card" href="./task-01.html">
    <span class="task-card__number">Task 01</span>
    <span class="task-card__title">[TASK TITLE]</span>
    <span class="task-card__description">[SHORT TASK DESCRIPTION]</span>
    <span class="task-card__seal" aria-hidden="true">Open</span>
  </a>
  ```

- The separate gameplay rules page is `rules.html`. Replace its bracketed guidance with the organiser's final rules, or remove sections that are not needed. Event logistics remain on the home page.
- The template is a starting point, not an issued task; link only completed task pages from the public catalogue.

## Publish with GitHub Pages

The repository's GitHub Actions workflow deploys the static site to GitHub Pages when changes are pushed to `main`. It can also be run manually from the Actions tab with **workflow_dispatch**. Publishing requires pushing the changes or manually starting that workflow.

The page and asset URLs are relative, so the site also works when published under a repository subpath. GitHub Pages provides the published URL in the Pages settings.
