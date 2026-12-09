# mathagents.org

The website for the MathAgents workshops: a few static pages, served by GitHub Pages at <https://mathagents.org>.

There is no build step. The pages are:

- `index.html`: the home page, with the workshops (the figure at the top is inline SVG);
- `tips.html`: tips for getting started;
- `guide.html`: the workshop guide, which is zab's workshop quick-start in HTML (see **Updating the workshop guide**, below);
- `next-steps.html`: next steps.

`style.css` holds the styles of every page, with the colours as variables at the top, and `fonts/` holds the two typefaces (Source Serif 4 and Source Sans 3, under the SIL Open Font License: `fonts/OFL.txt`). Each page repeats the top menu and the footer: a new page goes in both, on every page, with `aria-current="page"` on the links to the page itself.

## Adding or changing a workshop

Each workshop is one `<li class="event">` block in `index.html`. To add one, copy a block into the **Upcoming workshops** list, in date order, and edit it:

```html
<li class="event" data-starts="2027-02-06" data-ends="2027-02-06">
  <p class="when"><time datetime="2027-02-06">February 6, 2027</time> <span>Saturday</span></p>
  <div class="what">
    <h3>City, ST</h3>
    <p><a href="https://example.edu/event"><cite>Title of the workshop</cite></a> at the host, for whom.</p>
  </div>
  <p class="who">Organized by A, B and C</p>
</li>
```

- `data-starts` and `data-ends` are `YYYY-MM-DD`. For a one-day workshop they are the same.
- You don't move workshops to **Past workshops** by hand. A short script at the bottom of `index.html` does it in the reader's browser on the day after `data-ends`, and labels the earliest upcoming date "Next". (Without JavaScript, the page shows the lists as they are written in the file.)
- A workshop with no web page yet has no link: see the ICERM entry.

## Updating the workshop guide

`guide.html` is the participants' quick-start of zab, the software the workshops run on, converted by hand: `docs/quickstart.md` in [MathAgents/zulip-agent-bridge](https://github.com/MathAgents/zulip-agent-bridge), at the release named in the line at the foot of the guide. When a new release changes the quick-start:

1. See what changed, in a clone of zab: `git diff vOLD vNEW -- docs/quickstart.md` (for example `v0.2.25`).
2. Carry each change into `guide.html`, keeping the quick-start's wording. Its sections are `<section>`s with an `id` on the heading, in the order of the quick-start; the commands are rows of the `<table class="commands">`, one `<tr id="cmd-…">` each.
3. Keep the places where the guide deliberately differs from the quick-start:
   - the italic line under the quick-start's title is left out (it is about workshops run by others);
   - the quick-start's first step is left out: the guide starts from each person signing in their two bots with their own accounts;
   - "Signing in" spells out the quick-start's sign-in steps, with the name and place of ChatGPT's device code setting as OpenAI's pages give them (the [Codex authentication page](https://learn.chatgpt.com/docs/auth), and the help centre for the name of the security settings);
   - "Opting out of model training" is not in the quick-start at all: it follows Anthropic's and OpenAI's pages, which it links;
   - a VM kept after the workshop works the same way "for as long as you keep it", not "for its month".
4. Re-read the vendor pages that "Signing in" and "Opting out of model training" link, and update the menu paths and switch names if they changed, and the date in those sections and at the foot of the guide.
5. Update the release and the link in the line at the foot of the guide.
6. Check that the anchors `tips.html` and `next-steps.html` link to (`guide.html#…`) still exist, that the guide's table has as many rows as the quick-start's, and look at the page on a phone-sized window, in light and dark mode.

## Previewing a change

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

## Hosting

- **GitHub Pages:** in the repository's *Settings → Pages*, set the source to *Deploy from a branch*, branch `main`, folder `/ (root)`, and the custom domain to `mathagents.org`. The `CNAME` file in this repository holds the same domain, and `.nojekyll` tells Pages to serve the files as they are.
- **DNS** for `mathagents.org` (at the registrar):

  | Type | Host | Value |
  |---|---|---|
  | A | `@` | `185.199.108.153` |
  | A | `@` | `185.199.109.153` |
  | A | `@` | `185.199.110.153` |
  | A | `@` | `185.199.111.153` |
  | AAAA | `@` | `2606:50c0:8000::153` |
  | AAAA | `@` | `2606:50c0:8001::153` |
  | AAAA | `@` | `2606:50c0:8002::153` |
  | AAAA | `@` | `2606:50c0:8003::153` |
  | CNAME | `www` | `mathagents.github.io` |

  These are the addresses in GitHub's guide, [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site). Records for other subdomains are not affected.
- Once the DNS check in *Settings → Pages* passes, tick **Enforce HTTPS**.
