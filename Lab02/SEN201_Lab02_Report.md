
# SEN 201 Lab 2: Software Processes, Assessment and Process Metrics

Name: Oluwasemilore Makinde

Matric Number: 2025/1/101952SW

GitHub: https://github.com/CreamyMilo3/SEN201

## 1. Objectives

- Select suitable software development process models for different project requirements.

- Assess software process maturity and propose an improvement roadmap.

- Calculate and interpret software process metrics.

## 2. Tools and Environment

- Laptop

- Microsoft Word

- Git

- GitHub

## 3. Exercise 1: Process Model Selection Matrix

| Project profile | Recommended model | Requirement stability | Risk and cadence | Justification |
| --- | --- | --- | --- | --- |
| Medical infusion control | Spiral | Fairly stable | Very high risk, validation each cycle | Spiral supports repeated risk assessment and validation, helping the team address safety requirements throughout development. |
| University portal | Agile (Scrum) | Changing | Moderate risk, 2–4 week cycles | Agile accommodates changing requirements through short iterations and regular feedback from students and staff. |
| AI-assisted grading prototype | Prototyping | Unclear | High uncertainty, early demonstrations | Early prototypes help stakeholders clarify grading requirements and evaluate the proposed approach before full development. |
| Government tax module | Waterfall | Fixed | Low to moderate risk, planned release | Waterfall supports sequential development, detailed documentation and planned delivery when requirements are well defined. |

## 4. Exercise 2: Process Maturity Assessment and Roadmap

### Initial Process Maturity Assessment

The organisation is at Level 1 (Initial) because development depends heavily on individual effort. Coding standards are undocumented, root causes are rarely analysed, and builds are frequently delivered late. These conditions indicate that development activities are not consistently planned, documented or managed.

### Three-Step Roadmap to Level 2 (Repeatable)

**Step 1 — Plan and Track**

Document requirements, estimate tasks, assign responsibilities and review progress weekly. Compare actual progress with the plan to identify and address delays early.

**Step 2 — Control Changes**

Use Git to track changes and maintain version history. Establish a consistent process for integrating changes and use release tags to identify approved versions. This supports repeatable builds.

**Step 3 — Assure Quality**

Document coding standards, review changes before merging and maintain a defect log. Analyse recurring defects to identify causes and prevent similar problems in future releases.

### Figure 1: Process Maturity Progression

![Process maturity progression](process_maturity.png)

These steps support the transition toward Level 2. The organisation should verify that teams apply the practices consistently before claiming the higher maturity level.

## 5. Exercise 3: Process Metrics

### A. Defect Removal Efficiency (DRE)

The project recorded 40 defects. The team found 28 before release, and users discovered 12 after release.

**Formula**

DRE = (Defects found before release / Total defects) × 100

**Calculation**

DRE = (28 / 40) × 100 = 70%

**Interpretation**

The team detected 70% of the recorded defects before release. The remaining 30% reached users. More effective testing and code reviews could help detect defects earlier.

### B. Rework Ratio

Initial coding effort was 160 person-hours, and correcting defects required 48 person-hours.

**Total effort**

Total effort = 160 + 48 = 208 person-hours

**Formula**

Rework ratio = (Rework effort / Total effort) × 100

**Calculation**

Rework ratio = (48 / 208) × 100 = 23.1%

**Interpretation**

Approximately 23.1% of total recorded effort was spent correcting defects. Earlier requirements clarification, reviews and testing could reduce avoidable rework.

## 6. Version Control and Repository Evidence

Repository: https://github.com/CreamyMilo3/SEN201

Submission files in Lab02/

- 2025-1-101952SW_Lab02_SEN201.docx

- SEN201_Lab02_Report.md

- process_maturity.png

Release title: SEN201 Lab 2

Release tag: lab-02

Release description: SEN201 Lab 2 report (Word and Markdown).

### Figure 2: GitHub Commit History

[Insert actual screenshot showing the commits that added the two reports.]

### Figure 3: GitHub Release Page

[Insert actual screenshot showing the release title, lab-02 tag and both attached files.]

## 7. Reflection on Engineering Trade-offs

Balancing Agile's rapid delivery with Spiral's emphasis on risk analysis requires careful planning. Agile supports changing requirements through short cycles and regular feedback. Spiral provides structured risk assessment, especially when software failures could have serious consequences.

Combining short iterations with risk assessment, code reviews and testing can improve quality while maintaining delivery speed. A DRE of 70% and a rework ratio of 23.1% indicate opportunities to detect defects earlier and reduce correction effort. Consistent planning and quality checks can support these improvements over time.
