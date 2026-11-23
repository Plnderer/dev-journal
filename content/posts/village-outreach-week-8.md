---
title: "Week 8: Private Notifications and Member Cards"
description: "How I added a private backend inbox and member cards to Village Outreach, and what the API tests cover."
author: "Eric Reyes"
date: "2026-11-22"
category: "Village Outreach"
cover: "/images/village-outreach-week-8-private-notifications-and-member-cards.webp"
draft: false
---

If I ask for help picking up groceries in Village Outreach, I need to know when someone offers. The helper needs to know if I accept. Before I choose a helper, I also want to see a little about the person who offered. This week, I worked on two parts of that flow in our mutual-aid app. I built the backend inbox and connected member cards to the offer and chat screens in Flutter.

## Sending the update to the right person

The backend creates an inbox entry when someone submits an offer, accepts one, or sends a message. The API only returns entries for the signed-in account. Each entry identifies the event and the request, records when it happened, and tracks when it was read. The message text stays in the private conversation. [Sprint 5 API contract](https://github.com/HaleyLou333/village-outreach/blob/798c6afdf34bf9c79d5d8abee30f41cfeb6a0a51/backend/README.md#sprint-5-api-contracts)

![A new offer notifies the requester. Accepting it notifies the selected helper. A new message notifies the other person in the conversation.](/images/village-outreach-week-8-notification-routing.svg)

*Each action creates a backend inbox entry for one recipient.*

If the connection drops after a message is saved, the phone might send it again. I save the message and its inbox entry in the same database transaction so both records save together. If the phone retries with the same key and message, the API returns the original record without creating a second inbox entry. New offers work the same way. Repeating an acceptance while the request is active returns the accepted offer without adding another entry.

## Sharing a member card through a request

While a request is active, the requester can open a pending helper's card from the offer screen. The card shows the helper's display name, how many requests they've helped complete, any badges they've earned, and a photo if they chose to share one. Once the offer is accepted, both people can open each other's card from the conversation.

The API checks who made the request and who made the offer before it shares a card. It also saves an uploaded photo as a new JPEG from the image pixels, leaving out embedded details such as GPS coordinates. If a member removes the shared photo from their profile, future requests for their card return no photo. [Member card and photo code](https://github.com/HaleyLou333/village-outreach/blob/798c6afdf34bf9c79d5d8abee30f41cfeb6a0a51/backend/app/api/member_cards.py)

## What the backend tests showed

Three focused API tests passed against a local PostgreSQL test database.

| Scenario | Result |
| --- | --- |
| The phone repeats an offer, acceptance, or message. | Each action leaves one notification for the intended recipient. |
| Someone tries to mark another account's notification as read. | The API returns `404`. |
| The recipient marks an entry as read twice. | The API keeps the original read time. |
| A third account tries to open a member card for the request. | The API returns `404` and sends no card or photo. |
| A member shares a photo with embedded metadata, then removes the photo. | The stored copy has no embedded EXIF data, and the card stops returning the photo after removal. |

The notification button in Flutter is still a placeholder. My next Android check is to use two accounts to send and accept an offer, exchange a message, and open both member cards. I can check the inbox through the API after each action. [Backend test cases](https://github.com/HaleyLou333/village-outreach/blob/798c6afdf34bf9c79d5d8abee30f41cfeb6a0a51/backend/tests/test_sprint3_api.py)
