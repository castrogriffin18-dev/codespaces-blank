# Tyler Griffin Portfolio

## Accessibility fixes

- I darkened muted text to `#5b706e`, which has at least 4.93:1 contrast on the paper and white surfaces.
- I use high-contrast ink-colored keyboard focus outlines and clear focus indicators on form controls.
- I removed the brand link's overriding accessible name so it uses its visible text as its accessible name.
- I added explicit labels, a fieldset and legend, required fields, and associated hints to the contact form.
- I added inline validation messages, `aria-invalid` states, and a live status message so form feedback is available to assistive technology.
- I state that the demo form validates input but is not connected to a message service.

## Visual design

- **Proximity:** I group related form labels, controls, hints, and errors, and keep each project's details together in a card.
- **Similarity:** I repeat the same card surfaces, rounded project tags, and teal-and-rust palette across all three pages.

## Color contrast

The shared palette is ink `#173b3a`, muted text `#5b706e`, rust `#a74d34`, paper `#f7f8f3`, white `#ffffff`, and pale green `#e8efeb`. The lowest text contrast is muted text on paper at 4.93:1, above the WCAG AA 4.5:1 requirement; muted text on white is 5.27:1, rust on paper is 5.24:1, and white on the button is 12.19:1.

## WAVE testing

The site is published, but WAVE's interactive report returned only its loading screen in this environment, so I could not verify scan findings here; open the [Home](https://wave.webaim.org/report#/https://castrogriffin18-dev.github.io/codespaces-blank/), [Projects](https://wave.webaim.org/report#/https://castrogriffin18-dev.github.io/codespaces-blank/projects.html), and [About & Contact](https://wave.webaim.org/report#/https://castrogriffin18-dev.github.io/codespaces-blank/about.html) reports in a browser to complete the scans.

WebAIM's interactive Contrast Checker returned HTTP 403 here; the contrast ratios above were calculated using the WCAG relative-luminance formula and should be confirmed with the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).
