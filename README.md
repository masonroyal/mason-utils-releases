# Mason Utils (releases)

Boards and dashboard blocks for Obsidian: roadmap and planning boards, `files-created` and `periodic-cards` code blocks, and automatic dates in frontmatter. It's built for one person's vault, so some of its labels are in Chinese and some conventions are specific to that setup.

This repo holds the release builds. The source is developed in a separate private repo, so issues here may not get a reply.

## Install with BRAT

1. In Obsidian, install and enable **BRAT** from Community plugins.
2. In BRAT's settings, choose **Add beta plugin**.
3. Enter `masonroyal/mason-utils-releases` and pick the latest version.
4. Enable **Mason Utils** under Community plugins.

No GitHub token is needed. BRAT can keep the plugin up to date from here.

## What it writes to your notes

While the plugin is enabled, editing a note can change that note's frontmatter:

- A note with `type: project` gets missing `started` and `completed` dates, based on its status.
- A note with `type: thread` gets the current month added to `active-months`. You can change these stamping rules in settings.

## Health data and workouts (off until you switch them on)

These work on a desktop computer and are set per device, in the plugin's settings. They were made for two phone apps of mine that aren't published, so for most people they stay off. They also expect a vault set up like mine: the Journals plugin with a daily journal called `每日`, and session cards in `Efforts/Health`. Workouts that have no card get a note in a folder there.

- **Health receiver:** listens on your own computer for a phone app's uploads, which need an access token. It writes each day's figures under `health` in that day's daily note, and workouts as data files and onto their session cards. A figure you typed yourself stays when the phone has none.
- **Mailbox:** the same uploads, fetched every minute from a web address you enter. They are encrypted with a key that only the phone and this computer have.
- **Forge:** sends the workouts planned on your session cards to a workout app, and writes what you did back onto them, through an encrypted mailbox of its own.

Without these switched on, the plugin makes no network connections. Keys and tokens are kept on the device and aren't part of the plugin's synced settings.

## Install by hand

Download `main.js`, `manifest.json` and `styles.css` from the latest release into `<your vault>/.obsidian/plugins/mason-utils/`, then enable the plugin.

This is beta software. Back up your vault before trying it.
