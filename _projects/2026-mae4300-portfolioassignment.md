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

In MAE 4300, I worked through the Boeing 737 MAX case using the Luegenbiehl framework. This essay pulls those worksheets together. I ended up arguing that the crashes came from a chain of choices in which schedule and cost kept winning out over the safety of the people on board, and that the people best placed to break that chain had reasons not to.

### Background

The 737 MAX was Boeing's answer to the Airbus A320neo. Instead of designing a new airplane, Boeing fitted the existing 737 with larger, more fuel-efficient engines. They had to be mounted further forward and higher on the wing, and at high angles of attack (AoA) the engine housings produced a nose-up pitching moment the older 737 didn't have [1].

To make the MAX feel like the older 737, Boeing added the Maneuvering Characteristics Augmentation System (MCAS), software that automatically trimmed the stabilizer nose-down when it sensed a high angle of attack. Keeping the MAX "the same airplane" mattered commercially: if the FAA treated it as a derivative of the 737, airlines could move pilots onto it without costly simulator training [1].

Lion Air Flight 610 crashed on October 29, 2018, killing all 189 people on board [4]. Ethiopian Airlines Flight 302 crashed on March 10, 2019, killing all 157 [1]. In both cases a single faulty AoA sensor fed MCAS a false reading, and MCAS repeatedly pushed the nose down while the pilots fought it. The MAX was grounded worldwide for about 20 months.

Several design decisions made this possible. MCAS read only one AoA sensor, so a single failure had no backup, and it fired again each time pilots corrected it [1]. Boeing classified uncommanded MCAS activation as only a "major" hazard and assumed pilots would respond within seconds, which the NTSB later found ignored the confusing cascade of alerts a bad sensor sets off [3]. Much of that analysis was done by Boeing and then accepted by the FAA [2]. On the Lion Air airplane's previous flight, the crew recovered from the same problem, but the maintenance report didn't tell the next crew how [4]. That's the detail I keep coming back to: the knowledge that could have saved Flight 610 existed, and it didn't get passed on.

### Ethical Issues and Scope

My analysis started with a list of "should" questions, such as whether MCAS should have been left out of the pilot manual. Many share a root cause: avoiding new simulator training made the MAX cheaper for airlines, which gave Boeing a strong reason to keep MCAS out of the training material [1]. The cost fell on pilots and passengers, who had the least information and the least power.

I narrowed my focus to three issues, each at a different stage of the case:

1. **Oversight:** Should Boeing employees who do certification work on the FAA's behalf be paid and managed by Boeing?
2. **Certification:** Should Boeing have presented MCAS to regulators and pilots as the new technology it was?
3. **Response:** After Lion Air 610, should Boeing have pushed to ground the MAX and held off on public statements until the cause was known?

Each came early enough that a different answer could plausibly have prevented the second crash.

### Assumptions and Definitions

Some facts are still not public, such as what other fixes Boeing considered. Two assumptions seem reasonable: Boeing chose a software fix because it was faster and cheaper than an aerodynamic change, and the accident crews didn't know MCAS existed, since the FAA had to add MCAS behavior to the flight manual after Lion Air [2]. The case also depends on how key terms are defined:

| Term | Boeing | Victims' families | FAA |
|---|---|---|---|
| Responsibility | Sending a team to investigate and prevent future incidents | Taking accountability and accepting the legal and financial consequences | Making sure legal procedures are followed |
| Safety | An airworthy plane that doesn't deviate far from its predecessors | A plane that takes off and lands without incident | A plane that meets regulations and passes the required tests |
| Verification | Clearing minimum safety thresholds at the lowest cost | The plane has been thoroughly checked and is safe to fly | New technology is tested through every use case |

By the FAA's definition, the MAX was safe on paper, but only because the tests were too narrow. I use the families' definitions, because they come closest to the ASME requirement to hold public safety paramount [5].

### Ethical Analysis

For each issue, I found where the ASME canons conflict and decided which should take precedence. The relevant canons were Canon 1 (public safety is paramount), Canon 2 (work only within your competence), Canon 4 (act as a faithful agent of your employer and avoid conflicts of interest), and Canon 7 (make public statements truthfully) [5].

**Issue 1: Delegated oversight.** Boeing employees did certification work for the FAA while being paid by Boeing [2]. They may be fully competent (Canon 2), but they're paid by the company they're judging. Canon 4 takes precedence here, because the conflict of interest is built into the job and no amount of skill fixes it.

**Issue 2: Disclosing MCAS.** Downplaying MCAS looked like faithful service to Boeing under Canon 4, but it let MCAS skip the stricter testing meant to keep passengers safe. Canon 1 takes priority, and in a life-critical system I think that's unforgivable. This ordering holds generally, not just here.

**Issue 3: Responding to the first crash.** Canon 4 pulls against Canon 7, since a company doesn't want to make statements that implicate it. After Lion Air the airplanes kept flying [2]. Boeing should have prioritized Canon 7, because incomplete statements put passengers on every other MAX at risk, which also violates Canon 1.

In all three, loyalty to the employer was placed above the public, and the people who paid for it had the least power to change it.

### Practical Constraints

Step 9 of the Luegenbiehl framework asks what real-world constraints might partly excuse people for not reaching the ideal [6]. Four applied here:

- **Job security:** pushing to call MCAS new technology threatened Boeing's schedule and its no-simulator-training promise, and could have cost an engineer their career [1].
- **Regulatory ambiguity:** under delegation, engineers could assume that meeting the minimum was enough because the FAA was supposed to be checking [2].
- **Information silos:** engineers on one subsystem often didn't see how MCAS used their work, and a lone concern could expect to be dismissed.
- **Legal exposure:** after the first crash, admitting fault meant huge liability, which pushed Boeing toward minimal statements.

These partly excuse individual engineers. They don't excuse the organization, because Boeing's leadership created most of them.

### Prevention

Step 10 asks how these problems could have been prevented at the individual, organizational, and systemic levels, with each strategy aimed at a specific constraint [6].

**Individual level.** Engineers need ethics training that deals directly with the conflict between employer loyalty and public safety, plus habits like documenting concerns in writing and professional networks outside the company. These address the isolation individual engineers faced.

**Organizational level.** Boeing needed an independent safety review board with authority to stop certification, information sharing across engineering teams to break down silos, and real whistleblower protection to address job security.

**Systemic level.** People who certify on the FAA's behalf should report through a channel the manufacturer can't control, which the Aircraft Certification, Safety, and Accountability Act moved toward after the crashes [8]. Testing standards should require simulating the actual failure and realistic pilot response under multiple alerts [3], and any automated system that can move a flight control surface on its own should count as new technology by default.

None of this is free. But the alternative was 346 deaths, a 20-month grounding, and a deferred prosecution agreement in which Boeing agreed to pay more than $2.5 billion [7]. Next to those numbers, the time and money Boeing saved look small.

### Conclusion

The crashes weren't one mistake but many, and the same conflict between employer loyalty and public safety showed up at every step. Boeing should not control the people who certify its airplanes for the FAA. MCAS should have been disclosed and tested as the new technology it was. And after the first crash, Boeing should have pushed to ground the MAX and been open about what it knew. In each case, Canon 1 decides it. That's the part of this case I expect to carry into my own work: MCAS passed the tests it was given, and the problem was that nobody insisted on testing the failure that actually happened.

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
