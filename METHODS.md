# Exploratory ABM: two bicommunal assemblies

8 December 2026. **Scenario results under assumed dynamics. These are not estimated effects of deliberation, forecasts of returns, or reproductions of Loizos Michael's published figures.**

## Empirical starting conditions
The Leventis 2017 profiles supply joint solution ratings, candidate people-focused trust, reported displacement and property attributes. Two assemblies each contain 80 agents (40 GC, 40 TC): a general-population panel and a panel of personally displaced people or descendants. General panels include IDPs. The supplied 200 paired samples are used as alternative starting populations. Individuals do not overlap across the two assemblies within a replicate. No weighting or modern-population recalibration is claimed.

## What was run
- 200 replicate pairs, 2 assembly types, 3 schedules, 3 cooperative-cue settings and 3 trust-generalisation settings: 10,800 assembly runs.
- Six generic discussion rounds, eight tables of ten, with five GC and five TC agents at every table. This is a modelling choice, not a confirmed fieldwork schedule. It does not yet distinguish topic-specific session sequences, facilitators, experts or arguments.
- Stable: same partners every round. Rotating: choose balanced allocations from 30 candidates per round to reduce repeated cross-community pairs. Hybrid: stable for three rounds, then rotate for three.
- Same profiles and baseline ratings are reused across schedules; no treatment-group differences at entry. Schedules use deterministic seeded random generation. Variation across panel replicates reflects sampled profiles and schedules; it is not a confidence interval for real treatment effects.

## Explicit interaction equations and assumptions
Trust is transformed from the 1–7 scale to T in [0,1]. Directional partner trust D_ij initially equals perceiver i's general outgroup trust T_i. No baseline dyadic trust was observed; this is a parsimonious assumption.

For an encountered outgroup partner: D_ij,new = D_ij + .25*(c − D_ij), where c is an assumed expected cooperative signal of .4, .6 or .8. This deterministic cue is common to all encounters in a scenario; there are no observed dialogue-quality or mutual-respect effects. It can lower trust when initial trust exceeds c. Missing contact-quality ratings are not imputed or used to assign cues.

General trust: T_i,new = T_i + gamma*(mean encountered D_ij,new − T_i), with gamma=0, .15 or .4. The gain from repeated encounters is built into this rule. The model does not include perceived typicality, representational change, independent corroboration by diverse partners or a breadth-based generalisation mechanism. It therefore cannot decide whether those omitted processes would favour rotation. gamma=0 explicitly disables general trust updating.

Each of the four solution ratings is updated separately toward a partner-trust-weighted mean of observed outgroup-partner ratings: y_i,new = y_i + (.25*T_i,new)*(partner mean − y_i). The .25 receptivity parameter is assumed and held fixed here; it is not measured AOT/OMC. No same-community influence, argument quality, legal information or expert effects are represented. Averaging ordinal ratings as interval quantities is a simplifying assumption. A future alternative-rule comparison should relax it.

Return-link sensitivity: r_i,new = clip[1,7](r_i,baseline + 6*beta*(T_i,end − T_i,baseline)), with beta=−.5, 0 or +.5. None of these beta values is estimated from the survey. Reporting both signs and zero avoids presuming that greater trust necessarily increases desired return. Apply only to observed return responses among personally/family displaced respondents and report separately by community and administration. No return-intention value is generated for missing baseline responses. Wishes, household barriers and actual residential outcomes are not updated by this formula.

## Initial results
Each participant encounters exactly five distinct outgroup partners in the stable design, about 23.3 under rotation and about 17.3 under the hybrid design. This is generated exposure, not a measured benefit.

At c=.6, gamma=.15, the average general trust changes in 1–7 units are:
| Assembly | Stable | Rotating | Hybrid |
|---|---:|---:|---:|
| General population | +.280 | +.134 | +.157 |
| IDPs and descendants | +.344 | +.164 | +.193 |

These are full balanced-assembly means among agents with observed initial people-focused trust. Higher changes in the IDP panels should not be read as a causal IDP effect: their baseline distributions differ. The stable-group advantage follows from repeated partner learning in this particular mechanism. Replacing the generalisation rule with one involving diversity/typicality could change the ordering.

