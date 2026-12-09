<div align="center">

<img src="assets/University-Management-Ontology-cover-rounded.png" alt="University Management Ontology cover" width="100%" />

# University Management Ontology

**University knowledge model built twice: an OWL ontology queried with SPARQL, and a CLIPS rule base driven from a Java Swing GUI through CLIPSJNI.**

<p>
  <img src="https://img.shields.io/badge/OWL-005FAD?style=for-the-badge&logo=xml&logoColor=white" alt="OWL" />
  <img src="https://img.shields.io/badge/Prot%C3%A9g%C3%A9-A12F2F?style=for-the-badge" alt="Protégé" />
  <img src="https://img.shields.io/badge/CLIPS-8E44AD?style=for-the-badge" alt="CLIPS" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Java_Swing-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java Swing" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/university-ontology"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/University-Management-Ontology/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

A **knowledge model of a university**, built for the *Semantic Web* course at FCAI, Cairo University, and implemented twice:

1. as an **OWL ontology in Protégé**, queried with **SPARQL**, and
2. as a **CLIPS knowledge base** (COOL classes, instances, rules and message handlers), driven from a **Java Swing GUI** through **CLIPSJNI**.

Both answer the same five **competency questions** about TAs, students, courses, lecturers and faculties, and both return the same answers on the same data.

## ✨ Highlights

| Ontology metric | Count |
|---|:-:|
| Classes | **15** |
| Object properties | **6** (including the inverse pair `offers` / `offered_by`) |
| Data properties | **6** |
| Named individuals | **22** |
| Property assertions (object + data) | **56** (21 + 35) |

- **Classes**: University, Faculty, Department, Program, Course, Course_work, Exams, Thesis, academic_staff, Lecturer, TA, Student, Lecture_hall, Lab_room and Library.
- **Typed data properties**: `name`, `location`, `course_code` and `student_id` are strings and `grade` is a double. The allowed values of `department_code` (AI, CS, DS, IS, IT) are written as a union of `hasValue` restrictions.
- **Five SPARQL queries** in `protégé/Query.txt`, and the **same five questions as CLIPS rules** with prioritised firing (`salience` 9 → 0).
- **Swing GUI**: tick any combination of the five questions, type each parameter, and get one result window per question.

## 🧩 Ontology

<p align="center">
  <img src="prot%C3%A9g%C3%A9/SystemDesign.png" alt="Ontology graph exported from Protégé (OntoGraf)" width="90%" />
</p>

Every other class is a direct subclass of `University`, except `Course_work`, which is a subclass of `Course`. The object properties link the individuals like this:

```mermaid
flowchart LR
  TA -- belonging_to --> Department
  Student -- is_studying --> Course
  Course -- "offered_by / offers (inverse)" --> Faculty
  Lecturer -- lecturers_of_faculty --> Faculty
  Faculty -- faculties_of_university --> University
```

The knowledge base holds 2 universities, 3 faculties, 2 departments, 5 courses, 3 students, 3 lecturers and 4 TAs.

## 🔎 Competency Questions

| # | Question | SPARQL (`Query.txt`) | CLIPS trigger fact | Answer (both engines) |
|:-:|---|---|---|---|
| 1 | TAs of the **CS** department | `?TA uri:belonging_to ?Department` | `(dep CS)` | Ahmed Sayed, Samah, Aya, Khaled Ashraf |
| 2 | Courses that **Ahmed** is studying | `?student uri:is_studying ?course` | `(stu Ahmed)` | OOP, Algorithms |
| 3 | Courses offered by **Computer Science** | `?course uri:offered_by ?faculty` | `(Fac "Computer Science")` | OOP, Algorithms, c++ |
| 4 | Lecturers of **Computer Science** | `?lecturer uri:lecturers_of_faculty ?faculty` | `(FacL "Computer Science")` | Dr:Abir, Dr:Amin |
| 5 | Faculties of **Cairo University** | `?faculty uri:faculties_of_university ?university` | `(University "Cairo University")` | Computer Science, Engennering faculty |

