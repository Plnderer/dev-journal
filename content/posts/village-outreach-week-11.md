---
title: "Week 11: Same Radius, Same Requests"
description: "How I tested the miles-to-kilometers conversion in Village Outreach and brought the scheduling and reminder changes into our shared branch."
author: "Eric Reyes"
date: "2026-12-12"
category: "Village Outreach"
cover: "/images/village-outreach-week-11-search-radius.webp"
draft: false
---

During our Village Outreach demo, my instructor pointed out that one screen showed miles and another showed kilometers. That made it harder to tell whether two screens were talking about the same distance. I worked on the backend part of the fix this week. I wanted to make sure that someone who searches within 5 miles sees the same requests if they switch to the equivalent distance in kilometers.

## Keep the search radius precise

The nearby search API takes a radius in kilometers through `radius_km` and returns each distance as `distance_km`. I documented how the app should convert a miles input before sending it to the API. For example, 5 miles converts to 8.04672 kilometers. The app can round a distance label for readability, while the API uses the full converted radius to decide which requests to include. [Nearby search documentation](https://github.com/HaleyLou333/village-outreach/commit/2550609)

## Test the edge of the radius

I added an API test with three sample help requests. One was close to the search center, one was just inside the 5-mile radius, and one was outside. The test checks which request IDs come back and in what order. I also tried a rounded radius to see what would happen near the edge. [Distance regression test](https://github.com/HaleyLou333/village-outreach/commit/89f81563a129f89066b063bdcf3033d8ad372757)

| Search radius | Result |
| --- | --- |
| 5 miles, converted before the call | Two requests, closest first |
| 8.04672 kilometers | The same two requests in the same order |
| 8.0 kilometers | Only the closest request |

The request near the edge was about 8.039 kilometers away. It showed up as 8.0 kilometers in the response. Running the search at 8.0 kilometers dropped that request. That gave me a concrete case to use when we check the distance setting in the app.

## Integrate last week’s work

I brought the rescheduling and private rating reminder changes into `dev`. I added pull request checks so those changes could be tested together. The database migration ran successfully on an isolated PostgreSQL instance, all 88 backend tests passed, and the Flutter scheduling and notification widget tests passed. PR #31 merged on December 12. [Pull request](https://github.com/HaleyLou333/village-outreach/pull/31) · [Automated checks](https://github.com/HaleyLou333/village-outreach/actions/runs/48982927826)

## What I still need to verify

The Flutter distance preference is still planned. Once it’s available, I’ll switch units on the same Android build and check the distance labels, radius controls, and request results. I also prepared two shared-environment checks. One uses a requester and a helper to confirm that both accounts see the same rescheduled time. The other runs the reminder job on a schedule and checks that the eligible person gets one reminder across two runs.
