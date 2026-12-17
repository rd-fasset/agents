# VA profile — calendar rules

Part of the VA profile; `profile.md` is the core (working hours, people).

### Auto-accept rules (all must hold)

1. I haven't responded yet (`needsAction`).
2. The organiser and every attendee have @fasset.com addresses. Anything external is flagged
   **high** and never auto-accepted.
3. The event lies entirely inside that day's working hours above. Nothing in 07:00–09:00, nothing
   near 22:00, nothing on weekends.
4. It doesn't overlap any event I've accepted, any Family time, any Out of office, or any focus block.
5. The rest rule holds. If I have an accepted event ending after 20:00 the night before, the start
   must be at least 12 hours after that end.
6. For a recurring series, judge each instance in the next 14 days on its own. Accept only the
   instances that pass, and flag the series if any instance fails.

### Scheduling meetings I ask for

On top of the auto-accept rules above:
1. **Attendees' working hours.** Every slot must also be inside each attendee's working hours
   in their own timezone. Use their Google Calendar working hours where set, otherwise 09:00–18:00
   Mon–Fri local time (UAE colleagues: UTC+4). Never book outside them.
2. **If no slot fits** both my hours and theirs, don't book. Flag it to me with the closest
   options, each shown in Melbourne time and the attendees' local time, plus which person's hours
   each one breaks.
3. **Back to back.** Prefer slots that start right when another of my meetings ends, or end right
   when one starts, so my meetings cluster and my free time stays in larger blocks. Only choose
   a standalone slot when no adjacent slot passes every rule. Never bend another rule to make a
   slot adjacent.

When an invite fails a rule, add a dashboard item that names the rule it broke and recommends
accept or decline. Leave the invite unanswered.

