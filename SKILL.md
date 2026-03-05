---
name: macos-calendar
description: Use when users ask to manage macOS Calendar events from terminal automation, including create/query/delete, date updates, recurrence setup, and strict duplicate-event prevention.
---

# macOS Calendar Skill

## When to use
Use this skill when managing Calendar events on macOS from terminal automation:
- Create event
- Query calendars/events
- Delete event
- Update event date/time
- Set weekly recurrence and recurrence end date
- Handle one-week exception (this week changed, future schedule unchanged)

## Preconditions
- System: macOS
- App path: `/System/Applications/Calendar.app`
- Calendar access permission is required
- Use `swift + EventKit` for create/query/delete/update/recurrence
- `JXA` can list calendars/events, but recurrence-instance mutation/deletion may be inconsistent in some environments.

## Mandatory rules
1. Query defaults to `upcoming only` (event end time >= now).
2. Do not keep duplicate upcoming events with the same `title + startDate` in the same calendar.
3. Before create, run duplicate-event check; if duplicate exists, update existing or rename.
4. Reuse the same `TITLE` variable in action and verification scripts.
5. Always verify with a second read and report absolute date/time with timezone.
6. For recurrence operations, verify by `eventIdentifier/uid + concrete startDate`, not only by title count.
7. For cleanup, do a second-pass delete check and report remaining item count explicitly.

## Time handling
- If user says relative time like "this Saturday", compute concrete date first.
- If user provides a foreign timezone, convert to UTC instant first.

```swift
import Foundation
let startUTC = Date(timeIntervalSince1970: 1772884800) // Example absolute instant
print(startUTC)
```

## Common EventKit access block

```bash
swift - <<'SWIFT'
import Foundation
import EventKit

let store = EKEventStore()
let sem = DispatchSemaphore(value: 0)
var granted = false
if #available(macOS 14.0, *) {
  store.requestFullAccessToEvents { ok, _ in granted = ok; sem.signal() }
} else {
  store.requestAccess(to: .event) { ok, _ in granted = ok; sem.signal() }
}
_ = sem.wait(timeout: .now() + 20)
print(granted ? "ACCESS_GRANTED" : "ACCESS_DENIED")
SWIFT
```

## List calendars

```bash
swift - <<'SWIFT'
import Foundation
import EventKit

let store = EKEventStore()
let sem = DispatchSemaphore(value: 0)
var granted = false
if #available(macOS 14.0, *) {
  store.requestFullAccessToEvents { ok, _ in granted = ok; sem.signal() }
} else {
  store.requestAccess(to: .event) { ok, _ in granted = ok; sem.signal() }
}
_ = sem.wait(timeout: .now() + 20)
guard granted else { print("ACCESS_DENIED"); exit(2) }

for (idx, cal) in store.calendars(for: .event).enumerated() {
  print("\(idx + 1). \(cal.title) [\(cal.source.title)]")
}
SWIFT
```

## Duplicate-event check (must run before create)

```bash
swift - <<'SWIFT'
import Foundation
import EventKit

let TITLE = "Sample Saturday Alarm"
let CALENDAR_NAME = "Home"
let START = Date(timeIntervalSince1970: 1772884800)
let END = Date(timeIntervalSince1970: 1772888400)

let store = EKEventStore()
let sem = DispatchSemaphore(value: 0)
var granted = false
if #available(macOS 14.0, *) {
  store.requestFullAccessToEvents { ok, _ in granted = ok; sem.signal() }
} else {
  store.requestAccess(to: .event) { ok, _ in granted = ok; sem.signal() }
}
_ = sem.wait(timeout: .now() + 20)
guard granted else { print("ACCESS_DENIED"); exit(2) }

guard let cal = store.calendars(for: .event).first(where: { $0.title == CALENDAR_NAME }) else {
  print("CALENDAR_NOT_FOUND")
  exit(1)
}

let windowStart = START.addingTimeInterval(-60)
let windowEnd = END.addingTimeInterval(60)
let pred = store.predicateForEvents(withStart: windowStart, end: windowEnd, calendars: [cal])
let dup = store.events(matching: pred).filter { ($0.title ?? "") == TITLE && $0.startDate == START }.count
print("duplicate_upcoming=\(dup)")
SWIFT
```

## Create event (no-duplicate policy)

