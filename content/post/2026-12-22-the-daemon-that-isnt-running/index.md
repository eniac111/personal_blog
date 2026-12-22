---
title: "The daemon that isn't running"
author: "Blagovest Petrov"
date: 2026-12-22T13:30:00+02:00
description: "Dragomand is never started at login and nobody enables it, but it answers when an application asks for a translation and disappears again a few minutes later. This is how D-Bus activation, slow method calls and exiting on idle work in practice, with the real service files and Rust code."
tags:
  - "Linux"
  - "D-Bus"
  - "systemd"
  - "Rust"
  - "Open Source"
categories:
  - "Programming"
---

In the [post about Dragomand 0.3.0](/post/2026-12-15-dragomand-0-3-0/) I wrote one innocent sentence: "There is no service to enable, D-Bus starts it when something asks for a translation and it exits when idle." That sentence took me more time than the translation itself. Most D-Bus tutorials stop at "here is how to call a method", so here is the rest.

This is my desktop right now, with Dragomand installed and nobody using it:

```
$ busctl --user list | grep dragomand
dev.l10n_bg.dragomand.KRunner1        - - - (activatable) - - -
dev.l10n_bg.dragomand.SearchProvider  - - - (activatable) - - -
dev.l10n_bg.dragomand.Translator1     - - - (activatable) - - -
```

No PID, no process, zero bytes of RAM. "Activatable" means that the bus knows how to start the owner of this name if somebody sends a message to it. It knows it from a small file in `/usr/share/dbus-1/services/`:

```ini
[D-BUS Service]
Name=dev.l10n_bg.dragomand.Translator1
SystemdService=dragomand.service
# Fallback for sessions without the systemd user manager:
Exec=/usr/lib/dragomand/dragomand
```

When a message for `dev.l10n_bg.dragomand.Translator1` arrives and nobody owns the name, the bus doesn't return an error. It keeps the message, asks systemd to start `dragomand.service` (or just runs the `Exec` line if there is no systemd in the session) and waits for the name to show up. Then it delivers the message. The caller has no idea that the service was not there a moment ago. On my machine the difference looks like this:

```
$ time dragomanctl translate -f bg -t en "Добро утро. Как си днес?"
Good morning. How are you today?
0,252 total
$ time dragomanctl translate -f bg -t en "Добро утро. Как си днес?"
Good morning. How are you today?
0,017 total
```

A quarter of a second for starting the process and loading the model, 17 ms when it is already warm.

The systemd side is a user unit with `Type=dbus` and `BusName=dev.l10n_bg.dragomand.Translator1`. There is no `[Install]` section in it, so there is nothing to enable. I could live only with the `Exec` line, but going through systemd gives me the logs in the journal and the sandboxing for free: `ProtectHome=read-only`, `ProtectSystem=strict` and so on. Two things bit me here. In a user unit all these `Protect*` options fail with `226/NAMESPACE` unless you also set `PrivateUsers=yes`. And the directories from `ReadWritePaths` must exist before the namespace is built, otherwise the first start on a fresh account fails, so there is an `ExecStartPre=+/usr/bin/mkdir -p ...` in front. One more thing to remember: an activated service does not read your shell profile. If you export some variable in `.zshrc` and wonder why the daemon doesn't see it, that's why.

There is one small trap on the daemon's side too. The bus delivers the waiting message at the moment when the name is taken. If the daemon takes the name first and registers its object after that, the very first call (the one which started it!) can get "no such object". So the order is: connect, register the object, take the name.

```rust
let connection = builder
    .serve_at(names::OBJECT_PATH, Translator { state: Arc::clone(&state) })
    .name(names::BUS_NAME)
    .build()
    .await?;
```

## The 25 seconds problem

A D-Bus method call is expected to return fast. The usual default timeout in the client libraries is 25 seconds. A warm translation takes milliseconds, but the first one for a new language pair downloads about 40 MB, and a whole document through `TranslateFd` can take minutes. I didn't want to tell every application "please raise your timeout".

So I took the pattern from xdg-desktop-portal. The slow methods don't return the result. They return immediately with a path to a request object:

```
$ busctl --user call dev.l10n_bg.dragomand.Translator1 \
    /dev/l10n_bg/dragomand/Translator1 dev.l10n_bg.dragomand.Translator1 \
    Translate ssasa{sv} bg en 1 "Добро утро" 0
o "/dev/l10n_bg/dragomand/request/_1_1373/dragoman_2397013_0"
```

The translation comes later as a `Response` signal from that object, and during a download or a long document it also sends `Progress`. It has a `Cancel` method too.

The ugly part is that when everything is warm, the answer is ready in a few milliseconds, and the signal can fly out before the client even knows the path to listen on. This is what the `handle_token` option is for. The path is made from the unique bus name of the caller and a token which the caller chooses, so the client can calculate it in advance, subscribe for the signal and only then make the call. `busctl` above didn't send a token, so the daemon invented one, and of course I missed the signal.

The daemon also watches `NameOwnerChanged`. If a client disappears from the bus, everything it was waiting for is cancelled. No point translating a 300-page document for a Kate window which was closed. And every client is limited to 8 requests at the same time, because the clients are not trusted.

## Going away

Starting was the easy half. A daemon which sits around forever "just in case" is exactly what I didn't want, but deciding when it is safe to leave is not only a timer. Dragomand exits when three things are true at once:

```rust
if state.requests.active_count() == 0
    && state.workers.is_empty().await
    && state.activity.idle_for() >= idle_exit
{
    return;
}
```

No requests in flight, because a long document can run much longer than the idle time without a single new method call. No models loaded, because a loaded model is the whole reason to stay. Another task unloads the models which were not used for 10 minutes (and keeps at most two warm ones). And no method calls for 60 seconds, so `dragomanctl status` in a loop doesn't make it start and stop like crazy. In practice the daemon is gone about ten minutes after your last translation, and systemd writes the bill:

```
dragomand: idle; releasing the bus name and exiting
dragomand.service: Consumed 775ms CPU time over 10min 30.209s wall clock time
```

Then it releases the name and exits. From that moment the name is "activatable" again and the next call starts a fresh process.

To be honest, there is a small race here. The check and the release of the name are not one atomic operation. A call which arrives exactly between them is delivered to a process which is already leaving, and the caller gets a `NoReply` error from the bus instead of a translation. The window is tiny and I have never seen it happen, but it exists. The correct way is to release the name first, then answer whatever is still in the queue, and only then exit. It's not done yet.

About the memory. A loaded model is cheap, around 50 MB. The expensive state is translating, where one pair goes up to about 260 MB, and this is why the default budget is 512 MiB. When a new pair doesn't fit, the least recently used one is unloaded, but never one which is working at the moment. Active work always wins. There is also `MemoryPressureWatch=on` in the unit. With it systemd gives the daemon a file to watch, the kernel wakes it up when the system starts to stall for memory, and Dragomand drops every model which is not translating right now. Without systemd it does the same directly with `/proc/pressure/memory`. I didn't know this protocol existed before this project, and very few programs use it. They should.

If you want to try such things without breaking your own session: all tests of Dragomand run on a private bus. `dbus-daemon --session --print-address --nofork` gives you an empty bus and its address on stdout, and you can start and kill daemons there as much as you want.

The lifecycle code is in `crates/dragomand/src/lifecycle.rs`, it's under 200 lines.

# [>>GitHub page<<](https://github.com/VuteTech/dragomand)
