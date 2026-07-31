# Laragram

Laravel package for building Telegram bots in REST/MVC style.

## Requirements

- PHP **^8.3**
- Laravel **^12 | ^13**

The package is auto-discovered via Composer — no manual service provider registration needed.

> **Coming from 1.x?** 2.0 renames most classes and changes how a reply reaches Telegram, and it
> needs a database migration. Start with [Upgrading from 1.x](Upgrading).

## Pages

**Getting started**

- [Installation](Installation)
- [Upgrading from 1.x](Upgrading)
- [Configuration](Configuration)

**Building a bot**

- [Routing](Routing)
- [Controllers](Controllers)
- [Views](Views)
- [BotRequest](BotRequest)
- [BotResponse](BotResponse)
- [Keyboards & Media](Keyboards-and-Media)
- [Stations (State Machine)](Stations)
- [Scenes (Wizards)](Scenes)

**Telegram features**

- [Group Chats & Forum Topics](Group-Chats-and-Topics)
- [Payments (Telegram Stars & fiat)](Payments)
- [Inline Mode](Inline-Mode)
- [Receiving Files](Receiving-Files)
- [Message Reactions](Reactions)
- [BotAPI — Direct Telegram Calls](BotAPI)

**Running it**

- [Authentication & User Model](Authentication)
- [Queue (Scaling)](Queue)
- [Broadcasting (Mass Messaging)](Broadcasting)
- [Admin Panel](Admin-Panel)
- [Exception Handling](Exception-Handling)
- [Testing](Testing)
- [Artisan Commands](Artisan-Commands)

Before you start, read the official [Telegram Bot API](https://core.telegram.org/bots/api) docs.
Release notes live in the [changelog](https://github.com/wekser/laragram/blob/master/CHANGELOG.md).
