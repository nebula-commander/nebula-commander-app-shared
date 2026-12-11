# Contract tests

A fake service that speaks the service API schema (pinned to a released version), and
fixtures for each state: not enrolled, enrolling, connected, offline, revoked,
server moved, update available, needs elevation. Each app runs its tests against it.
