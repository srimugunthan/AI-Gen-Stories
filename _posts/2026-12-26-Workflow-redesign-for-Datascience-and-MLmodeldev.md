# Redesigning the data science and model development workflow

**Example:** a bank builds a model to detect account-takeover fraud. All numbers are illustrative.

**What bus factor changes:** the efficient team is 6 people, but four of its five roles then depend on one person. Adding backups takes the recommended team to **7**.

## The thought process

Each question uses the answers before it.

```
 1. DIAGNOSE     Where does the time go?
        v
 2. ALLOCATE     Which work should exist, and who should do it?
        v
 3. FLOW         Where must a human decide?
        v
 4. ROLES        Which decisions belong with one person?
        v
 5. RACI         Who answers for each activity?
        v
 6. BUS FACTOR   What stops if that person is away?
        v
 7. HEADCOUNT    How many people does that take?
        v
 8. PILOT        Which assumptions could be wrong?
```

Three facts about model development shape every answer:

- **Wrong work can look right.** A leaky model gets an excellent AUC.
- **The path is uncertain.** Experiments may show the model isn't worth building.
- **Validation must be independent**, so some roles can't merge.

## 1. Diagnose: where does the time go?

| Stage | Owner | Elapsed | Work |
|---|---|---|---|
| Problem framing | PM/analyst | 10d | 3d |
| Data access and preparation | Data engineer | 25d | 12d |
| Features and experiments | Data scientist | 20d | 15d |
| Documentation and validation | Validator, with data scientist | 30d | 12d |
| Production rebuild | ML engineer | 20d | 10d |
| Deployment and monitoring | MLOps | 15d | 3d |
| **Total** | | **120d** | **55d** |

**So:** 65 days are waiting. Cutting experiments from 20 days to 5 saves only 12.5%, so we redesign the flow rather than speed up one stage.

## 2. Allocate: which work should exist, and who should do it?

**First remove** work that exists only because of handoffs: the production rebuild, duplicate features and documents written from memory.

**Then assign** what remains. Agents suit work that is cheap to check, reversible and well documented.

| Agents do | Agents support, humans decide | Humans only |
|---|---|---|
| Data profiling and pipelines | Problem and success metric | Holdout custody |
| Feature code, experiments, tuning | Label definition | Release approval |
| Drafting documents from logged runs | Model choice and threshold | Agent permissions |
| Deployment and drift detection | Validation judgment | |

**So:** agents own the search. People own the definition of "good" and the decision to trust the result.

## 3. Flow: where must a human decide?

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

**So:** framing takes more human work than before, and validation becomes the likely bottleneck.

## 4. Roles: which decisions belong with one person?

Old roles were grouped by skill. New ones are grouped by the question they answer.

| New role | Question it answers | Formed from |
|---|---|---|
| **Decision product lead** | Which decision should improve? | PM + data analyst |
| **Model owner** | Does it work, from data to production? | Data scientist + ML engineer + project data engineering + model-level MLOps |
| **Model science lead** | Is the evidence sound? | Lead data scientist + senior ML design review |
| **Platform engineer** | Is the safe way the easy way? | Shared data engineering + MLOps platform |
| **Model validator** | Why should we not trust this? | Unchanged, not merged |

Each merge also removes a natural check, which needs replacing:

| Check lost | Replacement |
|---|---|
| ML engineer catching weak code | Templates, automated pipeline tests |
| Data engineer catching leakage | Point-in-time features, leakage checks |
| MLOps judging the model neutrally | Alert thresholds agreed before launch |
| Natural limit on experiments | Locked holdout, experiment budget, full logging |

## 5. RACI: who answers for each activity?

**R** does the work, **A** is accountable (one per row), **S** supports with evidence, **C** is consulted, **I** is informed.

### Before

