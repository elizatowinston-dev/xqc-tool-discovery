# Opportunity Register

This is the central index: keep one row per permanent opportunity ID and one active canonical record per distinct problem. Search this register and the opportunity files before issuing an ID. When another stream reveals the same problem, add its evidence to the existing record and link that ID from the stream record instead of adding a duplicate row.

Each detailed record lives in exactly one lifecycle folder: `discovered/`, `validated/`, `approved/`, or `rejected/`. On a status change, move the same record, retain its ID and decision history, and update its link here. If a duplicate ID was already issued, do not delete or recycle it: mark that record `REJECTED` as a duplicate of the canonical ID, cross-link both records, and do not count it as a second active opportunity.

Source references should name the stream ID and exact elapsed timestamp(s), for example `STREAM-001 @ 00:12:34`. Add multiple stream references in the same row as evidence accumulates. The linked opportunity record contains the full evidence and decision history.

| Opportunity ID | Opportunity | Lifecycle status | Classification | Validation status | Source streams and exact offsets | Canonical record |
|---|---|---|---|---|---|---|

_No opportunities have been registered yet._
