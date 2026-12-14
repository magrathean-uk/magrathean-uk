# Public project index

The profile is a reader's route to the projects. Start with `README.md`. Check each changed name, availability claim, icon and destination against the product's public release. Avoid publishing internal project names or a link that depends on a signed-in session.

Keep hand-edited assets separate from the generated contribution graph. The workflow is defined in `.github/workflows/profile-3d.yml`. If generated SVGs have advanced upstream, start from that revision and preserve them. Never trigger a generation run to check a copy change.

Run `git diff --check`, preview the edited section and inspect icons at their displayed size. Check relative paths with exact case and test changed public links signed out when appropriate. Report preview and link validation separately. Keep publishing decisions and owner-controlled wording outside routine maintenance.
