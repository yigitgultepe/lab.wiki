# Project Plan

**Project:** AI Assisted Multi Camera Football Analysis and Social Platform (working name: SAHA)  
**Course:** CENG 407 / 408, Computer Engineering, Çankaya University  
**Project pattern:** C. Data Science / AI / ML  
**Plan period:** September 2026 – June 2027 (CENG 407 in Fall 2026, CENG 408 in Spring 2027)  
**Last updated:** 13 December 2026

## 1. Project summary

SAHA is a mobile social platform for amateur small-sided football (5v5, 6v6, 7v7 and 8v8). Players organise matches, check in at the pitch with a QR code, and a fixed panoramic camera records the match. A computer-vision pipeline (detection, tracking, team assignment, pitch mapping, goal events) produces player statistics, heat maps and highlight clips, which go to the player’s profile and a social feed. The main evaluation is on the vision pipeline; the app and backend make the results usable by players.

## 2. Team and roles

**Team:** Ziya Can Oğuz, Ahmet Selim Bal, Çağla Yağmur Yaylacı, Ahmet Sirac Toptaş and Yiğit Gültepe.

Roles are not tied to particular people. Everyone works on both the vision side and the app side, and tasks are shared out as the project moves. The codes below are work streams, used to group the tasks in this plan.

| Work stream | Responsibility |
|---|---|
| **CV-1** | Detection, tracking and team assignment |
| **CV-2** | Pitch geometry, ball and goal events, optional extra cameras |
| **CV-3** | Data, annotation, statistics, clips and evaluation |
| **APP-1** | Backend, processing integration, deployment |
| **APP-2** | Mobile app, web panels, UX |

At each weekly meeting every open task gets one lead and, if needed, a helper. The lead is noted on the task board and can change from week to week, so no task depends on a single person.

## 3. Work packages

| WP | Title | Start | End | Work streams | Main deliverables |
|---|---|---|---|---|---|
| WP1 | Project management and documentation | 21 Sep 2026 | 04 Jun 2027 | All | Reports, wiki, final report, demos |
| WP2 | Requirements, architecture and design | 15 Aug 2026 | 27 Nov 2026 | APP-1, APP-2 | Feature list v6, schema, API and track-table contracts, UI design |
| WP3 | Data collection and annotation | 01 Sep 2026 | 30 Apr 2027 | CV-3 | Installed camera, recorded and annotated matches, dataset documentation |
| WP4 | Computer-vision pipeline | 12 Oct 2026 | 14 May 2027 | CV-1, CV-2, CV-3 | Detector, tracker, team assignment, homography, statistics, goal events, clips, metrics |
| WP5 | Backend and processing integration | 12 Oct 2026 | 07 May 2027 | APP-1 | API, booking and check-in logic, processing integration, KVKK jobs, deployment |
| WP6 | Mobile app and web panels | 19 Oct 2026 | 21 May 2027 | APP-2 | Mobile app, pitch-owner web panel, guest check-in page |
| WP7 | Integration, testing and evaluation | 14 Dec 2026 | 28 May 2027 | All | End-to-end system, test report, pilot, final demo |

## 4. Milestones and deadlines

| Date | Milestone |
|---|---|
| 15 Nov 2026 | Literature and Related Work report |
| 29 Nov 2026 | Dataset Description and Preprocessing report |
| 13 Dec 2026 | Methodology, Project Plan, Proposal Form v3 |
| 25 Dec 2026 | CENG 407 Final Report and Appendix |
| 28 Dec 2026 | Presentation: Baseline Results Demo |
| 30 Apr 2027 | MVP feature complete |
| 04 Jun 2027 | CENG 408 final report and demo (date to be confirmed) |

The CENG 408 dates (spring) are planned dates and will be updated when the department publishes the final schedule.

## 5. Gantt chart

Grey bars are done, light-blue bars are in progress, purple bars are planned, diamonds are deadlines. Work streams are in brackets.