```bash
swift - <<'SWIFT'
import Foundation
import EventKit

let TITLE = "Sample Saturday Alarm"
let CALENDAR_NAME = "Home"
let START = Date(timeIntervalSince1970: 1772884800)
let END = Date(timeIntervalSince1970: 1772888400)
let NOTES = "Sample note"

let store = EKEventStore()
let sem = DispatchSemaphore(value: 0)
var granted = false
if #available(macOS 14.0, *) {
  store.requestFullAccessToEvents { ok, _ in granted = ok; sem.signal() }
} else {
  store.requestAccess(to: .event) { ok, _ in granted = ok; sem.signal() }
}
_ = sem.wait(timeout: .now() + 20)
guard granted else { print("ACCESS_DENIED"); exit(2) }

guard let cal = store.calendars(for: .event).first(where: { $0.title == CALENDAR_NAME }) else {
  print("CALENDAR_NOT_FOUND")
  exit(1)
}

let pred = store.predicateForEvents(withStart: START.addingTimeInterval(-60), end: END.addingTimeInterval(60), calendars: [cal])
let dup = store.events(matching: pred).filter { ($0.title ?? "") == TITLE && $0.startDate == START }.count
if dup > 0 {
  print("DUPLICATE_EVENT_BLOCKED")
  exit(0)
}

let ev = EKEvent(eventStore: store)
ev.calendar = cal
ev.title = TITLE
ev.startDate = START
ev.endDate = END
ev.notes = NOTES
try store.save(ev, span: .thisEvent, commit: true)
print("created=\(TITLE)")
print("event_id=\(ev.eventIdentifier ?? "nil")")
SWIFT
```

Verification after create:

```bash
swift - <<'SWIFT'
import Foundation
import EventKit

let TITLE = "Sample Saturday Alarm"
let CALENDAR_NAME = "Home"
let START = Date(timeIntervalSince1970: 1772884800)
let END = Date(timeIntervalSince1970: 1772888400)

let store = EKEventStore()
let sem = DispatchSemaphore(value: 0)
var granted = false
if #available(macOS 14.0, *) {
  store.requestFullAccessToEvents { ok, _ in granted = ok; sem.signal() }
} else {
  store.requestAccess(to: .event) { ok, _ in granted = ok; sem.signal() }
}
_ = sem.wait(timeout: .now() + 20)
guard granted else { print("ACCESS_DENIED"); exit(2) }

guard let cal = store.calendars(for: .event).first(where: { $0.title == CALENDAR_NAME }) else {
  print("CALENDAR_NOT_FOUND")
  exit(1)
}

let fmt = ISO8601DateFormatter()
fmt.timeZone = TimeZone.current

let pred = store.predicateForEvents(withStart: START.addingTimeInterval(-60), end: END.addingTimeInterval(60), calendars: [cal])
let matches = store.events(matching: pred).filter { ($0.title ?? "") == TITLE && $0.startDate == START }
for ev in matches {
  print("start=\(fmt.string(from: ev.startDate)) end=\(fmt.string(from: ev.endDate))")
}
print("visible_total=\(matches.count)")
SWIFT
```

## Query events
Query upcoming events by exact title:

```bash
swift - <<'SWIFT'
import Foundation
import EventKit

let TITLE = "Sample Saturday Alarm"
let calendarSpanDays = 365

let store = EKEventStore()
let sem = DispatchSemaphore(value: 0)
var granted = false
if #available(macOS 14.0, *) {
  store.requestFullAccessToEvents { ok, _ in granted = ok; sem.signal() }
} else {
  store.requestAccess(to: .event) { ok, _ in granted = ok; sem.signal() }
}
_ = sem.wait(timeout: .now() + 20)
guard granted else { print("ACCESS_DENIED"); exit(2) }

let now = Date()
let future = Calendar.current.date(byAdding: .day, value: calendarSpanDays, to: now)!
let pred = store.predicateForEvents(withStart: now, end: future, calendars: store.calendars(for: .event))
let fmt = ISO8601DateFormatter()
fmt.timeZone = TimeZone.current

let matches = store.events(matching: pred).filter { ($0.title ?? "") == TITLE && $0.endDate >= now }
for ev in matches.sorted(by: { $0.startDate < $1.startDate }) {
  print("calendar=\(ev.calendar.title) start=\(fmt.string(from: ev.startDate)) end=\(fmt.string(from: ev.endDate))")
}
print("visible_total=\(matches.count)")
SWIFT
```

## Delete events
Delete upcoming events by exact title:

```bash
swift - <<'SWIFT'
import Foundation
import EventKit

let TITLE = "Sample Saturday Alarm"
let calendarSpanDays = 365

let store = EKEventStore()
let sem = DispatchSemaphore(value: 0)
var granted = false
if #available(macOS 14.0, *) {
  store.requestFullAccessToEvents { ok, _ in granted = ok; sem.signal() }
} else {
  store.requestAccess(to: .event) { ok, _ in granted = ok; sem.signal() }
}
_ = sem.wait(timeout: .now() + 20)
guard granted else { print("ACCESS_DENIED"); exit(2) }

let now = Date()
let future = Calendar.current.date(byAdding: .day, value: calendarSpanDays, to: now)!
let pred = store.predicateForEvents(withStart: now, end: future, calendars: store.calendars(for: .event))
let targets = store.events(matching: pred).filter { ($0.title ?? "") == TITLE && $0.endDate >= now }

var removed = 0
for ev in targets {
  try store.remove(ev, span: .thisEvent, commit: false)
  removed += 1
}
if removed > 0 {
  try store.commit()
}
print("removed=\(removed)")
SWIFT
```

