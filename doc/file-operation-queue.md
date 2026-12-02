<!-- SPDX-FileCopyrightText: 2026 Nextcloud contributors -->
<!-- SPDX-License-Identifier: AGPL-3.0-or-later OR GPL-2.0-only -->

# File operations in the Android app

Open **Background operations** in the navigation drawer or in a folder's toolbar menu. Tap a group to view individual filenames and results. The screen reads the current account's server history and the current process's local operations. The Files list checks visible items periodically. An item reserved by an operation is dimmed and excluded from selection. Operations on the other selected items can proceed.

The Android client negotiates queue version 1 with an authenticated DAV OPTIONS request. Eligible moves, renames, copies and deletes use the advertised execution mode. A server job uses a UUID saved before the mutation. The client follows the status using authenticated GET requests. Each confirmed active response extends observation. After a lost response the client can recover the same job, including through its UUID when the returned status location has expired. If the server repeatedly confirms that the job is unknown, the user can refresh the listing before submitting a fresh request. Connection failures and HTTP 429 or 5xx during mode discovery postpone the mutation. Selected trash deletion and emptying use the OCS queue when its dedicated per-account UUID lookup is available. Emptying requires a new confirmation for each new snapshot.

Uploading file contents, restoring an item from the trash, encrypted operations and storage that requires a live user session continue using their existing transports. Servers without the extension support ordinary DAV operations.

## Verification

The JVM suite is `DavOperationQueueTest`. The optional device test is `FileOperationQueueOnDeviceIT`. Install the debug client and register a dedicated disposable test account. Run only this instrumentation class, with `QUEUE_BASE_URL`, `QUEUE_USER_ID`, `QUEUE_MODE` (server or client) and `QUEUE_MOUNTS` (pipe-separated absolute mount paths, including / for home). The test creates a fresh directory, writes a file, renames it, copies it, moves it into a child directory and deletes it. It checks the execution route, destination bytes and source existence after each operation and removes its generated directory.

Set QUEUE_DEST_MOUNT to an absolute mount path to check a copy to a second storage and a move back to the first. Each end gets its own unique temporary directory.
