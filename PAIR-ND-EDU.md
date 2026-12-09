# Moving PAIR to pair.nd.edu

One site at one address: the PAIR pages at the root, with the Faculty Collaboration Network
and Michiana Manufacturing under it. All three keep their own repositories and pipelines and
share one chrome (`nd-pair/pair-theme` v1.1.0): the same header with the PAIR logo, the same
navigation and footer, and one members' gate.

| Page | Repository | Today | After the rename | After approval |
| --- | --- | --- | --- | --- |
| PAIR | `web`, renamed `nd-pair.github.io` | nd-pair.github.io/web/ | nd-pair.github.io/ | pair.nd.edu/ |
| Collaboration network | `fcn` | nd-pair.github.io/fcn/ | unchanged | pair.nd.edu/fcn/ |
| Michiana Manufacturing | `michiana-manufacturing` | nd-pair.github.io/michiana-manufacturing/ | unchanged | pair.nd.edu/michiana-manufacturing/ |
| Correll Laboratory | `correll` | correlllab.nd.edu | unchanged (own domain) | unchanged |

Why the rename: GitHub Pages only carries other repositories' sites under a custom domain when
that domain belongs to the organization's own site, the repository named `nd-pair.github.io`. A
domain set on `web` would cover `web` alone. Links between the three are relative (`fcn/`,
`../people.html`), so they work at nd-pair.github.io and at pair.nd.edu without a change.

## 1. Now: no approval needed

1. Push `pair-theme` and its `v1.1.0` tag. The three sites fetch it in CI.
2. Rename `nd-pair/web` to `nd-pair/nd-pair.github.io` (Settings → General). Pages stays on
   "GitHub Actions". nd-pair.github.io/web/ stops resolving; anything that links there needs
   the new address.
3. Merge `pair-org-site` in that repository, then `pair-chrome` in `fcn`. The sites deploy
   themselves.
4. Merge `pair-chrome` in `michiana-manufacturing` **only when you are ready for the academic mark
   and the PAIR logo to appear on a public page** (see below).

## 2. Approval: Notre Dame Creative

Do not advertise pair.nd.edu anywhere before it is approved, the site's own canonical URLs
included. Five business days each.

- **Subdomain:** request pair.nd.edu at [creative.nd.edu/subdomains](https://creative.nd.edu/subdomains/).
- **Hosting:** ask that GitHub Pages be accepted, as it was for correlllab.nd.edu. The approval
  for `correll` does not carry over.
- **QA review** (webgroup@nd.edu), with the content final. Raise these:
  - the **PAIR logo**: new logos need Public Affairs and Communications approval, and only
    institutes, centres and time-framed campaigns may have one. The header uses the kit's own
    With Logo layout (logo left, academic mark right, same plane, not locked up), and the
    mark's gold is the theme's `--brand-gold`, not the artwork's `#c99700`.
  - the **testbed illustrations**, which are AI-generated (from the MRB storyboard), and the MRB
    rendering. Whether generated imagery is acceptable is still an open question.

## 3. After approval

1. OIT points `pair.nd.edu` at `nd-pair.github.io` (CNAME).
2. In `nd-pair.github.io`: Settings → Pages → Custom domain `pair.nd.edu`, enforce HTTPS. Add
   a `CNAME` file containing `pair.nd.edu` and copy it into `_site` in the three workflows, as
   `correll` does.
3. Set `base` in each `site.json`: `https://pair.nd.edu/`, `https://pair.nd.edu/fcn/`,
   `https://pair.nd.edu/michiana-manufacturing/`. That updates canonical URLs, Open Graph and
   the sitemap. The global-menu search follows the host by itself.
4. Check: the three sites at their new addresses; the old github.io addresses redirect; one
   answer to the gate covers PAIR and the network; PageSpeed on mobile and desktop.
