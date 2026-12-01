Title: Understand the retrieval modes

[Read HTML](https://rawthoughts.in/scope/strict-and-model-assisted-context/)

Rights holder: RawThoughts Enterprises Private Limited

<a id="understand-the-retrieval-modes"></a>

# Understand the retrieval modes

An order number gives you something exact to look up. Finding the right maintenance instructions may take a search for related words, such as “servicing.” In Scope’s design, strict mode searches by reference, words and links. Full mode can also draw on a model to find related wording.

<a id="an-exact-reference-and-a-related-idea-need-different-help"></a>

## When each mode helps

Strict mode can find the approved order revision by reference, or a report through its words and links. Full mode can also connect “maintenance” in the question to “servicing” in the instructions.

| Mode | How it finds context | Model-generated material |
| --- | --- | --- |
| Strict | Reference and keyword lookup, links between permitted records, and fixed rules | Excludes summaries, embeddings and inferred links made by a model |
| Full | The same methods, with model-assisted search or reranking from [Counsel](https://rawthoughts.in/counsel/) | Keeps source and model references with embeddings, candidate links and summaries so they can be refreshed or removed |

Both modes check which records the task may use before searching. Finding a related passage cannot make a restricted record available, and neither mode can invent the missing arrival estimate in the [equipment-order example](https://rawthoughts.in/scope/context-for-a-task/).

<a id="if-the-model-service-is-unavailable"></a>

## If the model service is unavailable

A request can allow a fallback to strict retrieval. Scope identifies that change in the answer, and you can still find the order by reference or search the permitted records by keyword. If the request requires full mode, it must fail rather than silently supply a different kind of answer.

**Tip**

**Try a narrower question if related ideas are not being found.** An exact phrase or reference may be enough. You can also ask the source owner where to look; increasing the answer's size cannot replace the unavailable search method.

<a id="connect-model-assistance-with-permission"></a>

## Connect model assistance with permission

In the integrated setup, [Pale](https://rawthoughts.in/pale/) checks the request and permission to send the selected records, then connects to Counsel's memory host, the service that gives full mode its model assistance. When Scope works with Weave alone, it runs without Pale's background service and decides who may retrieve from it under its own grants. For full mode it loads Pale's Counsel port as a library. That port is the interface Pale itself uses to reach Counsel, and through it Scope calls the memory host named in Scope’s configuration, whether local or remote.

Permission to retrieve a report and permission to send it to a model are separate. The memory host checks the caller, the selected model profile and whether these records may be processed for this owner, relationship and purpose. It also checks the budget and any withdrawal of permission. Scope checks the returned material before adding it to a retrieval snapshot and again before use.

Counsel's memory and judgment hosts have separate profiles, models, caches and permissions. Connecting the memory host does not enable the judgment host.

<a id="check-what-a-cached-summary-describes"></a>

## Check what a cached summary describes

Suppose full mode summarised supplier report revision 7 as a partial delivery. Revision 8 then confirms the rest has arrived. The summary's bytes have not changed, but it can no longer answer today's delivery question.

Permission can change even when the report does not. If the owner withdraws permission for model processing, Scope cannot keep supplying the old summary under that withdrawn permission. Retiring the model profile that produced it also stops new use. Restoring an old index or backup cannot undo either change.

To make those checks, Scope keeps the summary connected to its source revision, the memory host and model profile, and the particular processing request that produced it. The earlier answer may remain evidence of what was known then, subject to its retention and deletion rules.

**Warning**

**A cached summary still needs permission for model-generated material.** If the host becomes unavailable, an allowed strict fallback uses the source reports directly. It excludes summaries, embeddings and model-inferred links before selecting candidates; their age does not make them model-free.

The [developer mode explanation](https://docs.rawthoughts.in/scope/concepts#scope-works-with-no-model-at-all) describes that separation. Either mode still needs to preserve the approved revision, the reported delivery and the unanswered question, as the [order example](https://rawthoughts.in/scope/context-for-a-task/) shows.


Reading path: [Scope](https://rawthoughts.in/scope/) > [Understand the retrieval modes](https://rawthoughts.in/scope/strict-and-model-assisted-context/)


Source code for [Scope](https://github.com/getHarshOnline/scope) is credited to [Harsh Joshi](https://getharsh.in/about/).
