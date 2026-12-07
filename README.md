# Premix King till setup

QZ Tray **2.3.0+1** installer for Premix King tills, with the no-admin install method and the QZ Connect trust steps.

Download it from the [qz-tray-2.3.0 release](../../releases/tag/qz-tray-2.3.0).

The installer is the official QZ Tray build, Authenticode-signed by QZ Industries LLC (DigiCert EV). Verify with:

```
Get-AuthenticodeSignature .\qz-tray-2.3.0+1-x86_64.exe | Format-List
```

QZ Tray is by QZ Industries — see https://qz.io for licence and support.

## Install on a till

1. Run `qz-tray-2.3.0+1-x86_64.exe`. The normal per-user install is fine.
2. If the Windows elevation prompt itself crashes (`consent.exe` / "File system error (-1073740791)"), install without admin:
   - Unpack the installer with 7-Zip and copy the contents of `$PLUGINSDIR\payload` into `%LOCALAPPDATA%\Programs\QZ Tray`.
   - Run `qz-tray.exe` from that folder.
   - Add a Startup shortcut to `qz-tray.exe` with that folder as its working directory.
3. Check the tray icon reads **QZ Tray 2.3.0+1** and https://localhost:8181 shows the About page.
4. Install the store's trust certificate:
   - Copy the store's `override.crt` into the QZ Tray folder.
   - Add `authcert.override=override.crt` to `qz-tray.properties` in the same folder.
   - Restart QZ Tray (tray > Exit, then start it again).
5. Open the store's Shitfront **QZ Connect** screen once. The Details panel must show Organization, Common Name and fingerprint, and there must be no "Untrusted website" prompt.

Never tick "Remember this decision" and then Block on an unsigned request.
