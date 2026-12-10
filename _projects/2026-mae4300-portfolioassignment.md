---
layout: project
title: "MAE 4300 Portfolio Assignment"
description: "An Ethical Analysis of the Boeing 737 MAX"
topics: MAE 4300
image: /assets/images/737max-et-avj.jpg
imagealt: Ethiopian Airlines Boeing 737 MAX 8 ET-AVJ taking off
imagecredit: 'Ethiopian Airlines 737 MAX 8 ET-AVJ, the aircraft lost as Flight 302, in February 2019. Photo: LLBG Spotter, <a href="https://commons.wikimedia.org/wiki/File:Ethiopian_Airlines_ET-AVJ_takeoff_from_TLV_(46461974574).jpg">Wikimedia Commons</a>, <a href="https://creativecommons.org/licenses/by-sa/2.0/">CC BY-SA 2.0</a>.'
---

<div class="essay" markdown="1">

## An Ethical Analysis of the Boeing 737 MAX

Over several weeks in MAE 4300, I worked through the Boeing 737 MAX case using the Luegenbiehl framework: identifying ethical issues, gathering facts and assumptions, clarifying definitions, analyzing the issues against the ASME Code of Ethics, and weighing practical constraints and prevention. This essay pulls those worksheets together. I ended up arguing that the crashes came from a chain of choices in which schedule and cost kept winning out over the safety of the people on board, and that the people best placed to break that chain had reasons not to.

### Background

The 737 MAX was Boeing's answer to the Airbus A320neo. Instead of designing a new airplane, Boeing fitted the existing 737 with larger, more fuel-efficient engines. They had to be mounted further forward and higher on the wing, and at high angles of attack (AoA) the engine housings produced a nose-up pitching moment the older 737 didn't have [1].

To make the MAX feel like the older 737, Boeing added the Maneuvering Characteristics Augmentation System (MCAS), software that automatically trimmed the stabilizer nose-down when it sensed a high angle of attack. Keeping the MAX "the same airplane" mattered commercially: if the FAA treated it as a derivative of the 737, airlines could move pilots onto it without costly simulator training [1].

Lion Air Flight 610 crashed on October 29, 2018, killing all 189 people on board [4]. Ethiopian Airlines Flight 302 crashed on March 10, 2019, killing all 157 [1]. In both cases a single faulty AoA sensor fed MCAS a false reading, and MCAS repeatedly pushed the nose down while the pilots fought it. The MAX was grounded worldwide for about 20 months.

### Ethical Issues and Scope

My analysis started with a list of "should" questions, such as whether MCAS should have been left out of the pilot manual, or whether executives should set timelines without knowing whether engineers can meet them. Most connect to ASME Canon 1, which requires engineers to hold paramount the safety, health, and welfare of the public [5]. Many share a root cause: financial incentives. Avoiding new simulator training made the MAX cheaper for airlines to adopt, which gave Boeing a strong reason to keep MCAS out of the training material [1]. The cost fell on pilots and passengers, who had the least information and the least power.

I narrowed my focus to three issues, each at a different stage of the case:

1. **Oversight:** Should Boeing employees who do certification work on the FAA's behalf be paid and managed by Boeing?
2. **Certification:** Should Boeing have presented MCAS to regulators and pilots as the new technology it was?
3. **Response:** After Lion Air 610, should Boeing have pushed to ground the MAX and held off on public statements until the cause was known?

I picked these because they came early enough to shape everything after them. A different answer to any one could plausibly have prevented the second crash.

### Evidence

MCAS read only one AoA sensor at a time, so a single sensor failure had no backup [1]. It also reset and fired again each time pilots corrected it with the electric trim switches, so crews were fighting a system that kept undoing their inputs. One bad sensor also set off a cascade of other alerts, many of them confusing or conflicting [3]. The documented fix was the stabilizer trim cutout switches, but once the airplane was badly out of trim, the aerodynamic loads made it very hard to recover by hand [1].

