# Training — completion-decision public contract facet (compatibility 1)

**Status:** documentation target for `@nuxt-layers/training`, not released or implemented. This facet realises the approved [Training conceptual specification](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/training/capability-record.md), outbound completion determination, decision lifecycles and cross-capability relationship register. The remaining Training design is not replaced by this narrow published facet.

```ts
export namespace TrainingCompletionV1 {
export type Id = string
export type Instant = string // qualified UTC RFC 3339, millisecond precision
export type Revision = number // positive safe integer, source-owned
export type Scope = Readonly<{installationId:Id;tenantId:Id;ownerGroupId:Id}>
export type Ref = Readonly<{owner:string;type:string;id:Id;scope:Scope;revision?:Revision}>
export type Context = Readonly<{scope:Scope;actor:Ref;purpose:string;correlationId:Id}>
export type ReadResult<T> =
 | {state:'complete';value:T;scope:Scope;observedAt:Instant;asOf:Instant;freshUntil:Instant;revision:Revision}
 | {state:'partial'|'stale';value?:T;scope:Scope;observedAt:Instant;asOf:Instant;limitations:readonly string[]}
 | {state:'concealed'|'denied'|'unavailable'|'unknown';code:string;correlationId:Id}

 export type CompletionQuery = {ref:Ref;subject:Ref;issuer:Ref;asOf?:Instant}
 export type Completion = {
   completion:Ref;subject:Ref;programme:Ref;authority:Ref;criteria:Ref;
   sourceRevisions:readonly Ref[];evidence:readonly Ref[];
   status:'in-progress'|'evidence-pending'|'eligible'|'completed'|'incomplete'|'disputed'|'corrected'|'withdrawn'|'superseded';
   finality:'final'|'non-final';
   review:'none'|'pending'|'resolved'|'unknown';
   effectiveAt:Instant;recordedAt:Instant;effectiveUntil?:Instant;predecessor?:Ref;
   title?:string;outcomes?:readonly {ref:Ref;met:boolean}[]
 }
 export interface Service {
   getCompletionDecision(c:Context,q:CompletionQuery):Promise<ReadResult<Completion>>
 }
}
```

Server-only typed completion-decision query; no new public HTTP endpoint introduced by this facet. Training checks trusted IAM caller/consumer, actual owner group, subject, purpose and explicit current permission to read that learner's completion decision; no implied cross-tenant access or new permission engine. Reference revision selects original immutable decision; absence of revision selects current; historical asOf is labelled and not current authority. Exact Course revision and frozen criteria, source revisions and evaluator/authority provenance must be confirmed. Only complete current final completed (or corrected with positively confirmed completion at its successor revision) and no pending/unknown review permits a Training achievement claim; provisional, participation, scheduled attendance, eligibility, external observations, disputed, incomplete, superseded, withdrawn or unavailable evidence never prove completion. This does not represent an accredited award or licence; Qualification independently determines its award, Credentials independently issues only an approved claim. Required withheld fields or source evidence produce partial/unknown. FreshUntil is the qualified minimum of applicable source/authority limits, never refreshed by transport or cache. Refuse if subject, issuer, source, purpose or scope mismatch; conceal absent/denied records consistently, safe source error codes for invalid evidence, denied request, stale revision, conflict, unavailable/uncertain, no raw error or learner dossier. Requery authoritative completion on committed authenticated completion/correction/dispute/withdrawal signal; at-least-once deduplication by owner/event ID, revision gaps reconciled from source, no stale event restoration. Consumer retains reference/revision and its own effect and receipts. No mandatory reverse dependency on Credentials. Isolated doubles reproduce current final, nonfinal/negative, withheld, stale, disputed, corrected/withdrawn, unknown/unavailable; never bypass access.
