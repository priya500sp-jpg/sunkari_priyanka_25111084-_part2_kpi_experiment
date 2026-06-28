# Part 2 – KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Context

A subscription-based digital product company launched a new onboarding campaign to improve user activation and paid conversion. An A/B experiment was conducted comparing the existing onboarding experience (Control) with a new onboarding campaign (Treatment).

## Dataset Description

The dataset contains user-level experiment information including:

* Experiment Group
* Landing Page Visit
* Trial Start
* Onboarding Completion
* Paid Conversion
* Revenue
* Refund Requests
* Support Tickets
* Engagement Score
* Days to Convert
* Region
* Device Type
* Traffic Source
* Plan Type

## North Star Metric

Paid Conversion Rate

This metric directly measures business growth by tracking how many users become paying customers.

## KPI Tree Summary

Primary Drivers:

* User Acquisition
* User Activation
* Revenue

Guardrail Metrics:

* Refund Rate
* Support Ticket Rate
* Engagement Score

## Experiment Analysis

The dataset was reviewed for:

* Missing values
* Duplicate User IDs
* Group distribution
* Invalid binary values
* Revenue outliers
* Segment distribution

Control and Treatment groups were compared across all major KPIs.

## Hypothesis Test Summary

A one-tailed hypothesis test was designed to determine whether the Treatment group improves Paid Conversion Rate.

## Guardrail Metrics

* Refund Rate
* Support Ticket Rate
* Engagement Score

These metrics were evaluated before making a recommendation.

## Final Recommendation

Launch the new onboarding experience only if Paid Conversion Rate improves while guardrail metrics remain stable.

## Assumptions

* Users were randomly assigned.
* Revenue values are accurate.
* Binary fields contain valid values.

## Limitations

* Short experiment duration.
* Long-term retention not included.
* Regional effects may require additional analysis.

## Screenshots Included

* Summary Metrics
* Hypothesis Test Output
* KPI Tree Preview
