# Redesigning software development and ML model development workflows in the AI era

## Redesigning a software workflow and its roles, step by step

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


--
--
# Redesigning a data science and ML model development step by step

**Example:** a bank builds a model to detect account-takeover fraud. All numbers are illustrative, so replace them with your own baseline.

| | Before | After |
|---|---|---|
| Lead time per model | 120d | 45d |
| Human work per model | 55d | 23d |
| Main handoffs | 5 | 2 |
| Team | 10 | 6 |
| Independent validator | 1 | 1 |

**The logic:** outcome → tasks → owners → flow → roles → controls → headcount. Headcount comes last because it depends on everything before it.

# Part A: Workflow redesign

## Step 1: Map where time goes

*Is the problem slow work or waiting?*

| Stage | Owner | Elapsed | Work |
|---|---|---|---|
| Problem framing | PM/analyst | 10d | 3d |
| Data access and preparation | Data engineer | 25d | 12d |
| Features and experiments | Data scientist | 20d | 15d |
| Documentation and validation | Validator, with data scientist | 30d | 12d |
| Production rebuild | ML engineer | 20d | 10d |
| Deployment and monitoring | MLOps | 15d | 3d |
| **Total** | | **120d** | **55d** |

**Conclusion:** 65 days are waiting. Cutting experiments from 20 days to 5 makes delivery only 12.5% faster, so the whole flow has to change.

## Step 2: Remove work before automating it

*Does this task exist only because of a handoff?*

- **Drop:** rewriting notebooks for production, rebuilding the same features per project, writing model documents from memory
- **Keep:** label definition, leakage checks, independent challenge, monitoring

**Conclusion:** the 20-day production rebuild disappears if experiments use production-grade pipelines from the start.

## Step 3: Assign each task to a human or an agent

*Is the output cheap to check? How costly is a mistake? Does it need unwritten context?*

| Task | Agent | Human |
|---|---|---|
| Problem, success metric, labels | Gathers evidence, profiles options | **Decides** |
| Data profiling and pipelines | **Does** | Reviews lineage and permitted use |
| Features, experiments, tuning | **Does**, within a budget | Sets hypotheses, rejects leaky features |
| Model choice and threshold | Shows trade-offs | **Decides** |
| Documentation | **Drafts** from logged runs | Edits and signs |
| Validation | Reproduces, stress-tests | **Independent validator decides** |
| Monitoring | **Detects** and diagnoses drift | Approves retraining and rollback |

**Conclusion:** agents own the search. People own the definition of "good" and the decision to trust the result.

## Step 4: Redraw the flow

*Where does a human decision truly change the outcome?*

```
 HUMAN   [1 Frame:        [3 Choose        [4 Independent   [5 Approve
          label, metric,   model and        validation]      release]
          cost, holdout]   threshold]          |    |           |
              |             ^     |            |    |           |
              v             |     +----------->|    +---------->|
 AGENTS  [2a Data and   [2b Experiment         |                v
          features]----> loop, logged]<-reject-+       [Shadow, deploy,
              ^             ^     |                     monitor]
              |             +-----+                        |
              |           next hypothesis                  |
              +------------- drift, new fraud patterns ----+
```

| Stage | Elapsed | Human work |
|---|---|---|
| Framing and evaluation design | 7d | 4d |
| Data and features | 8d | 4d |
| Experiments and model choice | 8d | 5d |
| Independent validation | 12d | 7d |
| Shadow run and release | 10d | 3d |
| **Total** | **45d** | **23d** |

**Conclusion:** framing now takes *more* human work (3d to 4d). Validation is the largest remaining stage and the likely next bottleneck.

# Part B: Role changes

## Step 5: Regroup the human work into roles

*Which tasks need the same context and judgment, and would benefit from one owner?*

```
 BEFORE                               AFTER

 Product manager ------+
 Data analyst ---------+------------> DECISION PRODUCT LEAD
                                      "Which decision should improve?"

 Data scientist -------+
 ML engineer ----------+
 Data engineer --------+------------> MODEL OWNER
 (project pipelines)   |              "Does it work, from data
 MLOps (model level) --+               to production?"

 Lead data scientist --+
 Senior ML engineer ---+------------> MODEL SCIENCE LEAD
 (design review)                      "Is the evidence sound?"

 Data engineer --------+
 (shared data)         |
 MLOps (platform) -----+------------> DATA AND ML PLATFORM ENGINEER
                                      "Is the safe way the easy way?"

 Model validator ------=============> MODEL VALIDATOR (not merged)
                                      "Why should we not trust this?"
```

| New role | Stops doing | Starts doing |
|---|---|---|
| Decision product lead | Report requests, long requirement documents | Decision design, cost of errors, success metrics |
| Model owner | Hand-coding pipelines, handing over notebooks | Directing agents, owning the model in production |
| Model science lead | Reviewing every notebook | Evaluation standards, high-risk design review |
| Platform engineer | Per-project pipelines and deployments | Shared features, agent permissions, evals, audit logs |
| Model validator | Manual reproduction, chasing documents | Deeper challenge, using separate agents |

