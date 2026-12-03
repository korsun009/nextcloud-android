<!-- SPDX-FileCopyrightText: 2026 Nextcloud contributors -->
<!-- SPDX-License-Identifier: AGPL-3.0-or-later OR GPL-2.0-only -->

# File operations in the Android app

Open **Background operations** using the themed button next to **+** in Files. Tap a group to view individual filenames and results. The screen reads the current account's server history and the current process's local operations. The Files list checks visible items periodically. An item reserved by an operation is dimmed and excluded from selection. Operations on the other selected items can proceed.

Use the All, Active and Errors filters. Status outlines identify waiting (blue), running (yellow), successful (green), failed (red) and other terminal outcomes (purple). Expand a batch to see at most 50 entries per page, including paths and per-item results. The trash view can show a preparation notice while the server is capturing a large snapshot. A hardware keyboard can invoke Undo with Ctrl+Z and Redo with Ctrl+Shift+Z in Files or in the operations panel. The settings button in the sheet reads and updates the same personal choices as Files on the web. Activity notices can be dismissed. Deleting without confirmation requires a working trash facility and a server-enforced trash requirement. Files with local copies, encrypted files, shared mount roots and offline operations retain their existing confirmation choices.

Tap the cross on a finished operation to remove its history immediately. For an active batch, the app asks for confirmation before stopping pending work and clearing the entry. Clear queue applies to the current account. A running filesystem call finishes before the server releases its reservation. An operation which already ran can be reversed using Undo when the server still recognizes the original result. Redo acts on the result of an undo. Permanent trash removal has no inverse. A failed operation may be retried after the server checks its identifiers. Direct client-mode file actions on compatible servers keep authenticated inverse receipts in the current app process. Force-stopping the app clears this local history.

The Android client negotiates queue version 1 with an authenticated DAV OPTIONS request. Eligible moves, renames, copies and deletes use the advertised execution mode. A server job uses a UUID saved before the mutation. The client follows the status using authenticated GET requests. Each confirmed active response extends observation. After a lost response the client can recover the same job, including through its UUID when the returned status location has expired. If the server repeatedly confirms that the job is unknown, the user can refresh the listing before submitting a fresh request. Connection failures and HTTP 429 or 5xx during mode discovery postpone the mutation. Selected trash deletion and emptying use the OCS queue when its dedicated per-account UUID lookup is available. Emptying requires a new confirmation for each new snapshot.

Uploading file contents, restoring an item from the trash, encrypted operations and storage that requires a live user session continue using their existing transports. Servers without the extension support ordinary DAV operations.

The current process remembers up to 50 finished operations per account, including a DAV operation on an older server whose compact receipt leaves the visible history after completion. Compatible servers accept the explicit full-history request so other devices can read and manage the result. Receipt recovery updates the same request. The panel combines local and server records by batch ID and shows active operations first. Restarting the process clears this local history. The panel then displays the records still available from the server. An unconfirmed response never creates a successful entry.

On servers advertising compact native trash receipts, the Android app remembers the result of a selected purge or full trash snapshot under the same account and request. The panel shows the actual count and up to 100 individual results, keeping failed items first when the preview fills. The panel uses a name from this account's trash listing when the complete deletion path and file ID match an item in the active snapshot. After compaction it keeps that observed name for the same ordinal. When the identity is unknown it shows the item number. Every item contributes to the outcome, including entries outside the preview. Servers without this extension continue to provide their existing trash history.

When a server handles the DAV request synchronously, a 207 Multi-Status response must confirm every child before the app marks the operation successful. A partial response or an unreadable outcome keeps the pending request for a status check before another mutation can be attempted.

## Verification

The JVM suite is `DavOperationQueueTest`. The optional device test is `FileOperationQueueOnDeviceIT`. Install the debug client and register a dedicated disposable test account. Run only this instrumentation class, with `QUEUE_BASE_URL`, `QUEUE_USER_ID`, `QUEUE_MODE` (server or client) and `QUEUE_MOUNTS` (pipe-separated absolute mount paths, including / for home). The test creates a fresh directory, writes a file, renames it, copies it, moves it into a child directory and deletes it. It checks the execution route, destination bytes and source existence after each operation and removes its generated directory.

Test fixture requests use a two-minute read timeout because creating a directory or reading a file can include a second network round trip to external storage. Protocol discovery and operation execution retain the timeouts of the installed app.

Set QUEUE_DEST_MOUNT to an absolute mount path to check a copy to a second storage and a move back to the first. Each end gets its own unique temporary directory.

## Device checks

The server-queue extension was exercised with Android 16 on a Samsung Galaxy S22 Ultra using disposable accounts. Each file-operation sequence checked the execution mode, final bytes and both the old and new names.

| Scenario | Observed result |
| --- | --- |
| Rename, copy, move and delete | All four passed on home storage, local external storage, WebDAV, Garage S3, Windows SMB, SFTP with a password and with a key, a second Nextcloud instance, FTP, FTPS via Nextcloud, and Swift. |
| Between storages | Copied from home to S3 and moved back. Repeated between key-authenticated SFTP and S3. |
| Client execution mode | Device instrumentation verified synchronous rename, copy, move, and delete on 12 routes. These included home storage, local external storage, WebDAV, Garage S3, SMB, both SFTP authentication methods, a second Nextcloud instance, FTP, direct FTPS, FTPS through a second Nextcloud instance, and Swift. Each run checked the source path and destination bytes. The installed app also listed a successful rename in Background operations after using the file row menu. |
| Live reservations | During a ten-file copy to FTPS, the busy rows were disabled beside an available row. All rows became available after completion. |
| Queue actions | A rename was undone and redone from the phone in both execution modes. Each result was checked by reading the original and new paths and the exact contents. With two more files and a hardware-keyboard event sequence, Ctrl+Z twice reversed both renames and Ctrl+Shift+Z twice reapplied them in order. A two-item copy with one failure offered both Retry and Undo. Undo removed the successful copy and kept its source. |
| Large trash batches | The phone opened a 28,011-entry synthetic batch and read the first two 50-entry pages. With a delayed snapshot request, the trash screen displayed a preparation notice and opened the active operation before a batch ID was available. |
| Trash | Restoring preserved the original contents. The worker purged a selected item. Cancelling a full purge preserved nine items. Confirming it removed the nine captured items and the app displayed another item trashed after acceptance. |
| External permissions | Read-only WebDAV and SMB rejected creation with 403. A session-authenticated WebDAV mount handled a move synchronously and retained the expected contents. |
