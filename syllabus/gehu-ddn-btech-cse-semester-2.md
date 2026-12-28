# B.Tech CSE — Semester 2 Syllabus
## Graphic Era Hill University (GEHU), Dehradun

> 📚 **Unit names + topic-by-topic checklist:** see the companion file
> [`gehu-ddn-btech-cse-semester-2-topics-and-units.md`](gehu-ddn-btech-cse-semester-2-topics-and-units.md)
> — every unit of TCS201, TMA201, TCH201, TEC201, THU201 & TEV201 broken into
> separate topics, plus lab experiment lists.

> **Which university?** GEHU = **Graphic Era Hill University, Dehradun**
> (`gehu.ac.in`, B.Tech I-Year site: `btechgehu.in`, CSE dept site: `btechcsegehu.in`).
> This is **not** GEU = Graphic Era (Deemed to be University), Dehradun (`geu.ac.in` /
> `btechgeu.in`). The two universities share a similar first-year structure, but
> course codes/schemes differ — e.g. GEU's 2025 CSE (AI/ML) scheme uses
> TCS202/TCS203 in Semester II. Don't copy that list for GEHU.

> **Scope:** Semester II in B.Tech is a **common first-year semester for all
> branches** (CSE, Civil, ECE, EE, ME, …). The only CSE-department subjects are
> **TCS201 Programming for Problem Solving** and its lab **PCS251 Computer Lab-II**.
> CSE-branch subjects proper (Data Structures, OOP-C++, Logic Design, …) start
> in Semester III — GEHU's CSE department site accordingly lists syllabus PDFs
> from Semester III onwards, while Semester I/II syllabi are hosted by the
> B.Tech I-Year department.

> **Scheme verified:** GEHU Scheme of Teaching and Evaluation 2024
> (OBE/CBCS as per NEP 2020, effective 2024-25; batch 2024-2028), Semester II
> table, cross-checked against the B.Tech II-Semester timetable
> (w.e.f. 27-01-2025, batch 2024-2028) and the individual subject PDFs below.
> In that scheme Semester I is the Physics group and **Semester II is the
> Chemistry group** for the regular track.

---

## 1. Semester II subject list (Chemistry group, regular track)

Evaluation for every theory/lab subject: **CIE 25 + MSE 25 + ESE 50 = 100**,
unless noted. L-T-P = Lecture-Tutorial-Practical periods/week.

| # | Code | Subject | Type | Credits | L-T-P | Total |
|---|------|---------|------|--------:|-------|------:|
| 1 | THU201 | Advanced Professional Communication | AEC / HSMC | 2 | 2-0-0 | 100 |
| 2 | TCH101/201 | Engineering Chemistry | DSC / BSC | 3 | 3-0-0 | 100 |
| 3 | TMA201 | Engineering Mathematics-II | DSC / BSC | 3 | 2-1-0 | 100 |
| 4 | TCS201 | Programming for Problem Solving | DSC / ESC | 3 | 3-0-0 | 100 |
| 5 | TEC101/201 | Basic Electronics Engineering | DSC / ESC | 2 | 2-0-0 | 100 |
| 6 | PCH151/251 | Chemistry Lab | DSC / LC | 1 | 0-0-2 | 100 |
| 7 | PME153/253 | Engineering Graphics and Design Lab | SEC / LC | 2 | 0-0-4 | 100 |
| 8 | PCS251 | Computer Lab-II | DSC / LC | 2 | 0-0-4 | 100 |
| 9 | PEC151/251 | Basic Electronics Engineering Lab | DSC / LC | 1 | 0-0-2 | 100 |
| 10 | PCE151/251 | Basic Civil Engineering Lab | DSC / LC | 1 | 0-0-2 | 100 |
| 11 | GP201 | General Proficiency-I | AEC / HSMC | 1 | — | 100 (CIE only) |
|   | **Total (graded credits)** | | | **21** | **12-1-14 = 27 contact hrs** | **1100** |
| MNG | TEV101/201 | Environmental Science | MNG / MC | 2 (non-graded) | 2-0-0 | Qualified / Non-Qualified |

