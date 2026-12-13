---
name: Fill Application
description: Fill out job application forms in the browser using the candidate's details and resume.
---

# Fill Application

Fill job application forms using the data below.
If any required field or question is not listed here, **ask the user** and update this skill with the new info.

## Candidate Info
- **First Name:** Marco
- **Last Name:** Di Francesco
- **Gender:** Male
- **Nationality:** Italy
- **Email:** marcodifran@gmail.com
- **Phone:** +41 779709103
- **Address:** Via Zurigo 6
- **Post Code:** 6900
- **City:** Lugano
- **Home Region / Canton:** Ticino
- **Country / Residence:** Switzerland
- **Preferred Office Location:** Zurich (first choice), otherwise German-speaking cities, otherwise other locations
- **Work Permit (Switzerland):** B permit (valid Swiss work permit, EU/EFTA national)
- **Notice Period:** 2 months
- **Salary Expectation:** 110,000 CHF (total compensation p.a.)
- **LinkedIn:** https://www.linkedin.com/in/MarcoDiFran
- **Website:** https://marcodifrancesco.com
- **GitHub:** https://github.com/MarcoDiFrancesco
- **Languages:** English (fluent), Italian (native), German (beginner)
- **Current Role:** Data Platform Engineer at Cornèr Banca (Apr 2025 – Present)
- **Education:** MSc Data Science (Aalto University / University of Twente, 2022–2024), BSc Computer Science (University of Trento, 2018–2022), CKAD (Sep 2026)
- **Resume PDF:** `latex/build/resume.pdf`
- **How did you hear about this position?:** Select randomly
- **Date of Birth:** Leave blank when optional, otherwise 1998-12-22
- **Privacy Policy / Terms & Conditions** Accept them
- **Keep information for other positions / Talent pool:** No

## Form Rules
- **Tailoring Check:** Before uploading the resume or filling the form, check `latex/header.tex` (`\bottomtext`) and `latex/cv/*` to verify whether `latex/build/resume.pdf` is already tailored to the target position/company. If not, prompt the user to update it first before proceeding.
- **Resume / CV:** Always upload/replace with `latex/build/resume.pdf`, even if an older resume is already attached.
- **Cover Letter:** Only upload `latex/build/coverletter.pdf` if it was generated for the target company.
- **Open-ended descriptions:** Write casually and naturally like a human (avoid robotic phrasing) and include a subtle, realistic typo.
- **Submit:** Submit directly once all required fields are filled; do not stop on the Review step to ask, and keep the confirmation page open after submitting (`keepOpen: true`, do not close the tab).

## Browser & Workday Notes
- **File Uploads (`browse`):** `tools.browse.upload` only accepts files inside `/tmp` owned by the user and not group/world-writable. Copy `latex/build/resume.pdf` into a `chmod 700` directory (e.g., `/tmp/marco-resume/resume.pdf`) with `chmod 600` on the file before uploading.
- **Workday Dates (`MM`/`YYYY`):** Overlay divs (`*-display`) cover the hidden spinbuttons. Click the `-display` element first, then `type` without a selector.
- **Workday Field of Study:** `"Data Science"` is not in Workday's standard list; select `"Computer and Information Science"`.
