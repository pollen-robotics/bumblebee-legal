---
title: Bumblebee Privacy Policy
permalink: /privacy/
---

# Bumblebee Privacy Policy

*Last updated: 23 December 2026*

Bumblebee is an AI support assistant (a Discord bot) operated by Pollen Robotics on the Pollen Robotics Discord server. This policy explains what data Bumblebee processes, why, and what you can do about it.

## Who is responsible

Pollen Robotics SAS, 2 Place Jean Jaurès, 33000 Bordeaux, France, is the data controller.
Contact: [contact@pollen-robotics.com](mailto:contact@pollen-robotics.com)

## What data Bumblebee processes

The only messages Bumblebee processes are:

- messages posted in the support channels where it operates,
- messages posted in the threads it answers in,
- messages that mention it, in those channels and threads,
- in some of the server's discussion channels (such as the general chat), messages that contain words about an order (such as "order", "shipping" or "refund"), and replies to Bumblebee's own answers there, so that it can answer people asking about their order.

For these messages it uses your Discord user ID, your display name, the text of your message, the file names of any attachments, and the **images** you attach (a screenshot of an error, a photo of your robot or a part), so that Bumblebee can see the problem. Other attachments are not opened. Please avoid posting images that show personal information, such as a shipping label, a document or someone's face.

**Microduck app reports.** The Microduck app's *Get help → Send a report* sends a report about your duck to Pollen Robotics and gives you a short ID (such as `MD-7K3Q9X`). If you post that ID in a support thread you opened, Bumblebee reads that report so it can help you: what you wrote in it, your duck's health, software, settings and recent logs. Before Bumblebee sees it, your duck's serial number, your Wi-Fi network's name and any network address are masked, so that an answer in the public thread can't repeat them. Bumblebee only reads a report whose ID the thread's author posted, never one posted by someone else. What the report itself contains, and how Pollen Robotics keeps it, is described in section XI of Pollen Robotics' [personal data protection charter](https://pollen-robotics.com/personal-data-protection-charter/).

**Reachy Mini maker badges.** Once a day, Bumblebee reads the public list of Reachy Mini apps on Hugging Face. If an app's README declares a maker's Discord user ID, Bumblebee uses that ID, the maker's Hugging Face username and the app's number of likes to give the matching badge role (Bronze, Silver or Gold) on this server. The role is visible to everyone on the server. This does not use your messages, and none of it is sent to Anthropic. If someone declared your Discord ID without your agreement, contact us and we will remove the badge.

Discord delivers to the bot other messages from channels it can see, including the rest of those discussion channels. Bumblebee discards them immediately, on the server it runs on: they are never stored, logged or sent anywhere. Bumblebee does not read direct messages, does not track you across servers and does not build profiles.

## Why

To answer your support questions, and to improve the documentation: when a support thread ends, Bumblebee may write a short summary of what the documentation lacked, **without your name or any personal information**, in a private channel of the Pollen team, with a link to the thread. The legal basis is Pollen Robotics' legitimate interest in providing support to its community and improving its documentation (GDPR art. 6(1)(f)).

For maker badges: to recognise the people who build Reachy Mini apps, based on the same legitimate interest in supporting our community.

## Who your data is shared with

- **Anthropic, PBC** (the Claude API) receives the messages listed above, and the masked app reports you share, to generate Bumblebee's answers. Anthropic processes this data as a service provider under its commercial terms, which do not allow it to train its models on this data. See [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy).
- **Amazon Web Services** (AWS) hosts the server Bumblebee runs on, in its Stockholm region (Sweden, European Union). It processes data only on Pollen Robotics' behalf, as a service provider. See [AWS's Privacy Notice](https://aws.amazon.com/privacy/).
- **Discord** hosts the messages themselves, under [Discord's Privacy Policy](https://discord.com/privacy). Bumblebee's answers are ordinary Discord messages.

Your data is never sold or used for advertising.

## How long it is kept

- **Conversation context** (the messages of a support thread, their images and the app reports shared in it, kept so Bumblebee can follow the conversation): kept **in memory only** on a server operated by Pollen Robotics and hosted by Amazon Web Services in Sweden (European Union), never written to disk, and **deleted automatically at most 30 days after the conversation started** (or earlier, when the server restarts).
- **Thread records** (the Discord user ID of the person who opened a support thread, the thread's state, and the IDs of app reports shared in it, so that Bumblebee knows whom it is helping): deleted 90 days after Bumblebee's last activity in the thread. They contain no message text.
- **Opt-out list** (Discord user IDs of people who opted out): kept until you opt back in.
- **Documentation summaries** (see "Why"): kept in the team's private channel until the documentation is fixed or the summary is rejected, and deleted when they are no longer needed.
- **Maker badges** (Discord user ID, Hugging Face username, badge level): kept on a server operated by Pollen Robotics and hosted by Amazon Web Services in Sweden (European Union) while the ID is declared in an app's README, then deleted at the next daily check. The Discord role stays until you ask us to remove it.
- **Technical logs and statistics**: contain no message text and no user ID, only metadata such as timestamps, how threads ended and processing costs.

Messages posted on Discord stay on Discord until you or the moderators delete them.

## Your choices and rights

- **Opt out at any time:** use the `/optout` command on the server. From then on Bumblebee ignores your messages entirely: they are not processed, stored or sent to Anthropic. Use `/optin` to undo it.
- **Or simply don't** post in the support channels, mention Bumblebee, or write about an order in the discussion channels.
- **Maker badges:** remove your Discord ID from the README and Bumblebee stops using it. To have the role removed too, email us or ask a moderator. If you use `/optout`, Bumblebee gives you no badge and deletes its badge record about you.
- Under the GDPR you can request **access to, correction or deletion of** your data, or object to its processing, by emailing [contact@pollen-robotics.com](mailto:contact@pollen-robotics.com) with your Discord username. We answer within 30 days.
- You can also lodge a complaint with the French data protection authority, the [CNIL](https://www.cnil.fr).

## Changes

We may update this policy when Bumblebee changes. The date at the top shows the latest version.
