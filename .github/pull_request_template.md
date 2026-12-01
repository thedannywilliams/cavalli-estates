<!--
Preview-first: nothing reaches the live site until the client has seen it.
1. Do the work on the client branch (or a branch off main for small fixes).
2. Push. Netlify builds a preview link for the branch and for this PR.
3. Send the client the preview link and wait for their OK.
4. Run /code-review on this PR and fix what it finds.
5. Merge. Merging to main publishes the live site.
-->

## What changed

<!-- One or two sentences a client would understand. -->

## Preview

- Client link: https://cavalli.preview.elvallemarketing.com
- This PR's preview: see the Netlify "Deploy Preview" check below

## Before merging

- [ ] Client approved the preview (who and when):
- [ ] /code-review run and findings fixed
- [ ] House rules checked (CLAUDE.md): brand colors, no em-dashes, no invented facts, real photos only
- [ ] Checked on a phone and a desktop
- [ ] Nothing in this PR should stay off the live site yet

## After merging

- [ ] Bring the client branch up to date with main (`git checkout cavalli && git merge main && git push`)