Exact codes as printed on your marksheet/timetable in Semester II are usually
the `…201 / …251` variants (e.g. TCH201, TEC201, PCH251, PEC251); the
`101/151` variants are the same course taken in Semester I by the other group.

### Physics-group variant (check your section)
Codes TCH/TEC/TPH/TEE are Sem-I/II paired courses. Sections labelled
**Physics Group** in Semester II (e.g. year-back/other-track sections in the
timetable) swap in: **TPH201 Engineering Physics** + **PPH251 Physics Lab** and
**TEE201 Basic Electrical Engineering** + **PEE251 Electrical Engineering Lab**
in place of the Chemistry/Electronics subjects. Confirm from your own section
timetable/ERP before buying books.

### Also seen in the Jan–Jun 2025 timetable (batch 2024-2028)
- **TOC201 Competitive Programming** — 2 hrs/week load in the timetable; it is
  not in the 2024 scheme credit table, so treat it as an extra/timetable
  subject for that batch and confirm its credit status for your batch.
- THU201 appears as *"Professional Communication"* in some timetable sections
  (its Semester-I name); the scheme name is **Advanced Professional Communication**.

---

## 2. Unit-wise syllabus

### TCS201 — Programming for Problem Solving ⭐ (CSE subject)
*Prerequisite: Basic mathematics and computer fundamentals.*
*Outcomes: apply strings/arrays, design with algorithms & flowcharts, use
pointers for memory management, process heterogeneous data with structures,
implement file handling in C, and solve basic problems in Python.*

- **Unit I — Arrays & Strings**
  - Arrays: single/multi-dimensional, initialisation, computing address of an
    element, row-major & column-major order, character strings/arrays,
    segmentation fault, bound checking.
  - Sorting: Bubble, Insertion, Selection sort.
  - Strings: declaration/initialisation via arrays & pointers, `<string.h>`
    functions, null-terminated strings, char arrays & pointers, comparing two
    strings, finding substring, tokenising with `strtok()`, `atoi()`.
- **Unit II — Pointers & Structures**
  - Pointers: basics, pointers & arrays, pointer arithmetic, passing pointers
    to functions, call by reference.
  - Dynamic memory: `malloc()`, `calloc()`, `realloc()`, `free()`, memory leak;
    dangling, void, null & wild pointers.
  - Structures: structures, array of structures, structure within structure,
    union, `typedef`, self-referential structure, pointer to structure.
- **Unit III — File Handling (C)**
  - Open/create, close, file modes; `getc()`, `putc()`, `fprintf()`, `fscanf()`,
    `fgets()`, `fputs()`; append vs write mode; binary files; counting lines;
    searching a text file; random access — `feof()`, `fseek()`, `ftell()`, `rewind()`.
- **Unit IV — Introduction to Python**
  - History, features, need, installation (Windows/Linux), first program,
    running scripts, variables, reserved words, indentation, quotations,
    comments, input/output.
  - Data types (numbers, strings, Boolean); operators — arithmetic, comparison,
    assignment, logical, bitwise.
- **Unit V — Python control flow, data structures & files**
  - `if / if-elif-else`, `for`, `while`, `break`, `continue`, `pass`, `range()`,
    nested loops.
  - List, Tuple, Dictionary.
  - File handling in Python: read, write, copy one file to another.

*Books (as listed): Prinz & Crawford, "C in a Nutshell"; Kanetkar, "Let Us C";
Kernighan & Ritchie, "The C Programming Language"; Schildt, "C: The Complete
Reference"; Balagurusamy, "Programming in ANSI C".*

### TMA201 — Engineering Mathematics-II
*Note: the standalone TMA201 syllabus PDF lists load 3-1-0 (4 credits, older
scheme); the 2024 scheme table lists 2-1-0 (3 credits). Content below is the
same in both; follow your ERP/scheme table for credits.*
*Outcomes: solve exact/linear/Bernoulli/Euler and 2nd-order ODEs; Laplace
transforms; Fourier series; PDEs (wave/heat); series solutions & special functions.*

- **Unit I — Differential Equations (9 hrs):** first-order ODEs (exact and
  reducible), nth-order linear ODEs with constant coefficients (CF & PI),
  Euler-homogeneous equation, variation of parameters and applications.
