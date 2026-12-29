# ToolNova UX Contract

## Product context
- Audience: people managing personal, study, work and small-business tasks.
- Primary jobs: capture tasks, plan dates, track completion and reserve focus time.
- Target market(s): India-compatible, English-first.
- Active locales: English UI; device-local dates and time.
- Accessibility target: semantic controls, visible focus, readable contrast and reduced-motion support.

## Visual contract
- Project DESIGN.md: DESIGN.md.
- Token ownership: DESIGN.md documents CSS variables in src/styles.css.
- Runtime source: src/styles.css :root and [data-theme=dark].
- Supported themes: light and dark.

## Canonical UI Map
| Capability | Canonical owner | Source of truth | Allowed variants | Verification |
|---|---|---|---|---|
| Date | Native date/time input | Browser / Android WebView | Native | Android device |
| Form | Task bottom-sheet form | src/main.js | Create / edit | Form submit |
| CRUD | Task data functions | src/main.js | Return to current view | Add/edit/complete/delete |
| Navigation | Bottom navigation | shell() in src/main.js | Four destinations | Tap navigation |

## Navigation and responsive behavior
- Persistent destinations: Today, Calendar, Focus, Profile.
- Task create/edit: bottom sheet with explicit close and save actions.
- Mobile: one-column layout, fixed bottom navigation and quick-add button.
- Authentication: local sign-up/sign-in uses a salted PBKDF2 password hash stored on this device; there is no email verification or server-side identity provider.
- Data: profile and task records are device-local; local sign-in works only on the device where the account was created. There is no cloud account or cross-device sync.

## Async and resilience
- Task data is stored locally on the device.
- Reminder scheduling is available only in the native Android build and requires notification permission.
- If permission is denied, tasks remain usable without notifications.
- Export provides a JSON backup.

## Validation
- Task title and due date are required.
- Profile name is required during first-run setup.
- Destructive delete is a separate labelled action.

## Verification
- Build with npm run build.
- Android packaging with npx cap sync android and ./gradlew assembleDebug.
- Remaining manual QA: Android notification permission and reminder delivery across app/background states.
