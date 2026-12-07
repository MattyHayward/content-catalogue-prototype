# Technology in government: catalogue

This repository decides what tech.gov.uk lists: the standards, policy,
guidance and methods for people working in government technology, wherever
they are published.

Each entry either holds its content here, points at another repository that
holds it, or links to where it is already published (for example GOV.UK). The
site reads this repository and builds its pages from it. Nothing about an
entry is set up in the site itself.


## Add or change an entry

1. Copy an existing file in `entries/` and name it after the new entry's
   `id`, for example `entries/my-standard.yml`.
2. Fill in the fields (see below). Take `type`, `groups`, `scope`, `tags`
   and `professions` from `vocabularies.yml`. To add a value, add it there in the same pull
   request.
3. Open a pull request. The checks validate every file, and the entry's
   owners, as listed in `.github/CODEOWNERS`, review it.

To check locally:

```bash
pip install jsonschema PyYAML
python scripts/validate.py
```


## Entry fields

| Field | Required | What it is |
| --- | --- | --- |
| `id` | yes | Lower case and hyphens. Must match the file name. It becomes the entry's address on the site (`/<id>/`), so don't change it once published. |
| `title` | yes | The entry's name, as its owner publishes it. |
| `short_description` | yes | One sentence, up to 180 characters, for the card that links to the entry. |
| `long_description` | yes | The opening paragraph of the entry's front page, up to 1,200 characters. |
| `type` | yes | One value from `types` in `vocabularies.yml`. It decides the entry's page layout, and the section it is listed under within a group. |
| `groups` | no | Any of `groups`: the sections of the site the entry is listed in, for example `[rules, methods]`. Leave it out to list the entry in none. |
| `layout` | no | `generic` to lay the entry out freely, as any other page of the site is, instead of in its type's layout: one page, whose `index` is its whole content. Any type may use it. Not for `external` entries, which have no page. |
| `primary` | no | `true` to rank the entry above others where they compete, for example in search and filtered lists. Defaults to `false`. |
| `scope` | yes | One value from `scope`: how widely the entry is meant to be used, from the whole public sector to a single organisation. |
| `tags` | yes | One or more topics from `tags`, used for filtering. |
| `professions` | no | Any of `professions`: who the entry is for. Leave it out if it isn't for any of them in particular. |
| `owner` | yes | `organisation`, and optionally `team` and a `contact` (`email`, `url` or `slack`). |
| `source` | yes | Where the content is (see below). |
| `status` | no | `current` (default), `draft` (not shown on the site) or `withdrawn` (shown with a withdrawn notice). |
| `applies_to` | no | Who the entry is for, or for standards and policy, who must follow it. One sentence. |
| `related` | no | Ids of other entries to link to. |
| `version` | no | Tool-layout types (resource, product) only: the version to show, for example `API v2`. |
| `links` | no | Tool-layout types only: the tool's links, each with a `title`, an `https://` `url` and an optional `description`. With links, the entry gets its own page; without them it links straight to its source. |


## Sources

Every source has a `type`, a `name` (where it is published, for example
`GOV.UK`, shown next to the link) and a `path`.

| `type` | `path` | Other fields | The site |
| --- | --- | --- | --- |
| `external` | The `https://` address where it is published | `parts` (optional, see below) | Lists the entry, and its card links straight to the address. There is no page for it on the site, unless it is a tool with `links`. |
| `repo` | The GitHub repository, as `owner/name` | `branch` (default `main`), `directory` (optional), `ref` (optional tag or commit to pin) | Syncs the repository and serves its pages under `/<id>/`. The repository can use the `guidance.yml` format or be a tech-docs site. A tech-docs site is read from the repository root, so leave out `directory`. |
| `hosted` | A directory under `content/` with a `guidance.yml` | | As `repo`, but the content is held here. |

### Parts of an external source

The site keeps a copy of an external source's text for search, and links
each answer to the page it comes from. Where the text is spread over pages
that the source's own page only links to, list them as `parts`, each with an
`https://` `path` and optionally a `title` (else the page's own title is
used):

```yaml
source:
  type: external
  name: GOV.UK
  path: https://www.gov.uk/guidance/the-technology-code-of-practice
  parts:
    - path: https://www.gov.uk/guidance/define-user-needs
      title: "1. Define user needs"
```

GOV.UK's own structure is followed without listing it: a publication's HTML
documents, a collection's documents, the Service Manual's topics and guides,
and the Service Standard's points, down to two levels below the source or a
part. Link straight to a single document instead when it is all the entry
needs. PDFs are not read.

Pinning a `repo` source with `ref` means changes in that repository only
reach the site when this repository is updated to a new `ref`, and so only
after review here.


## Groups

The site lists entries in the groups defined under `groups` in
`vocabularies.yml`, in that order, each at its own address (`/rules/`,
`/tools/` and `/methods/`). Each entry's `groups` says which it is listed
in: one, several or none. On a group's page, entries with `primary: true`
come first, then the rest in a section for each type, headed with the type's
`plural`.

As a guide, standards, principles, policy and strategy are rules, resources
and products are tools, and guidance and methods are methods. Add a second
group where an entry clearly fits both, for example a standard that is also
an assessment method. A blog is usually in no group.

An entry's address is `/<id>/` whatever its groups, so adding it to a group
or taking it out never moves it.


## Types and layouts

Each type in `vocabularies.yml` names one of these layouts:

| Layout | Used by | Shows |
| --- | --- | --- |
| `requirements` | standard, principles | Who it applies to, then the numbered requirements or principles, each with its own page where the source has them. |
| `policy` | policy | The policy's sections in order, each one expandable, with who it applies to, the owner and the latest change. |
| `guide` | guidance, strategy | A front page, then pages with the side navigation. |
| `steps` | method | The pages as numbered steps, in order, with previous and next links. |
| `tool` | resource, product | What it is, its version, who owns it, and its `links`. |
| `generic` | none yet | One free-form page, laid out as any other page of the site is, for what the other layouts do not fit. |
| `media` | blog | What it covers, who writes it and a link to read it. |

An `external` entry has no page, so its layout is not used, except for a tool
with `links`.

Any entry with a page may set `layout: generic` instead: one free-form page,
laid out as any other page of the site is, whatever its type.


## Hosted content

A `hosted` source is a directory under `content/` with a `guidance.yml` and
Markdown pages. Each page starts with front matter giving at least its
`title`. How the pages are arranged depends on the entry's layout:

| Layout | In `guidance.yml` | Example |
| --- | --- | --- |
| `requirements` | `index` for the front page, and `requirements`: the pages in order. They are numbered in that order, and each page's front matter has a `summary` for the front page's list. | `content/example-technology-code-of-practice` |
| `policy` | `index` only. The page has one `##` section for each part of the policy, in order, shown as expandable sections. | `content/example-byod-mobiles-policy` |
| `guide` | `index`, and `navigation`: groups of pages, each with a `title`, nested with `pages`. | `content/example-markdown-guide`, which also shows every kind of Markdown the site renders |
| `steps` | `index`, and `steps`: the pages in order, numbered in that order. Any `navigation` groups are reference pages outside the numbered steps. | `content/example-incident-reviews` |
| `generic` | `index` only: the page's whole content. Any other page in the directory is not used. | none yet |


## Licence

The catalogue data is © Crown copyright, available under the Open Government
Licence v3.0. Content held in `content/` is under the same licence unless its
files say otherwise. Linked content is under its publisher's licence.
