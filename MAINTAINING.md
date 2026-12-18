# Maintaining the profile README

`README.md` in this repository is shown on the [GitHub profile page](https://github.com/jahau). This file records how it is kept accurate.

## Featured projects

A repository is listed under **Featured Open-Source Projects** only when all of the following are true:

- it is an original repository, not a fork, and it is public
- it has a published (non-draft) GitHub Release
- its README documents installation and usage, with an example or demo
- it has a license file

Planned or unreleased repositories are not listed. Each row uses a dynamic [shields.io](https://shields.io) badge for the latest release; release numbers are never written by hand.

The table is generated: the [profile projects sync](.github/workflows/profile-projects-sync.yml) runs every Monday and on demand, and opens a pull request when the table needs to change. It lists the public repositories that are not forks, archived or templates and have a license and a published release, sorted by name. The project name comes from the repository name and the description from the repository's **About** text, so a description is changed on GitHub, not here. Do not edit the table between the `github-projects` markers by hand; the next sync would overwrite it. The installation-and-usage criterion is checked by a person when reviewing the sync pull request; a repository that does not meet it can be left out with `projects-exclude` in the workflow.

Above the generated table, the same projects are grouped by area (desktop applications, infrastructure and diagnostics, API and test-data tools, AI developer tools), with a one-line description and the main language. These sections are written by hand, because the sync only produces the table, which sits in a collapsed `<details>` block below them. When a sync pull request adds or removes a project, add it to or remove it from the right area in the same review. A **Mobile applications** area is added once a mobile app has a published release.

Forks are not featured. The README links to the [original repositories](https://github.com/jahau?tab=repositories&type=source) and [forks](https://github.com/jahau?tab=repositories&type=fork) filters so the two stay distinguishable.

Achievements, statistics, or other claims are added only when they can be verified from a public source.

## Updating

1. Wait for the Monday sync, or run **Profile projects sync** from the Actions tab. It opens (or updates) one pull request from `automation/profile-projects-sync`, authored by `github-actions[bot]`, and starts the README check on it.
2. Review the pull request against the criteria above, for example:

   ```console
   gh repo view jahau/<repo> --json isFork,visibility,licenseInfo,latestRelease
   gh release view -R jahau/<repo>
   ```

3. Merge it, or leave a repository out with `projects-exclude` in the workflow.
4. To check the README locally:

   ```console
   python scripts/check_readme.py README.md MAINTAINING.md
   ```

The sync never merges anything and never lists private repositories.

## Validation

[`scripts/check_readme.py`](scripts/check_readme.py) (Python standard library only) checks that:

- every Markdown table row has the same number of columns as its header
- relative links point to existing files
- external links and images return a non-error HTTP status, and `http://` links are flagged
- shields.io GitHub badges refer to a repository that exists, because shields.io renders an image even for a missing repository

`--offline` skips the network checks. The [README check workflow](.github/workflows/readme-check.yml) runs it on every push and pull request and weekly, to catch links that break later.

## Pinned repositories

Pinned repositories are chosen in the GitHub web UI (**Customize your pins** on the profile page). They cannot be set from this repository, so changes there are a manual step and are not part of a pull request.

Recommended six pins, original projects with published releases:

1. [github-contribution-doctor](https://github.com/jahau/github-contribution-doctor)
2. [ai-repo-rules-generator](https://github.com/jahau/ai-repo-rules-generator)
3. [workflow-trust-check](https://github.com/jahau/workflow-trust-check)
4. [agent-permission-map](https://github.com/jahau/agent-permission-map)
5. [sqlite-health-studio](https://github.com/jahau/sqlite-health-studio)
6. [wp-security-doctor](https://github.com/jahau/wp-security-doctor)

The list mixes the most mature releases with the first desktop application, so the pins show more than one kind of project. Original applications are preferred over forks. When a desktop or mobile application without a release today ([disk-write-watch](https://github.com/jahau/disk-write-watch), [document-privacy-studio](https://github.com/jahau/document-privacy-studio), [pocket-renewals](https://github.com/jahau/pocket-renewals)) gets its first release, consider pinning it in place of an overlapping tool.
