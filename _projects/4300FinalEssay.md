---
layout: project
title: MAE 4300 (Engineers and Society) Final Essay
description: My final essay for MAE 4300.
technologies: [N/A]
image: https://images.unsplash.com/photo-1473186505569-9c61870c11f9?fm=jpg&q=80&w=1200&fit=crop
imagealt: Black and silver fountain pen resting on paper
---

<div class="essay" markdown="1">

## Introduction

Between October 2018 and March 2019, two Boeing 737 MAX aircraft crashed, killing 346 people. In both, a single faulty angle-of-attack (AOA) sensor triggered a flight-control function called MCAS, which repeatedly pushed the nose down while the crews struggled to understand why. Investigators have shown that the crashes followed from design, certification, and disclosure decisions made by people who knew far more than the pilots did.

Using the Luegenbiehl framework, this essay answers three questions:

1. Should engineers fast-track a design to keep up with a competitive market?
2. Should engineers re-evaluate a system's calculations and physics after a design change, and voice what they find?
3. Should engineers speak up about possible design issues, even when it risks their job?

The questions form a chain. Market pressure set the terms of the program, re-evaluation was the engineering step that should have caught the resulting hazard, and speaking up was the human step that should have carried it to someone who could act. In the 737 MAX, all three failed. My answers: engineers may work fast but should not fast-track by cutting analysis, testing, or disclosure; re-evaluation after a significant change is an obligation that must include the humans in the loop; and speaking up is a graduated duty that organizations share responsibility for making survivable.

## Background

Boeing launched the 737 MAX in 2011 in response to Airbus's A320neo, updating the existing 737 airframe instead of designing a new aircraft and certifying it as a derivative of the 737 NG. Avoiding simulator training for NG pilots was a key selling point: Boeing's 2011 Southwest contract promised a $1 million per-aircraft rebate if the FAA required it (House T&I Committee, 2020). The MAX's larger LEAP-1B engines were mounted farther forward and higher, producing a nose-up pitching moment at high AOA. Boeing corrected this in software with MCAS, which automatically trimmed the horizontal stabilizer nose-down (NTSB, 2019).

MCAS was originally limited to high-speed maneuvers at about 0.6° of stabilizer movement per activation. In 2016, Boeing extended it to low speed and raised its authority to about 2.5°, while it still relied on one AOA sensor and could re-activate repeatedly (House T&I Committee, 2020). The FAA certified the MAX in March 2017, and MCAS was left out of pilot manuals and the FAA's training report (U.S. DOJ, 2021). Lion Air Flight 610 crashed on October 29, 2018, killing 189, after a miscalibrated sensor with a roughly 21° bias triggered MCAS more than 20 times (KNKT, 2019). Ethiopian Airlines Flight 302 crashed on March 10, 2019, killing 157. The fleet was grounded until late 2020, when MCAS was redesigned to compare both AOA sensors and activate only once per event.

## Ethical Issues, Scope, and Evidence

In Week 7 I listed ten ethical questions tied to the ASME Code of Ethics, covering honesty in public statements, competence, outsourcing, management responsibility, and communication across disciplines. I narrowed these to three that sit at different levels of the case and are causally linked: fast-tracking for the market (Canon 1, the upstream cause), re-evaluating after a design change (Canon 2, the technical hinge), and speaking up despite job risk (Canon 1, the human link). Related questions, such as changing schedules to appease investors and management responsibility, fold into these.

Lion Air's maintenance errors, crew performance, and the unresolved dispute over the Ethiopian sensor failure are outside my scope. They concern operators rather than engineering decisions, and focusing on them tends to shift blame toward the people with the least information. The scope is Boeing's engineers, managers, and the delegated certification process from 2011 to 2019. The key evidence from my Week 8 research:

- **Market pressure.** The Southwest rebate tied cost directly to training requirements, and in 2013 Boeing chose to describe MCAS as part of the speed trim system rather than a new function because of training and certification concerns (House T&I Committee, 2020). Derivative certification reviewed changes one at a time rather than at the aircraft level (DOT OIG, 2021).
- **The design change.** The 2016 expansion roughly quadrupled MCAS authority on a single sensor. Boeing rated uncommanded MCAS as only a "major" hazard, and its simulator validation left out the multiple alerts a real AOA failure produces (NTSB, 2019). Boeing's own 2012 simulator data showed a test pilot needing more than 10 seconds to respond (House T&I Committee, 2020). MCAS was never evaluated as an integrated function in FAA submissions (JATR, 2019).
- **Speaking up.** Engineers discussed repeated MCAS activation in 2016, but it was never tested. The chief technical pilot knew MCAS had changed, and it was removed from the FAA's training report; he was later acquitted of fraud (U.S. DOJ, 2021). A 2016 internal survey found roughly a third of Boeing's delegated certification staff perceived undue pressure, and Boeing waited more than a year to disclose that the AOA DISAGREE alert was inoperable on over 80% of the fleet (House T&I Committee, 2020).

