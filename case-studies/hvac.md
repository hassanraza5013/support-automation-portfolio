# HVAC GoHighLevel System: Case Study

A simple public case study of a GoHighLevel system I built and tested end to end for a heating and cooling company, using a fictional demo business. No client names, numbers or private data are shown here. The full ready-to-import system is on my Gumroad store, linked at the end.

## The problem

HVAC demand spikes on the hottest and coldest days of the year, exactly when the team is busiest.
Calls pile up, tune-up bookings get written on paper, and maintenance members forget to schedule their included visit.
When the rush ends, the list of people who asked for a quote sits untouched.

The pattern is the same in most small service businesses: the work itself is good, but leads wait too long for a first reply, bookings depend on memory, and follow-up stops after one try. This system fixes the waiting, not the trade.

## What I built

- A pipeline with stages that match how the work really moves: New Lead, Contacted, Estimate Booked, Quote Sent, Install Scheduled, Job Done, Lost.
- Missed-call text back, so every missed call gets a polite text within moments instead of silence.
- Online booking for tune-up visits and install estimates on separate calendars so a 45 minute tune-up never blocks a half day install slot.
- Appointment reminders that ask for confirmation, with a reschedule link instead of a dead end.
- A review request sent after a tune-up or install is completed, while the house is comfortable again.
- A reactivation path: quote follow-up for system replacements, plus a spring and autumn tune-up campaign to past customers.
- Tags and custom fields so the owner can see, at a glance, who is new, who is booked and who went quiet.
- Human handover rules: the moment a person replies with a real question, automation pauses and a human takes over.

## One detail that matters in this niche

A maintenance membership reminder: members get a booking prompt twice a year, before the summer and winter rush, so visits land in quiet weeks.

Small details like this are where generic templates fail. The workflow has to match how this trade actually runs its day, or the owner turns it off within a week.

## Workflow logic, step by step

1. A lead arrives by form, call or message. A contact is created, or matched to the existing contact so duplicates do not pile up.
2. The contact enters the pipeline at the first stage and gets a source tag, so the owner knows where the lead came from.
3. If the call was missed, the text back fires straight away and offers a booking link and a simple reply option.
4. When the person books, the pipeline moves, a confirmation goes out, and reminders are scheduled around the appointment.
5. If there is no reply, a short follow-up sequence runs over the next few days. It stops the moment the person replies, books or says no.
6. When the job is done, the review request goes out at the right moment, and the contact is tagged for future reactivation.
7. Old leads who never booked enter the reactivation path later, with one clear offer and an easy way to opt out.

## How I tested it

I do not call a system done because the workflow looks right on screen. I run a test lead through every path and read the execution log:

- [ ] Submit the form as a new lead and confirm the contact, tag and pipeline stage are correct..
- [ ] Submit again with the same details and confirm no duplicate contact is created..
- [ ] Book an appointment and confirm confirmation and reminder messages are scheduled..
- [ ] Reply to an automated message and confirm the sequence pauses for a human..
- [ ] Move the opportunity to the final stage and confirm follow-up stops and the review step fires..
- [ ] Book a tune-up and confirm it lands on the tune-up calendar, not the install calendar.
- [ ] Trigger the membership reminder and confirm the booking link opens the right calendar.
- [ ] Move a quote to Lost and confirm follow-up messages stop.

Every test above passed in the demo account before this case study was written. Where a step failed during building, I fixed the workflow and ran the whole path again, not just the broken step.

## What stays private

This page shows the structure and the thinking. The complete system, with every workflow, message, form, calendar and pipeline ready to import, is a paid snapshot. That keeps client-grade work protected and this repo safe to share with employers.

## Get the full system

- Gumroad store: https://ghlsnapshotworks.gumroad.com
- All my links: https://linktr.ee/ghlsnapshotworks
- GitHub profile: https://github.com/hassanraza5013
- LinkedIn: https://www.linkedin.com/in/hassanraza5013/

Built by Muhammad Hassan Raza, application support specialist and GoHighLevel systems builder. Nine years in support and monitoring since 2015.
