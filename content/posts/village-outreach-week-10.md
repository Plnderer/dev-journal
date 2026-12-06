---
title: "Week 10: Changing a Confirmed Time"
description: "How I added rescheduling and private rating reminders to Village Outreach, and what I planned for requests that need more than one helper."
author: "Eric Reyes"
date: "2026-12-06"
category: "Village Outreach"
cover: "/images/village-outreach-week-10-rescheduling.webp"
draft: false
---

Last week I worked on how a requester and a helper agree on a time in Village Outreach. This week I worked on what happens when that time needs to change. Say a helper agreed to pick up groceries at 3 p.m. and now needs to come at 5 p.m. If the app switches to 5 as soon as the helper proposes it, the requester might still be expecting them at 3. I wanted both people to see which time they had agreed to and which one still needed an answer.

## Keeping the confirmed time visible

I added a reschedule action that either person can use. It saves the new time as a pending replacement and sends the other person a private inbox notification. The notification opens the request, where the scheduling panel shows both times. In the grocery pickup example, 3 p.m. stays confirmed while 5 p.m. is pending. If the requester accepts the change, 5 p.m. becomes the confirmed time. If they decline it, the original pickup time still applies.

I also accounted for a phone retrying the same proposal after a lost connection. The API returns the saved proposal when it receives the same retry key and times. The other person gets one inbox notification for that proposal. [Rescheduling API contract](https://github.com/HaleyLou333/village-outreach/blob/83b28125fd346ecf35e4538be5129d403141bb71/docs/sprint-6-backend-contract.md#rescheduling-a-confirmed-window-ccvo-109)

## Reminding people to rate after pickup

The two people can leave separate ratings after the request is marked complete. I added a job that can place a private reminder in the inbox once the request has been complete for 24 hours. It checks whether each person has already rated and whether they allow notifications. If the requester already rated the pickup and the helper hasn't, only the helper is eligible for a reminder. The database limits reminders to one per person per request, so running the job again won't send another one. [Rating reminder implementation](https://github.com/HaleyLou333/village-outreach/blob/83b28125fd346ecf35e4538be5129d403141bb71/backend/app/jobs/rating_reminders.py)

## What I checked

All 21 tests in the scheduling and rating reminder suites passed against a local test database. Here are four cases from that run. [Scheduling tests](https://github.com/HaleyLou333/village-outreach/blob/d136c2a/backend/tests/test_assistance_windows_api.py) · [Reminder tests](https://github.com/HaleyLou333/village-outreach/blob/d136c2a/backend/tests/test_rating_reminders.py)

| Check | Result |
| --- | --- |
| Decline a proposed replacement. | The original time stayed confirmed. |
| Retry a reschedule proposal with the same key. | The API returned the original proposal. |
| Run the reminder job twice when only one person has rated. | Only the person who still needed to rate got a reminder, and they got it once. |
| Turn off notifications before the job runs. | That person got no reminder. |

## Planning for more than one helper

I also wrote a design for requests that need more than one person. For example, one helper could pick up a delivery and another could help unload it. I proposed giving each accepted helper a separate assignment so each pair has its own messages, schedule and ratings. That would let the requester mark the pickup complete while the unloading assignment is still open. The design is ready for team review. [Multiple-helper design](https://github.com/HaleyLou333/village-outreach/blob/83b28125fd346ecf35e4538be5129d403141bb71/docs/multiple-helper-requests-design.md)

For my next phone check, I'd use two accounts to open a reschedule notification, verify both times are visible, and confirm that both accounts show the new time after one person accepts it.
