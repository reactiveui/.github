<!-- Read the [Contribute guide](https://www.reactiveui.net/contribute/index.html) before opening a PR. -->
<!-- Give this PR a title that follows [Conventional Commits](https://www.conventionalcommits.org/), e.g. `fix: dispose the binding when the view detaches`. -->
<!-- Two people read this: the reviewer, and a user who followed a link here from the release notes.
     Put a strict "change" focus first in "What changed", then describe the problem you are solving
     afterwards in "Why". Fill in each section and keep it in proportion. A new subsystem earns more
     bullets; it never earns longer ones. A one-line fix earns one bullet. -->

## What changed
<!-- Focus strictly on what changed in this PR, not the backstory or root cause. Put the problem you
     are trying to solve in "Why" below.
     Start with one or two sentences on what this PR changes, then one bullet per distinct change.
     Write for someone who has not read the diff. Name the behaviour, type or API, not the files.
     One or two sentences per bullet, no sub-bullets. Cover everything the branch does.
     Describe the result, not the route you took to it, and not how it works inside. -->

## Why
<!-- Describe the problem this PR solves, after "What changed" has stated the changes.
     For bug fixes, list each bug being fixed with a brief description of what went wrong and under
     what conditions. Link each resolved issue with `Closes #123` so it closes on merge (use `Refs #123`
     when an issue is only partially addressed). If there is no issue, say what prompted the change. -->

## Breaking changes
<!-- Anything a consumer has to react to: removed or renamed public API, a changed default,
     different timing or threading, a new dependency, a dropped target framework.
     Say what breaks and what to write instead. Write a simple "None" if there are none. -->

## How this was verified
<!-- One or two lines. What the new tests cover, and anything you exercised by hand.
     "Tests cover every class this adds" and "ran the sample app on Android and iOS" are complete answers.
     Never list test counts, pass or fail results, individual test names, or which frameworks went
     green. The checks tab reports all of that already.
     Say plainly if something could not be tested here. -->

## Notes for the reviewer
<!-- Where to start reading, and what deserves the most attention.
     Say which parts are mechanical and safe to skim, and which parts are subtle.
     Flag any decision you were unsure about, and anything you left out of scope on purpose.
     Screenshots, traces and links go here. -->

## Checklist
- [ ] I have read the [Contribute guide](https://www.reactiveui.net/contribute/index.html)
- [ ] The PR title follows [Conventional Commits](https://www.conventionalcommits.org/)
- [ ] Tests cover this change, or the description says why they do not
- [ ] New or changed public API has XML documentation
