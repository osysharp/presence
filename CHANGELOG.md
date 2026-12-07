# Osysharp.Presence — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `Ago(…)` → `ConflictWords.Ago(…)`
  - `Colleagues(…)` → `RecordSeat.Colleagues(…)`
  - `MovedFirst(…)` → `ConflictWords.MovedFirst(…)`
  - `SeatActivity(…)` → `RecordSeat.Announce(…)`
  - `TookFirst(…)` → `ConflictWords.TookFirst(…)`
  - `WhoIsHere(…)` → `RecordSeat.WhoIsHere(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Presence@1;`, then the calls above.
