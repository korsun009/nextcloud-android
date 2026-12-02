<!-- SPDX-FileCopyrightText: 2026 Nextcloud contributors -->
<!-- SPDX-License-Identifier: AGPL-3.0-or-later OR GPL-2.0-only -->

# File operations in the Android app

Open **Background operations** in the navigation drawer or in a folder's toolbar menu. Tap a group to view individual filenames and results. The screen reads the current account's server history and the current process's local operations. The Files list checks visible items periodically. An item reserved by an operation is dimmed and excluded from selection. Operations on the other selected items can proceed.

The Android client negotiates queue version 1 with an authenticated DAV OPTIONS request. Eligible moves, renames, copies and deletes use the advertised execution mode. A server job uses a UUID saved before the mutation. The client follows the status using authenticated GET requests. Each confirmed active response extends observation. After a lost response the client can recover the same job, including through its UUID when the returned status location has expired. If the server repeatedly confirms that the job is unknown, the user can refresh the listing before submitting a fresh request. Connection failures and HTTP 429 or 5xx during mode discovery postpone the mutation. Selected trash deletion and emptying use the OCS queue when its dedicated per-account UUID lookup is available. Emptying requires a new confirmation for each new snapshot.

Uploading file contents, restoring an item from the trash, encrypted operations and storage that requires a live user session continue using their existing transports. Servers without the extension support ordinary DAV operations.

## Verification

The JVM suite is `DavOperationQueueTest`. The optional device test is `FileOperationQueueOnDeviceIT`. Install the debug client and register a dedicated disposable test account. Run only this instrumentation class, with `QUEUE_BASE_URL`, `QUEUE_USER_ID`, `QUEUE_MODE` (server or client) and `QUEUE_MOUNTS` (pipe-separated absolute mount paths, including / for home). The test creates a fresh directory, writes a file, renames it, copies it, moves it into a child directory and deletes it. It checks the execution route, destination bytes and source existence after each operation and removes its generated directory.

Set QUEUE_DEST_MOUNT to an absolute mount path to check a copy to a second storage and a move back to the first. Each end gets its own unique temporary directory.

## Device checks

The server-queue extension was exercised with Android 16 on a Samsung Galaxy S22 Ultra using disposable accounts. Each file-operation sequence checked the execution mode, final bytes and both the old and new names.

| Scenario | Observed result |
| --- | --- |
| Rename, copy, move and delete | All four passed on home storage, local external storage, WebDAV, Garage S3, Windows SMB, SFTP with a password and with a key, a second Nextcloud instance, FTP, FTPS via Nextcloud, and Swift. |
| Between storages | Copied from home to S3 and moved back. Repeated between key-authenticated SFTP and S3. |
| Client execution mode | The app used synchronous DAV for all four operations on home storage. Renaming through the UI updated the local history. |
| Live reservations | During a ten-file copy to FTPS, the busy rows were disabled beside an available row. All rows became available after completion. |
| Trash | Restoring preserved the original contents. The worker purged a selected item. Cancelling a full purge preserved nine items. Confirming it removed the nine captured items and the app displayed another item trashed after acceptance. |
| External permissions | Read-only WebDAV and SMB rejected creation with 403. A session-authenticated WebDAV mount handled a move synchronously and retained the expected contents. |
