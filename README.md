# Tickety

A mobile ticketing app built with Expo. Event passes (tickets) are held on the phone and checked at the door. There is no hosted server.

## Scope

**Phase 1 (current): event passes**
- Receive and store event passes on the device
- Show a pass as a scannable QR code for entry
- Validate passes offline at the door

**Phase 2 (after NFC approval)**
- Store and present passes via NFC (Apple Core NFC / Android HCE), pending platform approval

**Out of scope for now**
- Any hosted backend or account server
- Payments

## Constraints

- No server to host. Passes must be verifiable offline, and sync must work without a central service.
- Expo managed workflow, Expo Router for navigation (`src/app/`), components and logic outside `src/app/`.
- Native config goes in `app.json` and config plugins, never hand-edited `ios/` or `android/`.

## Decision: how passes sync without a server

**Signed passes with offline verification.** The organizer's device signs each pass with a private key (Ed25519). Door scanners verify the signature with the public key, so they need no network and no server.

- Passes are delivered to the holder's phone as a signed payload (QR code or file share). The app stores them locally.
- Entry is checked by verifying the signature and the event ID on the scanner.
- Double-entry prevention: scanners keep a local "redeemed" list. Scanners sync that list with each other by QR or local network when they are near each other. This is best-effort, so a pass could be used twice across two separated doors until the lists sync.

**Why this option:** it needs no server, works offline at the door, and avoids platform-specific cloud accounts. The tradeoff is that duplicate-entry detection is not instant across scanners. Device-to-device transfer and cloud storage were rejected because they either lack a backup copy or add OAuth setup, and neither is needed for the first version.

## Running

```powershell
npm install
npm run start
```

Use `npx expo install <package>` to add dependencies so versions match the SDK.
