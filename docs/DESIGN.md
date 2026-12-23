# Maintaining the engineering profile

GitHub displays the root README from the default branch of the public repository named after the account. Review a feature branch in the repository before publishing the profile. GitHub supplies the page layout, typography, navigation and native activity graph.

## Rendering choices

GitHub renders Markdown into HTML and sanitizes the result. Scripts, arbitrary inline styling and embedded applications cannot provide a dependable interface here. Headings, paragraphs and links carry the information even with images disabled. A single reading column follows the same order on a phone and desktop. Each lab opens a separate interactive workspace.

The hero borrows the portfolio’s warm paper, charcoal surfaces, orange connections and separation of interface, application, data and infrastructure. System sans and monospace fonts stand in for the portfolio’s locally served Geist fonts. A narrow accent rule frames the identity. Four overlapping plates carry the architecture motif without small labels.

The picture element offers a dark and light source using prefers-color-scheme, with a light img fallback and a single descriptive alt. The small diagrams have their own charcoal background and work in either appearance. Relative paths keep an edit and its images together on each branch and avoid third-party image requests.

## Editing the illustrations

Both heroes share a 900 × 188 coordinate system. Update text and geometry in both files. Each layer is a diamond in the same projection. A dotted vertical path crosses the stack. One circle moves down and back over 3.4 seconds to suggest a request and response. The animation runs once, only when the image renderer supports CSS motion and reports no reduced-motion preference. All identity text, connections and layers are present in the initial frame.

The flagship Job Board project uses a 440 × 90 panel. Supporting projects retain 360 × 100 diagrams, and the three Lab workspaces share a 420 × 100 strip. Keep node labels short. Branches indicate separate destinations and arrowheads indicate direction. Diagram descriptions belong in both SVG titles and the README’s contextual alt text. Keep user-facing explanations in Markdown so they can wrap, be selected and be read aloud.

## Technology logos

The 36 px logos in `assets/stack` come from the original SVGs in [Devicon v2.17.0](https://github.com/devicons/devicon/tree/v2.17.0/icons). The [upstream MIT notice](../assets/stack/LICENSE) accompanies the files. Brand marks belong to their respective owners. Each filename matches the upstream icon directory. Use its `*-original.svg` file when updating.

Express and Prisma use light artwork in dark mode. Next.js gains a light rim. The Oracle icon crops the initial O from the Oracle wordmark to identify the provider of OCI. All other marks use the upstream artwork. Inline images separated by whitespace wrap within each group. Every image has a technology name as alternative text and a hover title.

## Before publishing

Check relative paths from the branch, both GitHub appearances, keyboard navigation and the profile-width layout. Narrow devices scale the banner as one image. The introduction and links carry the identity and actions in native text. Review GitHub’s actual image serving and sanitizer after an approved branch push.

[GitHub profile READMEs](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme) · [GitHub theme-aware images](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github)