```mermaid
gantt
    title SAHA - Project Plan (CENG 407-408)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    tickInterval 1month
    section Deadlines
    Literature and Related Work report :milestone, m1, 2026-11-15, 0d
    Dataset Description and Preprocessing report :milestone, m2, 2026-11-29, 0d
    Methodology, Project Plan, Proposal Form v3 :milestone, m3, 2026-12-13, 0d
    CENG 407 Final Report and Appendix :milestone, m4, 2026-12-25, 0d
    Presentation - Baseline Results Demo :milestone, m5, 2026-12-28, 0d
    MVP feature complete :milestone, m6, 2027-04-30, 0d
    CENG 408 final report and demo (date to be confirmed) :milestone, m7, 2027-06-04, 0d
    section WP1 Project management and documentation
    1.1 Project setup and first proposal (All) :done, t1_1, 2026-09-21, 2026-10-09
    1.2 Reports - literature, dataset, methodology, plan (All) :active, t1_2, 2026-11-02, 2026-12-13
    1.3 CENG 407 final report and Appendix (All) :t1_3, 2026-12-14, 2026-12-25
    1.4 Baseline results demo (All) :t1_4, 2026-12-21, 2026-12-28
    1.5 CENG 408 progress notes and wiki upkeep (All) :t1_5, 2027-02-15, 2027-05-14
    1.6 CENG 408 final report, Appendix and demo (All) :t1_6, 2027-05-17, 2027-06-04
    section WP2 Requirements, architecture and design
    2.1 Research and feature list (v1 to v6) (All) :done, t2_1, 2026-08-15, 2026-10-20
    2.2 Architecture, database schema, API and track-table contracts (APP-1, CV-3) :done, t2_2, 2026-10-05, 2026-11-06
    2.3 UI/UX design (Figma) (APP-2) :done, t2_3, 2026-10-19, 2026-11-27
    section WP3 Data collection and annotation
    3.1 Camera selection and purchase (CV-2, CV-3) :done, t3_1, 2026-11-02, 2026-11-20
    3.2 Venue permission and camera installation (test pitch) (CV-3, CV-2) :active, t3_2, 2026-11-30, 2026-12-18
    3.3 Test recordings and calibration footage (CV-3, CV-2) :active, t3_3, 2026-12-10, 2026-12-24
    3.4 Match recordings with player consent (two or more pitches) (CV-3, All) :t3_4, 2027-02-15, 2027-04-23
    3.5 Annotation of preliminary data (CV-3, CV-1, CV-2) :done, t3_5, 2026-09-01, 2026-10-09
    3.6 Annotation of new-camera recordings with CVAT (CV-3, CV-1, CV-2) :t3_6, 2026-12-14, 2027-04-30
    section WP4 Computer-vision pipeline
    4.1 Player detection - YOLO11/YOLO26 comparison, tiling, fine-tuning (CV-1) :active, t4_1, 2026-10-12, 2027-03-12
    4.2 Multi-object tracking (ByteTrack) and tuning (CV-1) :active, t4_2, 2026-11-02, 2027-01-22
    4.3 Team assignment (CIELAB, reference colours, goalkeeper) (CV-1) :active, t4_3, 2026-11-23, 2027-02-05
    4.4 Pitch calibration and homography (panorama) (CV-2) :active, t4_4, 2026-10-26, 2027-01-29
    4.5 Statistics and heat maps (CV-3) :t4_5, 2027-01-18, 2027-03-05
    4.6 Ball detection and goal events (CV-2, CV-3) :t4_6, 2027-02-01, 2027-04-09
    4.7 Clip generation (FFmpeg, player highlight) (CV-3) :t4_7, 2027-03-01, 2027-04-16
    4.8 Identity support (check-in photo, track linking) (CV-1, CV-2) :t4_8, 2027-03-01, 2027-04-16
    4.9 Optional corner cameras (synchronisation, cross-camera link) (CV-2) :t4_9, 2027-04-05, 2027-05-07
    4.10 Baseline evaluation (CV-3, CV-1, CV-2) :t4_10, 2026-12-14, 2026-12-24
    4.11 Final evaluation and error analysis (CV-3, CV-1, CV-2) :t4_11, 2027-04-12, 2027-05-14
    section WP5 Backend and processing integration
    5.1 Backend skeleton, Docker, authentication (APP-1) :done, t5_1, 2026-10-12, 2026-11-20
    5.2 Move to requirements v6 - teams, matches, listings (APP-1) :done, t5_2, 2026-10-22, 2026-11-15
    5.3 Venues, pitches and booking requests (APP-1) :active, t5_3, 2026-10-26, 2027-02-26
    5.4 Check-in, recording sessions, video upload, processing jobs (APP-1) :t5_4, 2027-02-08, 2027-03-19
    5.5 ML result import, statistics, clip and identity APIs (APP-1, CV-3) :active, t5_5, 2026-11-02, 2027-04-09
    5.6 Social APIs and notifications (APP-1) :active, t5_6, 2026-11-09, 2027-04-09
    5.7 KVKK - consent, retention and deletion jobs (APP-1) :active, t5_7, 2026-11-09, 2027-04-23
    5.8 Deployment (VM, object storage, signed URLs) (APP-1) :t5_8, 2027-04-05, 2027-05-07
    section WP6 Mobile app and web panels
    6.1 Mobile skeleton - login, profile, match and listing screens (APP-2) :done, t6_1, 2026-10-19, 2026-11-15
    6.2 Teams, captain and join-request screens (APP-2) :done, t6_2, 2026-10-26, 2026-11-15
    6.3 Booking request screens and pitch-owner web panel (APP-2, APP-1) :active, t6_3, 2026-11-02, 2027-03-19
    6.4 QR check-in and guest web check-in (APP-2) :t6_4, 2027-02-22, 2027-03-31
    6.5 “That is me”, statistics, heat map and clip screens (APP-2) :t6_5, 2027-03-08, 2027-04-23
    6.6 Feed, follow, like, discover, notification screens (APP-2) :t6_6, 2027-03-01, 2027-04-30
    6.7 Polish and usability test (SUS) (APP-2, All) :t6_7, 2027-04-26, 2027-05-21
    section WP7 Integration, testing and evaluation
    7.1 Vertical slice - video → tracks → backend → heat map in app (All) :t7_1, 2026-12-14, 2026-12-27
    7.2 Full end-to-end integration (All) :t7_2, 2027-03-22, 2027-04-30
    7.3 System testing and bug fixing (All) :t7_3, 2027-04-26, 2027-05-21
    7.4 Pilot match day with real users (All) :t7_4, 2027-05-03, 2027-05-14
    7.5 Feature freeze and final demo preparation (All) :t7_5, 2027-05-17, 2027-05-28
```

