# Osysharp.HumanRequests — changes

## 2.0.0
- Grouped into classes (`osy restructure`): a request's own calls are members of `HumanRequest` (`request.Answer(…)`), what reads a request as a person sees it is on `RequestView`, and the lists of what waits on people are on `WaitLine`. Calls move:
  - `AcceptRecommendation(request, …)` → `request.AcceptRecommendation(…)`
  - `AnswerByLink(…)` → `HumanRequest.AnswerByLink(…)`
  - `AnswerLinkFor(request)` → `request.NewAnswerLink()`
  - `AnswerRequest(request, …)` → `request.Answer(…)`
  - `ApprovalCovers(request, …)` → `request.ApprovalCovers(…)`
  - `ApproveKey()` → `HumanRequest.ApproveKey()`
  - `ApproveRequests(…)` → `HumanRequest.ApproveAll(…)`
  - `CancelRequest(request, …)` → `request.CallOff(…)`
  - `EraseFromRequest(request, …)` → `request.ErasePerson(…)`
  - `ExtendRequest(request, …)` → `request.Extend(…)`
  - `OutcomeOf(request)` → `request.Outcome()`
  - `PutRequest(…)` → `HumanRequest.Put(…)`
  - `RejectKey()` → `HumanRequest.RejectKey()`
  - `ReplaceRequest(old, …)` → `old.AskAgain(…)`
  - `RevokeAnswerLink(request)` → `request.RevokeAnswerLinks()`
  - `SendAnswer(…)` → `HumanRequest.SendAnswer(…)`
  - `SendAnswerByLink(…)` → `HumanRequest.SendAnswerByLink(…)`
  - `UseApproval(request, …)` → `request.UseApproval(…)`
  - `ViewByLink(…)` → `RequestView.ReadByLink(…)`
  - `ViewRequest(…)` → `RequestView.Read(…)`
  - `WaitingLines(…)` → `WaitLine.Read(…)`
  - `WaitingLinesOf(…)` → `WaitLine.ReadFor(…)`
- No longer public, so a project cannot call them: `RequestKindKey(…)`, `DoneKey()`, `When(…)` and `AnswerDraft.ToAnswer()`. They are the package's own now; the helpers that were never public moved with them and are not listed.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.HumanRequests@2;`, then the calls above.
