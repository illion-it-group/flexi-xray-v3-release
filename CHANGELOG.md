# 3.0.6.1

Flexi XRay v3 now works without administrator rights (FMC-4796). An elevated agent works as before.

- Settings, the machine ID file and downloads moved to `C:\ProgramData\Flexi-Dent\XRay` (administrators write, users read). Logs moved to each user's `%LocalAppData%\Flexi-Dent\XRay\logs`. The first elevated start copies the old install-folder files once and never changes them.
- A standard user's setting changes last until the agent restarts. The Settings tab shows the config file, its mode and the log folder.
- The installer registers the `flexi`, `xrayproxy` and `flexiv3` links for every user (`HKLM\Software\Classes`) and creates the machine ID when it is missing.
- New installer switches: `/NOADMIN` and `/ADMIN` (sticky) and `/NOAUTOUPDATE` and `/AUTOUPDATE` (write `machine-policy.ini`).
- A non-elevated agent never downloads updates. It shows a notice at most once a day.
- A link opened without administrator rights now reaches an agent that already runs as administrator (same Windows user). Starting the agent as administrator while a standard-user agent runs, or while the running agent cannot be reached, shows a message.
- X-ray program launch failures that used to be silent now show a message that names the fix: administrator rights needed, approval cancelled, exchange folder not writable or missing, program not found, program still open. Old-format links show the not-registered, configuration, network and machine-ID errors too.
- Sidexis no longer opens on the previous patient when its handoff file cannot be written. TW is not restarted when the open copy cannot be closed.
- Fixed crashes when the log folder or working folder is not writable, and the NNT handler crashing on its first log line.
- At most one message box per click. In sync mode, the folder watcher is now set up after a failed program start too, so images saved after opening the program by hand are still uploaded.
- Fixed Oriswin launches when a patient name contains a quote character, and the Carestream folder argument when the patient ID is empty.
- Machine-ID problems are logged and sent to Sentry with an `error_code` tag (`MachineIdMissing`, `MachineIdBlank`, `MachineIdUnreadable`).
- A config file that cannot be read no longer resets the clinic's settings on disk.
- Built with Inno Setup 6.7.3 (3.0.5: 6.5.1).

---

# 3.0.5.0

- Fixed UI freeze during Sidexis launch when writing to slow or unavailable network paths.
    - `siomin.sdx` file operations now run asynchronously

---

# 3.0.4.0

- Added `flexiv3://` protocol support with JWT-based authentication
- Added automatic migration to ensure default protocol handlers exist in user configuration
- Refactored protocol handling to reduce code duplication

---

# 3.0.3.2

- Using a separate STA thread for Clipboard operations

---

# 3.0.3.1

- Fixed Digora thread pool issue with Clipboard usage

---

# 3.0.3.0

- Added the ability to use folder watcher path wildcards and placeholders:
    - `*`: This could be anything
    - `[PATIENT-ID]`: This will be the current patient's ID

---

# 3.0.2.9

- Fixed Carestream UI thread blocking issue that was caused by the killing of previous CS process

---

# 3.0.2.8

- Improved Sentry error reporting reliability
    - Debug information is now persisted to disk (debuginfo.txt)
    - Previous session's debug data is available even during early startup errors
    - Session values take precedence over stored values

---

# 3.0.2.7

- Fixed a null reference error and race conditions while writing the configuration file. [#6959810380]

---

# 3.0.2.6

- Reworked update process with error handling
- Updated & fixed Inno installer script

---

# 3.0.2.5

- Added the ability to move the status widget at the top edge of the screen (if the widget is enabled)

---

# 3.0.2.4

- Fixed a rare bug causing a crash due to a race condition
- Removed some information from the Sentry debug info because of security reasons
- Added repeated automatic update checks after startup (customizable, on every hour by default)

---

# 3.0.2.3

- Added debug information to Sentry calls

---

# 3.0.2.2

- Added the ability to choose the storage mode of the installation GUID
    - Registry (LOCAL MACHINE)
    - Registry (CURRENT USER)
    - Filesystem (guid.txt)
- Reverted the process initialization for the CliniView application handler

---

# 3.0.2.1

- Fixed Folder Watcher widget status label overflow
- The main window only gets focus when it is visible

---

# v3.0.2.0

- Fixed EzDent application errors
- Fixed the API debug options
- Added a way to start the XRay applications synchronously
- Added the ability to DISABLE the automatic startup updates
- Simplified process handling
- Added patient Folder Watcher widget (disabled by default)
- Added Sentry integration

---

# v3.0.1.0

- Removed Conexio support
- Added Owandy Olink support
- Added NNT support

---

# v3.0.0.0

- Initial release [BETA]
