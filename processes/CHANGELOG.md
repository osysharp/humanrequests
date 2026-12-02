# Osysharp.HumanRequests.Processes — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `Answered(…)` → `RequestsOnRuns.Answered(…)`
  - `Asked(…)` → `RequestsOnRuns.Asked(…)`
  - `AskedOf(…)` → `RequestsOnRuns.AskedOf(…)`
  - `CalledOff(…)` → `RequestsOnRuns.CalledOff(…)`
  - `ItsDatePassed(…)` → `RequestsOnRuns.ItsDatePassed(…)`
  - `NobodyAnswered(…)` → `RequestsOnRuns.NobodyAnswered(…)`
  - `RequestSubject()` → `RequestsOnRuns.SubjectKind()`
  - `TellItWithoutThem(…)` → `RequestsOnRuns.TellItWithoutThem(…)`
- `NamedOrSomebody(…)` and `TellTheRun(…)` are no longer public: they are `RequestsOnRuns`' own steps.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.HumanRequests.Processes@2;`, then the calls above.