If the chart is not shown in your viewer, use the task tables in sections 3 and 6: they contain the same dates.

## 6. Task list with dates and work streams

### WP1 Project management and documentation

| ID | Task | Start | End | Work stream(s) | Deliverable | Status |
|---|---|---|---|---|---|---|
| 1.1 | Project setup and first proposal | 21 Sep 2026 | 09 Oct 2026 | All | Proposal form (first version), team rules, repository | Done |
| 1.2 | Reports: literature, dataset, methodology, plan | 02 Nov 2026 | 13 Dec 2026 | All | Literature report, dataset report, methodology report, this plan, Proposal Form v3 | In progress |
| 1.3 | CENG 407 final report and Appendix | 14 Dec 2026 | 25 Dec 2026 | All | Final report (407), wiki page Appendix | Planned |
| 1.4 | Baseline results demo | 21 Dec 2026 | 28 Dec 2026 | All | Presentation and demo with first measured results | Planned |
| 1.5 | CENG 408 progress notes and wiki upkeep | 15 Feb 2027 | 14 May 2027 | All | Monthly progress notes, updated wiki | Planned |
| 1.6 | CENG 408 final report, Appendix and demo | 17 May 2027 | 04 Jun 2027 | All | Final report (408), updated Appendix, final demo | Planned |

### WP2 Requirements, architecture and design

