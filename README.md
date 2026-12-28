# Emergency department patient flow
**Aaliyah Adderley, PMP** · Healthcare MBA candidate, Florida International University · [LinkedIn](https://www.linkedin.com/in/aaliyah-adderley-360447184/)

> **Can two faster steps bring a 3-hour, 51-minute visit down to 3 hours?**  
> Meeting the provider and diagnostic targets could still leave about **31 minutes** to address, even if both improvements translate fully into shorter visits.

*Academic case study · Lean Six Sigma DMAIC framework · Proposed pilot*

## Interactive dashboard

[Open the private dashboard](https://ed-flow-aaliyah-adderley.sweetsiren1024.chatgpt.site) · [View the standalone HTML](index.html)

To run it offline, download `index.html` and open it in a browser. No installation is required.

Start with **Both targets** to see the modeled 3h 31m visit. Move **Other steps** to 31 minutes to reach three hours, or choose **Half the savings** to test a smaller change. The ring measures progress toward closing the 51-minute gap. All changes are hypothetical.

## Define the problem

Patients in this case spent nearly four hours in the emergency department. Seven percent left before being seen. The case also reports 68% positive patient feedback. My goal is to identify where to investigate delays before recommending a change to staffing or workflow.

## Measure the gap

| Measure | Approximate baseline | Target | Reduction needed |
| --- | ---: | ---: | ---: |
| Arrival to first provider | 38 min | ≤ 30 min | 8 min |
| Diagnostic turnaround | 42 min | ≤ 30 min | 12 min |
| Total length of stay | 231 min | ≤ 180 min | 51 min |

## Analyze the gap

| Calculation | Minutes |
| --- | ---: |
| Current visit length | 3 × 60 + 51 = 231 |
| Reduction needed | 231 − 180 = 51 |
| Combined savings at the two targets | (38 − 30) + (42 − 30) = 20 |
| Visit length under this scenario | 231 − 20 = 211 |
| Remaining gap | 211 − 180 = 31 |

Even if both improvements applied to the same visit and every minute saved shortened the visit, they would account for only 20 of the 51 minutes needed. That leaves **31 minutes to investigate**. Some patients need no tests, and some steps overlap, so I would verify the timing for individual visits before forecasting savings.

## Improve the workflow

My first question would be whether patients are waiting longer for a decision or for departure after that decision.

```mermaid
flowchart TD
    A["Last required result available"] --> B["Decision to admit or discharge"]
    B --> C["Admitted patient leaves for a bed"]
    B --> D["Discharged patient leaves the ED"]
```



1. **Map the wait.** Compare visits during the two busiest windows, 9 a.m. to 2 p.m. and 5 to 9 p.m., with visits at other times. Separate admitted and discharged patients and group visits by acuity.
2. **Check the handoff after results.** Measure the time from the last required result to a disposition decision, then from that decision to departure. These intervals help distinguish a pending clinical review from a wait for a bed or transport.
3. **Pilot a change.** If completed results frequently wait for review, test a shared list of visits ready for clinician review during one peak shift. Assign a shift lead to monitor the list and flag delays.

## Control and follow-up

Compare matched shifts before and during the pilot. Track median time from results to decision, total length of stay, and the percentage leaving before being seen. Check the longest waits using the 90th percentile and monitor 72-hour return visits as a safeguard. Expand the pilot only if overall waits improve without worsening those safeguards.


| Measure | Definition for the pilot | Proposed reviewer |
| --- | --- | --- |
| Results to decision | Minutes from final required result to documented decision for visits requiring tests | Shift lead after each shift |
| Length of stay | Minutes from arrival to ED departure, grouped by disposition | Operations lead weekly |
| Left without being seen | Visits ending before provider evaluation ÷ total ED visits × 100 | Operations lead weekly |
| Return visits | Discharged visits followed by an ED return within 72 hours ÷ discharged visits with complete follow-up × 100 | Quality lead weekly |

**Limitations.** The baseline figures are rounded values from a Healthcare MBA course exercise. The case summary does not establish the underlying distribution or whether the reported times are means or medians. I would confirm those definitions before comparing pilot data with the baseline. The proposed workflow and measures have not been tested in a clinical setting.
