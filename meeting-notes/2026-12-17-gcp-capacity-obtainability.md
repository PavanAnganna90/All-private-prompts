# GCP Capacity Obtainability: Schwab Data Platform x Google

**Date:** 2026-12-17
**Topic:** Getting GCP capacity in us-central1 and us-west as N1/N2 tighten; plan for 2027 and the DR tests
**People mentioned (best guess from the recording):**
- Google: Woody, Eric, Keith, Sumit, Raghavan (compute expert)
- Schwab: Bobby (Bob Deep), Dakota, Jason, Jennifer (built the workload sheet), Romeo (forum coordinator), Sophia, Ryan (Cloud Services, left early)

> Notes start at the Cloud SQL question. The earlier part of the meeting (reservations discussion) was not captured.

## Transcript decoder

| Heard as | Means |
|---|---|
| shop | Schwab |
| CentralN | us-central1 |
| DI exercise | DR exercise |
| data IQ upgrade | most likely the Dataiku upgrade |
| Pamela | PAML |
| pizza cooker | pizza tracker (a view of which gate a request is at) |
| auto VM / right fitting | same Dataflow feature |
| flex MIGs | MIGs with instance flexibility |
| DFE | Design for Efficiency, Google's flexibility program (no public doc found) |

## 1. Cloud SQL

- **Problem:** in Schwab's regions, retiring N1/N2 leaves essentially one Cloud SQL machine type. Asked whether C4/C4D are coming to us-central1 and us-west.
- **Google's answer:** no timeline yet, will follow up. Expect yes, since N2 and C4A capacity is already tight and us-central1 is the busiest US region.
- **Cloud SQL works differently:** the Cloud SQL team runs its own fleet, so normal Compute Engine reservation rules don't apply. Google can ask that team to hold capacity, and Schwab isn't billed until it's used.
- **Catch:** don't let held capacity sit unused, or the next request gets harder.
- **Example:** once a C4A hold wasn't possible, the Cloud SQL team pointed to new N2 capacity instead, and the team switched successfully.
- **What Google needs from Schwab:** sizing in both N2 and C4A, project IDs, timeline.
- **Gotcha (from docs):** you can't change an instance's machine series after creation. Switching series means a new instance and a migration.

## 2. Compute Engine: proposed process

1. Try on-demand first.
2. If it fails, open a support case. Google escalates internally.
3. Once capacity is secured, request a reservation exemption for:
   - DR nodes that sit idle
   - critical apps rebuilt every 30 days (rehydration)
4. Provision the reservation.

- **Expected pushback from Google internally:** "Why isn't Schwab using MIGs and GKE surge upgrades?" Both create the new node before deleting the old one, which mostly removes the need for a reservation.
- **Nuance:** surge still needs room for the extra node. If capacity isn't there, GKE waits to upgrade until it is.

## 3. What Schwab asked for (Bobby)

- **Recommendations per line item** in Jennifer's sheet:
  - short-term: what's doable now
  - long-term: target state
- **Module concern:** mixing machine types may need Terraform module changes. Unclear if modules support it today.
- **DR requirement:** must be able to run in the alternate region for 7 days.
  - Google noted Schwab's rule: capacity only counts once secured in both regions.
  - Last year's DR test worked, but that was before the capacity crunch.
- **Process view:** a gate-by-gate tracker: capacity secured, then exemption, then reservation.
- **PAML:** already moving N1 to N4 as part of the Dataiku upgrade, first half of the year.
  - Keith: N1/N2 likely at risk after 2027, so doing long-term moves now saves rework.
  - No public N1/N2 end-of-life notice found. "At risk after 2027" was Google's read on capacity, not a published date.

## 4. Flexibility options Google pitched

### Dynamic Workload Scheduler (DWS)
- Jobs queue until capacity frees up, then run, at lower cost.
- Schwab pushback: with a hard 8 a.m. deadline, people would just start jobs 4 hours earlier.
- Public docs target DWS at TPUs and NVIDIA GPUs, with capacity requests up to 7 days. Only fits PAML if PAML uses accelerators.

