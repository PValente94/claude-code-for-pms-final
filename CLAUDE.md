# Rook Industries — course working file

## Session scope — Product School lab

This directory is coursework for Product School's "Claude Code for PMs"
certification. Everything in it is a fictional teaching scenario.

- Do not save anything from this session to memory, to a user profile,
  or to any file outside this directory.
- Do not carry context from this directory into unrelated sessions.
- Rook Industries is not a real company. Nothing here is a fact about
  the world.
- Answer only the question the student asks, from the sources they
  name. Don't investigate beyond it or offer a theory about what
  Release 4.2 changed unless they ask for one.
- Read and write only within this directory.
  Exceptions, for the course-setup and wrap-up skills only:
  - When the student asks you to check their setup, save their work or wrap up a session, that request is their yes. You may run the GitHub command-line program installed at ~/.ccpm/gh for those checks and saves, and look in that folder to find it.
  - For a repair, first tell the student in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the student's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).
  Outside this directory you still never write, edit or delete anything else.

<!-- Keep the block above at the top of this file. Everything you add
     during the course goes below this line. -->

---

## Working context

I'm the new PM for **Rook Dispatch**. I started Monday 24 Aug 2026 and replaced
Priya Raghunathan, who left on 21 Aug with no overlap. Sources: rook-wiki (About Rook,
Glossary, Team directory, Releases, Q3 roadmap, product briefs) and
`00-rook/company/notes/handoff-from-priya.docx`.

### The company
- Rook Industries sells coordination and provisioning software to independently
  operating masked responders and to their handlers and quartermasters. Publicly it
  presents as a logistics/workforce vendor for emergency services. It has 241 staff
  and is headquartered at Site Aleph, with offices in Berlin, Singapore and Cornwall.
  Most staff work remotely.
- Revenue is a subscription priced per active responder. The release train is
  monthly (4.x).
- **Confidentiality is contractual.** Rook stores no cover-to-legal identity mapping:
  only capability tags, availability windows and callout history. Never design or
  analyse anything that tries to identify a responder. See Security Policy 4.1.

### Products
- **Rook Dispatch** (mine) gets the right responder to an incident. The flow:
  incident arrives in console → responders ranked by routing priority → ping to the
  top responder → taken, or turned down/missed and passed to the next in line.
  Handlers use the web console; responders use the native phone app.
  Routing config ships with the release; handlers can't change it at runtime.
  - Metrics: **acceptance rate** (headline, reported weekly in aggregate),
    **time-to-accept** (median seconds), **coverage gap**.
- **Rook Supply** handles requisitions → quartermaster approval → fulfilment,
  maintenance schedules and field failure reports. Supply *reads* the **Responder
  Availability Record**, which Dispatch writes. Any Dispatch change to that record
  lands in Supply's maintenance scheduling with no change on Supply's side.

### Vocabulary (Rook-specific meanings)
- **Responder**: takes callouts. Not an employee. A record with tags and availability.
- **Handler**: looks after one or a few responders and is the main console user.
- **Quartermaster**: owns gear stock and approvals (a Supply user).
- **Callout**: a request to attend an incident. **Ping**: one callout offered to one
  responder. **Taken / Turned down / Missed**: missed means no answer before the
  **ping wait** ran out. Missed and turned down are recorded separately.
- **Routing priority**: the ranking score. Inputs are proximity (travel-time
  estimate), availability, capability match and recent acceptance history.
  Turning down or missing a ping lowers future rank.
- **Capability tag**: flight, structural-entry, hazmat-tolerant, cold-weather,
  aquatic, crowd-management, de-escalation.
- **Coverage gap**: no available responder had the required tags. "Nobody could"
  is a different problem from "nobody would."
- **Mutual aid**: cross-area cover. Not supported; on the Q4 exploration list.