At gamma=0, general trust changes are exactly zero in all schedules. At beta=0, return intentions do not change. At nonzero beta, their direction is conditional on the specified sign and on trust change; no supported prediction of actual return follows. The scenario CSVs include changes in all four solution ratings, but no single ideological axis, consensus-as-success criterion or welfare conclusion is imposed.

## Missingness and scope limits
- Initial missing trust remains missing. Those agents do not update trust or their own policy ratings; their observed opinions may still influence others whose trust is observed. This explicit frozen-state policy is a provisional computational assumption and may create selection effects. It is not imputation or evidence of closed-mindedness. An alternative missingness strategy must be tested before substantive conclusions.
- Missing policy ratings stay missing. No unknown alternative is classified as rejected. Primary dynamic outputs are for available observed ratings; denominators should be checked in the source coverage files.
- TC return under TC administration has no observed values in the source file; all corresponding output cells have n=0. No symmetric return comparison is possible.
- Contact quality is missing disproportionately among GC profiles; original routing still needs checking. No contact is not equated with poor contact.
- No recruitment nonresponse, institutional legitimacy, compensation budget, property-specific owner-user matching or settlement feasibility is simulated.
- Return barriers, wishes and user housing needs remain baseline covariates. This version does not simulate property agreement, fulfilment of return wishes, actual relocation or sustainable return. Those require a separate explicit remedy/residence module.
- The current runs test one mechanism with parameter variation, not a validated competition among psychological mechanisms. They cannot establish that stable groups outperform rotating groups in Cyprus.

## Practical use
These outputs are suitable for discussing model assumptions with Christos and Loizos and deciding what the pilot must observe. Collect per-round partner identity, partner trust, perceived typicality, mutual respect, argument engagement, general trust, acceptable solutions and conditional return intentions. Separate owners' return wishes from feasibility and current users' housing interests.

Next substantive extensions are (1) competing trust-generalisation rules involving partner diversity and perceived typicality; (2) sensitivity to receptivity, ordinal-update rules and missingness; (3) property arrangements with separate ownership, residential choice, user accommodation, costs and implementation. They should be specified transparently before any policy recommendation.

## Files and reproduction
Scenario_results.csv contains run-level changes and valid counts; Scenario_summary.csv contains means and SDs across replicates. Return_link_sensitivity.csv contains community-specific return changes and denominators; Encounter_coverage.csv records distinct partners. Figure whiskers are 5th–95th percentiles across sampled panels, not causal-effect confidence intervals.

Run `python run_exploratory_abm.py` after installing numpy, pandas and matplotlib. The package includes source-derived profiles and membership files in input/. These are confidential respondent-derived research inputs, not freely distributable synthetic data. Original case identifiers and exact ages are absent. No source SAV was modified.


# Version 2 additions

Independent affective outcome: warmth normalised to [0,1]. Directional partner-affect A_ij starts at W_i. For encountered partners A_ij,new=A_ij+eta(c−A_ij), eta in {0,.15,.30}; W_i,new=W_i+.15(mean encountered A_ij,new−W_i). Prejudice=100−warmth. No trust score enters this equation. Both trust and affect share the assumed expected encounter signal c, which is not an empirically measured conversation outcome. eta=0 keeps warmth fixed exactly, regardless of trust change. Missing warmth is left missing.

Before/after mean ratings and changes are reported for E2.1–E2.4 separately, plus the share above >=4 or >=5. Threshold crossing is a property of the simulation, not observed voting change. Continuous averaging near an anchor can change threshold membership without a large substantive movement; inspect mean-rating changes alongside percentage changes.

Outcomes are aggregated separately by community. 200 paired starting samples are retained for each scenario. 324 public community/assembly/schedule/parameter combinations summarise 32,400 assembly-level parameter combinations, with shared intermediate trust/policy computations. The public file contains aggregate summaries, not respondent records or individual network data.

The observed-finding panel uses full empirical source cohorts: general population, or personal/family displaced respondents (ownership not required). Return metrics further require personal/family displacement and valid item responses. Displayed valid n for observed results is the source denominator. Displayed simulation n is the mean valid number per sampled community panel (maximum 40), never the sum over replicated panels.

GitHub Pages hosts a static aggregation explorer. Controls choose among precomputed outcomes; no parameters are inferred online. Opinion receptivity=.25 and general-affect transfer=.15 remain fixed in this version. No breadth/typicality mechanism, actual return or owner-user remedy matching is implemented.
