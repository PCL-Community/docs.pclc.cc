---
order: 5
---

# API Documentation

## Launcher components

* [Lifecycle management](./lifecycle) Register services, schedule startup, and inject dependencies.
* [Event bus](./eventbus) Publish events, subscribe to channels, and handle notifications.
* [Configuration](./config) Declare settings, choose storage, and observe changes.
* [Platform abstractions](./platform) Query platform capabilities and use system and UI services.
* [Localization](./localization) Maintain language resources and display translated text in C# and AXAML.
* [Logging and exception handling](./logging) Write log entries, choose severity levels, and handle exceptions.

## Files and networking

* [Data directories and file operations](./files) Choose storage locations, read and write files, and extract resource packs.
* [HTTP requests and responses](./http) Select a client, build requests, read responses, and configure retries.

## User interface

* [ViewModels and asynchronous operations](./view-model) Manage page state, cancel work, and dispatch UI updates.
* [Dialogs and hints](./dialogs) Show messages, collect input, and select files.
* [Animations](./animation) Combine animations, adjust playback speed, and cancel transitions.
* [Page navigation](./navigation) Register pages, pass parameters, and manage back navigation.

## Minecraft accounts

* [Authentication](./identity) Use the OAuth, OpenID Connect, and Yggdrasil clients.
* [Account management](./profiles) Load profiles, refresh credentials, and switch accounts.

## Task management

* [Loaders](./loaders) Combine loaders, pass results, report progress, and abort tasks.

## Interprocess communication

Local processes can use [named pipe RPC](./rpc) to check readiness or request activation of the main window.
