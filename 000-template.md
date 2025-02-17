title: <Name Of The Proposal>
id: <the next available number>
status: <draft|submitted|accepted|withdrawn|deprecated>
discussion: https://issues.guix.gnu.org/<number assigned by issue tracker>
authors: <Author Name>
sponsors: <Sponsor Name>
date: <date when the discussion period starts>
SPDX-License-Identifier: CC-BY-SA-4.0 OR GFDL-1.3-no-invariants-or-later
---

# Summary

A one-paragraph explanation: motivation and proposed solution.

# Motivation

Describe the problem(s) this GCD attempts to address as clearly as possible
and optionally give an example.  Explain how the status quo is insufficient or
not ideal.

# Detailed Design

Main part.  The sections compares this solution to other options, including
the status quo, and describes the various tradeoffs in this space.  Explain
details, corner cases, provide examples.  Explain it so that someone familiar
can understand.

It is best to exemplify, including with contrived examples. If the Motivation
section describes something that is hard to do without this proposal, this is
a good place to show how easy that thing is to do with the proposed solution.

## Cost of Reverting

This section explains the impact on users and/or community members of the
proposed change, and estimates the effort it would take to revert it.

For code changes, assess the expected impact on existing code or processes on
the following scale:

0. No incompatibility
1. Incompatible only in extremely rare cases (corner cases)
2. Incompatible in rare cases (only visible to advanced users)
3. Unavoidable incompatibility (affecting most)

Describe the migration path and consider how to follow the Deprecation Policy
of the project.

For non-coding activities such as processes of the project, similarly explain
what impact they will have on workflows.

How will your proposed change evolve over time?  What is the cost of changing
or reverting the approach later?

# Drawbacks and Open Issues

At submission time, be upfront about open issues so others in the community
can help.

At the end of the process, this section might be empty.  If not, please be
explicit with the known issues and potential directions to address them.
