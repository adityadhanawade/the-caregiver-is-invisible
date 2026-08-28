# The Caregiver Is Invisible

**Aditya Dhanawade** · B.Tech CSE

A UI/UX case study submitted to the Zuntra UI/UX Design Awards 2026 design competition (Digital Health Guardian theme). Covers the full process solo: research, flow design, a working Figma prototype, and two rounds of usability testing.

Health apps assume the patient is the user. For a large share of elderly care, that's wrong: the person actually managing an aging parent's health is usually an adult child, often remote, often splitting the work with siblings, coordinating medicines and appointments through WhatsApp threads and memory. This project designs for that person instead, scoped to one journey: managing a parent's medication and appointments from a distance, with a sibling, under one hard constraint. The parent can see the entire interface. That's a design rule, not a settings toggle, and if a decision can't survive the parent seeing it, it's the wrong decision.

- **Case Study (PDF):** [`case-study.pdf`](case-study.pdf)
- **Figma Prototype:** [Caregiver Coordination App](https://www.figma.com/proto/7oqNT0vnzsKvgh5XyFjOVm/Caregiver-Coordination-App?node-id=11-2&p=f&t=2oP20axCROex8a9E-1&scaling=scale-down&content-scaling=fixed&page-id=4%3A45&starting-point-node-id=11%3A2&show-proto-sidebar=1)

## Research

Interview-led, not task-simulation-led, since the problem spans people and months, which a single-session test can't reconstruct. 5 caregiver interviews, screened for structural variety (remote/co-resident, with/without an involved sibling, one/two conditions), plus 2 parent conversations run separately from their children to test the transparency constraint honestly rather than assume the answer.

### Key findings

| Finding | Evidence |
|---|---|
| Finding a document is consistently hard, and organization alone doesn't fix it | 4 of 5 caregivers took 2–6 min to find a recent document; one couldn't in 10 min. A dedicated folder was no faster than an accidental chat thread — the real problem is findability, not storage |
| Medication is tracked from memory by default | 4 of 5 had nothing written down; the one exception was also the only multi-condition case |
| More people coordinating didn't mean more failure | The 3-person case had zero missed tasks; the one real failure came from a sibling who exists but doesn't participate |
| Fairness, not information, drives frustration with an uninvolved sibling | A missed follow-up's frustration was about the sibling not showing up, not about not being told — a system that surfaces "who did what" risks worsening this, not helping |
| Visibility should be available on request, not a forced dashboard | One parent was fully comfortable being visible but felt no need to actively monitor a shared view herself |

## Design response

**Documents** is organized by doctor, date, and condition at the point of capture, not a flat photo roll, and search sits on top of that structure rather than instead of it. **Family Coordination** deliberately shows no per-person activity history, no last-active timestamp, no completion count. That's a direct response to the fairness finding: surfacing who has or hasn't acted risks reading as evidence of neglect.

<table>
<tr>
<td><img src="screenshots/01-Home.png" width="200" alt="Home"><br><sub>Home</sub></td>
<td><img src="screenshots/03-Documents.png" width="200" alt="Documents"><br><sub>Documents</sub></td>
<td><img src="screenshots/04-Family-Coordination.png" width="200" alt="Family Coordination"><br><sub>Family Coordination</sub></td>
<td><img src="screenshots/07-Adding-a-Document.png" width="200" alt="Adding a Document"><br><sub>Adding a Document</sub></td>
</tr>
<tr>
<td><img src="screenshots/02-Medication-Today.png" width="200" alt="Medication Today"><br><sub>Medication Today</sub></td>
<td><img src="screenshots/06-Appointments.png" width="200" alt="Appointments"><br><sub>Appointments</sub></td>
<td><img src="screenshots/08-Post-appointment-Note.png" width="200" alt="Post-appointment Note"><br><sub>Post-appointment Note</sub></td>
<td><img src="screenshots/09-Parent-View.png" width="200" alt="Parent View"><br><sub>Parent View</sub></td>
</tr>
</table>

## Prototype walkthrough

A real recorded click-through of the working prototype, not a mockup: Home → Appointments → Post-appointment Note → Documents → Search → Family Coordination → Medication Today → Full Medication List → Low Supply Flag → Home → Parent View.

[`screenshots/00-Prototype-Walkthrough.mp4`](screenshots/00-Prototype-Walkthrough.mp4)

## Usability testing

Two rounds with original research participants, chosen because both had a timed baseline for finding a document already on record: an honest before/after, not a fresh opinion.

| Metric | Baseline | With prototype |
|---|---|---|
| Document search (Participant 1) | 10 min, not found | 2 min, found via doctor/date/condition filters |
| Document search (Participant 2) | 5 min (physical file) | 2 min, same filters |

Both participants also tried to skip the required tagging step in Adding a Document, a repeated finding rather than an individual quirk, which led directly to pre-filling the doctor field with the most recently used value. The no-activity-history decision in Family Coordination was independently confirmed by the second participant, whose own family situation had nothing to do with the interview that originally produced it. One real usability failure was also found and fixed: the medication confirm control needed the whole row tappable, not just the icon.

## Accessibility

Touch targets sized for a population that skews elderly and low-digital-confidence (48×48px minimum, found undersized at 28px during an accessibility audit and fixed), body text defaulting to 18px rather than the more common 14–16px, and visibility for the parent that's opt-in and never forced. No engagement nudges, no check-in prompts.

## Limitations

Sample size is small (5 caregivers, 2 parents, 2 usability sessions), so findings are directional, not generalized beyond what the evidence supports. Neither parent interviewed has a strained relationship with their caregiver or something to hide, so the transparency constraint is softly supported here, not proven under harder conditions.

## Tools used
Figma. Component-based design system with bound variables, interactive prototyping.
