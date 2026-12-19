# Maintaining the profile README

`README.md` in this repository is shown on the [GitHub profile page](https://github.com/jahau). This file records how it is kept accurate.

## Featured projects

A repository is listed under **Featured Open-Source Projects** only when all of the following are true:

- it is an original repository, not a fork, and it is public
- it has a published (non-draft) GitHub Release
- its README documents installation and usage, with an example or demo
- it has a license file

A public, licensed original repository that has no release yet is listed separately under **In development** until its first release. Each row uses a dynamic [shields.io](https://shields.io) badge for the latest release; release numbers are never written by hand.

The tables are generated: the [profile projects sync](.github/workflows/profile-projects-sync.yml) runs every Monday and on demand, and opens a pull request when the tables need to change. It lists the public repositories that are not forks, archived or templates and have a license, sorted by name within each group. The project name comes from the repository name (or the `names` entry of the groups file) and the description from the repository's **About** text, so a description is changed on GitHub, not here. Do not edit anything between the `github-projects` markers by hand; the next sync would overwrite it. The installation-and-usage criterion is checked by a person when reviewing the sync pull request; a repository that does not meet it can be left out with `projects-exclude` in the workflow.

### Use-case groups

The projects are grouped by what they are used for, in the same way as the JSP-IT profile: one table per group, with the group's title and summary above it. The groups are defined in [`.github/project-groups.json`](.github/project-groups.json):

- A group names its `repositories`, and can also name GitHub `topics`. A new repository with the `ai-agents` topic joins **AI coding agents** by itself; any other new repository is added to the right group in the groups file.
- A released repository that is in no group is listed under **Other published projects**, so nothing disappears; move it into a group in the same review.
- A group summary may be at most 1000 characters. `names` gives a display name where the one derived from the repository name is wrong (for example SQLite).
- The platform (desktop, Android, command line) is shown in each project's description and language, not by the group.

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
6. [document-privacy-studio](https://github.com/jahau/document-privacy-studio)

The list mixes the most mature releases with two desktop applications, so the pins show more than one kind of project. Original applications are preferred over forks. [pocket-renewals](https://github.com/jahau/pocket-renewals) is a good candidate once a release includes a signed APK; v0.1.0 is source only.