| Activity | PM | Analyst | Data eng | Data scientist | Lead DS | ML eng | MLOps | Validator |
|---|---|---|---|---|---|---|---|---|
| 1. Problem and metric | **A/R** | R | - | C | C | I | - | I |
| 2. Label definition | C | R | C | R | **A** | - | - | I |
| 3. Holdout custody | - | - | - | **A/R** | I | - | - | - |
| 4. Data and pipelines | I | C | **A/R** | C | I | - | - | - |
| 5. Features and experiments | I | C | C | R | **A** | I | - | - |
| 6. Model choice, threshold | C | C | - | R | **A** | C | I | I |
| 7. Documentation | I | - | C | R | **A** | C | - | I |
| 8. Independent validation | I | - | - | C | C | - | - | **A/R** |
| 9. Production rebuild | - | - | C | C | I | **A/R** | C | - |
| 10. Release approval | **A** | - | - | C | C | R | C | C |
| 11. Deployment | I | - | - | I | - | R | **A/R** | - |
| 12. Monitoring | I | - | - | C | - | C | **A/R** | I |
| 13. Retraining, rollback | C | - | - | R | **A** | R | R | C |

### After

| Activity | Decision product lead | Model owner | Model science lead | Platform engineer | Validator | Agents |
|---|---|---|---|---|---|---|
| 1. Problem and metric | **A/R** | C | C | - | C | S |
| 2. Label definition | C | R | **A** | - | C | S |
| 3. Holdout custody | - | I | **A** | R | C | - |
| 4. Data and pipelines | I | **A/R** | I | C | - | R |
| 5. Features and experiments | I | **A/R** | C | C | - | R |
| 6. Model choice, threshold | C | R | **A** | - | I | S |
| 7. Documentation | I | **A/R** | C | - | I | R |
| 8. Independent validation | I | C | C | - | **A/R** | R* |
| 9. Production rebuild | *Removed* | | | | | |
| 10. Release approval | **A** | R | C | C | C | I |
| 11. Deployment | I | **A** | - | C | I | R |
| 12. Monitoring | I | **A/R** | C | C | I | R |
| 13. Retraining, rollback | C | **A/R** | C | I | C | R |
| 14. Agent permissions, evals (new) | I | C | C | **A/R** | C | - |

*\*Only a challenger agent that reports to the validator.*

**So:** agents are never accountable, and the model owner never approves alone. Release approval may sit with a model risk committee in your bank. If so, move that **A**.

## 6. Bus factor: what stops if that person is away?

Bus factor is the number of people who must be unavailable before work stalls. A bus factor of 1 is a single point of failure.

**Merging roles cuts both ways.** Each model owner understands the whole chain, so less knowledge is lost between specialists. But fewer people hold more of it.

| Role in the 6-person design | People | Bus factor | What stops |
|---|---|---|---|
| Decision product lead | 1 | **1** | Framing, release approval |
| Model science lead | 1 | **1** | Labels, holdout, model choice |
| Platform engineer | 1 | **1** | Agent permissions, shared pipelines |
| Validator | 1 | **1** | Every release |
| Model owner, as a role | 3 | 3 | Work slows but continues |
| Model owner, per model | 1 | **1** | Drift response on about 10 live models |

The last two rows show the trap: the role looks safe, but **each individual model still depends on one person**.

**Name a backup without breaking independence:**

| Role | Backup | Limit |
|---|---|---|
| Decision product lead | A model owner for framing; a senior business owner for release approval | Model owners never approve releases |
| Model science lead | A senior model owner | Never for a model they own or back up |
| Platform engineer | A cross-trained model owner | Permission changes to their own agents need a second approver |
| Validator | A validator from another team | Never someone from the model team |
| Model owner | A named secondary owner for each model | Must have run a retraining or rollback on it |

**Agents create their own bus factor:**

- **Hidden knowledge:** prompts, evals and agent settings belong in version control, not one person's laptop.
- **Vendor dependence:** keep a tested alternative model or a manual runbook for monitoring and rollback.
- **Fading skills:** if only agents have ever done a task, nobody can take over. Do it by hand periodically.