- **Unit II — Laplace Transform (9 hrs):** existence & properties, transforms of
  derivatives/integrals, inverse transform, periodic/unit-step/Dirac-delta
  functions, convolution theorem, solving linear & simultaneous ODEs.
- **Unit III — Fourier Series (9 hrs):** periodic functions, period-2π series,
  Euler's formula, arbitrary period, change of interval, even/odd functions,
  half-range sine & cosine series.
- **Unit IV — Partial Differential Equations (9 hrs):** linear PDEs with
  constant coefficients (2nd order), separation of variables, 1-D wave & heat
  equations, 2-D Laplace equation.
- **Unit V — Special Functions (9 hrs):** series solution of ODEs, Legendre's
  equation & polynomials, Bessel's equation & functions, recurrence relations,
  generating functions, Rodrigues' formula.

*Books: Gupta/Singh/Mukesh Kumar, "Engineering Mathematics for Semesters I
and II"; Kreyszig, "Advanced Engineering Mathematics"; Grewal, "Higher
Engineering Mathematics"; Jain & Iyengar, "Advanced Engineering Mathematics".*

### TCH101/201 — Engineering Chemistry
*Outcomes: molecular structure from bonding & spectroscopy; water purification;
polymer classification & applications; conventional vs non-conventional fuels;
electrochemistry — cells, corrosion, fuel cells. Total ≈ 42 hrs.*

- **Unit I — Molecules & bonding:** hydrogen bonding & applications; metallic
  bonding (band theory) applied to conductors/semiconductors/insulators;
  nanoscale materials — properties & applications; basic principles of
  spectroscopy for molecular structure.
- **Unit II — Water Technology (8 hrs):** hardness — causes, types,
  measurement; boiler troubles (sludges, scales, caustic embrittlement);
  softening by Lime-Soda, Zeolite, Reverse Osmosis, Ion-Exchange & Calgon
  processes; numericals on L-S/Zeolite processes & hardness; membrane concept
  for microplastics treatment.
- **Unit III — Polymers (8 hrs):** definition, degree of polymerisation,
  functionality; classification; addition vs condensation polymerisation &
  mechanism; thermoplastic/thermosetting plastics (PVC, Bakelite); fibres
  (Nylon, Dacron); conducting polymers; biodegradable polymers (PLA, PVA);
  liquid-crystalline polymers.
- **Unit IV — Fuels & Renewable Energy (8 hrs):** fuel definition/classification,
  good-fuel characteristics, calorific value & bomb calorimeter (numericals);
  natural gas, CNG, LPG; solar, wind, hydroelectric, geothermal; biofuels
  (biomass, biogas).
- **Unit V — Electrochemistry & Applications (10 hrs):** electrode potential
  & standard electrode potential, factors affecting it; Nernst equation &
  electrochemical series; Daniel cell, concentration cells; numericals on
  electrode potential/EMF; fuel cells — principles, classification, applications;
  corrosion — causes, chemical & electrochemical theories.

### TEC101/201 — Basic Electronics Engineering
*Prerequisite: basic physics & mathematics. Total 30 hrs (2 credits in 2024 scheme).*

