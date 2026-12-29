# Three Roads: Choose Your Stack with AI

Marwan Khaled · AI Fluency track · Week 4

What I gave the model: free only; my honest skill level (Python and C++ at student level, HTML/CSS I can read and edit, no JavaScript framework, never deployed a site alone); the sitemap (Home, Work with three case studies, About, Contact); how the work has to be shown (code repo link, notebook screenshots, long-form reading); nothing dynamic yet.

What it gave back: three options, simplest to most powerful, all static, all free to host on GitHub Pages. Its one-line framing was the useful part: **all three need no backend** - the only real difference is how much machinery I put between me and a page.

## The three options

**1. Hand-written HTML and CSS.** Seven pages and one shared stylesheet, published from the main branch. No backend. Trade-off: no reuse - a navigation change means editing seven files, and case studies live inside HTML tags.

**2. Jekyll (Markdown plus templates).** Case studies as Markdown files, one or two layouts for header and footer. GitHub Pages builds it for me. No backend. Trade-off: folder rules and Liquid syntax to learn, and without a local install I only see errors after pushing.

**3. Astro.** Components, content collections that can require a title, repo link and screenshot per case. Deployed by a GitHub Actions workflow. No backend. Trade-off: Node, npm, a build step and JavaScript syntax, none of which my content needs.

## The pressure test

- **Simplest (HTML/CSS):** what breaks is drift - the nav and footer go out of sync between pages, and a link that works on my laptop fails online because of a capital letter (`Plot.png` is not `plot.png`). Wide notebook screenshots overflow on a phone unless I set `max-width: 100%`. It gets noticeably worse at a fourth and fifth project.
- **Most powerful (Astro):** what I would maintain is Node and package versions, security alerts, major-version upgrades that can change code, and a deploy workflow that can fail after months of sitting untouched.
- **Two weeks while studying:** HTML/CSS needs roughly 4-7 hours of setup plus 5-12 hours of writing; Astro needs 8-14 hours of setup and is possible but at real risk. The case studies, not the stack, are the bigger job at 2-4 hours each.

## What I chose, and why

**Hand-written HTML and CSS, hosted free on GitHub Pages.**

Two of the three were rejected for the same reason: they add a step between me and the page, and the thing I actually have to do is write three case studies. Jekyll buys me templates at the cost of learning Liquid and debugging blind on push. Astro buys me a real build system and a place for an interactive demo later, at the cost of Node, package upgrades and a workflow that can break while I am not looking.

Can I maintain it? Yes, and that decided it. Seven static files and one stylesheet is something I can open in a year and still understand, and if GitHub Pages disappears I can move the same files anywhere. I cannot say that about a build pipeline I would have set up in an afternoon and then not touched for a year.

Does it show my work well? Yes. My work is a repo link, a notebook screenshot and a long case study in text - all three are native to a plain page. Nothing I need requires a component.

What I lose, and how I cover it: the navigation duplication. I keep one header and footer block and paste it, and before any push I open the site and click every page. If the page count passes five, or if I add an interactive demo, that is the signal to move to Astro - not before.

The backend question: not yet, honestly. A contact form is the only thing that would need one, and a `mailto:` link does the same job for a portfolio nobody is attacking.