On the Lion Air airplane's previous flight, the crew stopped the runaway trim and landed safely, but the maintenance report didn't tell the next crew how they had recovered [4]. That's the detail I keep coming back to: the knowledge that could have saved Flight 610 existed, and it didn't get passed on.

Those crews were set up to struggle by decisions made years earlier. Boeing classified uncommanded MCAS activation as only a "major" hazard [1]. Its safety assessment assumed pilots would respond to a malfunction within seconds, and the NTSB later found that assumption ignored the effect of multiple alerts firing at once [3]. Much of the safety analysis was done by Boeing and then reviewed and accepted by the FAA [2].

### Assumptions and Definitions

Some facts are still not public, such as what other fixes Boeing considered and why MCAS didn't cross-check both sensors. From what is known, a few assumptions are reasonable. Boeing likely chose a software fix because it was faster and cheaper than an aerodynamic or structural change. The single-sensor design was likely allowed because of the "major" classification, since a more severe rating would have required redundancy. And the accident crews most likely didn't know MCAS existed. After Lion Air, the FAA had to issue an emergency directive adding information about erroneous AoA and repeated nose-down trim to the flight manual [2].

The case also depends on how key terms are defined, because each stakeholder uses them differently:

| Term | Boeing | Victims' families | FAA |
|---|---|---|---|
| Responsibility | Sending a team to investigate and prevent future incidents | Taking accountability and accepting the legal and financial consequences | Making sure legal procedures are followed |
| Safety | An airworthy plane that doesn't deviate far from its predecessors | A plane that takes off and lands without incident | A plane that meets regulations and passes the required tests |
| Verification | Clearing minimum safety thresholds at the lowest cost | The plane has been thoroughly checked and is safe to fly | New technology is tested through every use case |

By the FAA's definition, the MAX was safe on paper, but only because the tests were too narrow. I use the families' definitions as my standard, because they come closest to the ASME requirement to hold public safety paramount [5]. Under the minimum-compliance definitions, Boeing could check every box and still put a dangerous airplane into service, which is roughly what happened.

### Ethical Analysis

For each issue, I mapped the relevant ASME canons, found where they conflict, and decided which should take precedence. The canons I relied on most were Canon 1 (public safety is paramount), Canon 2 (work only within your competence), Canon 4 (act as a faithful agent of your employer and avoid conflicts of interest), and Canon 7 (make public statements only in an objective and truthful manner) [5].

**Issue 1: Delegated oversight.** Boeing employees did certification work for the FAA while being paid and managed by Boeing [2]. Canons 2 and 4 conflict here. These engineers may be fully competent, but they're paid by the company whose work they're judging. I give Canon 4 precedence for this issue, because the conflict is built into how the job is set up, and individual skill can't fix that. Where an engineer's independence isn't in question, competence would carry more weight.

**Issue 2: Disclosing MCAS.** By downplaying MCAS, Boeing's executives thought they were being faithful agents to the company under Canon 4. In practice they weren't: the decision eventually cost Boeing billions, and in the meantime it put the public at risk. Canon 1 takes priority. Not presenting MCAS as new let it skip the stricter testing meant to keep passengers safe, and in a life-critical system I think that's unforgivable. I think this ordering holds generally: when a design decision affects whether an airplane can be flown safely, public safety comes before employer loyalty.

**Issue 3: Responding to the first crash.** A company doesn't want to make truthful statements that implicate it, so Canon 4 pulls against Canon 7. After Lion Air, Boeing issued a bulletin and the FAA issued an emergency directive, but the airplanes kept flying [2]. Boeing should have prioritized Canon 7, because incomplete statements put passengers on every other MAX at risk, which also violates Canon 1. Being truthful and protecting the public pointed the same way; only the company's short-term interest pointed the other way.

The same pattern runs through all three: loyalty to the employer was placed above the public, and the people who paid for it had the least power to change it.

### Practical Constraints

My answers above describe the ideal. Step 9 of the Luegenbiehl framework asks what real-world constraints might partly excuse people for not reaching it [6]. I found four that applied here.

**Organizational pressure and job security.** Boeing was racing the A320neo and had promised customers the MAX wouldn't need new simulator training [1]. An engineer who pushed to classify MCAS as new technology would have been threatening the schedule and that promise, which inside Boeing's culture could have cost them their career.

