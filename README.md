# Fund Data Management Platform – Architecture Deck

The presentation is written as **Marp Markdown**; GitHub Actions turns it into a versioned `.pptx` (and `.pdf`) on every change.

```
slides/Fund_Data_Management_Architecture_Proposal.md   <- edit this
themes/fund.css                                        <- look & feel
VERSION                                                <- MAJOR.MINOR (bump by hand)
dist/Fund_Data_Management_Architecture_Proposal_latest.pptx   <- always the newest build
dist/versions/…_v1.0.<run>.pptx                        <- every past build
.github/workflows/build-deck.yml                       <- the CI
```

## How it works
1. Edit the `.md` (or theme) and push to `main`.
2. The **Build presentation** workflow stamps `v<VERSION>.<run number>` into the slide footer, runs Marp, writes the PPTX/PDF to `dist/`, commits them back (`[skip ci]`, no loop) and cuts a GitHub Release `v1.0.N`.
3. Bump `VERSION` (e.g. `1.1`) for a minor/major release; the patch number is automatic.

## Local preview
```bash
npx @marp-team/marp-cli@latest -c .marprc.yml -s slides      # live preview
npx @marp-team/marp-cli@latest -c .marprc.yml slides/*.md --pptx
```
VS Code: install the *Marp for VS Code* extension (theme is picked up from `themes/`).

## Notes
- Marp's PPTX holds each slide as a picture (pixel-faithful, not click-to-edit). For editable shapes add `--pptx-editable` (experimental, needs LibreOffice; layout may shift).
- Repo settings: *Settings → Actions → General → Workflow permissions → Read and write*.
