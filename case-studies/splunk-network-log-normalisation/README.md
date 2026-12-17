# Splunk Network Log Onboarding, Normalisation & Analysis

**Completed:** December 2026 · **Environment:** Splunk Enterprise 9.0.3, Linux · **Focus:** SIEM data quality and SOC visibility

## Project overview

Reliable threat detection depends on reliable telemetry. During the TryHackMe **Fixit** challenge, I completed a simulated SOC Level 2 technical assessment in which network logs were arriving in Splunk but were not in a usable state for analysis.

I was responsible for diagnosing the ingestion and parsing issue, configuring custom field extraction, and validating whether the resulting data could support meaningful security monitoring.

## The problem

The original telemetry contained multi-line records that were incorrectly separated in Splunk. Related information appeared across separate events, making it difficult to associate user activity with the corresponding network attributes.

Simply running more searches would not resolve the underlying data-quality issue. The ingestion and parsing configuration needed to be corrected first.

## Technical competencies demonstrated

| Area | Practical experience |
| --- | --- |
| Linux and Splunk administration | Located and inspected the data source and worked with application-level configuration. |
| Data onboarding | Configured a scripted data input and assigned appropriate Splunk metadata. |
| Event parsing | Addressed incorrect event boundaries so related attributes remained in the same event. |
| Regular expressions | Configured capture groups for structured extraction from unstructured log messages. |
| Index-time extraction | Configured custom indexed fields and validated their presence in Splunk. |
| SPL analysis | Investigated user activity, resource access and network address distributions. |
| Troubleshooting | Resolved a case-sensitive filesystem path issue and reviewed the limitations of index-time changes. |

### Configuration work

I created the application-local configuration files rather than modifying Splunk's system defaults.

| Configuration file | Role in the project |
| --- | --- |
| `inputs.conf` | Defines how Splunk receives the telemetry and assigns input metadata. |
| `props.conf` | Controls event parsing and associates the data with the appropriate extraction configuration. |
| `transforms.conf` | Defines regular-expression capture groups and maps matched values to custom fields. |
| `fields.conf` | Declares the custom fields used for indexed field extraction. |

The exact settings and regular expressions are omitted to avoid publishing the active challenge's solution.

## Data quality: before and after

| Before | After |
| --- | --- |
| A single logical record could appear as multiple events. | Complete record examples displayed the related information together. |
| Relevant attributes were difficult to query independently. | Custom fields were populated and usable in searches. |
| Investigative questions were difficult to answer reliably. | Search results enabled analysis of resource usage, user activity and network address groupings. |

### Practical evidence from the lab

The following are genuine screenshots captured during my assessment. Browser chrome, raw log contents, field values and result counts have been cropped out or redacted. The remaining interface and event layout have not been recreated.

**1. Before correction — fragmented event records**

![Splunk before correction: two separately indexed rows share the same timestamp; event content is redacted.](evidence/before-event-boundaries.png)

The original search showed related parts of one record appearing in separate event rows. The screenshot preserves the timestamps and separate row boundaries while concealing the log content.

**2. After correction — related information within an event**

![Splunk after correction: multi-line event records appear within individual rows; event content is redacted.](evidence/after-event-boundaries.png)

After the parsing changes, the displayed examples contained multiple related lines within each event. These are illustrative captures from different searches, not a controlled comparison of the same record or proof of complete remediation.

**3. Custom field extraction — verification in Splunk**

![Splunk Selected Fields pane displaying Country, Department, Domain, SourceIP, URI and Username with counts redacted.](evidence/extracted-fields.png)

I verified that the six intended custom fields were present in Splunk: `Username`, `Department`, `Domain`, `URI`, `SourceIP` and `Country`. This demonstrates field availability, not 100% extraction coverage.

## Analysis and validation

I used Splunk's field inspection and search capabilities to examine the available telemetry, identify the most frequently observed activity and aggregate source addresses. This established a more useful basis for subsequent SOC investigation.

An important part of the exercise was distinguishing **distinct field values** from **the number of events containing those fields**. Similarly, grouping addresses by a prefix does not, on its own, establish the actual network's subnet masks.

The field inspection also showed that not every event in the broader search contained the newly extracted fields. Index-time configuration changes do not retroactively correct historical indexed data. As the captured searches were performed at different times, I would use a fixed time range and a clean test dataset to measure extraction coverage before claiming complete remediation.

## SOC relevance

This exercise reinforced a lesson that applies equally to alert triage, threat hunting and incident response: if an analyst cannot trust the event structure or field coverage, conclusions drawn from those events may be incomplete or misleading.

My outcome was to improve the usability of telemetry for analysis. The activity observed was not, by itself, evidence of a confirmed security incident.

## Next steps

A useful next step would be an independent synthetic log dataset with a Splunk ingestion configuration, documented field-coverage measurements and before/after screenshots. This would provide reproducible evidence without exposing active challenge content.

## Scope and evidence

This is a spoiler-free account of a completed training exercise, not a solution or a walkthrough. The screenshots are redacted copies of my own lab captures. Exact configuration contents, parsing expressions, challenge-specific queries, answers, and unredacted screenshots are intentionally excluded from this public repository in consideration of the [TryHackMe Acceptable Use Policy](https://tryhackme.com/legal/acceptable-use-policy).

For further technical reading, see Splunk's documentation on [index-time field extraction](https://help.splunk.com/en/splunk-enterprise/get-started/get-data-in/9.4/configure-indexed-field-extraction/create-custom-fields-at-index-time) and [event parsing configuration](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/configuration-file-reference/10.4.4-configuration-file-reference/props.conf).
