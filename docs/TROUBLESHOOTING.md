# Troubleshooting

### Windows SmartScreen blocks the installer

This is expected — the installer isn't code-signed (certificates cost money, and this is a free project). Click **More info**, then **Run anyway**. If you'd rather verify first, the source for this project is in this repository.

### My antivirus flags or quarantines the installer

Unsigned installers that modify another application (Discord) are commonly flagged by antivirus heuristics even when there's nothing malicious in them. If this happens:

- Check the file against the hash published on the [release page](https://github.com/Jajkea/FkeNitro/releases/latest), if one is listed.
- If you're not comfortable running it, you can read the installer script (`FkeNitro-Setup.iss`) and plugin source in this repository instead of using the prebuilt `.exe`.

### FkeNitro doesn't show up in BetterDiscord's plugin list

- Confirm BetterDiscord itself installed correctly: open **Discord Settings** and check that a **BetterDiscord** section appears in the sidebar.
- Re-run the FkeNitro installer — it installs BetterDiscord if it's missing and re-copies the plugin file.
- Fully quit Discord (check the system tray) and reopen it after installing.

### A Discord update broke the plugin

Discord updates occasionally overwrite the files BetterDiscord patches into the client. Run the FkeNitro installer again; it reapplies BetterDiscord and the plugin.

### My pasted profile text doesn't show up correctly

- Make sure you pasted the full block exactly as copied, without extra edits.
- Remember that these effects are only visible to you and to other people running the 3y3 viewer mod — everyone else sees plain/invisible text by design. This isn't a bug.

### Still stuck?

Please [open an issue](../../issues/new/choose) with what you tried and what happened.