| ID | Task | Start | End | Work stream(s) | Deliverable | Status |
|---|---|---|---|---|---|---|
| 2.1 | Research and feature list (v1 to v6) | 15 Aug 2026 | 20 Oct 2026 | All | Research report, feature list v6 (MVP scope) | Done |
| 2.2 | Architecture, database schema, API and track-table contracts | 05 Oct 2026 | 06 Nov 2026 | APP-1, CV-3 | Schema, OpenAPI draft, tracks.json format | Done |
| 2.3 | UI/UX design (Figma) | 19 Oct 2026 | 27 Nov 2026 | APP-2 | Screen designs for the MVP flows | Done |

### WP3 Data collection and annotation

| ID | Task | Start | End | Work stream(s) | Deliverable | Status |
|---|---|---|---|---|---|---|
| 3.1 | Camera selection and purchase | 02 Nov 2026 | 20 Nov 2026 | CV-2, CV-3 | Camera decision note, purchased camera | Done |
| 3.2 | Venue permission and camera installation (test pitch) | 30 Nov 2026 | 18 Dec 2026 | CV-3, CV-2 | Installed camera, working recording | In progress |
| 3.3 | Test recordings and calibration footage | 10 Dec 2026 | 24 Dec 2026 | CV-3, CV-2 | Test videos, pitch calibration frames | In progress |
| 3.4 | Match recordings with player consent (two or more pitches) | 15 Feb 2027 | 23 Apr 2027 | CV-3, All | Recorded matches, consent records | Planned |
| 3.5 | Annotation of preliminary data (existing corner cameras) | 01 Sep 2026 | 09 Oct 2026 | CV-3, CV-1, CV-2 | Labelled frames | Done |
| 3.6 | Annotation of new-camera recordings with CVAT (rolling) | 14 Dec 2026 | 30 Apr 2027 | CV-3, CV-1, CV-2 | Labelled frames, goal log, team labels | Planned |

### WP4 Computer-vision pipeline

| ID | Task | Start | End | Work stream(s) | Deliverable | Status |
|---|---|---|---|---|---|---|
| 4.1 | Player detection: YOLO11/YOLO26 comparison, tiling, fine-tuning | 12 Oct 2026 | 12 Mar 2027 | CV-1 | Detector and detection metrics | In progress |
| 4.2 | Multi-object tracking (ByteTrack) and tuning | 02 Nov 2026 | 22 Jan 2027 | CV-1 | Tracker, track table, ID fragmentation result | In progress |
| 4.3 | Team assignment (CIELAB, reference colours, goalkeeper) | 23 Nov 2026 | 05 Feb 2027 | CV-1 | Team labels per track, accuracy result | In progress |
| 4.4 | Pitch calibration and homography (panorama) | 26 Oct 2026 | 29 Jan 2027 | CV-2 | Calibration tool, re-projection error in metres | In progress |
| 4.5 | Statistics and heat maps | 18 Jan 2027 | 05 Mar 2027 | CV-3 | Distance, heat map, per-match statistics | Planned |
| 4.6 | Ball detection and goal events | 01 Feb 2027 | 09 Apr 2027 | CV-2, CV-3 | Goal events, goal detection result | Planned |
| 4.7 | Clip generation (FFmpeg, player highlight) | 01 Mar 2027 | 16 Apr 2027 | CV-3 | Goal clips, match highlights, highlighted player clips | Planned |
| 4.8 | Identity support (check-in photo, track linking) | 01 Mar 2027 | 16 Apr 2027 | CV-1, CV-2 | Candidate tracks for check-in, merged tracks | Planned |
| 4.9 | Optional corner cameras (synchronisation, cross-camera link) | 05 Apr 2027 | 07 May 2027 | CV-2 | Optional extra view for goal checks | Planned |
| 4.10 | Baseline evaluation | 14 Dec 2026 | 24 Dec 2026 | CV-3, CV-1, CV-2 | First measured numbers for the demo | Planned |
| 4.11 | Final evaluation and error analysis | 12 Apr 2027 | 14 May 2027 | CV-3, CV-1, CV-2 | Final metrics tables, error analysis | Planned |