The SPARQL answers come from running the five queries of `Query.txt` with rdflib, adding only the `xsd:` prefix declaration. The CLIPS answers come from the rules in `clips.clp`, run in CLIPS and through the GUI.

### SPARQL

```sparql
PREFIX uri: <http://www.semanticweb.org/midos/ontologies/2022/11/untitled-ontology-14#>

# Q1: all TAs belonging to the CS department
SELECT ?name ?TA ?Department
WHERE { ?TA uri:belonging_to ?Department .
        ?Department uri:department_code "CS"^^xsd:string .
        ?TA uri:name ?name . }
```

| name | TA | Department |
|---|---|---|
| Khaled Ashraf | TA1 | D1 |
| Ahmed Sayed | TA2 | D1 |
| Samah | TA3 | D1 |
| Aya | TA4 | D1 |


The same graph answers questions that span several entities. For example, here are each student's courses, with the course code and the faculty that offers it:

```sparql
SELECT ?student ?gpa ?course ?code ?faculty WHERE {
  ?s uri:name ?student ; uri:grade ?gpa ; uri:is_studying ?c .
  ?c uri:name ?course ; uri:course_code ?code ; uri:offered_by ?f .
  ?f uri:name ?faculty .
} ORDER BY DESC(?gpa) ?code
```

| student | gpa | course | code | faculty |
|---|:-:|---|:-:|---|
| Manar | 3.7 | OOP | CS123 | Computer Science |
| Manar | 3.7 | Math3 | CS521 | Engennering faculty |
| Khaled | 3.45 | c++ | CS113 | Computer Science |
| Khaled | 3.45 | DataBase | CS321 | Engennering faculty |
| Ahmed | 3.22 | Algorithms | CS112 | Computer Science |
| Ahmed | 3.22 | OOP | CS123 | Computer Science |

### Reasoning

The **HermiT** reasoner finds the ontology **consistent**. Because `offers` is declared the inverse of `offered_by`, it infers values that are never asserted: **Computer Science `offers` OOP, Algorithms, c++** and **Engennering faculty `offers` DataBase, Math3**.

## ⚙️ CLIPS Knowledge Base

`clips.clp` mirrors the ontology in CLIPS's object system (COOL):

- **15 classes** (`defclass`) with typed slots, for example `Student` has a multislot `courses` and a numeric `GPA`, and `Department.Name` is limited to `CS IT AI DS`.
- **22 instances** in `definstances` blocks: 2 universities, 3 faculties, 4 TAs, 2 departments, 3 students, 3 lecturers and 5 courses.
- **5 rules**, one per question. Each rule fires when its query fact is asserted, matches objects with `object` patterns, and sends a message to each match. The message handler prints the answer and appends it to `TEMP/GUI<n>.txt` for the GUI.

```clips
(defrule print-Lecturer-Faculty
  (declare (salience 3))
  ?y <- (FacL ?d)
  (object (name ?name) (FacultyNameL ?d) (is-a Lecturer))
=>
  (send ?name printLecturer))
```

```text
CLIPS> (load "clips.clp")
###############@@@@@@@*****~~~~~
TRUE
CLIPS> (reset)
CLIPS> (assert (stu Manar))
<Fact-1>
CLIPS> (assert (Fac "Engennering faculty"))
<Fact-2>
CLIPS> (assert (FacL "Computer Science"))
<Fact-3>
CLIPS> (assert (University "Cairo University"))
<Fact-4>
CLIPS> (run)
(OOP Math3)
(Math3)
(DataBase)
(Dr:Amin)
(Dr:Abir)
("Engennering faculty")
("Computer Science")
```

The answers come out in salience order: student (7), faculty courses (5), lecturers (3), faculties (0).

## 🖥️ GUI

`ClipsGui` (Swing, laid out with the IntelliJ GUI Designer) works like this:

