# Migrating from Signal

If you are currently using Signal and want to use Molly instead (with the same
phone number), follow these steps.

Note, the migration should be done when the available Molly version is equal to
or later than the currently installed Signal app version.

1. Verify your Signal backup passphrase. In the Signal app: **Settings** >
   **Chats** > **Chat backups** > **Verify backup passphrase**.
2. Optionally, put your phone offline (enable airplane mode or disable data
   services) until after Signal is uninstalled in step 5. This will prevent the
   possibility of losing any Signal messages that are received during or after
   the backup is created.
3. Create a Signal backup. In the Signal app, go to **Settings** > **Chats** >
   **Chat backups** > **Create backup**.
4. Uninstall the Signal app. Now you can put your phone back online (disable
   airplane mode or re-enable data services).
5. Install the Molly or Molly-FOSS app.
6. Open the Molly app. Enable database encryption if desired. As soon as the
   option is given, tap **Transfer or restore account**. Answer any permissions
   questions.
7. Choose to **Restore from backup** and tap **Choose backup**. Navigate to
   your Signal backup location (`Signal/Backups/`, by default) and choose the
   backup that was created in step 3.
8. Check the backup details and then tap **Restore backup** to confirm. Enter
   the backup passphrase when requested.
9. If asked, choose a new folder for backup storage. Or choose **Not Now** and
   do it later.

Consider also:

- Any previously linked devices will need to be re-linked. Go to **Settings** >
  **Linked devices** in the Molly app. If Signal Desktop is not detecting that
  it is no longer linked, try restarting it.
- Verify your Molly backup settings and passphrase at **Settings** >
  **Chats** > **Chat backups** (to change the backup folder, disable and then
  enable backups). Tap **Create backup** to create your first Molly backup.
- When you are satisfied that Molly is working, you may want to delete the old
  Signal backups (in `Signal/Backups`, by default).

