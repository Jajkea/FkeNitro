# Frequently Asked Questions

**Who can see my profile?**
Only you and people who run the 3y3 viewer mod. Everyone else just sees invisible text, because Discord's own servers can't render these features for other people.

**Does Discord updating break it?**
Sometimes a Discord update removes the connection to BetterDiscord. Run the FkeNitro installer again and it will be restored.

**How do I uninstall?**
Go to **Windows Settings › Apps › FkeNitro › Uninstall**. See [UNINSTALLATION.md](UNINSTALLATION.md) for details — it also restores Discord to its original state.

**Are my passwords or account touched?**
No. Everything runs locally on your PC, in your own user folders. The plugin only generates text for you to copy; it does not read your password, token, or send any account data anywhere. The full source is in this repository.

**Where do my settings go?**
They are stored locally by BetterDiscord. Nothing is uploaded anywhere.

**Is this against Discord's Terms of Service?**
Yes — modifying the Discord client with BetterDiscord (or any client mod) is against Discord's Terms of Service. See the [Disclaimer](../README.md#disclaimer) in the main README. Use FkeNitro at your own risk.

**Do I need Discord Nitro for this?**
No. FkeNitro is independent of Discord Nitro and does not interact with your Discord account's subscription status.

**Why is the installer flagged by SmartScreen / my antivirus?**
The installer isn't code-signed, because code-signing certificates cost money and this is a free, independent project. An unsigned `.exe` is more likely to be flagged by default, regardless of what it actually does. If you're concerned, you're welcome to read through the source in this repository before running it.
