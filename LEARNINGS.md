# Engineering challenges and learnings

## From prototype to production

A working interface was not enough: the school needed persistent storage, managed authentication, reliable deployment and recovery.

**Learning:** separate presentation, persistence, access control and operational concerns.

## Managed authentication and sensitive exports

Fresh export authentication introduced an additional state transition. A CSV acceptance failure led to investigation of export request handling and audit evidence, followed by a targeted fix and successful verification.

**Learning:** verify complete user journeys, preserve progress and make interrupted workflows resumable.

## Backup versus recovery

The launch workflow restored synthetic records, revision history and audit events in isolation before ordinary admissions were enabled. The first scheduled encrypted production snapshot was subsequently verified.

**Learning:** a backup is not evidence of recoverability until a restore is tested. CSV exports are not complete database backups.

## Independent releases

Initial production activation preserved the older public website. A separate release updated the public experience while preserving administration.

**Learning:** independent release boundaries reduce unnecessary operational risk.

## AI-assisted engineering

AI tools supported implementation, debugging and test iteration. My role included defining requirements, reviewing decisions, operating deployment tools, completing real authentication and recovery steps, and resolving acceptance blockers.

**Learning:** AI output is not proof of production readiness; live evidence and precise diagnosis matter.
