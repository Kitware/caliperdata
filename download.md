---
layout: download
permalink: /download/
title: Download CALIPeR
description: Download instructions for the CALIPeR dataset.

# ==================================================
# DOWNLOAD INSTRUCTIONS
# Modeled on https://mevadata.org/resources/README-meva-kf1-data.html
# TODO: replace everything in [Placeholder: ...] and [BRACKETS], then
# remove "notice".
# ==================================================
download:
  subheadline: Data access
  headline: Download CALIPeR
  text: How to download each part of the CALIPeR dataset.
  notice: "This page is a placeholder. CALIPeR has not been released yet, and the items in brackets are still to be confirmed."

  access:
    headline: Access
    paragraphs:
      - >-
        [Placeholder: confirm where the data is hosted (for example, AWS Open Data), the bucket name and region, and whether downloads are open to everyone or need approval.]
      - >-
        The commands below use the [AWS Command Line Interface](https://aws.amazon.com/cli/). The `--no-sign-request` option downloads without an AWS account and only works if the bucket is public.

  # Each "id" is the link target for the matching Get Data button in index.md.
  parts:
    headline: Dataset parts
    items:
      - id: ground-part-1
        title: Ground Camera Data - Part 1
        size: "[Placeholder: package size]"
        contents: "[Placeholder: file types, number of clips or images, hours]"
        command: "aws s3 sync s3://[BUCKET-NAME]/[GROUND-PART-1-PATH] . --no-sign-request"

      - id: ground-part-2
        title: Ground Camera Data - Part 2
        size: "[Placeholder: package size]"
        contents: "[Placeholder: file types, number of clips or images, hours]"
        command: "aws s3 sync s3://[BUCKET-NAME]/[GROUND-PART-2-PATH] . --no-sign-request"

      - id: elevated-part-1
        title: Elevated Camera Data - Part 1
        size: "[Placeholder: package size]"
        contents: "[Placeholder: file types, number of clips or images, hours]"
        command: "aws s3 sync s3://[BUCKET-NAME]/[ELEVATED-PART-1-PATH] . --no-sign-request"

      - id: elevated-part-2
        title: Elevated Camera Data - Part 2
        size: "[Placeholder: package size]"
        contents: "[Placeholder: file types, number of clips or images, hours]"
        command: "aws s3 sync s3://[BUCKET-NAME]/[ELEVATED-PART-2-PATH] . --no-sign-request"

      - id: indoor-part-1
        title: Indoor Enrollment Data - Part 1
        size: "[Placeholder: package size]"
        contents: "[Placeholder: file types, number of clips or images, hours]"
        command: "aws s3 sync s3://[BUCKET-NAME]/[INDOOR-PART-1-PATH] . --no-sign-request"

      - id: indoor-part-2
        title: Indoor Enrollment Data - Part 2
        size: "[Placeholder: package size]"
        contents: "[Placeholder: file types, number of clips or images, hours]"
        command: "aws s3 sync s3://[BUCKET-NAME]/[INDOOR-PART-2-PATH] . --no-sign-request"

  sections:
    - headline: Directory structure and filenames
      paragraphs:
        - >-
          [Placeholder: folder layout and file naming convention, with one worked example.]

    - headline: Usage restrictions
      paragraphs:
        - >-
          [Placeholder: any limits on how the data may be used, including face, body and gait data.]

    - headline: License
      paragraphs:
        - >-
          [Placeholder: license name and link to the full terms.]

    - headline: Citation
      paragraphs:
        - >-
          If you use CALIPeR, please [cite the dataset paper](/#citation).

    - headline: Acknowledgement
      paragraphs:
        - >-
          See the [funding acknowledgement](/#funding).

    - headline: Dataset updates
      paragraphs:
        - >-
          [Placeholder: dated list of releases and corrections.]

    - headline: Contact
      paragraphs:
        - >-
          For questions about the data, use the [inquiry form](/#inquiries).
---
