# Design spec

Written once, implemented natively three times. Each page of the spec says what the
user can do and see, not how it is drawn.

## Pages (starting point, taken from the Windows app; to be reviewed)

| Page | Purpose |
|------|---------|
| Enrollment | Enter a one-time code and enroll this device |
| Networks | The networks this device is in, with per-network actions |
| Status | Connection state, addresses, last contact |
| Settings | Service and update settings (changing them needs an administrator) |

Plus the tray or menu-bar item: state icon, a short status line, and a few actions.

## To write
- Navigation model and page order, per platform conventions that must still match
- Status states and their wording (connected, connecting, offline, revoked, moved, update available, needs elevation)
- Tray or menu-bar menu items
- Error and empty states
- Which behaviour is identical everywhere, and which follows platform conventions
