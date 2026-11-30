---
title: "Week 9: Scheduling Help and Sharing Ratings"
description: "How I added time proposals and two-way ratings to the Village Outreach backend, and what the tests showed."
author: "Eric Reyes"
date: "2026-11-29"
category: "Village Outreach"
cover: "/images/village-outreach-week-9-scheduling-and-ratings.webp"
draft: false
---

If someone accepts an offer to help pick up groceries in Village Outreach, they still need to agree on when the pickup will happen. After the pickup, both people need a way to leave feedback without seeing the other person's score first. This week I added those two steps to the backend of our mutual-aid app.

## Agreeing on a time

An assistance window is a proposed start and end time. The requester or the accepted helper can propose one while the request is active. The other person can confirm it or decline it. A revised proposal replaces the pending one and leaves it in the history. If someone taps Confirm on the old proposal, the API rejects it so the two people can't end up looking at different confirmed times.

I also had to handle retries. If the phone loses its connection after a proposal is saved, it can resend the same proposal with the same key. The API returns the original window and its current status without creating a second one. The phone sends times with a time zone offset, and the API returns them in UTC so both phones can display the same window in their local time. [Sprint 6 API contract](https://github.com/HaleyLou333/village-outreach/blob/593087ea418eaf72fb6be543495eb7be63a02684/docs/sprint-6-backend-contract.md)

## Letting both people rate the experience

Once the request is complete, the requester and the accepted helper can each submit one score from 1 to 5. The API keeps each score hidden from the other person until both have submitted. That way the first score can't influence the second one. For example, if the requester submits a 5 first, the helper sees it only after submitting their own score. If the requester tries to submit again, the API keeps the original 5.

## What the tests showed

The Sprint 6 pull request records 360 passing backend tests against a disposable local PostgreSQL database. That run included 13 scheduling tests and 14 rating tests. [Pull request and test results](https://github.com/HaleyLou333/village-outreach/pull/22)

| What I checked | What happened |
| --- | --- |
| The phone retries a proposal after a newer one replaced it. | The API returns the original proposal as superseded. The newer one stays pending. |
| The helper confirms the same window twice. | The API returns the same confirmed window. |
| Only one person has submitted a rating. | The other person can't see that score yet. |
| A helper whose offer was declined tries to rate the request. | The API denies access. |

## Where the app stands

Last week the Flutter notification button was a placeholder. This week I resolved merge conflicts in Matthew's frontend branch, and his inbox and notification links are now in our shared `dev` branch. Scheduling and ratings are available in the backend. The mobile check for those features will use two accounts to revise and confirm a time, close the request, and make sure each person sees the other score only after both submit. [Frontend pull request](https://github.com/HaleyLou333/village-outreach/pull/21)

I also wrote a backend quickstart and drafted the rules for member blocking. One case in that proposal is a block after both people have already exchanged messages. The proposed flow stops new contact and keeps the earlier messages available for a report. The blocking rules are still at the design stage. [Backend quickstart](https://github.com/HaleyLou333/village-outreach/blob/593087ea418eaf72fb6be543495eb7be63a02684/backend/QUICKSTART.md) · [Member blocking proposal](https://github.com/HaleyLou333/village-outreach/blob/593087ea418eaf72fb6be543495eb7be63a02684/docs/member-blocking-design.md)
