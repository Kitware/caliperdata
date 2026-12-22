---
layout: home

# ==================================================
# HERO AREA
# Button styles: btn-primary or btn-outline
# ==================================================
hero:
  # Replace image paths with the final hero image in assets/images.
  # background_image is faded into background
  # feature_image is on the right side in the foreground.
  background_image: ""
  feature_image: "/assets/images/Banner_Image.png"
  subheadline: Open Benchmark. Long Range Person Recognition
  headline: >-
    CALIPeR: Co-Temporal Atmospheric Long-range Imagery for Person Re-identification
  text: >-
    Explore person recognition across distance, viewpoint, clothing, and time. The dataset features over 1,100 hours of multi-view, co-temporal field recordings alongside controlled indoor biometric captures—covering face, body, and gait—collected under a structured enrollment protocol.
  buttons:
    - label: Browse releases
      url: "#releases"
      style: btn-secondary
    - label: Read the overview
      url: "#overview"
      style: btn-outline

# ==================================================
# OVERVIEW
# Button styles: btn-primary or btn-outline
# ==================================================
overview:
  subheadline: Overview
  headline: Built to study person recognition across distance, viewpoint and changing environmental/physical conditions.
  paragraphs:
    - >-
      CALIPeR combines two collects, captured a year apart, containing outdoor video from ground and elevated cameras with controlled face and whole-body images, gait videos, and depth scans. Its near-simultaneous views capture the same person and activity from multiple distances and angles, upto ground-camera ranges reaching 1,000 m.
  cta_section:
    paragraphs:
      - >-
        <strong>The paper</strong> describes the dataset and evaluation protocols, reports baseline results, and explores ground-camera calibration and the use of simulated imagery for recognition research.
    buttons:
      - label: Read the paper
        url: "https://openaccess.thecvf.com/content/WACV2027/html/Ravichandran_CALIPeR_Co-Temporal_Atmospheric_Long-range_Imagery_for_Person_Re-identification_WACV_2027_paper.html"
        enabled: true
        target: _blank
        style: primary

  stats:
    - value: ">1,100"
      label: Raw video hours
    - value: "~53M"
      label: Annotated frames@30fps
    - value: "411"
      label: Unique subjects with clothing changes
    - value: "9"
      label: Co-Temporal, cross-range Ground and Aerial view Outdoor camera sources
    - value: "5-station"
      label: Biometric indoor enrollment
    - value: "1-year apart"
      label: Longitudinal collects at the same location across varying physical/weather conditions

# ==================================================
# THE DIFFERENCE
# ==================================================
difference:
  subheadline: What makes it different?
  headline: Largest Open Long-Range Person Recognition dataset
  items:
    - title: Observations out to one kilometer
      text: Ground cameras record people at multiple standoff distances up to 1,000 m, providing real observations of the image degradation encountered in long-range recognition.
    - title: Multiple viewpoints of the same activity
      text: Ground and elevated cameras provide near-simultaneous views of a participant's activity within a collection site, including elevated observations at depression angles up to 43°.
    - title: Enrollment beyond a single photograph
      text: Controlled indoor enrollment includes face photographs, whole-body imagery, gait video, and depth scans alongside each participant's field observations.
    - title: Clothing changes and a year between captures
      text: Both collections were designed to capture participants in two outfits, with 39 people returning for field recordings one year later.
    - title: Sensor profiles for controlled simulation
      text: Camera profiles combine sensor specifications with modeling parameters for camera jitter, radial lens distortion, optical aberrations, and detector noise. These settings support controlled studies of imaging degradation and can be used to configure physics-based simulators like <a href="https://github.com/Kitware/pybsm" target="_blank">pybsm</a>.

