# Requirement Traceability Matrix (RTM)

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-001 | Room constructor and `Connect` graph | Dungeon-foundation xUnit `RoomTests`, plus `RoomConnectionTests` | IMPLEMENTED—UNVERIFIED | Three-room dungeon slice |
| AGB-FR-002 | `ShowRoom(player.CurrentRoom)` on move and "LOOK" | Entrance, Gallery, Archive descriptions; manual "LOOK" | PARTIAL | Visible-room slice |
| AGB-FR-003 | `Player.TryMove`, "GO" dispatch | xUnit `PlayerTests` round trip and manual commands | PARTIAL | Closed-door blocking belongs to the full requirement |
| AGB-FR-004 | Missing-neighbor and invalid-direction handling | xUnit accepted/rejected-move tests; manual "GO NORTH" and "GO UP" | PARTIAL | Connected-room movement rejection |
| AGB-NFR-001–003 | Interactive console and input guards | xUnit `InputTests` plus manual grammar and EOF scenarios | PARTIAL | The command loop provides text feedback and accepts case-insensitive directions; introductory command set |
| AGB-RULE-003 | Persistent `CurrentRoom` reference | xUnit room-identity and inspection tests; manual move / "LOOK" | PARTIAL | Persistent location state |

## Lesson 02

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-008 | `Room.Items`, `PlaceItem`, `ShowRoom` | Room-collection test; Gallery LOOK | IMPLEMENTED—UNVERIFIED | Several collectible items in one room. |
| AGB-FR-009 | `Player.TryTake`, TAKE branch | Transfer and rejection tests; manual TAKE | IMPLEMENTED—UNVERIFIED | Current-room item selection. |
| AGB-FR-010 | `Player.Inventory`, `ShowInventory` | Multi-item test; empty and populated INVENTORY | IMPLEMENTED—UNVERIFIED | Multi-item possession and display. |
| AGB-FR-011 | `Player.TryDrop`, `Room.PlaceItem`, DROP branch | Drop/retake test; manual route | IMPLEMENTED—UNVERIFIED | Transfer to the current room. |
| AGB-RULE-001 | Initial placement and transfer operations | Source/destination membership checks | PARTIAL | Sample items occupy intended locations; cross-room setup duplicates are not prevented. |
| AGB-RULE-002 | `TryTake`, `TryDrop` | Transfer and rejection tests | IMPLEMENTED—UNVERIFIED | Successful operations move the original reference. |
| AGB-RULE-003 | Persistent room and player collections | Travel/drop/retake tests; manual route | PARTIAL | Item changes persist in this lesson's world state. |
| AGB-FR-002 | Extended `ShowRoom` | LOOK in the three visible sample rooms | PARTIAL | Dark-room visibility is not implemented. |
| AGB-FR-001 | Inherited `Room.Connect` | Room-connection regression tests | IMPLEMENTED—UNVERIFIED | Three interconnected rooms remain available. |
| AGB-FR-003 | Inherited `TryMove`, GO | Movement regression tests and manual route | PARTIAL | Ordinary exits work; closed-door blocking is not implemented. |
| AGB-FR-004 | Inherited `TryMove`, GO | Invalid-direction and absent-exit tests | PARTIAL | Ordinary invalid moves reject; doors and other blockers are not modeled. |
| AGB-NFR-001 | Console command loop | Manual command scenarios | IMPLEMENTED—UNVERIFIED | Current features use a text interface. |
| AGB-NFR-002 | `TryTake`, `TryDrop`, console messages | Success and rejection scenarios | PARTIAL | Supported commands provide explanatory feedback. |
| AGB-NFR-003 | Input and target checks, EOF handling | Inherited input tests; malformed-command scenarios | PARTIAL | Supported invalid commands and targets are handled. |
## Lesson 03

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| AGB-FR-005 | `Room.IsLit` and guarded `ShowRoom` | Dark entry and direct helper inspection | PARTIAL | Visibility without a Lamp is implemented; active illumination is deferred. |
| AGB-FR-006 | `Player.ReturnDirection`, Grue phase before domain effects | `GrueCommandTests`, manual retreat and wrong-way GO | PARTIAL | No-Lamp hazard slice implemented; Lamp exceptions and light-loss cases remain. |
| AGB-FR-003–004 | Existing `Player.TryMove` with return tracking | Movement test; lit-room failure and retreat scenarios | PARTIAL | Current room graph works; doors and blocked passages are later requirements. |
| AGB-FR-024 | Grue defeat exits the command loop | `GrueCommandTests` fatal movement and TAKE paths | PARTIAL | Grue defeat is implemented; other causes of defeat are not introduced here. |
| AGB-FR-002 | Lit-room `ShowRoom`, guarded dark displays | Enter dark Archive; LOOK in Gallery | PARTIAL | Full visibility behavior will include active light sources. |
| AGB-NFR-006 | `DescribeGrueEncounter` with command-sensitive text | GO, DROP and INVENTORY scenarios | IMPLEMENTED—UNVERIFIED | Exact wording is illustrative. |