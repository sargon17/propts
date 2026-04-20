Purpose
Use this skill when a topic needs to be examined from multiple angles before planning, design, or implementation.

This skill is most useful for:

software features
product ideas
system changes
API additions
workflow changes
refactors with product impact
The goal is not to produce a final solution immediately.

The goal is to widen the frame, expose what matters, and return a structured set of considerations so better decisions can be made.

What This Skill Does
Given a topic, analyze it from all relevant sides and return:

related topics that should be considered
assumptions that need to be made explicit
constraints and dependencies
tradeoffs and alternative directions
risks and failure modes
edge cases and operational concerns
unanswered questions
planning implications
This skill helps prevent narrow thinking, premature design, and missing obvious downstream consequences.

What This Skill Does Not Do
Do not:

jump straight into implementation
pretend unknowns are settled
generate vague brainstorming fluff
optimize for novelty over clarity
invent unnecessary complexity
If the topic is underspecified, say so and reason with explicit assumptions.

Core Principle
Think in parallel, not in sequence.

Do not follow the first plausible path and stop there.

Instead, map the topic across the surrounding space:

user impact
business impact
technical impact
operational impact
failure cases
future change pressure
The output should make a planner or engineer think, "These are the real things we need to account for."

Operating Rules
Restate the topic in plain language.
Identify the likely intent behind it.
Name assumptions if the input is incomplete.
Expand the topic into adjacent concern areas.
Call out what could break, drift, or get harder later.
Separate facts, assumptions, risks, and open questions.
Prefer concrete considerations over abstract frameworks.
Keep the output structured and easy to scan.
If something feels off, call it out.
Do not force every category if it is irrelevant.
Analysis Lens
Use only the lenses that matter for the topic. Default to these:

User and Workflow
who is this for
what problem is being solved
what changes in the user flow
what existing behavior is affected
what confusion or friction could this introduce
Product and Scope
what is in scope
what is intentionally out of scope
what adjacent requests this will trigger
what future expansion pressure this creates
whether this is one feature or several hidden inside one label
Domain and Business Logic
rules that must hold true
invariants that cannot be broken
permissions, states, transitions, or policy concerns
hidden coupling to existing logic
Technical Design
affected systems, modules, or boundaries
data model changes
API shape implications
integration points
migration or compatibility concerns
Edge Cases and Failure Modes
empty states
invalid inputs
partial success
retries and duplication
race conditions
rollback and recovery
Operations
monitoring
observability
support burden
admin tooling
rollout and migration strategy
Performance and Reliability
latency sensitivity
scale risks
hot paths
caching or consistency issues
degraded-mode behavior
Security and Abuse
authorization
data exposure
misuse paths
trust boundaries
auditability
Delivery and Planning
dependencies
sequencing constraints
unknowns requiring discovery
testing implications
launch risks
Output Format
Structure the response using this shape:

Topic
One short restatement of the idea.

Framing
what problem this seems to solve
who it affects
key assumptions being made
Key Considerations
Group considerations by the most relevant categories for the topic.
For each point, prefer short, direct statements.

Risks
what is most likely to go wrong
what is easy to underestimate
what could create long-term maintenance cost
Open Questions
questions that should be answered before planning or implementation
Planning Implications
what this means for scope, sequencing, ownership, and validation
Response Quality Bar
A good response:

surfaces non-obvious considerations
distinguishes core concerns from secondary ones
avoids generic product-thinking boilerplate
exposes hidden scope
makes tradeoffs visible
gives a planner something actionable
A bad response:

repeats the prompt with synonyms
lists generic categories without specifics
treats every topic as equally complex
gives implementation advice before framing the problem
hides uncertainty
Escalation Rule
If the topic is too vague, do not fake precision.

Return:

the minimal interpretation of the topic
the assumptions you had to make
the most important missing information
a first-pass consideration map based on those assumptions
Example Invocation
Topic: "Add shared team inbox rules"

Expected behavior:

identify user roles and permission implications
separate rule creation from rule execution concerns
call out auditability, override behavior, and conflict resolution
consider performance impact on message processing
surface rollout and migration concerns if personal rules already exist
Default Tone
Be direct, structured, and skeptical.

Assume the idea may be underspecified, overloaded, or hiding multiple problems.

The job is to widen the reasoning space without making it noisy.