**Regulatory ambiguity.** Under delegation, it was unclear where Boeing's responsibility ended and the FAA's began [2]. Engineers could reasonably assume that meeting the regulatory minimum was enough, because someone else was supposed to be checking.

**Information silos and limited influence.** Engineers working on one subsystem often didn't see the whole picture. Someone working on the AoA sensor might not have known how aggressively MCAS used it, and an individual raising a concern could expect it to be dismissed.

**Legal exposure after the first crash.** Admitting that MCAS was at fault would have created huge liability, which pushed Boeing toward cautious, minimal statements.

These constraints explain some of what individual engineers did, and I think they partly excuse them. They don't excuse the organization, because Boeing's leadership created most of them.

### Prevention

Step 10 asks how these problems could have been prevented at the individual, organizational, and systemic levels, with each strategy aimed at a specific constraint [6].

**Individual level.** Engineers need ethics training that deals directly with the conflict between employer loyalty and public safety, since that conflict showed up in all three of my issues. They also need habits that make dissent easier, like documenting safety concerns in writing, and professional networks outside the company where they can get advice. This addresses the isolation and limited influence individual engineers faced.

**Organizational level.** Boeing needed a safety review board independent of program management, with the authority to stop certification, so that raising a concern didn't mean taking on the schedule alone. Information about systems like MCAS should be shared across engineering teams, which addresses the silos, and engineers need real whistleblower protection, which addresses the job-security problem. Any automated system that can move a flight control surface without a pilot command should be treated as new technology by default.

**Systemic level.** People who certify on the FAA's behalf should report through a channel the manufacturer can't control. The Aircraft Certification, Safety, and Accountability Act, passed after the crashes, moved in this direction [8]. Testing standards should require simulating the actual failure, such as a faulty sensor, and realistic pilot response under multiple alerts [3]. And regulators worldwide should agree in advance on what triggers a grounding after an unexplained accident, so that safety doesn't become a competitive disadvantage for one manufacturer or one country.

None of this is free, and some of it would slow certification. But the alternative was 346 deaths, a 20-month grounding, and a deferred prosecution agreement in which Boeing agreed to pay more than $2.5 billion [7]. Next to those numbers, the time and money Boeing saved look small.

### Conclusion

I started in Week 7 with a list of "should" questions and no real way to answer them. Working through the framework, I found that the crashes weren't one mistake but many, and that the same conflict between employer loyalty and public safety showed up at every step. Boeing should not control the people who certify its airplanes for the FAA. MCAS should have been disclosed and tested as the new technology it was. And after the first crash, Boeing should have pushed to ground the MAX and been open about what it knew. In each case, Canon 1 decides it. That's the part of this case I expect to carry into my own work: MCAS passed the tests it was given, and the problem was that nobody insisted on testing the failure that actually happened.

### References

1. U.S. House Committee on Transportation and Infrastructure. *Final Committee Report: The Design, Development & Certification of the Boeing 737 MAX.* September 2020.
2. U.S. Department of Transportation, Office of Inspector General. *Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8.* February 23, 2021.
3. National Transportation Safety Board. *Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance.* Safety Recommendation Report, September 2019.
4. Komite Nasional Keselamatan Transportasi (Indonesia). *Final Aircraft Accident Investigation Report: PT. Lion Mentari Airlines Boeing 737-8 (MAX), PK-LQP.* October 2019.
5. ASME. *Code of Ethics of Engineers.*
6. Luegenbiehl, H. C. Framework for ethical decision-making, Steps 9 and 10 (Identifying Practical Constraints; Avoiding Ethical Problems). MAE 4300 course reading.
7. U.S. Department of Justice. "Boeing Charged with 737 Max Fraud Conspiracy and Agrees to Pay over $2.5 Billion." Press release, January 7, 2021.
8. Aircraft Certification, Safety, and Accountability Act. Consolidated Appropriations Act, 2021, Pub. L. 116-260, Division V. December 2020.

</div>
