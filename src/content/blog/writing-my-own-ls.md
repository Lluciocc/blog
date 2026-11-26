---
title: "Writing My Own ls in C"
slug: "writing-my-own-ls"
date: "2026-11-27"
description: "How I built my_ls at EPITECH, from reading directory entries to sorting timestamps, handling symlinks, and testing terminal output."
banner: "/images/my-ls-terminal.png"
labels: ["C", "EPITECH", "Linux", "Systems Programming"]
authors: ["Lluciocc"]
draft: false
---

Run `ls` in a terminal and you get a list of names. Add a few flags, and the same command starts printing permissions, sorting by modification time, and walking through subdirectories. For an EPITECH systems programming project, I built my own version of that command in C: `my_ls`.

One command exercises most of the implementation:

```sh
./my_ls -altR src
```

It lists hidden entries, prints their metadata, puts the most recently modified entries first, and repeats the process inside each subdirectory. To make those options work together, I split the program into three stages: parse the arguments, collect the entries in memory, and display the result.

## How the program is organized

```mermaid
flowchart TD
    A["Parse options and paths"] --> B["Resolve operands"]
    B --> C{"List directory contents?"}
    C -->|Yes| D["Read entries and collect metadata"]
    C -->|No| E["Collect operand metadata"]
    D --> F["Store entries in linked lists"]
    E --> F
    F --> G["Apply the listing order"]
    G --> H["Print names or long-format rows"]
    H --> I{"Recurse into subdirectories?"}
    I -->|Yes| D
    I -->|No| J["Finish the current listing"]
```

The main loop handles the command-line paths. Inside each directory, the same collection, ordering, and display steps run again for every subdirectory visited with `-R`. With `-d`, directory operands go straight to the metadata collection for explicit paths.

## From arguments to entries

The parser turns `-altR` into four options and keeps `src` as a path to process. It also handles the case where a filename looks like an option. In `./my_ls -- -example`, the `--` tells the parser to treat everything that follows as a path. With no path, the program starts in the current directory.

The program opens a directory with `opendir` and reads its entries with `readdir`. Each entry can be stored in a linked list along with the metadata needed for sorting and display. Collecting the entries first matters for `-t`: the last name returned by `readdir` could belong to the newest file and need to appear first. The same list lets the long format calculate its `total` line before printing any of the entries.

By default, entries within a directory are sorted by name. With `-t`, I compare modification timestamps down to the nanosecond and use the name to break ties. The linked list kept the implementation manageable, but both appending at the end and bubble sorting can take quadratic time on large directories.

## A link and its target have different metadata

A symbolic link is a filesystem entry with its own metadata. `lstat` gives me information about the link itself, `stat` follows it, and `readlink` gives me the target path stored in the link.

That distinction changes what the same argument does. If `shortcut` points to `src`, `./my_ls shortcut` can list the directory behind it. With `./my_ls -l shortcut`, the program displays the link and adds `-> src` after its name. A broken link can still be displayed because the link exists even when the target is missing. Links encountered during the directory walk stay as link entries.

## Printing a long listing

The first characters on a line like `-rw-r--r--` encode both the type and the permission bits. The leading `-` marks a regular file. The next nine positions describe what the owner, group, and everyone else can do. Special bits make the formatting a little trickier. For example, the owner’s execute position becomes `s` when setuid and execute are both set, or `S` when only setuid is set.

The rest of the line uses the metadata to show the hard-link count, owner, group, size, and last modification date. With `-lh`, a file of 1,536 bytes appears as `1.5K`. The directory’s `total` still reports allocated space in 1,024-byte blocks, so it measures something different from the file sizes printed below it.

I also used `isatty` to check where the output is going. A terminal can show directories in blue, symbolic links in yellow, and executable files in green. Redirecting the listing to a file produces plain text.

## What recursion does to a simple listing

With `-aR`, the listing shows both `.` and `..`. The recursive walk has to skip them because they refer to the current directory and its parent. Hidden subdirectories can still be visited. With `-d`, the operand itself is displayed and the walk stops there, even if `-R` is also present.

Errors need to survive that walk. If a path is inaccessible, the program can report the problem on standard error and continue listing the accessible paths. It still returns `84` at the end so that a script calling it can detect the failure.

## Testing the combinations

The Criterion suite had 214 passing tests, with 91.5% line coverage and 83.4% branch coverage across `src/`. It covered small pieces like permission formatting and larger cases like recursive listings, symbolic links, and errors. I checked terminal colors using a pseudo-terminal so the program would actually take the colored-output path.

I also wrote a functional script that compares standard output against `/bin/ls` over 43 calls. Comparing two listings forced me to look closely at the output rules. Terminal columns, sort order, and spacing can produce differences even when both programs find the same entries. The script uses `diff -b -u` to ignore changes in the amount of whitespace while showing the remaining differences.

A plain `ls` was easy to describe in one sentence. Rebuilding it made me pay attention to where each decision belongs. In `my_ls`, the parser decides what the user asked for, the filesystem code gathers what the operating system knows, and the display code turns it into something the user can read. That structure was what let me reason about combinations like `-altR` without treating each combination as a separate command.