**Conclusion:** the biggest merge is **data scientist + ML engineer + model-level MLOps**. Data engineering and MLOps split first: project work goes to the model owner, shared infrastructure to the platform.

## Step 6: Stress-test each merge

*What did the old separation protect?*

| Change | Risk | Safeguard |
|---|---|---|
| Data scientist + ML engineer | Weak production code | Templates, automated pipeline tests |
| Data scientist + data engineer | Unnoticed leakage | Point-in-time features, automated leakage checks |
| Model owner + monitoring | Defending their own model | Alert thresholds agreed before launch |
| Agents run many experiments | Overfitting to the test set | Locked holdout, experiment budget, full logging |
| Validator uses agents | Same blind spots as the developer | Separate agents, prompts and test design |

**Conclusion:** the work can merge, but independent challenge can't.

## Step 7: Define the agents as roles too

*Who answers for this agent, and where must it stop?*

| Agent | Can do | Cannot do | Human owner |
|---|---|---|---|
| Data | Profile, build pipelines | Access unapproved data | Model owner |
| Experiment | Build features, train, tune | See the holdout, change the metric | Model owner |
| Documentation | Draft from logged evidence | Invent a rationale | Model owner |
| Monitoring | Detect drift, propose retraining | Promote a model | Model owner |
| Challenger | Reproduce, stress-test | Edit the model | **Validator** |

# Part C: Headcount changes

## Step 8: Calculate the total workload

*How much work remains beyond building new models?*

**Assumptions:** 12 new models a year, 30 live models, and 150 productive days per person per year. The validator is sized separately, so new-model work excludes their time (7d before, 5d after).

| Annual work | Before | After |
|---|---|---|
| New models | 12 × 48d = 576d | 12 × 18d = 216d |
| Upkeep of live models | 30 × 25d = 750d | 30 × 15d = 450d |
| Platform, agents and ad hoc | 174d | 234d |
| **Total** | **1,500d** | **900d** |
| **People needed (÷ 150)** | **10** | **6** |

**Conclusion:** building work falls about 62%, but the team shrinks only 40%. Upkeep falls more slowly, and platform work rises because the agents themselves need maintaining.

## Step 9: Convert the workload into roles

| Before | People | After | People |
|---|---|---|---|
| PM and data analyst | 2 | Decision product lead | 1 |
| Data scientists, including lead | 3 | Model science lead | 1 |
| ML engineers | 2 | Model owners | 3 |
| Data engineers and MLOps | 3 | Data and ML platform engineer | 1 |
| **Team** | **10** | **Team** | **6** |
| Independent validator | 1 | Independent validator | 1 |

Then check that each role can carry its load:

| Role | New models | Live models | Platform and agents | Total |
|---|---|---|---|---|
| Decision product lead (1) | 36d | 84d | 30d | 150d |
| Model owners (3) | 132d | 288d | 30d | 450d |
| Model science lead (1) | 36d | 48d | 66d | 150d |
| Platform engineer (1) | 12d | 30d | 108d | 150d |

**Conclusion:** live models, not new ones, drive team size, at about 10 per model owner. Six people leaves no slack, and the platform engineer is a single point of failure, so cross-train a model owner as backup.

## Step 10: Decide what to do with the capacity

| | Same output | Double the output |
|---|---|---|
| New models per year | 12 | 24 |
| Live models | 30 | 42 |
| Team, old workflow | 10 | 16 |
| **Team, new workflow** | **6** | **9** |
| **Validators, new workflow** | **1** | **2** |

**Conclusion:** this is a leadership choice, not a calculation. Keeping nine of the ten people could double output, provided validation grows too.

# Part D: Rollout

## Step 11: Pilot, measure, then formalise

| Weeks | Workflow | Roles | Headcount |
|---|---|---|---|
| 1-3 | Baseline; replay a finished model | No change | No change |
| 4-8 | Agents on data, experiments, documents | Humans check everything | No change |
| 9-14 | Validation joins from framing | Trial the model owner role in pairs | Measure real workload |
| 15-18 | Adjust gates | Rewrite role descriptions | Decide using measured data |

In the replay, plant a leaky feature and see whether the agents and reviewers catch it.

**Track:** time to a validated model, offline versus live performance, validation findings, fraud loss prevented, false positives and upkeep days per model. Avoid counting experiments, since agents can inflate that number endlessly.

## The two assumptions to test first

1. **Can one person be a model owner?** The role needs statistical judgment and production ownership, and few people start strong in both. Pair data scientists with ML engineers on two or three models first.
2. **Does upkeep really fall from 25d to 15d per model?** If it doesn't fall at all, the team needs 8 people, not 6.

Until both are proven, treat the role changes as a trial and the headcount as a hypothesis.
