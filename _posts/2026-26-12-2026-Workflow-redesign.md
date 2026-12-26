# Redesigning a software workflow and its roles, step by step

**Example:** a bank adds "dispute a card transaction" to its mobile app. All numbers are illustrative.

**The logic:** outcome → tasks → owners → flow → roles → controls. Roles come late because they should follow from the work.

## Step 1: Map where time goes

*Question: is the problem slow work or waiting?*

| Stage | Owner | Elapsed | Work |
|---|---|---|---|
| Requirements | PM/BA | 5d | 1d |
| Design | Architect | 4d | 1d |
| Code | Developers | 5d | 4d |
| Review | Peer developer | 3d | 0.5d |
| Test | QA | 5d | 2d |
| Release | DevOps | 3d | 0.5d |
| **Total** | | **25d** | **9d** |

**Conclusion:** 16 of the 25 days are waiting, spread across 5 handoffs. Cutting coding from 5 days to 1 still leaves 21 days, so a coding agent alone won't fix this.

## Step 2: Remove work before automating it

*Question: does this task exist only because of a handoff?*

- **Drop:** long requirement documents, status meetings, test handover notes, deployment tickets
- **Keep:** decisions, verification and controls

**Conclusion:** automating a handover document is wasted effort if the handover can disappear.

## Step 3: Assign each task to a human or an agent

*Questions: is the output cheap to check? How costly is a mistake? Does it need unwritten context?*

| Task | Agent | Human |
|---|---|---|
| Scope and priorities | Gathers evidence | **Decides** |
| Spec and acceptance tests | **Drafts** | Edits and approves |
| Architecture | Offers options | **Decides** |
| Code, tests, pipeline and infrastructure code | **Does** | Directs and spot-checks |
| Low-risk review | **Does** | Samples |
| Money movement and data access review | Assists | **Decides** |
| Production release | Prepares and executes | **Approves** |
| Monitoring and triage | **Does** | Decides on major incidents |

**Conclusion:** agents take most of the execution, while people keep intent, judgment and accountability.

## Step 4: Redraw the flow

*Question: where does a human decision truly change the outcome?* Put gates only there.

```
 HUMAN    [1 Intent] --> [2 Approve    [4 Risk      [5 Approve
              |           spec+design]  review]      release]
              |             ^    |        ^   |         |
              v             |    v        |   +-------->|
 AGENTS   [Draft spec,------+  [3 Build,--+             v
           tests, design]       test, scan]         [Deploy, monitor]
              ^                  ^      |               |
              |                  +-fail-+               |
              +---------- production learnings ---------+
```

| Stage | Elapsed | Human work |
|---|---|---|
| Intent and spec | 2d | 1d |
| Design approval | 1d | 0.5d |
| Build and verify | 1d | 0.5d |
| Risk review | 1d | 1d |
| Release | 1d | 0.5d |
| **Total** | **6d** | **3.5d** |

**Conclusion:** the remaining human work is mostly deciding and checking, which no longer matches the old job boundaries.

## Step 5: Regroup the human work into roles

*Question: which tasks need the same context and judgment, and would benefit from one owner?*

Old roles were split by **skill**. Agents make adjacent skills cheaper, so roles can now form around **decisions**.

```
 BEFORE                             AFTER

 PM ----------------+
 Business analyst --+-------------> PRODUCT BUILDER
 UX (routine) ------+               "Are we solving the right problem?"

 Frontend dev ------+
 Backend dev -------+
 QA (execution) ----+-------------> PRODUCT ENGINEER
 DevOps (app level)-+               "Does it work, and keep working?"

 Architect ---------+
 Lead developer ----+-------------> TECH LEAD
 QA (strategy) -----+               "Is it sound and safe enough?"

 DevOps (platform) -+
 SRE ---------------+-------------> PLATFORM ENGINEER (shared)
 Security tooling --+               "Is the safe way the easy way?"
```

**Conclusion:** some roles **split before they merge**. DevOps divides into app-level work, which the product engineer absorbs, and platform work, which becomes more specialised. QA divides the same way.

## Step 6: Stress-test each merge

*Question: what did the old separation protect?*

| Merge | Risk | Safeguard |
|---|---|---|
| Developer + QA | Marking your own homework | Tests approved with the spec; separate test agent |
| Developer + DevOps | One person writes and releases | Second approver or enforced pipeline gate |
| Developer + on-call | Overload | Limit services per squad; automatic rollback |
| Architect + lead | Lead becomes the bottleneck | Standards encoded as rules; review only high-risk changes |

**Conclusion:** merge the *work*, but keep the *approval* independent. In a bank, that is usually a control requirement.

## Step 7: Define the agents as roles

*Question: who answers for this agent, and where must it stop?*

| Agent | Can do | Cannot do | Human owner |
|---|---|---|---|
| Spec | Draft specs and edge cases | Approve scope | Product builder |
| Coder | Branch, code, open PR | Merge, change acceptance tests | Product engineer |
| Verifier | Test, scan, block a PR | Edit the code it checks | Tech lead |
| Release and monitoring | Deploy approved builds, roll back | Approve releases | Product engineer |

The platform engineer sets permissions, cost limits and audit logs for all four.

## Step 8: Size the team

*Question: how much does the workload really fall?*

| Before | After |
|---|---|
| 2 PM/BA | 1 product builder |
| 4 developers, 2 QA | 3 product engineers |
| 1 DevOps | 0.25 platform engineer |
| 1 architect/lead | 1 tech lead |
| **10 people** | **5.25 people** |

Work per feature falls about 61%, but the team shrinks only about 48%. Support, incidents, learning and coordination don't shrink at the same rate. The freed capacity can form a second squad or clear the backlog.

## Step 9: Pilot, measure, then formalise

| Weeks | Action |
|---|---|
| 1-2 | Baseline one squad |
| 3-6 | Introduce agents; humans approve everything |
| 7-10 | Add risk tiers, remove handoffs, trial merged roles |
| 11-12 | Rewrite job descriptions from what people actually do |

Track lead time, escaped defects, rework, review queue length and on-call load. Expand agent autonomy only while escaped defects stay flat or fall. Protect junior development with verification work, debugging and some tasks without agents.

## Summary

| | Before | After |
|---|---|---|
| Lead time | 25d | 6d |
| Human work per feature | 9d | 3.5d |
| Handoffs between people | 5 | 2 |
| Roles organised around | Skills | Decisions |
| Human contribution | Producing | Directing and verifying |

**The least certain step is 5.** The task split can be tested in weeks, but whether one person can sustain build, test, deploy and on-call depends on your platform's maturity. Trial that merge before putting it in an org chart.
