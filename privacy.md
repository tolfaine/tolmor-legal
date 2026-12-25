---
title: Tolmor Privacy Policy
permalink: /privacy/
---

# Tolmor: Privacy Policy

_Last updated: 2026-12-25_

Tolmor ("the bot") is a read-only Discord app run by one game developer ("the operator").
It is used in a game's community server to help the game's development team understand
what players say about the game.

## What the bot reads

When the operator runs a feedback report, the bot reads messages posted during a chosen date
range in the server's feedback and discussion channels, including threads and forum posts.
For each message it receives:

- the message text
- the author's Discord username
- the time it was posted
- the message ID
- links to attachments

It also reads the names and IDs of the server, its channels and its threads. It does not read
direct messages, and it can only read channels it has been given access to.

## How the data is used

- Messages are read on demand through the Discord API. The bot does not listen to the server
  continuously, and it never posts, reacts to or edits messages.
- Message data is processed with Claude, an AI assistant, to group and summarize feedback.
  This means it is sent to Anthropic, the company that provides Claude, and handled under
  [Anthropic's privacy terms](https://www.anthropic.com/legal/privacy).
- The result is an internal report for the development team. A report may quote messages with
  the author's username, the date and a link to the original message.

## What is not done with the data

- It is not sold or rented.
- It is not used for advertising.
- The operator does not use it to train AI models.
- It is not used to build profiles of individual users.

## Who receives the data

The operator, the game's development team, and Anthropic as described above. Data may also be
disclosed if the law requires it.

## Storage and retention

The bot has no message database. Working copies of messages may be saved in temporary files and
AI session logs while a report is prepared. Reports and working files are kept on the operator's
machine or in the development team's internal tools for as long as they are useful for developing
the game, and are deleted on request as described below.

## Your choices

You can ask to:

- know what data about you is held
- have your messages removed from existing reports and working files
- have your messages left out of future reports

Use the contact below and include your Discord username. Requests are handled within 30 days.

## Changes

Updates to this policy are posted on this page with a new "Last updated" date.

## Contact

Open an issue at
[github.com/tolfaine/tolmor-legal/issues](https://github.com/tolfaine/tolmor-legal/issues).
Issues are public, so do not include sensitive information.