- **Unit 1 — Number Systems & Boolean Algebra (10 hrs):** systems & conversion,
  logic gates, Boolean algebra, universal-gate implementations, SOP/POS &
  canonical forms, simplification — algebraic & Karnaugh map (2, 3 & 4-variable
  K-maps with don't-cares).
- **Unit 2 — Semiconductor Devices: PN Junction Diode & BJT (10 hrs):** energy
  bands; intrinsic/extrinsic semiconductors, mobility & conductivity, mass-action
  law, charge densities; PN junction — depletion region, V-I of diode & Zener
  diode; BJT construction (NPN/PNP), CB/CE/CC characteristics.
- **Unit 3 — AC→DC Conversion & Op-Amp Introduction (10 hrs):** half-wave,
  centre-tapped full-wave & bridge rectifiers; rectifier parameters with/without
  capacitor filter; op-amp basics — inverting, non-inverting, summing &
  difference amplifiers.

**PEC151/251 Lab experiments include:** measuring-instrument/component
familiarisation; resistive network on breadboard (multimeter); CRO amplitude/
frequency measurement; logic-gate truth tables (incl. NAND-only & NOR-only
design); PN-diode V-I & static/dynamic resistance; half/full-wave rectifiers
with/without filter; Zener V-I & voltage regulation; CB transistor
characteristics; inverting/non-inverting op-amp amplifiers; (+ innovative:
CC characteristics, op-amp IC design/verification).

### THU201 — Advanced Professional Communication
*Unit titles vary slightly between batch documents; the 2024-onwards
first-year syllabus lists:*
- **Unit 1 — Functional Grammar (10 hrs):** pronoun, adjective, verb, adverb,
  preposition, conjunction, modals; sentence correction — nouns, tenses,
  subject-verb agreement.
- **Unit 2 — Effective Communication (10 hrs):** principles, evolution,
  barriers; oral/written (formal, media, party), non-verbal communication —
  paralanguage, kinesics, proxemics.
- **Unit 3 — Corporate Communication (10 hrs):** memo, notice & report writing,
  agenda and minutes of meetings.

*The newer (2025-29) document organises the same course as Writing Skills
(précis, paragraph & CV/job-application/e-mail writing), Soft Skills-I
(interviews, extempore/JAM, group discussion, presentations) and Soft Skills-II
(listening & negotiation). Check which document your batch faculty follows.*

### Labs (brief)
- **PCS251 Computer Lab-II (2 cr, 4 hrs/wk):** practical counterpart of TCS201 —
  C programs on arrays, strings, pointers, structures and file handling, plus
  basic Python programs (control flow, list/tuple/dictionary, file I/O).
- **PCH151/251 Chemistry Lab, PCE151/251 Basic Civil Engg Lab,
  PME153/253 Engineering Graphics & Design Lab (AutoCAD/manual drawing):**
  follow the experiment lists in the lab manuals issued by the respective
  departments for your section.

---

## 3. Official sources

1. GEHU B.Tech (Civil) Scheme 2024, Semester I/II tables (common first-year
   scheme, effective 2024-25) —
   https://d.gehu.ac.in/uploads/doc/B.Tech-CE-Scheme-GEHU.pdf
2. GEHU CSE Department (curriculum & syllabus links, Sem III onwards) —
   http://btechcsegehu.in/
3. GEHU B.Tech I-Year — Syllabus of First Sem 2024 page —
   https://btechgehu.in/syllabus-of-first-sem-2024/
4. TCS201 Programming for Problem Solving syllabus (GEHU) —
   https://btechgehu.in/wp-content/uploads/2022/04/TCS-201-Syllabus-1.pdf
5. TMA201 Engineering Mathematics-II syllabus (GEHU) —
   https://btechgehu.in/wp-content/uploads/2022/08/Maths-II-syllabus.pdf
6. TEC101/201 + PEC151/251 syllabus (GEHU, 2024) —
   https://btechgehu.in/wp-content/uploads/2024/08/2024-TEE-Syllabus-TEC101-201_PEC151-251.pdf
7. B.Tech II Semester timetable, batch 2024-2028 (w.e.f. 27-01-2025) —
   https://btechgehu.in/wp-content/uploads/2022/09/TIme-Table-2024-25-second-sem.pdf
8. First-year syllabus document (2024 onwards) — chemistry/communication
   unit details — https://btechgeu.in/wp24/wp-content/uploads/2024/08/BTech_2024-2028.pdf
   *(note: btechgeu.in is the sister deemed university's site; used only where
   GEHU's own copy wasn't publicly linked)*

*Notion copy: https://app.notion.com/p/GEHU-DDN-B-Tech-CSE-Semester-2-Syllabus-4447b8e4106a819fb6f6e38898f1567c*

*Compiled from the sources above. If your batch/section is under a newer
scheme (2025-26 onwards), re-check the credit table on ERP — the subject list
for GEHU Semester II is expected to remain the same, but confirm codes
(especially TCS201 vs any renumbering) with your class coordinator.*