1. Tick one or more of **Question 1–5**. Each tick opens a pop-up that asks for the parameter (department, student, faculty or university name).
2. **Run** clears the CLIPS environment through CLIPSJNI, loads `clips.clp`, calls `reset` and asserts one query fact per answered pop-up (`(dep CS)`, `(stu Ahmed)`, …).
3. After `run`, the GUI reads `TEMP/GUI1.txt` … `TEMP/GUI5.txt` and opens one result window per question.

| Question 1 pop-up | Question 5 pop-up | Results of all five questions |
|:-:|:-:|:-:|
| <img src="assets/1_.png" alt="Question 1: department name" width="270" /> | <img src="assets/5_.png" alt="Question 5: university name" width="270" /> | <img src="assets/output_.png" alt="Five result windows" width="300" /> |

More screenshots are in [`assets/`](assets/), and the project report (team, problem definition, system design and GUI) is in [`report/Project Report.pdf`](report/Project%20Report.pdf).

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Ontology** | OWL (RDF/XML), Protégé, SPARQL, HermiT reasoner |
| **Rule engine** | CLIPS 6.3 / 6.4 (COOL classes, definstances, rules with salience, message handlers) |
| **GUI** | Java Swing (IntelliJ GUI Designer), CLIPSJNI 0.5 (Java ↔ CLIPS bridge) |

## 📁 Project Structure

```text
University-Management-Ontology
├── protégé/
│   ├── 20190034_20190186_20190123_20190248.owl   # the ontology (RDF/XML)
│   ├── Query.txt                                  # the five SPARQL queries
│   └── SystemDesign.jpg                           # ontology graph
├── clips.clp                # CLIPS classes, instances, rules and message handlers
├── src/                     # Swing GUI: Main, ClipsGui, popup, popupOutput (+ .form files)
├── out/production/project/  # compiled GUI classes (IntelliJ, JDK 19)
├── CLIPSJNI/                # CLIPSJNI.jar + CLIPSJNI.dll (Windows)
├── TEMP/                    # GUI1.txt … GUI5.txt, written by the rules, read by the GUI
├── Gui img/                 # GUI screenshots
└── report/                  # project report (PDF / DOCX)
```

## 🚀 Getting Started

```bash
git clone https://github.com/KhaledAshrafH/University-Management-Ontology.git
cd University-Management-Ontology
```

### Ontology (Protégé)

1. Install [Protégé](https://protege.stanford.edu/) 5.x and open `protégé/20190034_20190186_20190123_20190248.owl`.
2. Paste a query from `protégé/Query.txt` into the **SPARQL Query** tab.
3. Start a reasoner (**Reasoner → HermiT**) to see the inferred `offers` values.

### CLIPS

Start CLIPS (6.3 or 6.4) in the repository root, because the rules append to files in `TEMP/`:

```clips
(load "clips.clp")
(reset)
(assert (dep CS))
(run)
```

### GUI (Windows)

The GUI uses IntelliJ GUI Designer forms, so build it with **IntelliJ IDEA**: open the folder as a project, add `CLIPSJNI/CLIPSJNI.jar` as a library, and run `Main` with `-Djava.library.path=CLIPSJNI` and the repository root as the working directory.

The compiled classes in `out/production/project` can also be started directly with Java 19 or newer:

```bat
java -cp "out\production\project;CLIPSJNI\CLIPSJNI.jar" -Djava.library.path=CLIPSJNI Main
```

`CLIPSJNI.dll` is a Windows x64 library. On Linux or macOS, use a CLIPSJNI native library built for your platform instead.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Ahmed Sayed Hassan | [@AhmedSayed117](https://github.com/AhmedSayed117) |
| Samah Moustafa Hussien | [@SamahMoustafa](https://github.com/SamahMoustafa) |
| Ayatullah Esam El-din | [@oshaesam1](https://github.com/oshaesam1) |

## 🙏 Acknowledgments

Built for the *Semantic Web* course at the Faculty of Computers and Artificial Intelligence, Cairo University. Thanks to **Prof. Abeer Elkorany** for her guidance throughout the course.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