### WP5 Backend and processing integration

| ID | Task | Start | End | Work stream(s) | Deliverable | Status |
|---|---|---|---|---|---|---|
| 5.1 | Backend skeleton, Docker, authentication | 12 Oct 2026 | 20 Nov 2026 | APP-1 | Running API with login | Done |
| 5.2 | Move to requirements v6: teams, matches, listings | 22 Oct 2026 | 15 Nov 2026 | APP-1 | Updated schema and endpoints | Done |
| 5.3 | Venues, pitches and booking requests | 26 Oct 2026 | 26 Feb 2027 | APP-1 | Booking flow with slot locking | In progress |
| 5.4 | Check-in, recording sessions, video upload, processing jobs | 08 Feb 2027 | 19 Mar 2027 | APP-1 | Check-in API, job status | Planned |
| 5.5 | ML result import; statistics, clip and identity APIs | 02 Nov 2026 | 09 Apr 2027 | APP-1, CV-3 | Import contract, stats and clip endpoints | In progress |
| 5.6 | Social APIs and notifications | 09 Nov 2026 | 09 Apr 2027 | APP-1 | Feed, follow, like, notifications | In progress |
| 5.7 | KVKK: consent, retention and deletion jobs | 09 Nov 2026 | 23 Apr 2027 | APP-1 | Consent records, scheduled deletion | In progress |
| 5.8 | Deployment (VM, object storage, signed URLs) | 05 Apr 2027 | 07 May 2027 | APP-1 | Running test deployment | Planned |

### WP6 Mobile app and web panels

| ID | Task | Start | End | Work stream(s) | Deliverable | Status |
|---|---|---|---|---|---|---|
| 6.1 | Mobile skeleton: login, profile, match and listing screens | 19 Oct 2026 | 15 Nov 2026 | APP-2 | Working app skeleton | Done |
| 6.2 | Teams, captain and join-request screens | 26 Oct 2026 | 15 Nov 2026 | APP-2 | Team and request screens | Done |
| 6.3 | Booking request screens and pitch-owner web panel | 02 Nov 2026 | 19 Mar 2027 | APP-2, APP-1 | Booking UI, owner panel | In progress |
| 6.4 | QR check-in and guest web check-in | 22 Feb 2027 | 31 Mar 2027 | APP-2 | Check-in flow with consent | Planned |
| 6.5 | “That is me”, statistics, heat map and clip screens | 08 Mar 2027 | 23 Apr 2027 | APP-2 | Profile with statistics and clips | Planned |
| 6.6 | Feed, follow, like, discover, notification screens | 01 Mar 2027 | 30 Apr 2027 | APP-2 | Social screens | Planned |
| 6.7 | Polish and usability test (SUS) | 26 Apr 2027 | 21 May 2027 | APP-2, All | Usability results, fixes | Planned |

### WP7 Integration, testing and evaluation

| ID | Task | Start | End | Work stream(s) | Deliverable | Status |
|---|---|---|---|---|---|---|
| 7.1 | Vertical slice: video → tracks → backend → heat map in app | 14 Dec 2026 | 27 Dec 2026 | All | End-to-end baseline for the demo | Planned |
| 7.2 | Full end-to-end integration | 22 Mar 2027 | 30 Apr 2027 | All | Complete flow on real matches | Planned |
| 7.3 | System testing and bug fixing | 26 Apr 2027 | 21 May 2027 | All | Test report, fixes | Planned |
| 7.4 | Pilot match day with real users | 03 May 2027 | 14 May 2027 | All | Pilot feedback | Planned |
| 7.5 | Feature freeze and final demo preparation | 17 May 2027 | 28 May 2027 | All | Frozen release, demo script | Planned |

## 7. Tasks per work stream

### CV-1: Detection, tracking and team assignment