## Assumptions and Definitions

The public record is incomplete, so the analysis relies on five reasonable assumptions.

| Missing fact | Reasonable assumption | Supporting evidence |
|---|---|---|
| Who approved expanding MCAS in 2016 | It was treated as handling-qualities tuning, not a new safety-critical function | The safety assessment given to the FAA did not reflect the change |
| Whether the chief technical pilot saw the change as a hazard | He knew MCAS had changed and that disclosure threatened the minimal-training goal | His 2016 messages; his acquittal shows intent was not proven |
| Whether delegated staff approved findings they doubted | Pressure was diffuse, coming from schedule and workload rather than explicit orders | The 2016 internal survey |
| Whether a dual-sensor design was considered | It was technically and economically feasible | The return-to-service fix uses it |
| Which FAA staff knew of the expansion | Pieces reached the FAA, but never as a whole | The DOJ agreement says other employees told other FAA officials |

Together, these point to an organization where no one was positioned to put the pieces together, rather than one bad actor hiding a known danger.

Four value-laden terms also need defining. **Safe** means acceptable risk for the whole system, including real pilots, not just compliance with each regulation; the MAX was compliant piece by piece. **Fast-track** means compressing a schedule, which is different from dropping analysis, testing, or disclosure to meet it. **Speak up** is a ladder rather than a single act: raise the concern with a supervisor, document it, escalate through formal channels, notify the regulator, and, as a last resort, go public. **The public** includes the foreign pilots and passengers who bore the most risk but had no voice in the decisions that created it.

## Ethical Analysis

### Fast-tracking for a competitive market

In Week 7 I called market pressure the root of the disaster. The evidence supports that, but more specifically: the goal of no simulator training became a design constraint that limited what could be said about MCAS. Once Boeing had framed MCAS as part of speed trim in 2013, the 2016 expansion had to fit inside that framing. The trade failed even by Boeing's own measure. After Lion Air, the FAA's analysis projected about 15 more fatal crashes if MCAS went uncorrected (House T&I Committee, 2020), and Boeing went on to face a second crash, a 20-month grounding, and a $2.5 billion DOJ settlement.

The costs were also unequal. Boeing and the airlines kept the training savings, while pilots and passengers carried a risk they could not consent to because they were never told the system existed. Canon 1 settles the priority: public safety comes before schedule. Speed itself is not the problem; what matters is whether the steps that establish safety survive the schedule.

**Resolution:** Engineers may accelerate a program, but they should not fast-track by narrowing what gets analyzed, tested, or disclosed. When a business goal starts shaping how a technical change is described to regulators or users, engineers should name that conflict.

### Re-evaluating after a design change

In Week 7 I argued that more pushback on the engine placement could have avoided a software fix altogether. I would now revise that. Software that augments handling qualities is common in modern aircraft and is not unethical on its own. The failure came in 2016, when MCAS changed substantially and the safety analysis did not change with it. More authority, low-speed operation, repeated activation, and single-sensor input would each justify a new hazard assessment, yet the safety assessment the FAA reviewed did not reflect them.

Re-evaluation also had to include the human in the loop. Boeing tested pilot response to a single cue, while real crews faced a stick shaker and several disagree alerts at once, and Boeing's own 2012 data had already contradicted its assumption of an immediate response (NTSB, 2019). Under Canon 2, engineers who sign off on a function must understand what it now does, yet the House committee found that the MAX's chief project engineer approved MCAS without fully understanding it.

**Resolution:** Yes, and it is an obligation. Any change to a system's authority, operating envelope, sensor inputs, or failure modes requires the hazard assessment to be redone with realistic assumptions about human response, and the findings must reach everyone whose approval depends on them, including the regulator.

### Speaking up despite job risk

People inside Boeing saw pieces of the problem: engineers discussed repeated activation, the technical pilots knew MCAS had changed, delegated staff felt pressured, and the company knew the AOA DISAGREE alert was broken. None of it reached anyone who could stop the program before Lion Air. Canons 1 and 4 do not really conflict here, since a faithful agent raises concerns and Boeing was badly damaged by the silence. The real tension is between public safety and the engineer's own livelihood.

The graduated definition of speaking up resolves this. Raising a concern internally and in writing costs little and is always required. Going to the regulator or the public becomes obligatory when the conditions often attributed to philosopher Richard De George are met: the harm is serious, the evidence is documented, internal channels have been tried, and going outside is likely to prevent the harm. The Forkner acquittal adds a further point. A juror described the case as a corporate and regulatory failure of communication, which suggests speaking up depends on the organization as much as on individuals.

