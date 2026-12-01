Title: Rehearse a decision

[Read HTML](https://rawthoughts.in/rawfish/rehearse-a-decision/)

Rights holder: RawThoughts Enterprises Private Limited

<a id="rehearse-a-decision"></a>

# Rehearse a decision

A team is preparing a return-to-office policy. Asking whether staff will like it tells them little about what to change. Asking where the proposed phasing conflicts with team responsibilities gives them something to work on: a timetable, an exception or a responsibility that needs clarifying.

[RawFish](https://rawthoughts.in/rawfish/) is designed to rehearse a decision this way. The planned rebuild would take a proposal, the groups it affects and the assumptions you want to test, then show how the decision might play out in a simulated world. The team could take a better question or a revised proposal back to the people affected. The workplace walkthrough below follows that design.

**Note**

**Using the reference prototype?** Its [Creator walkthrough](https://rawthoughts.in/rawfish/use-the-local-prototype/) generates a report without running an agent conversation. Treat that report as a model's response to your material, not a record of simulated exchanges.

<a id="give-the-rehearsal-something-to-question"></a>

## Give the rehearsal something to question

Start with the proposal people would actually encounter. For the workplace team, that means the policy text and its rollout dates, rather than a summary saying that people must return to the office. Add the question about phasing, the groups affected, what success would look like and the failures you want to examine.

Then make the assumptions visible. Do managers have time to explain the change? Are teams working to the same schedule? What would change each group's view? Include the strongest case for the proposal as well as the objections. A rehearsal built entirely from reasons to reject the policy is unlikely to tell you much about why it might work.

Begin with pasted text. Review any scenario details or groups RawFish suggests before using them. Uploads and live feeds need their own source controls before they can become part of a run.

<a id="choose-the-decision-context"></a>

## Choose the decision context

RawFish calls each kind of rehearsal a **lane**. The choice changes the groups, language and questions in the report:

| Lane | Bring a decision about | Look for |
| --- | --- | --- |
| Creator | A post, announcement, newsletter or episode | Lost context, audience confusion and tensions between groups of readers |
| Internal policy | A workplace change or rollout | Conflicting responsibilities, manager bottlenecks and unclear exceptions |
| Public policy | A regulation, consultation or civic decision | Implementation constraints, unequal effects and unintended incentives |

The workplace proposal belongs in Internal policy. It needs groups such as employees and managers, with their different responsibilities. A public consultation needs a different account of who is affected and how they can respond. Neither calls for inventing the thoughts of a named person. The design uses aggregate groups and archetypes; it excludes impersonation, decisions about named employees, workplace-emotion inference, election influence and fabricated constituent voices.

**Important**

**Use only material you have authority to use.** Sensitive workplace material is excluded. Internal-policy rehearsals take no public social feeds, and public-policy rehearsals take no workplace material.

<a id="decide-who-hears-what"></a>

## Decide who hears what

The **Build** step turns the scenario into a graph of groups, institutions and channels. This is where the workplace team can examine an assumption that might otherwise pass unnoticed: does everyone read the complete policy, or do managers explain it to their teams? Those are different situations, even with identical policy text.

In **Cohorts**, describe how the groups take part: their activity, response delay, active hours, sentiment and influence. Policy lanes also account for how strongly people hold their initial views, how others influence them, when they compromise and how trust decays. Creator uses the smaller set its own model needs.

Read each control's value, where it came from and its uncertainty. A default is a starting assumption, not a measurement of the people affected. Lock a value while changing another, or follow the source behind it. This matters when interpreting a reaction: did it emerge from an exchange, or did the setup largely decide it?

<a id="follow-the-exchange-into-the-report"></a>

## Follow the exchange into the report

Before a run, **Preflight** checks the chosen model and shows the proposed scale, token estimate, latency and any available external cost. Choose Ollama or another compatible local server, or explicitly configure an external provider. An unknown price remains unknown. Graph memory can call other services even when the report model runs locally. The [model and memory explanation](https://rawthoughts.in/rawfish/configure-the-prototype/) follows where those different calls can send data.

In the rebuild, **Simulate** would freeze the configuration and run the exchange round by round. In the workplace case, follow a manager’s explanation and the responses to it. A creator conversation or a public comment uses its own lane’s language. Follow a report’s claim back to events recorded in the run. An exchange quoted in a report may sound plausible without appearing in those records.

**Findings** has three ways into that result: **Read** for the report, **Ask** for questions about its support, and **Analysis** for settings, comparisons and underlying data. The scenario, settings, seeds and model stay with the run. They let you inspect its conditions, although a later model call may produce different wording. [Read the findings](https://rawthoughts.in/rawfish/read-the-findings/) explains how the five claim labels distinguish a source passage, an assumption and a simulated reaction.

<a id="change-one-thing-you-can-account-for"></a>

## Change one thing you can account for

Suppose the workplace team revises the rollout dates. To compare proposals they need both versions and a record of what changed. In the rebuild, **Save** would keep a version of the settings before the run. **Save and re-seed** would prepare a separate run for the same scenario with new random seeds and leave the original available.

To test the rollout dates, change just the dates and use the same sequence of random seeds for both plans. To see how much the results vary under one plan, keep the plan fixed and run it several times with different seeds. Compare the settings first, then the reports and their evidence. A missing report leaves a gap in the comparison. A slider alone cannot show how sensitive the result is to its value; full sensitivity analysis, outside priors and individual-trait editing are later work. In the rebuild, you would compare a direction taken with one left untried by changing one declared thing in the same simulated world. In the prototype, a second version of the proposal gets its own scenario and report. Compare those reports by hand and check the saved settings to see what each run used.

<a id="take-the-question-back-to-the-real-setting"></a>

## Take the question back to the real setting

The rehearsal might expose an exception the policy never addressed or a responsibility that two groups understood differently. The team can revise the proposal, ask affected people about the problem or try a reversible operational change. Generated personas are not a sample of employees; their reactions help identify what to investigate. That is also how a lane earns weight over time: observed outcomes, compared with what its rehearsals proposed, calibrate it.

In a notebook, a team could put a rehearsal beside a calculation of what making the change would cost. Either can come first. The rebuild is designed to run on its own, inside an application that owns the work, or as a service another tool calls. That design gives the swarm of simulated agents, the comparison of alternatives and each lane their own callable interfaces, with components a chat or an application could use to show a run, cohort, claim or comparison beside the work it concerns.

[Pale](https://rawthoughts.in/pale/understand-your-world/#use-connected-applications-for-their-own-strengths) could arrange the rehearsal and calculation without a notebook, or run a rehearsal and follow-up investigation as part of a method for search optimisation or policy review. [Weave](https://rawthoughts.in/weave/) could link the rehearsal to the decision and its discussion. RawFish would keep the run itself. The team would still decide what to change.

The same distinction applies to other decisions. A library considering mandatory appointments might uncover tension between predictable staffing and unplanned access. Service records, conversations and a trial can show whether that tension occurs in practice. A rehearsal about a publication might suggest that an unfamiliar reader misses a qualification; actual reader feedback can test it, while the publisher still decides what to release.


Reading path: [RawFish](https://rawthoughts.in/rawfish/) > [Rehearse a decision](https://rawthoughts.in/rawfish/rehearse-a-decision/)