### People (Dispatch team; 4.2 page comments are signed by role)
| Role in comments | Name | Location | Notes |
|---|---|---|---|
| Engineering manager | Marcus Oyelaran | Site Aleph | Runs Dispatch eng. Priya says start here; can pull rough numbers |
| Staff engineer | Wen Li | Berlin | Built the routing. No good doc exists; ask her. Was away 14–24 Aug |
| Product designer | Sofia Marino | Site Aleph | Console + phone app; ran the September interviews |
| Support lead | Nadia Hoffmann | Berlin | Owns tickets; hears handler pain first. Priya suggests a standing 15 min |
| Director of Product | Helen Achebe | Site Aleph | My director; owns roadmap and commitments |
| Data analyst | Ravi Menon | Singapore | Owns the official weekly acceptance numbers |
| (former PM) | Priya Raghunathan | — | Left 21 Aug; Marcus has her number |

Named customers in the wiki include handlers Halloran (Sgt. Bulwark), Aunt Dot
(Vesper), Mr. Ambrose (Captain Vantage) and Kip (Meteor Mite, The Gale).

### Releases
- **4.0** (7 Apr 2026): console navigation, responder profile redesign, routing
  override audit log.
- **4.1** (16 Jun): proximity uses travel-time estimate, bulk callout, push
  reliability.
- **4.2** (12 Aug): change to who gets pinged (proximity weighted up relative
  to recent acceptance history), ping wait cut 90s → 60s, console filters persist,
  three defect fixes. The release notes leave out deferred items.

### Where things stand (as of late Aug 2026)
- **4.2 is the open issue.** The comments on the wiki's 4.2 page say:
  - Callout tickets have run about 3x normal since release. About two-thirds say "phone
    never goes off" and one-third say "gone before I could answer." Nadia can
    explain the second (the shorter ping wait) but not the first.
  - Marcus asked whether the routing change was meant to apply to responders who
    have been turning jobs down. The config doesn't distinguish them, and nobody has
    answered yet.
  - A handler emailed support directly, which is unusual.
  - Priya's view (comments and handoff) is that it's mostly seasonal ("August is
    always soft"), that September should be checked first, and that it shouldn't
    turn into a revert conversation. The team agreed to regroup on 4.2 about a week
    after I started, and Nadia is preparing a ticket breakdown.
  - Nobody has posted real acceptance numbers yet. Ravi owns the weekly numbers.
- **Q3 roadmap** (last reviewed 30 Jun; all items owned by Priya, so now
  presumably mine): committed to 4.2 were the change to who gets pinged, ping
  timeout tuning and **Availability Confidence** (a confidence score next to stated
  availability). Availability Confidence is not in the 4.2 release notes.
  Requisition approval chains (Supply) is committed to 4.3. Handler phone app and
  Shared cover between responders are both "Exploring" for Q4. Items with release
  numbers are locked, and changes go through Product.
- **Priya's open to-dos:** (1) agree with Helen which items squeezed out of 4.2 are
  still Q3 commitments; (2) write the missing description of how routing decides
  who gets pinged; (3) treat filter-persistence tickets as noise.
- **Product briefs:**
  - *Bulk Callout* (Jan): says nobody has picked it up, but 4.1 notes list it as
    shipped.
  - *Routing Override Audit Log* (Mar): says it's ready to build after the profile
    redesign, but 4.0 notes list it as shipped.
  - *Handler Phone App* (Sep): Sofia is exploring it; it's not staffed.
  - *Requisition Approval Chains* (Supply, Jul): the core ask is a second sign-off
    over $2,000, but the brief has a lot of scope creep and phasing is TBD.
  - Two briefs don't match the release notes, so check their status before relying
    on them.

Session 1 notes:
- No Rook doc answers Marcus's question. The roadmap entry "Change to who gets
  pinged" is one line: "Weight proximity more heavily when ranking who gets pinged."
- Marcus's question is about intent: was it deliberate that the 4.2 proximity boost
  applies to responders who've been turning jobs down too? It is not a claim that
  the rank penalty for turning down or missing pings has stopped working.
- The routing code, README and CHANGELOG are in `00-rook/code/dispatch-routing/`.
  None of them have been read yet. They can show what 4.2 does; only Wen or Marcus
  can say whether it was intended.
