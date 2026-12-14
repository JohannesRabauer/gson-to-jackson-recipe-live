# Gson to Jackson recipe, built live

This repository belongs to a live-coding session of the [JUG Oberpfalz](https://www.meetup.com/jug-oberpfalz/) Online Live Coding Sessions. Everything in here is written live on stream, in front of an audience, so expect work in progress, dead ends and mistakes.

**Session:** Who Uses Your Java API? Find Out with Moderne Code Search
**When:** Tuesday 15 December 2026, 8pm CET
**Watch:** https://youtube.com/live/gKWXmxnFLNI
**Event page:** https://www.meetup.com/jug-oberpfalz/events/317803176/

## Who

- Johannes Rabauer hosts and types.
- Tim te Beek (Moderne / OpenRewrite) is the guest. He guides, corrects and steers.

## What this is about

Before you change an API, upgrade a dependency or swap a library, you want to know how real code uses it. [Moderne Code Search](https://codegenomeproject.org/code-search) searches the source code of published open source Java packages, so that question gets an answer from code that exists.

We use it on a concrete case: moving from [Gson](https://github.com/google/gson) to [Jackson](https://github.com/FasterXML/jackson). Moderne's recipe catalog has no Gson migration recipe yet. During the session we search for how Gson is used, build an [OpenRewrite](https://docs.openrewrite.org/) recipe for it, and try it on real code.

## Targets

The three active forks of the Camunda 7 engine use Gson in a similar way, mostly as a JSON tree in `JsonUtil` and the `*JsonConverter` classes:

- [operaton/operaton](https://github.com/operaton/operaton)
- [cibseven/cibseven](https://github.com/cibseven/cibseven)
- [finos/fluxnova-bpm-platform](https://github.com/finos/fluxnova-bpm-platform)

## Things to watch

- The engine shades Gson and does not depend on Jackson, so keeping Gson there may be deliberate.
- The JSON ends up in the database. Gson escapes `<`, `&`, `=` and `'` as unicode escapes and Jackson does not, so newly written JSON differs byte for byte. Jackson can read old Gson output into the same tree.
- Number handling differs: Jackson returns Integer, Long or BigInteger where the engine does its own int, long and double parsing.

## Status

Nothing is finished yet. The recipe is built during the session, and the recording will be on YouTube afterwards. We make no promise that it migrates all three forks or that any change gets merged upstream.

## Run it yourself

You need the [Moderne CLI](https://docs.moderne.io/user-documentation/moderne-cli/getting-started/cli-intro) and a Java build setup for the target project. Exact commands are added here once we have run them on stream.