# ==================================================
# RELEASES
# Set "enabled: false" on a card's button to switch its Get Data link off.
# ==================================================
releases:
  subheadline: Data and Code Releases
  headline: The Dataset
  paragraphs:
    - >-
      <strong>CALIPeR is planned for release in six parts:</strong> ground camera data, elevated camera data, and indoor enrollment data, each split into part 1 for collect-1 and part 2 for collect-2. Each part will have its own release information, including download links, version, package size, contents, and usage terms. Release dates and detailed package coverage are pending.
  data:
    - title: Ground Camera Data - Part 1
      text: >-
        Ground-camera data from collect-1 provide observations of participants at multiple distances for studying long-range recognition.
      image:
        src: "/assets/images/ground_range-collect_1.png"
        alt: Image needed
      # metadata:
      #   - icon: ri-time-line
      #     text: "To be released"
      button:
        text: Get Data
        url: "/download/#ground-part-1"
        enabled: true
        target: "_blank"

    - title: Ground Camera Data - Part 2
      text: >-
        Ground-camera data from collect-2 provide observations of participants at multiple distances for studying long-range recognition.
      image:
        src: "/assets/images/ground_range-collect_2.png"
        alt: Image needed
      # metadata:
      #   - icon: ri-time-line
      #     text: "To be released"
      button:
        text: Get Data
        url: "/download/#ground-part-2"
        enabled: true
        target: "_blank"

    - title: Elevated Camera Data - Part 1
      text: >-
        Elevated-camera data from collect-1 provide observations of participants from downward-looking viewpoints for studying recognition across viewing angles.
      image:
        src: "/assets/images/elevated-collect1.png"
        alt: Image needed
      # metadata:
      #   - icon: ri-time-line
      #     text: "To be released"
      button:
        text: Get Data
        url: "/download/#elevated-part-1"
        enabled: true
        target: "_blank"

    - title: Elevated Camera Data - Part 2
      text: >-
        Elevated-camera data from collect-2 provide observations of participants from downward-looking viewpoints for studying recognition across viewing angles.
      image:
        src: "/assets/images/elevated-collect2.png"
        alt: Image needed
      # metadata:
      #   - icon: ri-time-line
      #     text: "To be released"
      button:
        text: Get Data
        url: "/download/#elevated-part-2"
        enabled: true
        target: "_blank"

    - title: Indoor Enrollment Data - Part 1
      text: >-
        Indoor enrollment data from collect-1 provide face, whole-body, gait, and depth observations of participants under controlled conditions.
      image:
        src: "/assets/images/indoor_enrollment-collect_1.png"
        alt: Image needed
      # metadata:
      #   - icon: ri-time-line
      #     text: "To be released"
      button:
        text: Get Data
        url: "/download/#indoor-part-1"
        enabled: true
        target: "_blank"

    - title: Indoor Enrollment Data - Part 2
      text: >-
        Indoor enrollment data from collect-2 provide face, whole-body, gait, and depth observations of participants under controlled conditions.
      image:
        src: "/assets/images/indoor_enrollment-collect_2.png"
        alt: Image needed
      # metadata:
      #   - icon: ri-time-line
      #     text: "To be released"
      button:
        text: Get Data
        url: "/download/#indoor-part-2"
        enabled: true
        target: "_blank"
  code:
    title: Paper Benchmark Code
    text: >-
      A companion GitHub repository is planned for the paper's benchmarking code. This repo includes evaluation protocols, split manifests, baseline configurations, and documentation for the ReID and synthetic imagery experiments. Camera profiles and simulation settings support studies of atmospheric, sensor, and optical degradation.
    # metadata:
    #   - icon: ri-time-line
    #     text: "Repository Status: To be released"
    button:
      text: View on GitHub
      icon: ri-github-line
      url: "https://github.com/Kitware/CALIPeR-Experiments"
      target: "_blank"

# ==================================================
# EXPLORE MORE FROM KITWARE
# The logo and homepage link come from "organization" in _data/site.yml.
# ==================================================
explore:
  subheadline: Explore further
  headline: More from Kitware
  items:
    - title: Natural Robustness Toolkit (NRTK)
      text: >-
        Explore perturbations for training and test-time data augmentation, and for benchmarking model robustness, with Kitware's open source toolkit.
      button:
        label: Visit NRTK
        url: "https://nrtk.readthedocs.io/en/stable/"
    - title: Kitware expertise
      text: >-
        See Kitware's work across artificial intelligence, computer vision, scientific visualization and simulation, healthcare, and software and data solutions.
      button:
        label: All Areas of Expertise
        url: "https://www.kitware.com/expertise/"

# ==================================================
# FUNDING ACKNOWLEDGEMENT
# TODO: replace the placeholder paragraph with the approved statement.
# ==================================================
funding:
  subheadline: Funding
  headline: Acknowledgement
  paragraphs:
    - >-
      [Placeholder: funding acknowledgement statement to be added.]

# ==================================================
# INQUIRY FORM
# ==================================================
inquiries:
  subheadline: Inquiries
  headline: Looking for additional information?
  text: >-
    Use this form if you have questions, need additional information, or would like to request a split that is not currently available.
  benefits:
    - Ask questions about the data or documentation
    - Request additional or specialized dataset splits
  form:
    # Get "action" by inspecting your google form, searching for "action"
    # and then copy/pasting the URL (should end in "formResponse").

    action: "https://docs.google.com/forms/u/0/d/e/1FAIpQLSd-3hHZ1n9i-nU3nQsyyqZOfGCVrmtgNk--F-rFqEFj9szcow/formResponse"

    submit_label: Submit inquiry
    submitting_label: Submitting…
    error_message: We could not send your request. Check your connection and try again.

    success:
      eyebrow: Request received
      headline: Thanks for your submission
      text: We have received your request and will be in touch.

    fields:
      # Get "name" field by inspecting your Google form, searching for "entry."
      # (include the period for faster searching) and copy/pasting the number.

      - type: text
        name: entry.1464040265
        label: Full name
        autocomplete: name
        required: true
        width: half

      - type: email
        name: entry.1665415076
        label: Work email
        autocomplete: email
        required: true
        width: half

      - type: text
        name: entry.303163178
        label: Organization
        autocomplete: organization
        required: false
        width: full

      - type: textarea
        name: entry.391722536
        label: Inquiry
        required: true
        width: full

# ==================================================
# CITATION
# ==================================================
citation:
  subheadline: Citing this dataset
  headline: Reference the dataset paper
  text: If you use CALIPeR, please cite the paper below.
  bibtex: |
    @InProceedings{Ravichandran_2027_WACV,
        author    = {Ravichandran, Bharadwaj and Hashemi, Connor and Collins, Roderic and Yellin, Florence and Anderson, Connor and RichardWebster, Brandon and Hoogs, Anthony and Fieldhouse, Keith and Hu, Brian and McCloskey, Scott},
        title     = {CALIPeR: Co-Temporal Atmospheric Long-range Imagery for Person Re-identification},
        booktitle = {Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
        month     = {January},
        year      = {2027},
        pages     = {3423-3433}
    }

# ==================================================
# CONTACT CALL TO ACTION
# Displayed inside the citation section, below the BibTeX.
# ==================================================
contact:
  headline: Questions, corrections, or collaboration?
  text: Our team can help with access and research partnerships.
  button:
    label: Contact the team
    url: "https://www.kitware.com/contact/"
    target: _blank

---
