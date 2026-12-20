# Save Vault — User Guide

Save Vault is a desktop save-management and editing project for supported GTA VI single-player save data. Its Meridian interface brings save editing, garage tools, local snapshots, comparisons and platform-specific workflows together.

> **Compatibility and testing:** Features depend on the save format, game build, platform, and available integration. The interface has been demonstrated with synthetic saves; that is not evidence of successful live Xbox or PS5 transfer. Console integration is experimental and is not guaranteed to work on every console, account or game update. Save Vault is an independent project, not an official Rockstar Games, Microsoft or Sony product. Use only your own single-player saves.

## Contents

1. [Features](#1-features)
2. [System requirements](#2-system-requirements)
3. [Installation and first launch](#3-installation-and-first-launch)
4. [Meridian interface](#4-meridian-interface)
5. [Platform workflows](#5-platform-workflows)
6. [Editing and applying a save](#6-editing-and-applying-a-save)
7. [Story and inventory editing](#7-story-and-inventory-editing)
8. [Character editor](#8-character-editor)
9. [Garage workshop](#9-garage-workshop)
10. [Snapshot vault](#10-snapshot-vault)
11. [Batch operations](#11-batch-operations)
12. [Save comparison](#12-save-comparison)
13. [Data browser](#13-data-browser)
14. [Backups and recovery](#14-backups-and-recovery)
15. [Accounts and privacy](#15-accounts-and-privacy)
16. [Troubleshooting](#16-troubleshooting)
17. [Safe editing practices](#17-safe-editing-practices)
18. [Frequently asked questions](#18-frequently-asked-questions)
19. [Versions and updates](#19-versions-and-updates)
20. [Project resources](#20-project-resources)

---

## 1. Features

| Area | Purpose |
| --- | --- |
| Save editor | Inspect and edit supported single-player save fields. |
| Character and inventory | Manage recognised money, possessions, clothing, inventory and progression fields. |
| Garage workshop | Inspect and adjust supported vehicle appearance and performance parameters. |
| Xbox and PlayStation tabs | Access platform-specific integrations, where available and authorised. |
| Snapshot vault | Preserve local copies of accessible saves, compare changes and recover from earlier snapshots. |
| Batch tools | Process compatible saves together, within the currently supported batch limit. |
| Comparison | Review decoded differences and inspect raw bytes in a read-only comparison. |
| Validation | Identify detectable problems before exporting or applying a save. |

Feature availability depends on the detected format and the information present in the opened save. A control being visible does not guarantee that a particular value is supported by the current game build.

## 2. System requirements

- A supported desktop operating system and a compatible Python installation where required by the release.
- Windows 10 or 11 (64-bit) for Windows-specific Xbox functionality.
- macOS or Linux may be used for compatible local tooling; platform integrations may require Windows or separately configured services.
- Enough free disk space for the extracted application, Python dependencies, original saves, working copies and backups.
- Internet access for the initial dependency installation and platform services that require it; local snapshot work does not inherently require a console connection.
- Permissions to read and write the chosen working directory.

Use the requirements listed in the repository for the downloaded version. Console access, compatible save data and any required third-party integration must already be legitimately available to you.

## 3. Installation and first launch

1. Open the project's repository or Releases page and obtain the desired version.
2. Extract the entire archive into a normal local folder rather than running scripts inside the ZIP.
3. On Windows, double-click `Start-Windows.bat` if included, or open a terminal in the extracted folder and run:

   ```powershell
   py launch.py
   ```

4. On macOS or Linux, use the supplied launch script if present, or run:

   ```sh
   python3 launch.py
   ```

5. Allow the first-run launcher to install its required Python dependencies. If installation fails, inspect the terminal output before continuing.
6. Open the interface displayed by the launcher. Keep its process running while using the local application.
7. Select a local working folder and prepare a backup of the save you intend to inspect.

Do not run unexpected installers or scripts from unofficial mirrors. Check the release documentation for changes to supported Python versions and launch commands.

### Windows virtual machines and shared folders

When running Windows in a virtual machine on a Mac, move the extracted application to a local Windows folder such as `C:\SaveVault`. Paths such as `\\Mac\Home\Downloads` are UNC network paths; some Windows launchers and virtual environments cannot use them as their current directory.

## 4. Meridian interface

The interface is designed around task-focused screens rather than exposing every field at once. The exact tabs and labels may differ between releases.

- **Dashboard / Home:** entry point for opening saves, checking the active workspace and choosing a workflow.
- **PlayStation:** platform-specific functionality and its connection/setup state.
- **Xbox:** platform-specific functionality and its connection/setup state.
- **Editor:** decoded save fields, categories and editing controls.
- **Garage:** vehicle selection and supported customisation parameters.
- **Vault:** local snapshots, import, export, restoration and comparison tools where available.
- **Settings / dialogs:** configuration, validation results, confirmation prompts and feedback.

Always check which save, platform and slot are active before applying a change. A preview or pending edit is not necessarily a successfully written console save.

## 5. Platform workflows

### Xbox

Xbox save containers and cloud synchronisation are not interchangeable with ordinary desktop files. The Windows-specific integration depends on the supported services, account permissions, save format and available configuration.

1. Use a supported Windows environment and your own Xbox account.
2. Use the platform's normal sign-in and authorised integration flow if the installed release provides it.
3. Confirm the title, profile and save are the intended ones.
4. Preserve any available original copy before editing.
5. Open the save only when the integration can read and validate its format.
6. Export or apply through a supported workflow, if available, and verify the result in single-player.

A direct USB import for arbitrary Xbox console saves is not implied. Windows cloud integration does not guarantee compatibility with every Xbox console, title or account. Live console synchronisation has not been independently verified here.

### PlayStation 5

PlayStation save containers are platform- and account-bound. Accessible local data, a separately authorised worker or compatible integration may be needed depending on the installed release.

1. Use your own console and account.
2. Follow supported platform backup and transfer processes and the installed release's documented integration prerequisites.
3. Keep an untouched copy where the supported workflow allows.
4. Inspect the save only after the integration recognises the data.
5. Validate the edited data and use an authorised supported restore/export route if available.
6. Verify the result in single-player.

Stock PS5 system backup and data transfer are not equivalent to unrestricted per-title save editing. Save Vault cannot promise direct access to arbitrary native PS5 containers. A local decrypted save also cannot automatically become a valid native console save. A separate integration must meet applicable platform requirements.

### Local files and cross-platform limitations

The local vault can manage accessible save files without a console connection. Use matching title, save format, schema and build. Copying a file between platforms, changing its extension or importing it into the vault does not convert or re-sign its container.

## 6. Editing and applying a save

Use this sequence for any supported editing session:

1. **Backup:** preserve the original separately.
2. **Open:** choose the intended save and wait for successful format recognition.
3. **Inspect:** review the current values, character, slot and build information when exposed.
4. **Edit:** change one small group of supported fields at a time.
5. **Validate:** review warnings and fix invalid or incompatible values.
6. **Compare:** examine differences from the original before committing.
7. **Export:** write a separate output file or use the appropriate supported integration.
8. **Test:** load the result in single-player, verify the modified fields and check ordinary game behaviour.
9. **Snapshot:** retain a known-good copy and a record of the changes.

Never interpret a successful local export as proof of a successful console upload. If a required platform integration or validation step fails, stop rather than forcing the file through.

## 7. Story and inventory editing

Depending on the supported schema, the editor may expose:

- Character balances and story-mode money.
- Owned weapons, ammunition and consumables.
- Clothing, wardrobe entries and outfit-related fields.
- Owned items and other recognised inventory entries.
- Character statistics and selected progress counters.
- Recognised mission, completion and progression fields.

Select the appropriate character or record before editing. Use values that the game format supports, avoid impossible combinations, and leave unknown flags unchanged. A mission completion value may not perform the associated prerequisites, rewards or world-state changes; progression editing can therefore create inconsistent saves.

These tools are intended for single-player data only. They do not promise modification of online balances, purchases or account entitlements.

## 8. Character editor

The character editor groups recognised player-specific values into a more manageable view.

### Typical workflow

1. Open a supported save and select the intended character.
2. Inspect the existing attributes and available item lists.
3. Adjust supported money, outfit, inventory or character statistics fields.
4. Confirm each changed value in the editor.
5. Validate and export a working copy.
6. Test the character and outfit in-game.

Not all characters or clothing IDs are interchangeable. An item absent from the current build, an invalid ID or an incompatible outfit combination may be ignored, reset or cause loading problems. Back up before experimenting with appearance or progression.

## 9. Garage workshop

The workshop provides a dedicated view of supported vehicle records and their available modification fields.

### Vehicle selection

Choose an existing recognised garage entry. Review the model, slot, original values and the available fields. Keep a separate backup before modifying a vehicle.

### Performance categories

| Category | What it represents |
| --- | --- |
| Engine | Recognised engine upgrade or performance-related parameters. |
| Turbo / supercharger | Supported forced-induction settings or upgrade flags where the schema exposes them. |
| Suspension | Available suspension upgrades, ride-height or related handling parameters. |
| Steering | Recognised steering or handling values, where present. |
| Grip and traction | Supported traction-related values or upgrades. |
| Braking and drivetrain | Relevant parameters only where supported by the current schema. |

These are save fields, not a full vehicle-physics engine. Availability, units and actual in-game effects depend on the vehicle model and game build. For instance, changing an upgrade flag does not necessarily create a functional supercharger simulation or a freely adjustable suspension system.

### Appearance categories

Recognised visual fields may include paint, body options, wheels, plates, lights and other model-specific modifications. Only apply options supported by the selected vehicle. Models can use different modification slots.

### Recommended workflow

1. Select the garage vehicle.
2. Inspect its original configuration.
3. Change the desired engine, forced-induction, suspension or appearance fields.
4. Review the change summary and validation results.
5. Export a new copy.
6. Test the vehicle in-game, including normal driving and loading the saved garage.

Visual previews are illustrative unless explicitly backed by an actual supported asset. External 3D models are not necessarily bundled, and must be obtained and used with the appropriate rights.

## 10. Snapshot vault

The Vault is a local management layer for accessible save data.

- **Capture:** record the already-open, accessible save or working state.
- **Import:** add an available compatible save file to the local workspace.
- **Compare:** inspect differences between selected snapshots.
- **Branch:** maintain separate working histories where the feature is exposed.
- **Restore:** return to a known snapshot.
- **Export:** save an available local copy for backup or later use.

Suggested snapshot labels include `original`, `before-garage`, `garage-test-01`, and `verified-in-game`.

A snapshot is not necessarily a native signed console backup. Restoring a snapshot does not automatically revert arbitrary external changes or cloud state. Console restoration requires a compatible and authorised platform mechanism.

## 11. Batch operations

The batch workflow supports groups of **2–8 compatible saves** where available. This limit refers to a batch operation, not the total number of save slots supported by a console or the vault.

1. Select the intended files.
2. Confirm they use compatible platform, profile and format/build metadata.
3. Review the proposed operation and affected files.
4. Preserve individual originals.
5. Run the operation and inspect its result for each file.
6. Keep failed or unvalidated outputs separate.

Do not mix unrelated accounts or incompatible schemas. A successful operation on one file does not prove that the rest succeeded.

## 12. Save comparison

Use the comparison tools to review changes before exporting.

- Select the original and modified snapshot.
- Inspect recognised decoded fields and values where available.
- Inspect raw byte differences using the read-only hexadecimal comparison view.
- Pay attention to unexpected changes outside the intended category.
- Keep the original when a difference cannot be explained.

The comparison view is not a general-purpose hex editor. A byte difference by itself does not identify a safe editable field or prove that a game will load the result.

## 13. Data browser

The data browser is useful for inspecting accessible decoded data and recognised raw fields.

Known fields may be grouped by category. Unknown or unrecognised values should be treated as read-only unless the installed version provides a supported editor for them. Avoid guessing field meanings, offsets, field types or checksums. Game updates can change the schema, and an apparently valid value may have additional dependencies.

The data browser does not grant access to encrypted or otherwise inaccessible console data.

## 14. Backups and recovery

### Before editing

- Keep an untouched original outside the normal working directory.
- Create a local snapshot where supported.
- Record the platform, game build and save date.
- Verify that the original is usable before relying on it.

### If an edit fails

1. Stop editing or applying the problematic copy.
2. Preserve the failure output separately for diagnosis.
3. Reopen the last known-good snapshot or original.
4. Confirm its detected format and metadata.
5. Use the supported platform recovery workflow if necessary.
6. Retest with one small change at a time.

Cloud services may synchronise a newer save over an older one. Understand the platform's sync behaviour before restoring. A local snapshot is not a guarantee of external rollback.

## 15. Accounts and privacy

- Use only accounts and saves you own or are authorised to manage.
- Prefer the platform's legitimate sign-in and authorisation interfaces.
- Do not share passwords, access tokens, refresh tokens, session cookies, recovery codes or encryption keys through webhooks, issue reports, screenshots or chat.
- Keep local save data, backups and any sensitive integration configuration private.
- Report possible security defects without including secrets or complete personal save content.
- Review the release's source, dependencies and security documentation before using real accounts.

Local file-management features and remote platform services are different trust boundaries. No claim is made that every release has been independently security-audited or that it never communicates with external services.

## 16. Troubleshooting

### Missing cryptography package

If the editor reports `ModuleNotFoundError: No module named 'cryptography'`, the Python environment used by the engine does not contain a required package.

First restart through the normal launcher and allow dependency setup to finish. If using your current Python environment explicitly, install the release requirements from the application folder with that same interpreter:

```powershell
py -m pip install -r requirements.txt
```

For macOS/Linux, use the corresponding `python3 -m pip` command. Installing into an unrelated Python environment will not fix the engine. Do not install arbitrary package files from unknown websites.

### UNC paths or launch.py not found

If Command Prompt reports that UNC paths cannot be current directories, extract or move the application to a local Windows folder, open a terminal there and run the supplied launcher again. Verify that `launch.py` and `requirements.txt` exist in that folder.

### Failed to locate pyvenv.cfg

This normally means the virtual environment is incomplete or points to an invalid installation. Close the app, check that the underlying Python installation runs, and use the current release's documented environment-rebuild procedure. Rebuild only the disposable application Python environment, not the save or backup directories. A locally installed Python from a supported distribution may help with virtual-machine or Microsoft Store path problems.

### Save does not open

- Check that the file is an accessible save format supported by the installed release.
- Confirm the platform and game build.
- Test an untouched original.
- Check the error output without sharing any account secrets.
- Do not rename an unrelated encrypted file to force recognition.

### Platform connection does not work

Check the supported integration requirements for the current release, local network connectivity when applicable, account permissions and provider service availability. A local editor working correctly does not establish that a console connection is working. Do not repeatedly attempt failed sign-ins or bypass the provider's safeguards.

### Changes do not appear in-game

Confirm that the intended save and character were edited, the correct output was used, and the field is supported for the current model/build. Check whether a platform service restored a different copy. Test with a single recognised modification before trying the entire edit again.

## 17. Safe editing practices

- Work on a copy, never the only original.
- Test small changes individually.
- Respect field limits and model-specific constraints.
- Use matching platform and build information.
- Keep backups separate from temporary files.
- Do not apply unverified outputs to important saves.
- Avoid online or multiplayer data and account entitlements.
- After updates, re-check compatibility with a disposable local save before editing a valued save.

## 18. Frequently asked questions

**Does Save Vault work directly with every Xbox or PS5?**  
No. Console workflows depend on compatible integrations, platform restrictions and format support. Live end-to-end console transfer is not independently verified in this guide.

**Can I change my single-player money and clothes?**  
The editor can expose supported money and wardrobe fields. Exact availability and in-game results depend on the save schema and game build.

**Can I install a different engine, turbo or suspension?**  
Use the supported garage modification parameters if they are available in the vehicle's data. Actual game behaviour depends on the model and implementation; arbitrary new vehicle parts or physical simulations are not guaranteed.

**Can I convert a PlayStation save to Xbox?**  
Do not assume cross-platform conversion is supported. Native platform containers have different requirements.

**Can I restore a previous snapshot?**  
Yes for accessible local snapshot data where the restore feature is available. This is not an automatic rollback of remote console or cloud state.

**Is the hexadecimal comparison writable?**  
No. It is a read-only inspection aid; use supported decoded editor fields to make edits.

**Do I need to sign in for local editing?**  
Local file and snapshot work may not need an account. Remote platform services can require their own legitimate authorisation.

**Is it safe to use every option after a game patch?**  
No compatibility guarantee is made. New builds can alter fields, codes, validation and container formats. Keep originals and test first.

## 19. Versions and updates

Check the repository's Releases and changelog (when present) for the latest available versions, installation requirements, changes and known limitations. Do not infer a feature or platform support from a version number alone.

Before upgrading, preserve originals, export any important local snapshots and check whether the new release supports the relevant save schema. Documentation may lag behind changes in the application; treat visible configuration and validation results as version-specific.

## 20. Project resources

- [Repository](https://github.com/archivealf/SaveVault)
- [Releases](https://github.com/archivealf/SaveVault/releases)
- [Issue tracker](https://github.com/archivealf/SaveVault/issues)
- [Wiki](https://github.com/archivealf/SaveVault/wiki)

When reporting a bug, include the application version, operating system, platform, a short reproduction sequence, and sanitised error output. Use synthetic or redacted example data where possible. Do not upload credentials, session data, private account identifiers or personal save files to public issues.

---

This guide describes the documented workflows and their limitations. Always prioritise the safety of the original save and verify that the installed release supports the intended operation.
