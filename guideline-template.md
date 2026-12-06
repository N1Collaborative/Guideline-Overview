---
# Copy this file into the _guidelines folder and rename it, e.g. _guidelines/antibody.md
# The file name becomes the page address: antibody.md -> /antibody/
title: New guideline name
tier: modality              # overarching | gene-disease | modality
order: 7                    # position within its level (lower = first)
status: development         # available | development
icon: ""                    # e.g. /assets/icons/antibody.svg
scope: ""                   # one-line description shown under the title
versions:
  - version: v1.0
    date: Spring 2028
    status: development     # available | development
    links:                  # shown once the version is available
      - label: Guideline
        detail: Zenodo
        url: https://...
      - label: Preprint
        detail: coming soon # leave out url to show it as not yet available
tools:                      # assessment tools (section hidden when empty)
  - label: Tool name
    detail: for v1.0
    url: https://...
materials:                  # assessment forms, supplementary files (hidden when empty)
  - label: Assessment form
    url: https://...
---
Optional longer introduction, written in Markdown. Leave empty to show none.
