# Yusuf Khan · Portfolio

Personal site of Yusuf Khan, Odoo Techno-Functional Consultant in Chennai, India.
Live at **https://yusufi8.github.io** (GitHub Pages).

A static site with no build step.

```
index.html                 Home: hero, services, work, how I work, experience, skills, FAQ, contact
work/<project>/index.html  One case study per project (requisition, export packing, people tracking, Elakku);
                           jobpilot/ and variant-configurator/ are redirect stubs
404.html                   Not-found page (GitHub Pages serves it automatically)
style.css                  Design tokens (light/dark) and all components
script.js                  Theme toggle, mobile menu, scroll highlights, reveal, "How I work" tabs
screens/                   The clickable Odoo screens (screens.js draws them, screens.css styles them)
chat/                      The chat: answers.md (every answer) and chat.js
images/                    Profile photo, share image (share.png); images/brand/ holds the logo (mark.png for light,
                           mark-dark.png for dark, logo-full*.png with name and title), favicon and phone icon; images/work/ holds sanitized
                           screenshots, not used on pages
resume/                    Downloadable CV (Yusuf-Khan-CV.pdf)
robots.txt, sitemap.xml    Search engine files; add new pages to the sitemap
netlify.toml               Publish settings and response headers
```

## Run locally

```bash
python3 -m http.server 4321
```

Then open http://127.0.0.1:4321. Pages use root-relative paths (`/style.css`), so open them through a server rather than as files.

## The chat

`chat/answers.md` holds every answer the chat can give, written in my own words: one `## question` per answer,
with other ways of asking it (`asked:`), follow-up buttons (`next:`) and contact buttons (`buttons:`). Instructions
are at the top of the file. Edit it, push, and the site has the new answers within a minute or two.

`chat/chat.js` runs a small Hugging Face model (all-MiniLM-L6-v2, about 25 MB, cached after the first visit) in the
visitor's browser to find the closest question. It doesn't write text of its own, needs no API key and costs nothing. On
slow connections it uses keyword matching instead. Unanswered questions, "I have a project" and "I'm hiring" end in a
ready-written WhatsApp or email message. Contact details and the Instagram link are at the top of `chat/chat.js`.

## Editing

- "How I work" is a tab panel and the FAQ uses `<details>` in `index.html`.
  Any button with `data-chat="question"` opens the chat with that question, and `data-chat-flow="project"` or `"job"` starts a flow.
- Services are `<article class="service">` cards; each ends with an "Ask for a quote" WhatsApp link.
- Home-page projects are `<article class="project">` blocks (with a clickable screen) and `<article class="case">` cards in `index.html`.
- The clickable Odoo screens live in `screens/`: `<div data-screen="requisition|management|people|packing">` draws one.
  They are redrawn from my work with sample data only (User 1, Hex Bolt, Sample Exports), never real company records.
- Each case study has the same sections: problem, what I did, how it works, try it, tools, call to action, previous/next.
- Colours and fonts are CSS variables at the top of `style.css`; light-theme colours are chosen to meet WCAG AA contrast.
- To update a CV, replace the PDF in `resume/` and keep the file name.

## Content rules

- No counts (modules, tests, projects, users, years beyond "more than a year").
- No status labels such as "live", "in UAT" or "in testing".
- No prices: every offer ends in "Ask for a quote".
- No certifications.
- No Tally.
- Sample data only on every screen and image.

## Deploy

GitHub Pages serves the repository root from the `yusufi8.github.io` repository; `.nojekyll` keeps files such as
`chat/answers.md` exactly as they are. `origin` pushes to both GitHub repositories, so one `git push` updates
this repository and the live site:

```bash
git push origin main
```

`netlify.toml` makes the Netlify copy (iyusufkhan.netlify.app) forward every address to GitHub Pages the next time it deploys. Until then it shows an old version: delete that site on app.netlify.com to take it down now.
