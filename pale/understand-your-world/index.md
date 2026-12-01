Title: Introduction to Pale

[Read HTML](https://rawthoughts.in/pale/understand-your-world/)

Rights holder: RawThoughts Enterprises Private Limited

<a id="introduction-to-pale"></a>

# Introduction to Pale

A new coding session begins with a familiar job: explain the project, point the agent to its instructions and make sure it knows how to check a change. When several repositories share a way of working, those explanations can drift apart. Changing the review method in one place leaves you wondering where else it applies.

[Pale](https://rawthoughts.in/pale/) lets you write your world once, and compiles it into the permissions and context the coding tools you already use ask for at every step. The design lets the same description work across coding hosts and models. Start with the local tools for the repositories you already use: choose a method for a responsibility and see what a change would affect.

<a id="what-you-can-use-now"></a>

## Start with a repository

Start with either task using a local source build:

- [Add coding instructions to a repository](https://rawthoughts.in/pale/materialize-repository-guidance/). Review what Pale proposes for Codex or Claude Code, then install it alongside the instructions you already keep there.
- [Inspect your workspace](https://rawthoughts.in/pale/inspect-your-workspace/). Find what applies to a project and compare a proposed edit before changing files.

**Note**

**Today you can try the two local tools above.** Connecting your everyday chat tools and handing work to agents needs a deployed Pale service and its integrations, which are the part being built.

<a id="your-workspace-gives-the-work-its-context"></a>

### Put the responsibility in its setting

Suppose the job is reviewing code. Your workspace says which project the repository serves, who carries the responsibility and which applications are involved. The same description can distinguish your own project from client work, or a repository from the service that runs its code.

When review is a continuing duty, a **role** names that duty separately from whoever performs it. The reviewer can change while the responsibility remains. [The structure a responsibility needs](https://rawthoughts.in/collections/systems/making-a-working-world-intelligible/starting-with-the-duty/) explains when to introduce a role and what a handover should preserve.

A project can run in several settings, each an **execution workspace**. A **machine binding** supplies the paths to files and executables on one computer. If Pale cannot find the checkout, fix its machine binding. If the review belongs to the wrong project, fix that relationship in the workspace. Connecting an application still requires the access that application grants.

<a id="select-procedures-for-the-responsibility"></a>

### Choose how the review should work

A **Package** supplies reusable roles, procedures and policies. Select a code-review procedure for this responsibility, and Pale can turn it into instructions and skills for your coding host. The repository keeps its own build commands and conventions alongside them. After installation, ask the agent to use the guidance on a small task and follow its findings back to the code. The useful question is whether those instructions helped it do the work.

<a id="understand-a-change-before-applying-it"></a>

## See what a changed method affects

Now suppose you choose a different review procedure from a Package you already use. Which responsibilities depend on that choice? [Compare the current and proposed workspaces](https://rawthoughts.in/pale/inspect-your-workspace/#compare-a-candidate-without-applying-it) to find them. A responsibility can depend on the change even when its final settings stay the same; the review shows that connection too.

Preview the comparison to see what would change. When you accept, reject or cancel, Pale returns your decision and leaves both workspaces as they were. If you also want to install different instructions, [read the file plan](https://rawthoughts.in/pale/materialize-repository-guidance/#save-the-plan-before-changing-repositories) before applying it. Seeing how a choice affects the workspace and agreeing to change repository files are separate steps.

<a id="the-connected-work-experience-pale-is-building-toward"></a>

## When the work crosses applications

A code review is one responsibility. An account review might involve several: the customer system holds the account, a reporting tool produces a comparison, and the receiving team decides whether it is useful. A report for the wrong period still needs correction after the tool finishes. Pale’s service is designed to carry that work between applications and bring you back in when it needs your decision.

The design distinguishes asking for advice, handing work to another system, checking progress and requesting a stop. If the reporting tool’s reply goes missing, it may already have acted. Before trying again, Pale would check the application’s records.

The coding host must enforce Pale's permission decisions: a refusal has to prevent the action. [How Pale fits together](https://rawthoughts.in/collections/systems/making-a-working-world-intelligible/architecture/) explains how permission, context and recovery connect the host to Pale's service.

<a id="use-connected-applications-for-their-own-strengths"></a>

### Use connected applications for their own strengths

The design gives [Weave](https://rawthoughts.in/weave/) the organisation’s account and work records. [Scope](https://rawthoughts.in/scope/) would supply the context a task may use, and [Counsel](https://rawthoughts.in/counsel/) would offer judgment and memory assistance. [Reckon](https://causality.in/reckon/) (on Causality) runs the evaluation lab, and its design adds the services for investigating whether a changed method helped. In the shared learning design, Reckon would draw cases from Pale’s genealogy, the history of context: an append-only map of references showing where work came from, what it relied on and what followed, with each record staying in the system that owns it.

In this design, integrated requests for Scope’s context, Counsel’s judgment and Reckon’s evaluations would pass through Pale. Each application would check the caller’s permission and keep responsibility for its own result. Scope is designed to work with Pale, Weave or both. The other products are designed to work alone under their own access rules as well.

[Gazette](https://rawthoughts.in/gazette/) already builds a publication from selected sources without calling Scope, Counsel or Reckon. The design lets Pale arrange the publishing task through Gazette’s interface. Permitted Weave records could become one of the sources Gazette builds from.

<a id="explore-the-whole-picture-with-paleuniverse"></a>

### Explore the whole picture with PaleUniverse

PaleUniverse connects the picture of your world to the source that describes it, and is planned for a coming release. Its first views show your World, open the Source behind it and compare a proposed Change, so you can follow a responsibility back to its declaration. Later views follow work in progress (Now), system health (Doctor) and a result's genealogy: what it relied on, what changed and what followed (Trace).

<a id="related-ideas"></a>

## The question behind the system

[Building a place to think](https://getharsh.in/collections/building-products-and-teams/building-a-place-to-think/) (on getHarsh) explains the motivation: returning to work without having to reconstruct its context each time. Structure takes effort to prepare and maintain, so [the cost of understanding](https://rawthoughts.in/collections/systems/making-a-working-world-intelligible/the-cost-of-understanding/) asks whether it repays that effort. [Improving the system between runs](https://rawthoughts.in/collections/systems/making-a-working-world-intelligible/improving-the-system-between-runs/) follows how results could inform a change to the method.

[MONAD](https://causality.in/monad/) (on Causality) studies what descriptions preserve and when they need to change. [MUON](https://causality.in/muon/) (on Causality) and [HENA](https://causality.in/hena/) (on Causality) explore adaptive units and their collective organisation. These research questions connect to Pale's ambition, and the tools you can use today work with an explicit workspace.

[Harsh Joshi](https://getharsh.in/about/) (on getHarsh) is Pale’s author, and RTEPL owns the project. The release plan sets out two profiles of the same community code, with the same rights: Bare selects the smallest working set of parts, and Curated assembles a reference selection of connected products.

<a id="choose-your-next-step"></a>

## Build an integration

To embed or extend Pale, read the [developer architecture](https://docs.rawthoughts.in/pale/architecture) or [choose an SDK](https://docs.rawthoughts.in/pale/sdks). For the first repository task, return to [adding coding instructions](https://rawthoughts.in/pale/materialize-repository-guidance/) with a repository you control.


Reading path: [Pale](https://rawthoughts.in/pale/) > [Introduction to Pale](https://rawthoughts.in/pale/understand-your-world/)


Source code for [Pale](https://github.com/getHarshOnline/pale) is credited to [Harsh Joshi](https://getharsh.in/about/).