### Dataflow Auto VM (right fitting)
- Pass min RAM and CPU count instead of a machine type. Dataflow picks from several machine families.
- No Terraform change. Only changes how the Composer DAG submits the job.
- No queue wait. Different feature from DWS.
- Dakota: most Schwab Dataflow jobs have moved or are moving, no issues.
- Google's top recommendation for that line item.
- Docs: Auto VM Selection turns on automatically when `min_ram` or `cpu_count` hints are set on non-accelerator steps. Right fitting doesn't work with FlexRS.

## 5. Dakota's wider list

- Flexibility recommendations **per service**, since modules are split that way. Feeds 2027 planning.
- Share demand forecasts with Google before new workloads land.
- **30-day rehydration:** use Terraform `create_before_destroy` so the replacement (for example, a Dataproc cluster) is up before the old one is destroyed. Cloud Services would need to build this into modules.
- **Region diversity:** biggest effort on the list. Foundational Cloud Services work.

## 6. Cadence and DR plan

- **Roadmap:** Bobby wants one per platform. Large shared platforms take priority over individual apps. Rehydration is compliance-driven, so it stays.
- **Cadence:** Keith recommended every 2 weeks, high priority.
  - Romeo coordinates for Schwab.
  - Include Cloud Services, since modules will change.
- **DR timeline:**
  - Feb/Mar: half-day DR planning session
  - May: PAML mock DR
  - August: production DR test
- **Agreed principle:** DR must prove real failover, not just pass the test. Don't create reservations just for the test. If failover fails on capacity, that's a real gap to fix.

## 7. Machine generations (Sophia's question)

- **Rule of thumb:** the number is the generation. N2, N2D, E2 are 2nd gen. N1 is 1st. Target 4th gen: N4, C4, C4D, C4A.
- **Policy idea:** stay on generation N or N-1.
- **Google's end goal:** be machine-agnostic like BigQuery, so workloads pick up each new generation automatically.
  - Google claimed roughly 20 to 30% efficiency gain per generation.
  - Rigid "exact shape, exact zone" requests are part of why capacity is tight.
- **Schwab takeaway:** make flexibility a design theme for compute-heavy Terraform modules.

## Action items

| Owner | Action |
|---|---|
| Google | Return Jennifer's sheet with short- and long-term recommendations per line |
| Google | Follow up on C4/C4D for Cloud SQL in us-central1 and us-west |
| Google | Share current flexibility features per service |
| Schwab (Cloud SQL owner) | Send N2 and C4A sizing, project IDs, timeline |
| Schwab | Check modules for mixed-machine support; loop in Cloud Services |
| Romeo | Start the biweekly forum |
| Both | Half-day DR planning session, Feb/Mar |
| Both (optional) | In-person session at Google Bellevue |

## Learn more

- [MIG instance flexibility](https://docs.cloud.google.com/compute/docs/instance-groups/about-instance-flexibility) and [creating one (Terraform example)](https://docs.cloud.google.com/compute/docs/instance-groups/create-mig-with-multiple-machine-types). Zonal MIGs don't support instance flexibility.
- [GKE custom ComputeClasses](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-custom-compute-classes): fallback machine families. Don't span machine generations for stateful workloads.
- [GKE node upgrade strategies (surge)](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/node-pool-upgrade-strategies)
- [Terraform lifecycle / create_before_destroy](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [Dataproc flexible VMs](https://docs.cloud.google.com/dataproc/docs/concepts/configuring-clusters/flexible-vms)
- [Dataflow right fitting / Auto VM](https://docs.cloud.google.com/dataflow/docs/guides/right-fitting)
- [Reservation types compared](https://docs.cloud.google.com/compute/docs/instances/choose-reservation-type) and [future reservations](https://docs.cloud.google.com/compute/docs/future-reservations)
- [Dynamic Workload Scheduler intro](https://cloud.google.com/blog/products/compute/introducing-dynamic-workload-scheduler)
- [Cloud SQL machine series](https://docs.cloud.google.com/sql/docs/mysql/machine-series-overview)
- [Machine families and generations guide](https://docs.cloud.google.com/compute/docs/machine-types)
