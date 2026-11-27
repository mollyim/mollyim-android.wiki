# Migrating from Signal

If you are currently using Signal and want to use Molly instead (with the same
phone number), follow these steps.

Note, the migration should be done when the available Molly version is equal to
or later than the currently installed Signal app version.

1. Optionally, put your phone offline (enable airplane mode or disable data
   services) until after Signal is uninstalled in step 3. This will prevent the
   possibility of losing any Signal messages that are received during or after
   the backup is created.
2.
    1. Either create a Signal backup. In the Signal app: **Settings** >
   **Backups** > **On-device backups** > **Turn on backups**.
    2. Or verify your Signal backup recovery key. In the Signal app: **Settings** >
   **Backups** > **On-device backups** > **View recovery key**.
3. Uninstall the Signal app. Now you can put your phone back online (disable
   airplane mode or re-enable data services).
4. [Download](https://github.com/mollyim/mollyim-android#download) and install Molly.
5. Open the Molly app. Enable database encryption if desired. As soon as the
   option is given, tap **Restore or transfer** > **I don't have my old phone**. Answer any permissions
   questions.
6. Choose to **Restore on-device backup**
7. Login with your phone number or your account ID
8. Tap **Choose backup**. Navigate to
   your Signal backup location (`Signal/Backups/`, by default) and choose the
   backup that was created in step 2.
7. Check the backup details and then tap **Restore backup** to confirm. Enter
   the backup passphrase when requested.
8. If asked, choose a new folder for backup storage. Or choose **Not Now** and
   do it later.

Consider also:

- Any previously linked devices will need to be re-linked. Go to **Settings** >
  **Linked devices** in the Molly app. If Signal Desktop is not detecting that
  it is no longer linked, try restarting it.
- Verify your Molly backup settings and passphrase at **Settings** >
  **Backups**. To change the on-device backup folder, go to **On-device backups**, disable and then
  enable backups. Tap **Turn on backups** to create your first Molly backup.
- When you are satisfied that Molly is working, you may want to delete the old
  Signal backups (in `Signal/Backups`, by default).

