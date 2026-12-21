# ImpactStack

[Explore the live directory](https://jg1bball.github.io/ImpactStack/) · [Suggest a program](https://github.com/JG1bball/ImpactStack/issues/new)

Find nonprofit grants, student benefits, cloud training and open-source programs. Choose an audience and category, check the provider’s requirements and save promising options. Providers handle applications and make eligibility decisions.

## Privacy and tracking

Choose **Save +** on a card to record a stage. Use **My tracker** to see saved programs. **Remove** clears a single entry. Clearing browser data erases the tracker. Stages stay in local storage on this browser and do not sync between devices. Suggestions go to public GitHub issues. Please leave out private application information.

## Run locally

Open index.html or run `python3 -m http.server 8000` in the repository and visit http://localhost:8000. The site uses HTML, CSS and JavaScript with no build step. GitHub Pages publishes the root of main.

## Maintain the directory

Each row of the programs array in index.html contains a permanent key, display mark, background color, name, audience, category, benefit, guidance, official HTTPS link, last review date and optional inclusive end date. Use YYYY-MM-DD in UTC. Keep keys stable so existing trackers work.

Check the original provider before changing a listing. Use reviewed plain text only. Never insert issue text or untrusted HTML directly into the catalog. A missing deadline means no cutoff was recorded. Dates are checked on page load and once per minute for day changes. Expired entries remain in trackers as closed. Provider terms and links need manual review.

## Quick checks

- Search for Codex and reset the filters.
- Match Nonprofits with AI and check the source link.
- Save a program, mark it Applied, reload and check My tracker. Remove the entry.
- In a local copy, add a past deadline to a saved program. Confirm that Explore hides it and the tracker shows Closed.

MIT licensed. Independent project with no provider affiliation.