If recurrence events remain due provider sync behavior, run a second pass using `eventIdentifier` from the verification output and delete by identifier.

Verification after delete:

```bash
swift - <<'SWIFT'
import Foundation
import EventKit

let TITLE = "Sample Saturday Alarm"
let store = EKEventStore()
let sem = DispatchSemaphore(value: 0)
var granted = false
if #available(macOS 14.0, *) {
  store.requestFullAccessToEvents { ok, _ in granted = ok; sem.signal() }
} else {
  store.requestAccess(to: .event) { ok, _ in granted = ok; sem.signal() }
}
_ = sem.wait(timeout: .now() + 20)
guard granted else { print("ACCESS_DENIED"); exit(2) }

let now = Date()
let future = Calendar.current.date(byAdding: .day, value: 365, to: now)!
let pred = store.predicateForEvents(withStart: now, end: future, calendars: store.calendars(for: .event))
let remaining = store.events(matching: pred).filter { ($0.title ?? "") == TITLE && $0.endDate >= now }.count
print("remaining_visible=\(remaining)")
SWIFT
```

## Update event date/time
Update one upcoming event by exact `title + old start`:

```bash
swift - <<'SWIFT'
import Foundation
import EventKit

let TITLE = "Sample Saturday Alarm"
let OLD_START = Date(timeIntervalSince1970: 1772884800)
let NEW_START = Date(timeIntervalSince1970: 1772971200)
let NEW_END = Date(timeIntervalSince1970: 1772974800)

let store = EKEventStore()
let sem = DispatchSemaphore(value: 0)
var granted = false
if #available(macOS 14.0, *) {
  store.requestFullAccessToEvents { ok, _ in granted = ok; sem.signal() }
} else {
  store.requestAccess(to: .event) { ok, _ in granted = ok; sem.signal() }
}
_ = sem.wait(timeout: .now() + 20)
guard granted else { print("ACCESS_DENIED"); exit(2) }

let pred = store.predicateForEvents(withStart: OLD_START.addingTimeInterval(-60), end: OLD_START.addingTimeInterval(60), calendars: store.calendars(for: .event))
guard let target = store.events(matching: pred).first(where: { ($0.title ?? "") == TITLE && $0.startDate == OLD_START }) else {
  print("NOT_FOUND")
  exit(1)
}

target.startDate = NEW_START
target.endDate = NEW_END
try store.save(target, span: .thisEvent, commit: true)
print("updated=\(TITLE)")
SWIFT
```

## Recurrence and end date
Use recurrence on an event:

```bash
swift - <<'SWIFT'
import Foundation
import EventKit

let TITLE = "Sample Medication"
let START = Date(timeIntervalSince1970: 1772884800)
let END = Date(timeIntervalSince1970: 1772888400)
let RECUR_END = Date(timeIntervalSince1970: 1804420800)

let store = EKEventStore()
let sem = DispatchSemaphore(value: 0)
var granted = false
if #available(macOS 14.0, *) {
  store.requestFullAccessToEvents { ok, _ in granted = ok; sem.signal() }
} else {
  store.requestAccess(to: .event) { ok, _ in granted = ok; sem.signal() }
}
_ = sem.wait(timeout: .now() + 20)
guard granted else { print("ACCESS_DENIED"); exit(2) }

let pred = store.predicateForEvents(withStart: START.addingTimeInterval(-60), end: END.addingTimeInterval(60), calendars: store.calendars(for: .event))
guard let ev = store.events(matching: pred).first(where: { ($0.title ?? "") == TITLE && $0.startDate == START }) else {
  print("NOT_FOUND")
  exit(1)
}

ev.recurrenceRules = [EKRecurrenceRule(
  recurrenceWith: .weekly,
  interval: 1,
  daysOfTheWeek: [EKRecurrenceDayOfWeek(.saturday)],
  daysOfTheMonth: nil,
  monthsOfTheYear: nil,
  weeksOfTheYear: nil,
  daysOfTheYear: nil,
  setPositions: nil,
  end: EKRecurrenceEnd(end: RECUR_END)
)]
try store.save(ev, span: .futureEvents, commit: true)
print("updated_recurrence")
SWIFT
```

## One-week exception without duplicate conflict
If this week must move to Sunday but future remains Saturday:
- One-off: `Sample Medication (This Week)`
- Recurring series: `Sample Medication`

Do not keep both as `Sample Medication` at the same start time.

## Output contract to user
Always include:
- Action performed (`created`, `queried`, `deleted`, `updated`)
- Title
- Concrete date/time (with timezone)
- Count (`visible_total`, `removed`, `remaining_visible`)
- If duplicate-event policy triggered, explicitly state conflict and resolution
- For recurrence tasks: include `eventIdentifier/uid` and post-delete residual count