| ID | Task | Dates |
|---|---|---|
| 3.5 | Annotation of preliminary data (existing corner cameras) | 01 Sep 2026 – 09 Oct 2026 |
| 3.6 | Annotation of new-camera recordings with CVAT (rolling) | 14 Dec 2026 – 30 Apr 2027 |
| 4.1 | Player detection: YOLO11/YOLO26 comparison, tiling, fine-tuning | 12 Oct 2026 – 12 Mar 2027 |
| 4.2 | Multi-object tracking (ByteTrack) and tuning | 02 Nov 2026 – 22 Jan 2027 |
| 4.3 | Team assignment (CIELAB, reference colours, goalkeeper) | 23 Nov 2026 – 05 Feb 2027 |
| 4.8 | Identity support (check-in photo, track linking) | 01 Mar 2027 – 16 Apr 2027 |
| 4.10 | Baseline evaluation | 14 Dec 2026 – 24 Dec 2026 |
| 4.11 | Final evaluation and error analysis | 12 Apr 2027 – 14 May 2027 |

### CV-2: Pitch geometry, ball and goal events, optional extra cameras

| ID | Task | Dates |
|---|---|---|
| 3.1 | Camera selection and purchase | 02 Nov 2026 – 20 Nov 2026 |
| 3.2 | Venue permission and camera installation (test pitch) | 30 Nov 2026 – 18 Dec 2026 |
| 3.3 | Test recordings and calibration footage | 10 Dec 2026 – 24 Dec 2026 |
| 3.5 | Annotation of preliminary data (existing corner cameras) | 01 Sep 2026 – 09 Oct 2026 |
| 3.6 | Annotation of new-camera recordings with CVAT (rolling) | 14 Dec 2026 – 30 Apr 2027 |
| 4.4 | Pitch calibration and homography (panorama) | 26 Oct 2026 – 29 Jan 2027 |
| 4.6 | Ball detection and goal events | 01 Feb 2027 – 09 Apr 2027 |
| 4.8 | Identity support (check-in photo, track linking) | 01 Mar 2027 – 16 Apr 2027 |
| 4.9 | Optional corner cameras (synchronisation, cross-camera link) | 05 Apr 2027 – 07 May 2027 |
| 4.10 | Baseline evaluation | 14 Dec 2026 – 24 Dec 2026 |
| 4.11 | Final evaluation and error analysis | 12 Apr 2027 – 14 May 2027 |

### CV-3: Data, annotation, statistics, clips and evaluation

| ID | Task | Dates |
|---|---|---|
| 2.2 | Architecture, database schema, API and track-table contracts | 05 Oct 2026 – 06 Nov 2026 |
| 3.1 | Camera selection and purchase | 02 Nov 2026 – 20 Nov 2026 |
| 3.2 | Venue permission and camera installation (test pitch) | 30 Nov 2026 – 18 Dec 2026 |
| 3.3 | Test recordings and calibration footage | 10 Dec 2026 – 24 Dec 2026 |
| 3.4 | Match recordings with player consent (two or more pitches) | 15 Feb 2027 – 23 Apr 2027 |
| 3.5 | Annotation of preliminary data (existing corner cameras) | 01 Sep 2026 – 09 Oct 2026 |
| 3.6 | Annotation of new-camera recordings with CVAT (rolling) | 14 Dec 2026 – 30 Apr 2027 |
| 4.5 | Statistics and heat maps | 18 Jan 2027 – 05 Mar 2027 |
| 4.6 | Ball detection and goal events | 01 Feb 2027 – 09 Apr 2027 |
| 4.7 | Clip generation (FFmpeg, player highlight) | 01 Mar 2027 – 16 Apr 2027 |
| 4.10 | Baseline evaluation | 14 Dec 2026 – 24 Dec 2026 |
| 4.11 | Final evaluation and error analysis | 12 Apr 2027 – 14 May 2027 |
| 5.5 | ML result import; statistics, clip and identity APIs | 02 Nov 2026 – 09 Apr 2027 |

### APP-1: Backend, processing integration, deployment