**So:** a backup counts only once that person has actually done the job. Reaching a bus factor of 2 takes time, which must be in the headcount.

## 7. Headcount: how many people does that take?

**Per model**, the 23 days of human work split like this:

| Stage | Product lead | Model owner | Science lead | Platform | Validator | Total |
|---|---|---|---|---|---|---|
| Framing | 1.5 | 1 | 1 | - | 0.5 | 4 |
| Data and features | - | 3.5 | - | 0.5 | - | 4 |
| Experiments | 0.5 | 3.5 | 1 | - | - | 5 |
| Validation | - | 2 | 0.5 | - | 4.5 | 7 |
| Release | 1 | 1 | 0.5 | 0.5 | - | 3 |
| **Total** | **3** | **11** | **3** | **1** | **5** | **23** |

**Per year**, assume 12 new models, 30 live models and 150 productive days per person. The validator is counted separately.

| Work | Before | After, lean | After, resilient |
|---|---|---|---|
| New models | 576d | 216d | 216d |
| Live model upkeep | 750d | 450d | 450d |
| Platform, agents, ad hoc | 174d | 234d | 234d |
| Backup cover | *Not planned* | 0d | 150d |
| **Total** | **1,500d** | **900d** | **1,050d** |
| **People** | **10** | **6** | **7** |

The 150 days of backup cover are:

| Backup work | Days |
|---|---|
| Secondary owners on live models (30 × 2d) | 60d |
| Secondary owners on new models (12 × 1d) | 12d |
| Shadowing three single-person roles (3 × 16d) | 48d |
| Agent failure and manual drills | 30d |

| Role | Before | Lean | **Resilient** |
|---|---|---|---|
| PM, data analyst → Decision product lead | 2 | 1 | **1** |
| Lead data scientist → Model science lead | 1 | 1 | **1** |
| Data scientists, ML engineers → Model owners | 4 | 3 | **4** |
| Data engineers, MLOps → Platform engineer | 3 | 1 | **1** |
| **Team** | **10** | **6** | **7** |
| Validator | 1 | 1 | **1 + named external backup** |
| Single-person roles with no backup | 5 of 8 | 4 of 5 | **0 of 5** |

**So:** the seventh person is a **fourth model owner**, because model owners supply most of the backups. Each then has 7 or 8 live models instead of 10. Backup keeps critical work moving, but doesn't replace the absent person's full capacity.

If you want growth instead of savings, about **10 people and 2 validators** could deliver twice as many new models with backups in place.

## 8. Pilot: which assumptions could be wrong?

| Assumption | Test | If it fails |
|---|---|---|
| Upkeep falls from 25d to 15d per model | Measure on live models | Team is 9, not 7 |
| One person can be a model owner | Pair data scientists with ML engineers on 2-3 models | Keep two roles in one squad |
| Humans catch bad agent output | Replay an old model with a planted leaky feature | Hold back agent autonomy |
| Backups really work | Planned two-week absence for each key role | Not a bus factor of 2 yet; extend shadowing |
| Validation can keep pace | Track the queue | Add a validator before more models |

| Weeks | Action |
|---|---|
| 1-3 | Baseline, replay test, list single points of failure |
| 4-8 | Agents do the work, humans check everything, name backups |
| 9-14 | Trial merged roles and the new RACI, start shadowing |
| 15-18 | Run absence tests, then decide headcount from measured data |

## Summary

| | Before | After |
|---|---|---|
| Lead time | 120d | 45d |
| Human work per model | 55d | 23d |
| Human roles, including validator | 8 | 5 |
| Team | 10 + 1 validator | **7 + 1 validator** |
| Single-person roles with no backup | 5 | 0 |
| Human contribution | Building models | Defining "good" and deciding what to trust |

**The main lesson:** 6 is what the workload needs, and 7 is what the team needs to survive an absence. Don't release anyone until the absence tests pass, because the people leaving are often the undocumented backups.
