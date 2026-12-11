# 7th Kibo Robot Programming Challenge (Kibo-RPC): Guidelines

A Markdown version of the official **7th Kibo-RPC Guidebook, Version 1.1 (October 5, 2026)**, published by the Japan Aerospace Exploration Agency (JAXA).
The original PDF is in [`docs/The 7th Kibo-RPC_Guidebook.pdf`](docs/The%207th%20Kibo-RPC_Guidebook.pdf). If anything here differs from it, the PDF wins.

| Version | Date | Changes |
|---|---|---|
| 1.0 | July 6, 2026 | First release |
| 1.1 | October 5, 2026 | Schedule (sections 2.1 and 3.3) |

## Contents

1. [Introduction](#1-introduction)
2. [Event information](#2-event-information)
3. [Entry application](#3-entry-application)
4. [Game explanation](#4-game-explanation)
5. [FAQ](#5-faq)
6. [Terms and conditions](#6-terms-and-conditions)

---

## 1. Introduction

### 1.1 Kibo-RPC

The Kibo Robot Programming Challenge is an educational program where students program free-flying robots (Astrobee and Int-Ball2), first in a simulator and, in the final, inside the Japanese Experiment Module **Kibo** on the International Space Station (ISS). Students work with space experts, learn programming and robotics, and build their STEM skills.

The program is hosted by **JAXA** in cooperation with **NASA**. *Kibo* is pronounced "key-bow" and means "hope" in Japanese.

### 1.2 Educational objectives

- Learn to bridge the gap between simulation and reality by running real robots on the ISS based on hypotheses tested in simulation.
- Write programs robust enough to handle uncertainties that are hard to simulate, such as external disturbances.
- Learn about repeated program revisions, attitude control for free-flying robots, and how missions run on the ISS.
- **7th edition focus:** relative positions and attitudes, so programs need more accurate positioning and orientation. Route design and team strategy matter more than before, because some scoring depends on Int-Ball2's route.

### 1.3 ISS robots

Students program **Int-Ball2** to move to designated locations inside Kibo.

| Robot | Description |
|---|---|
| **Int-Ball2** (JAXA) | Spherical free-flying camera drone, successor to Int-Ball. Built to take over routine video capture from the crew and give ground operators flexible views. |
| **Astrobee** (NASA) | Free-flying robot for inventory, documenting experiments and moving small cargo. **Not used in this competition**; it will only watch. |

---

## 2. Event information

### 2.1 Event schedule

*Dates are subject to change.*

| Phase | Dates | What happens |
|---|---|---|
| **Call for participation** | July 6 – October 14, 2026 | Applications open. A guidance session (briefing) is held during this period. |
| **Self-learning** | July – September 2026 | Study with the Int-Ball2 simulator and ROS tutorials (links below). |
| **Program development** | October 2026 – 2027 | Develop the preliminary-round program in the simulator. The rule book is released with the simulator. |
| **Preliminary round** (national qualifiers) | January 21 – February 17, 2027 | Run by the local organization in each country or region. Submit your program through the web simulator by the deadline. Winners advance to the ISS final. |
| **Program modification** (finalists only) | Early March – mid-April 2027 | Adapt the program to run on the real Int-Ball2. The ISS final simulator comes out in mid-March. |
| **ISS final round run** | Early May 2027 | Finalists' programs run on Int-Ball2 aboard the ISS. Each team can watch only its own run online; no scores or rankings are announced yet. |
| **Final round event** | June 2027 | Results and rankings of the on-orbit run are announced, judged on JAXA's scoring and rules. |

**Preliminary round notes**
- Because the number of ISS final slots is limited, national winners may be narrowed down further. The number of teams and the selection method depend on the astronaut's schedule and will be announced later.
- Judging uses JAXA's scoring elements and rules, plus each country's own evaluation criteria.
- Venues and schedules are announced by each country's or region's space agency or organization.

**Self-learning resources**
- Int-Ball2 simulator: <https://github.com/jaxa/Int-Ball2_simulator/tree/melodic>
- Int-Ball2 simulator (Docker): <https://github.com/jaxa/Int-Ball2_simulator_docker/tree/melodic>
- ROS tutorials: <https://wiki.ros.org/ROS/Tutorials>
- Programs are written in **C++ and Python**, with **ROS** as the main middleware.

**Required versions** (fixed by Int-Ball2's operating system, Ubuntu 18.04)

| Tool | Version |
|---|---|
| C++ compiler | g++ (Ubuntu/Linaro 7.5.0-3ubuntu1~18.04) 7.5.0 |
| Python | 2.7.17-1~18.04ubuntu1.8 (Python 2) |
| ROS | ROS Melodic |

### 2.2 Website and simulator release

The 7th Kibo-RPC website opened on July 6, 2026.

| Release | Date |
|---|---|
| Programming Manual | October 5, 2026 |
| Rule Book | October 5, 2026 |
| JAXA web-based simulation environment | October 15, 2026 |
| Simulator update for the ISS final | Mid-March 2027 |

Previous Kibo-RPC websites: [1st](https://humans-in-space.jaxa.jp/krpc/1st/index.html) · [2nd](https://humans-in-space.jaxa.jp/krpc/2nd/index.html) · [3rd](https://humans-in-space.jaxa.jp/krpc/3rd/index.html) · [4th](https://humans-in-space.jaxa.jp/krpc/4th/index.html) · [5th](https://humans-in-space.jaxa.jp/krpc/5th/) · [6th](https://humans-in-space.jaxa.jp/krpc/6th/)

---

## 3. Entry application

> Requirements such as nationality, team size and age limits can differ between participating countries and regions. Check with your country's or region's space agency.

### 3.1 Entry requirements

Students who live in a Kibo-ABC member country or region, or the US (to be confirmed), and who are enrolled in any school up to graduate school in a participating country or region (foreign students included) can enter.

**Special cases** (need approval from your country's or region's point of contact, the POC):
1. Non-students may compete if they are not professional programmers.
2. Students studying abroad may form a team representing their country where they study.

**Kibo-ABC member countries and regions:** Australia, Bangladesh, Cambodia, Indonesia, Japan, Malaysia, Nepal, New Zealand, the Philippines, Republic of Korea, Singapore, Taiwan, Thailand, United Arab Emirates, Vietnam. ([Kibo-ABC](https://humans-in-space.jaxa.jp/biz-lab/kuoa/kibo-abc/))

**Countries and regions in the 7th Kibo-RPC** (as of June 2026): Australia, Bangladesh, Cambodia, Indonesia, Japan, Malaysia, Nepal, the Philippines, Singapore, Taiwan, Thailand, the United States (to be confirmed), Vietnam. Other Kibo-ABC members are being arranged.

**UNOOSA international slot:** a new slot, made with the United Nations Office for Outer Space Affairs, for students from developing and transition economies that are UN member states and not in the list above. See the [UNOOSA website](https://www.unoosa.org/oosa/index.html) or <https://jaxa.krpc.jp/>.

**Team categories**

| Case | Nationality of participants | Location of school | How to enter |
|---|---|---|---|
| 1 | Participating country/region | Participating country/region | Preliminary round of the members' country/region or the school's |
| 2 | Participating country/region | Non-participating country/region | Preliminary round of the members' country/region |
| 3 | Non-participating country/region | Participating country/region | Preliminary round of the school's country/region |
| 4 | Non-participating, developing or transition economy | Non-participating, developing or transition economy | UNOOSA international slot |
| 5 | Non-participating, developing or transition economy | Non-participating, developed economy | UNOOSA international slot |
| 6 | Non-participating, developed economy | Non-participating, developing or transition economy | UNOOSA international slot |

- A team may enter only one preliminary round.
- Economy classes follow the UN *World Economic Situation and Prospects 2026*.

### 3.2 Team formation rules

**Team structure**
- **3 to 8 members** (guardians are not counted). Some countries set their own limits.
- At least one member must fit one of the cases above. If the team fits several, apply under the **lowest-numbered case** (for example, case 1 rather than case 3).
- A student can be on only one team.
- Members cannot change after the preliminary round once a team is selected.

**Team leader**

A student, guardian or teacher can lead the team. The leader:
- manages the team's programming progress,
- submits the application forms and the programs,
- communicates with the POC and the secretariat (check their messages).

**Other conditions**
- Preferred but not required: C++ and Python, and college-level physics and mathematics.
- When applying, read the Kibo-RPC Entry Agreement and tick the consent box on the application form.

### 3.3 Application

1. Open your country's or region's preliminary-round link on <https://jaxa.krpc.jp/> and submit the form. Have these ready (exact fields depend on the POC):
   - Team name (English)
   - Team leader: name (English), age, nationality, affiliation, address, phone, email
   - Team sub-leader (optional): backup email
   - Guardian and teacher details (high school and younger): name, phone, email
   - Team members: name, age, nationality, affiliation, past Kibo-RPC participation
   - How you learned about Kibo-RPC
   - Team introduction and why you want to join
   - Consent to the terms of participation
2. After acceptance you get an email with a login ID and password for JAXA's web simulator and the participants' page. Allow **3 business days**.

> **Application deadline: October 14, 2026, 23:59 JST**

### 3.4 Beginner Course

A side event for beginners, alongside the Regular Course.
- Programs run in the simulator, like the Regular Course preliminary round, but the game is easier: **fewer checkpoints and orientation is not scored**.
- Winners advance to a final and top teams get awards, but Beginner Course teams **do not fly on the ISS**.
- **Eligibility:** every member is junior high school age or younger at submission, and every member is a self-described programming beginner.
- Any team may also enter the Regular Course; the same program can be used but must be submitted to each course separately.
- Rules are in the rule book released October 5.

---

## 4. Game explanation

### 4.1 Scenario: "Crisis on the ISS. Track down the invisible anomaly"

*(fiction)* Kibo's monitoring logs show a very slight pressure drop. It could be an equipment error or an air leak. Before astronauts investigate, Int-Ball2 does a preliminary inspection. Likely leak spots (joints, hatch areas, ends of experiment racks) have **checkpoints with AR markers**. Leaks are invisible to the eye, so the cameras and sensors only diagnose correctly when Int-Ball2 is at the **exact position and orientation**. The more accurate the positioning, the better the diagnosis. After all checkpoints are surveyed, the data is combined to find the real leak or show it was a false alarm.

### 4.2 Game overview

Int-Ball2 starts at the **docking station**, flies to the checkpoints where leaks are suspected and **reads the AR marker** at each. The goal is to read the markers within the time limit and find the cause of the pressure drop. The mission ends when Int-Ball2 reaches the goal checkpoint or has passed through all checkpoints.

### 4.3 Game flow

1. Start from the docking station.
2. Process the position and orientation of the automatically generated checkpoints.
3. Plan an efficient route through the checkpoints.
4. At each checkpoint, record Int-Ball2's position and orientation when it reads the AR marker.
5. The mission is complete when every point is visited and the goal checkpoint is reached.
6. Report mission complete.

### 4.4 Evaluation criteria

Scored on **speed**, **orientation** and **AR marker recognition accuracy** at each checkpoint. In the preliminary round, the simulation runs in several patterns on the same route and the **average score** is final. Details are in the rule book.

### 4.5 Published later in the rule book (October 2026)

1. Starting position and orientation
2. Placement area of each checkpoint
3. How passing each checkpoint (waypoint) is judged
4. Goal point location

---

## 5. FAQ

| # | Question | Answer |
|---|---|---|
| 1 | How do we add a member or change registration details? | Allowed within the maximum team size. Email the POC with: team name, and the added or changed members' names, affiliations, nationalities, ages and past participation. |
| 2 | We registered but have no ID or password yet. | Allow about 3 business days. If it takes longer, email the POC. |
| 3 | When can we start developing? | The web simulator comes out in October. Until then, self-study (see section 2) and use materials from previous years' websites. |
| 4 | "University-level physics and math" is mentioned. Can elementary or middle school students join? | Yes. Some content needs university-level knowledge, but teams of only elementary school students have competed in past qualifiers. |
| 5 | How do we contact other teams? | Use the bulletin boards and other features in the simulator. |
| 7 | Can I use a Mac? | You may code on a Mac, but it is not the recommended environment and the secretariat cannot support it. |
| 8 | I can't build the local simulator. | Follow the Programming Manual (October). If it still fails, use the contact form with: your environment, the command you ran (which manual step), and the error output or logs. |
| 9 | Is the competition split by school level? | The Regular Course is open to all levels. The Beginner Course is for junior high and younger beginners (section 3.4). Some countries may not offer it. |
| 10 | I'll graduate during the program. Can I still take part? | You lose eligibility when you graduate. The team can continue if graduating members leave and the team still meets the minimum size. Tell your POC, with the team name. |

*(The guidebook's numbering skips 6.)* More answers: <https://jaxa.krpc.jp/faq>

---

## 6. Terms and conditions

Applicants must agree to all of these. Applicants in the EU must also agree to the GDPR consent below.

**Privacy policy**
- Personal information is used only to run Kibo-RPC, and possibly for JAXA event publicity and career-path surveys.
- Videos and photos taken at the tournament will be made public.

**Applicant responsibility and JAXA exemption**
- JAXA is not liable for problems during participation; applicants are responsible for solving them.
- Applicants guarantee that application information and program code do not violate legal rights or obligations (such as intellectual property or export control) and take full responsibility for any such problem.
- Violations can cancel registration, even after registration is complete.

**Notes**
- Applicants under age must have parental consent.
- Use the Kibo-RPC simulator only for Kibo-RPC. Simulator login details are for applicants only; **do not share them**.
- JAXA may use program code and results for publicity and education.

**EU GDPR consent (summary)**

JAXA collects personal data to send competition information, prize certificates and gifts, and to share with POCs in other countries for running the event. The data is transferred to Japan and to the POCs and teams of participating countries. Under the GDPR you can withdraw consent, access, correct, erase or port your data, object to its processing, and set instructions for your data after death. Contact: `Z-KRPC7@ml.jaxa.jp`.

---

*Source: The 7th Kibo Robot Programming Challenge Guidebook, Version 1.1, JAXA, October 5, 2026. Official site: <https://jaxa.krpc.jp/>.*
