This wiki is a git repository of its own, `synmux/miasma.wiki`, and the main repository holds it as the `docs/` submodule. A change to it takes two commits, GitHub's wiki has its own rules for names and links, and Miasma adds a few conventions on top. Each fact about GitHub comes from the sources at the end, or from the live wiki where the text says so.

## Where the wiki lives

- Clone the main repository with `git clone --recurse-submodules`, or run `git submodule update --init` in a checkout that you already have. The wiki alone clones from `https://github.com/synmux/miasma.wiki.git`.
- GitHub serves the wiki only from its `master` branch, and has no setting to change that. Other branches can be pushed, but readers never see them. One user who renamed the branch lost their wiki, so the branch stays `master`.
- Miasma's repository is public, so the wiki is public too. Nothing here may name the Presto's location, the network it joins, or anything from `secrets.py`.
- By default only the repository's collaborators can edit the wiki. "Restrict editing to collaborators only", under Features in the repository's settings, controls that.
- Search engines index a wiki only when its repository has 500 or more stars and public editing is off, so expect people to reach these pages through the repository, not a search engine.

## Change a page

To change a page from a checkout, follow these steps:

1. Edit the pages and run prettier on each one that changed.
2. Run `just commit "<message>"`. It commits the wiki on `master`, then commits the main repository with the wiki's new commit as the submodule's pointer. `just commit "<message>" "<wiki message>"` gives the wiki a message of its own.
3. Run `just push`, which pushes the wiki first and the main repository second.

`just commit` takes every change in both repositories, so commit by hand when only some of them belong together. By hand, run `git -C docs switch master` first because `git submodule update` leaves the submodule on no branch. Then commit in `docs/`, push the wiki, and commit and push the main repository. [Commit and push](Development#commit-and-push) describes the two recipes.

Push the wiki first. Until it is pushed, the main repository's pointer names a commit that nobody else can fetch.

Prefer a checkout, where you can run prettier and keep the main repository in step. GitHub's own editor suits a one-line fix, and its Edit and New Page buttons appear to people who can edit. Save Page commits straight to `master`, with the text in "Edit message" as the commit message. The main repository's pointer then names an older commit, so pull in `docs/` and commit the new pointer when you next work there.

Every save is a commit. The revision link at the top of a page opens its history, at `/wiki/<Page>/_history`, which shows who changed it, the commit message, and when. From there you can view an old version, compare two revisions, and revert a change if you can edit the wiki.

## Pages and filenames

- A page's filename is its title, and GitHub shows a hyphen in the name as a space, so `Screens-and-navigation.md` is the page "Screens and navigation". The extension picks the markup, and every page here is Markdown, `.md`.
- GitHub shows the title above the page, so a page starts with its first section and has no title of its own.
- Titles must not contain `\ / : * ? " < > |`.
- Chip pages drop the hyphen from the chip's name, as `SCD41.md` and `ICP10125.md` do, so that the title does not read "SCD 41".
- `Home.md` is the front page, at both `/wiki` and `/wiki/Home`.
- `_Sidebar.md` and `_Footer.md` appear on every page. On the live wiki, GitHub also shows its own Pages list above the sidebar, with 15 pages and a "Show more pages" link, and a "Find a page" box that filters by title.
- Keep every page at the top level. GitHub's documentation says nothing about folders in a wiki.
- A new page goes in `_Sidebar.md`, in the list on Home, and in the table under "Documentation" in the main repository's README.
- GitHub sets a soft limit of 5000 files per wiki, past which some pages may not load.

## Links

- Pages link to each other with ordinary relative links, such as `[A stuck bus](The-I2C-bus#a-stuck-bus)`. GitHub keeps such a link relative, so it resolves beside the page that holds it.
- Home, `_Sidebar.md`, and `_Footer.md` use wiki links instead, such as `[[The I2C bus|The-I2C-bus]]`, which GitHub turns into an absolute link to `/synmux/miasma/wiki/The-I2C-bus`. On Home, GitHub rewrites a relative link to `wiki/The-I2C-bus`, which works at `/wiki` but breaks at `/wiki/Home`.
- In a Markdown page, a wiki link puts the text first and the page second, as in `[[text|Page-name]]` or `[[text|Page-name#anchor]]`. `[[AS3935]]` shows the page's own name. GitHub's documentation shows the page first, `[[Page|text]]`, which is the order for pages written in MediaWiki's markup instead.
- Keep wiki links out of tables because the `|` inside one splits a table cell for prettier and for most Markdown viewers.
- An anchor is the heading in lower case, with spaces as hyphens and punctuation dropped. A heading that repeats on a page gets `-1`, `-2` and so on.
- Link to a file in the main repository by its full address, such as `https://github.com/synmux/miasma/blob/main/README.md`.
- From the main repository, the README, and the other files that GitHub displays, link to `https://github.com/synmux/miasma/wiki/<Page>` because GitHub cannot open a file inside a submodule. Code comments name the file in the checkout, such as `docs/Verdicts.md`.

## Formatting

- Pages are GitHub Markdown, as in the rest of GitHub: tables, fenced code with its language named, Mermaid diagrams, and math. The block diagram on [Hardware](Hardware#block-diagram) renders from a `mermaid` block on the live wiki.
- Two parts of MediaWiki's markup work in every page: `---` for a horizontal rule, and named characters such as `&delta;` and `&euro;`.
- GitHub leaves out transclusion (pulling one page into another), definition lists, indentation, and a table of contents. A long page gets no outline, so each section needs a heading that says what it covers.
- A page can show PNG, JPEG, and GIF images. GitHub documents the form `[[https://github.com/synmux/miasma/blob/main/<path>|alt=text]]`, with the image's address in the main repository, and its editor has an Insert Image button. A screenshot of the engineering screen's network tab never goes here because it shows the network's name.
- Alerts such as `> [!NOTE]` and footnotes have not been tried in this wiki. Check one on a test page before you rely on it.

## Search the wiki

The "Find a page" box filters the pages by title. GitHub's search finds text in the pages too. Search for `repo:synmux/miasma`, open the Wikis results, and narrow them with `in:title`, `in:body`, or `updated:>2026-12-01`.

## Turn the wiki off

Unticking Wikis under Features in the repository's settings hides the wiki but keeps its pages. Turning it on again brings them back.

## Sources

- GitHub's documentation: [About wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis), [Adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages), [Editing wiki content](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content), [Creating a footer or sidebar for your wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki), [Viewing a wiki's history of changes](https://docs.github.com/en/communities/documenting-your-project-with-wikis/viewing-a-wikis-history-of-changes), [Changing access permissions for wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/changing-access-permissions-for-wikis), [Disabling wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/disabling-wikis), and [Searching wikis](https://docs.github.com/en/search-github/searching-on-github/searching-wikis), all read on 2026-12-19.
- The `master` branch: a reply from GitHub Support quoted in [community discussion #48537](https://github.com/orgs/community/discussions/48537), January 2024, which a comment of 2026-06-09 says still holds. The wiki's own remote names `master` as its default.
- The links, titles, Pages list, Mermaid, and missing outline: the live wiki and the public Gollum wiki, as GitHub rendered them on 2026-12-19.