**Resolution:** Yes. Engineers must always raise safety concerns internally and in writing, and escalate when ignored. Going outside becomes obligatory when the risk is serious, the evidence is documented, and internal channels have failed. Organizations and regulators share responsibility for making the lower rungs work so that individuals rarely need to reach the top.

## Constraints and Solutions

Real engineers work under constraints that limit what they can see and risk. Job security and a hierarchical culture made challenging a flagship program look career-ending. Information about MCAS was split across flight controls, flight test, technical pilots, and certification, so few people saw the whole function after 2016. Delegated certification let each reviewer assume someone else was checking the integrated system, and derivative certification gave engineers whose piece met its requirement little reason to question aircraft-level interactions. Competition with the A320neo made schedule and minimal training feel fixed, and pressure came from workload rather than explicit orders, so no single moment felt like the point to refuse. These constraints partly excuse individuals for not reaching the top of the speaking-up ladder. They do not explain why concerns failed at the bottom rungs, where the personal cost was low. That gap is organizational.

Prevention has to work at three levels:

- **Individual:** Treat any change to a function's authority or failure modes as a new safety question. Write concerns down so they can be escalated. Learn enough about adjacent disciplines, such as human factors and certification, to see how one's piece connects to the whole, and know the escalation paths before they are needed.
- **Organizational:** Give an independent safety review board the authority to halt certification. Assign one owner per function to assemble the integrated picture for the regulator. Keep commercial commitments, like the training rebate, out of hazard classification, and provide confidential, non-punitive reporting with visible follow-up.
- **Systemic:** Some reform has happened. The Aircraft Certification, Safety, and Accountability Act of 2020 requires manufacturers to run FAA-approved safety management systems with confidential reporting, makes pressuring delegated certification staff unlawful, requires disclosure of safety-critical systems to pilots, and expands whistleblower protections (CRS, 2021). Certification should also assume realistic pilot performance under multiple alerts, as the NTSB recommended, and treat interacting changes on derivative aircraft with the scrutiny of a new design.

Laws can create a reporting channel, but they cannot make anyone use it or make managers listen. Culture still decides whether these reforms work.

## Conclusion

The 737 MAX did not fail because of one bad calculation. Commercial pressure set the program's terms, a major design change went through without a matching safety reassessment, and the people who noticed pieces of the problem raised them into a system that never put them together. The Luegenbiehl framework was useful because it does not stop at the ideal answer: Step 9 made me admit that "engineers should have spoken up" is easy to say from outside, and Step 10 shifted the question from blame to design.

As a future engineer, I take three practices from this. When something I work on changes what a system can do, I will ask whether its safety assessment still holds, including its assumptions about the people who will use it. When a business goal starts shaping how a technical decision is described, I will name that conflict. And when I see a possible safety problem, I will put it in writing and follow up, because the lowest rung of speaking up is cheap, and in this case nobody carried a concern all the way up.

## References

- ASME. Society Policy P-15.7: Ethics (Code of Ethics of Engineers). American Society of Mechanical Engineers.
- Congressional Research Service (CRS). Report R46904, 2021, on FAA aircraft certification reform after the 737 MAX, including the Aircraft Certification, Safety, and Accountability Act, Division V of Pub. L. 116-260, December 27, 2020.
- Joint Authorities Technical Review (JATR). Boeing 737 MAX Flight Control System: Observations, Findings, and Recommendations, October 11, 2019.
- Komite Nasional Keselamatan Transportasi (KNKT). Final Aircraft Accident Investigation Report, PT. Lion Mentari Airlines, Boeing 737-8 (MAX), PK-LQP, October 25, 2019.
- National Transportation Safety Board (NTSB). Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance (ASR-19-01), September 19, 2019.
- NTSB. Comments on the EAIB Final Report, Ethiopian Airlines Flight 302, December 2022, and additional comments, January 24, 2023.
- Luegenbiehl framework, Steps 9 and 10: Identifying Practical Constraints and Avoiding Ethical Problems, course handout.
- U.S. Department of Justice. United States v. The Boeing Company, No. 4:21-cr-00005-O, Deferred Prosecution Agreement, January 7, 2021; and Former Boeing 737 MAX Chief Technical Pilot Indicted for Fraud (updated with March 23, 2022 acquittal).
- U.S. Department of Transportation, Office of Inspector General (DOT OIG). Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8, February 23, 2021.
- U.S. House Committee on Transportation and Infrastructure. Final Committee Report: The Design, Development & Certification of the Boeing 737 MAX, September 2020.

</div>

<p style="font-size: 0.85rem; color: #666;">Cover photo by <a href="https://unsplash.com/photos/black-and-silver-fountain-pen-hjwKMkehBco" target="_blank" rel="noopener">Álvaro Serrano on Unsplash</a>.</p>
