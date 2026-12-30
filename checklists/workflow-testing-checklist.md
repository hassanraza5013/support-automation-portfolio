# Workflow Testing Checklist

How I test an automation before I call it done, in GoHighLevel, n8n, Make or Zapier. The rule is simple: a workflow is not done because it looks right. It is done when a real test run proves every path, including the unhappy ones.

## Before testing

- [ ] Test contact or test record created and clearly labelled
- [ ] Expected result written down for each path before running it
- [ ] Execution log open, so evidence is read, not remembered

## Happy path

- [ ] Trigger fires from the real entry point, not a manual shortcut
- [ ] Contact or record created once, with correct tags and fields
- [ ] Messages arrive in the right order with the right personalisation
- [ ] Pipeline stage, task and calendar entry all land correctly
- [ ] Timing steps wait the intended time, not zero, not forever

## Unhappy paths

- [ ] No reply: follow-up runs, then stops on its own
- [ ] Reply mid-sequence: automation pauses for a human
- [ ] Opt-out or stop word: everything stops, tag applied
- [ ] Wrong or missing data: workflow fails loudly, not silently
- [ ] Duplicate submission: no duplicate contact, no double messages
- [ ] Cancelled or rescheduled booking: reminders follow the new state

## Evidence

- [ ] Execution log read step by step for at least one full run
- [ ] Screenshots or log notes saved with the test date
- [ ] Any failure fixed, then the whole path re-run, not only the fixed step

## Safety

- [ ] No real customer data used in tests
- [ ] No credentials inside workflow fields, code or screenshots
- [ ] Error alert configured so a future failure is noticed the same day

Full GoHighLevel systems: https://ghlsnapshotworks.gumroad.com
All links: https://linktr.ee/ghlsnapshotworks