| ID | Task | Dates |
|---|---|---|
| 2.2 | Architecture, database schema, API and track-table contracts | 05 Oct 2026 – 06 Nov 2026 |
| 5.1 | Backend skeleton, Docker, authentication | 12 Oct 2026 – 20 Nov 2026 |
| 5.2 | Move to requirements v6: teams, matches, listings | 22 Oct 2026 – 15 Nov 2026 |
| 5.3 | Venues, pitches and booking requests | 26 Oct 2026 – 26 Feb 2027 |
| 5.4 | Check-in, recording sessions, video upload, processing jobs | 08 Feb 2027 – 19 Mar 2027 |
| 5.5 | ML result import; statistics, clip and identity APIs | 02 Nov 2026 – 09 Apr 2027 |
| 5.6 | Social APIs and notifications | 09 Nov 2026 – 09 Apr 2027 |
| 5.7 | KVKK: consent, retention and deletion jobs | 09 Nov 2026 – 23 Apr 2027 |
| 5.8 | Deployment (VM, object storage, signed URLs) | 05 Apr 2027 – 07 May 2027 |
| 6.3 | Booking request screens and pitch-owner web panel | 02 Nov 2026 – 19 Mar 2027 |

### APP-2: Mobile app, web panels, UX

| ID | Task | Dates |
|---|---|---|
| 2.3 | UI/UX design (Figma) | 19 Oct 2026 – 27 Nov 2026 |
| 6.1 | Mobile skeleton: login, profile, match and listing screens | 19 Oct 2026 – 15 Nov 2026 |
| 6.2 | Teams, captain and join-request screens | 26 Oct 2026 – 15 Nov 2026 |
| 6.3 | Booking request screens and pitch-owner web panel | 02 Nov 2026 – 19 Mar 2027 |
| 6.4 | QR check-in and guest web check-in | 22 Feb 2027 – 31 Mar 2027 |
| 6.5 | “That is me”, statistics, heat map and clip screens | 08 Mar 2027 – 23 Apr 2027 |
| 6.6 | Feed, follow, like, discover, notification screens | 01 Mar 2027 – 30 Apr 2027 |
| 6.7 | Polish and usability test (SUS) | 26 Apr 2027 – 21 May 2027 |

Tasks marked **All** (WP1, WP7 and recordings) are shared by the whole team; the report sections are split between members and merged by one editor per report.

## 8. How we work

- **Weekly meeting** (30 minutes): what is done, what is blocked, what is next. Notes go to the wiki.
- **Repository rules:** every member works on a personal branch, changes reach `main` only through pull requests, and large files (videos, model weights, `.env`) are not committed.
- **Contracts between vision and app:** the track table (`tracks.json`) and the OpenAPI schema are fixed early, so the vision team and the app team can work in parallel. The app never calls vision code directly; it only talks to the backend, which imports processing results.
- **Vertical slice first:** a rough end-to-end flow (video → tracks → backend → heat map in the app) is built before the details are improved.
- **Fall exams and semester break** (about January 2027): the plan has only continuing work in this period (tuning, calibration, annotation, app work). The remaining spring tasks start from 18 January.

## 9. Main risks

| Risk | Effect | Mitigation | WP |
|---|---|---|---|
| Small players are missed or tracks break | Wrong statistics | Tiling, fine-tuning on own frames, link fragmented tracks in the identity step | 4.1, 4.2, 4.8 |
| Panorama homography is inaccurate | Wrong distance and heat map | Distortion correction or separate left/right calibration, report error in metres | 4.4 |
| Ball and goal detection is weak | Missing goal clips | Tune on annotated goals, optional corner camera; keep player statistics and highlights as the guaranteed result | 4.6, 4.9 |
| Camera access or too few recordings | Not enough data | Record test footage early, organise friendly matches, use public datasets for development | 3.2, 3.4 |
| Processing is too slow | Late results | Offline queue, lower frame rate for players, Colab/university GPU | 4.1, 5.4 |
| Integration problems between vision and app | Late demo | Fixed contracts, early vertical slice, weekly meetings | 2.2, 7.1 |
| KVKK / privacy problems | Cannot record or publish | Consent at check-in, short retention, no face recognition | 5.7, 6.4 |
| Scope too large for five students | Unfinished MVP | Fixed MVP list; optional extra cameras, badges, chat, store release are future work | all |