# @nordeck/matrix-meetings-bot

## 2.9.1

### Patch Changes

- 6642d27: Update `i18next` to 27.2.17, `react-i18next` to 18.0.5, `i18next-cli` to 1.100.0.
- aa8333f: Update NestJS to 12.7.4.
- 6e540ed: Update `@matrix-widget-toolkit/events` to 1.1.0.
- 7b6aba6: Update `@vector-im/matrix-bot-sdk` to 0.12.1, `luxon` to 3.7.2, `class-validator` to 0.15.1,
  `@supercharge/promise-pool` to 3.3.0, `html-entities` to 2.6.1, `uuid` to 11.0.5,
  `react-router` to 7.18.8, `matrix-widget-api` to 1.20.0, `timezones-ical-library` to 1.11.1,
  development dependencies updates.
- Updated dependencies [6642d27]
- Updated dependencies [7b6aba6]
  - @nordeck/matrix-meetings-calendar@1.0.3

## 2.9.0

### Minor Changes

- cab1235: Use the Element fork `@vector-im/matrix-bot-sdk` 0.10.1-element.0 instead of `matrix-bot-sdk` 0.8.0

## 2.8.10

### Patch Changes

- ed251cc: Disable room creation for guest users by the bot
- 34a3234: Remove appConfig data from the possible parameters in default_events.json
- c03b866: Check that the user is a member of the parent room and has the required power level to create a meeting.
- 43d192f: Remove unnecessary Mustache rendering from the invite message sent by the bot.

## 2.8.9

### Patch Changes

- a5ab303: Update NestJS to version 12. Use Vitest instead of Jest for the bot and calendar packages.
- 834c212: Replace `@nordeck/matrix-bot-sdk` fork with upstream `matrix-bot-sdk` 0.8.0. Use Node version 24, and the Docker image builds on `node:24-trixie-slim` to keep support for s390x.
- Updated dependencies [a5ab303]
  - @nordeck/matrix-meetings-calendar@1.0.2

## 2.8.8

### Patch Changes

- 96422b4: Fix the issue that recent Synapse versions (>= 1.162) enforce stripped state on
  `/sync` invite state, which doesn't include `origin_server_ts`, required for
  monitoring calendar rooms. When this happens, we use the join event timestamp
  instead of the invite event.
- 90ac072: Fix power level calculations for the bot in v12 rooms

## 2.8.7

### Patch Changes

- 4bfd2ca: Pin trivy version to 0.69.3
  Pin trivy-action to v0.35.0
- f5f26e8: Update i18next-cli to 1.50.3, i18next to 25.10.10
- cfd73bc: Upload helm charts to OCI Registry, release helm charts
- 6d84653: Update direct message room detection logic
- Updated dependencies [f5f26e8]
  - @nordeck/matrix-meetings-calendar@1.0.1

## 2.8.6

### Patch Changes

- 0e678c8: Use i18next-cli instead of i18next-parser

## 2.8.5

### Patch Changes

- 765bce1: Improve Matrix Room Version 12 support by using `/_matrix/client/v3/capabilities` endpoint to retrieve synapse room default version. The `DEFAULT_ROOM_VERSION` option is not needed and is deleted.

## 2.8.4

### Patch Changes

- d3072da: Add support for Matrix Room Version 12. Added a new option `DEFAULT_ROOM_VERSION` to configure room version for the Bot.
- b4e01aa: Updates form-data package to mitigate CVE-2025-7783

## 2.8.3

### Patch Changes

- 348ac70: Adds SBOM report to widget, build and release assets

## 2.8.2

### Patch Changes

- dfccac3: Dependency updates to address CVE-2024-21538, CVE-2024-55565, CVE-2024-52798, CVE-2024-45296 and CVE-2023-26136

## 2.8.1

### Patch Changes

- 205a689: Use Node.JS 20 LTS and Debian Bookworm for the bot image

## 2.8.0

### Minor Changes

- 075c456: Enables encryption support for the Bot

## 2.7.2

### Patch Changes

- 73fd982: improve bot message formatting

## 2.7.1

### Patch Changes

- e6edc93: Use `@nordeck/matrix-meetings-calendar` package
- Updated dependencies [e6edc93]
  - @nordeck/matrix-meetings-calendar@1.0.0

## 2.7.0

### Minor Changes

- dc64521: Change the dockerfile run to alpine

### Patch Changes

- cb8bfda: Demote guest users if promoted by moderator

## 2.6.0

### Minor Changes

- 34c4ef8: Sign the release containers with cosign.

## 2.5.0

### Minor Changes

- ebbdfbd: Change power level of the guest users

## 2.4.2

### Patch Changes

- c76c8c8: Add missing invitation text when user is invited into existing meeting

## 2.4.1

### Patch Changes

- Update dependencies.

## 2.4.0

### Minor Changes

- 480b567: Bot sends a message when a single meeting is edited.

## 2.3.0

### Minor Changes

- c9d31a5: Include the recurrence information in the invitation text.

### Patch Changes

- ff6a877: Provide a base32_room_id50 template parameter for widget urls that can for example be used to template the pad-id of Etherpad.

## 2.2.0

### Minor Changes

- a1dfcb8: Add a messaging permission switch into the meeting creation view.
- d54db57: Use NeoDateFix as the product name.
- c80bfea: Include recurrence information in the meeting update notifications.

### Patch Changes

- 41937a2: Enable the s390x architecture in release builds.
- 3fc82e8: Apply the configured room layout when widgets are added or removed.

## 2.1.0

### Minor Changes

- aef42fb: Add support for recurring meetings to be created via Open-Xchange.

## 2.0.0

### Major Changes

- 6feb722: Remove support for redis and pantalaimon. The bot will use the file storage by default.

### Minor Changes

- d55243f: Configure widgets to be optional so they are not added to all meetings by default.

### Patch Changes

- 6feb722: Update the default values for the `MEETINGWIDGET_COCKPIT_NAME` and `BREAKOUT_SESSION_WIDGET_NAME` configurations.

## 1.1.1

### Patch Changes

- 5949a45: Performance optimizations to speedup and stabilize the operations when the bot manages a lot of meeting rooms.
- b8c3a9c: Only allow to remove participants that have a lower power level.
- 3e82540: Update the invite reason of pending invites when the meeting details are changed.
- 18ea615: Make sure meeting room is updated before invitations are sent
- 56c37ef: Delete a recurring meeting room after the last event took place.
- 098eb75: Add basic support to handle the storage of recurring meetings in a meeting room.

## 1.1.0

### Minor Changes

- 6e1763e: Include `arm64` and `s390x` builds.

### Patch Changes

- 2e5b96f: Bot not works in the bot to user private chat when 'enable_control_room_migration' is disabled.

## 1.0.4

### Patch Changes

- 04b1fbe: Meeting title could contain special characters.
- 7422816: Correctly handle missing configuration of `AUTO_DELETION_OFFSET`.
- ff8945f: Allow users to clear the meeting description.

## 1.0.3

### Patch Changes

- 6852977: Move static images and locales to the correct directory.

## 1.0.2

### Patch Changes

- 95b8d84: Include `LICENSE` file in container output and define concluded licenses in case of dual licenses.

## 1.0.1

### Patch Changes

- a711629: Include a `licenses.json` in the container image, which includes a list of all dependencies and their licenses.

## 1.0.0

### Major Changes

- 529947d: Initial release
