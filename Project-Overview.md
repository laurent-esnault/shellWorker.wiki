# shellWorker

shellWorker is a server-side JavaScript (SSJS) module for Wakanda Server. It uses Wakanda's `SystemWorker` to run shell commands from a Wakanda application.

## What it provides

- `exec(command, folder, variables)` runs a command and returns its standard output as text. If the command exits with a non-zero status, it throws a `ShellError` with the exit status in `code` and the error output in `message`.
- `create(command, folder, variables)` creates a `SystemWorker`-backed worker. The returned object forwards the worker's `onmessage`, `onerror`, and `onterminated` events to corresponding callbacks you assign to it.

The optional `folder` and `variables` arguments are passed to `SystemWorker` as the working folder and environment variables.

## Platform and text encoding

On Windows, shell commands are run through `cmd`; on Unix-like systems, they are run through `sh -c`. Output is decoded as UTF-8 by default on Unix-like systems and with the current ANSI code page on Windows. Set `shellWorker.encoding` to `"ucs2"` on Windows to use `cmd /u`.

## Installation

The module targets Wakanda Server 10 and later. It can be installed using Wakanda Studio's Add-ons Extension.

> Shell commands run with the permissions of the Wakanda Server process. Pass only commands and arguments that your application intends to execute.
