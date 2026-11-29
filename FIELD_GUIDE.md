# Before the Vibes

## A field guide to the C files that survived, the word search that did not, and the right to show your ugly homework

*AI-assisted draft. This is original reporting and interpretation from the public repository at commit [`7ca4255`](https://github.com/stevenammer/before-the-vibes/tree/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a), prepared with AI assistance and checked against cited public files. The archive is the record for this book. Steven's recollection is identified separately.*

## 1. The archaeological site behind the prompt box

Before the Vibes is a small archive of C coursework from 2013 and 2014. The README calls the files rough coursework and says plainly how Steven works with AI now. That opening does a useful bit of housekeeping. It moves the evidence before the mythology can set up folding chairs.

The four individual files cover Roman numerals, strings, structs, and an unfinished word-search generator. A separate redacted folder holds group assignments. The public repo includes an assessment, provenance notes, checksums, and an empty place for any later reconstruction. It's a labeled box in a garage, except the box has hashes and the garage is full of `scanf` calls.

The key fact needs to stay in its exact lane. The word search was a group final project. Steven reports that he built the finished version on his own in 2014, much of it in a text editor at work and debugged at home. The finished version hasn't been recovered. The only copy found in Steven’s documented search is an unfinished snapshot from February 6, 2014, sent with the note "This is what I got so far." That snapshot hangs. The repo says all of this plainly in its [README](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/README.md).

That distinction is the spine of the project. The reported memory may be true. The public archive can't prove the finished version existed or worked. It can prove that a rough draft survives. A lot of people would sand this down until it sounded like a clean origin story. This repo leaves the splinters in.

## 2. The word search enters a wall and keeps walking

The failure is one character wide. In `wordSearchProjectSoFar.c`, the assessment identifies `while (doesItFit = 'N')`. The assignment puts `'N'` into the variable on every pass. Its value keeps the condition true. The loop never gets the answer it expects. Seven of eight direction functions are empty. A 26-letter word can overflow a 20-character buffer. The grid is never initialized or printed. It's a program-shaped warning flare.

The public assessment says it compiled the code with `gcc -Wall -Wextra -std=c11`, ran programs that were safe to run, and used sanitizers for memory behavior. It reports that the word search hangs. The public assessment supplies that run result. See [the line-by-line assessment](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/ASSESSMENT.md).

There is a useful lesson in the rubble. Introductory C has a special talent for making a one-character mistake behave like a tiny legal system with no appeals process. `=` means assignment. `==` means comparison. The compiler will often let you make the wrong choice, then watch calmly as your program wanders into the woods carrying a lantern and a packed lunch.

The surviving file supplies the code you can check.

## 3. What the code actually shows

The archive contains more than the failed word search. `roman numerals.c` is the cleanest individual result. The assessment reports it was tested against every integer from 1 through 1000 with zero errors. It still accepts zero and prints an empty line, and nonnumeric input loops forever. It's a working beginner algorithm with visible edges.

`structs.c` reads and prints a person record. Normal input works, according to the assessment. A long name can overflow a buffer, and two labels are copy-pasted wrong. `stringsAssignment.c` uses the Microsoft-specific `scanf_s`, works for normal strings with a shim, reads past the terminator in its triangle option, and fails on a plain Linux build without that accommodation.

The assessment also sees a real progression. Small named functions appear early. Menus use `switch` inside loops. Values move through pointers. Later code moves from parallel arrays to structs, then to arrays of heap pointers that are sorted by swapping pointers. Those are concrete observations about the files. The [assessment identifies the limits of that evidence](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/ASSESSMENT.md#what-the-code-does-not-prove).

This is where the archive earns its keep. A flattering portfolio tells you what somebody wants credit for. A useful archive tells you what a file can bear. Here, the answer is curiosity, decomposition, persistence, and the kind of bug that makes a future programmer learn to stare at punctuation like it owes them money.

## 4. The group work stays group work

The group folder is carefully fenced off. It includes a drinking game, tally-project versions, and a birthday program, with classmates' names and some assignment details redacted. The README says there are no reliable records showing each person's contribution. It doesn't use similar formatting or remembered coding habits as a back door to individual credit.

That is rarer than it should be. Old group work is a tempting little machine for accidental mythmaking. A diff can show that one version changed into another. It can't identify who typed a line. A header can show a team. It can't untangle a team. The repo's provenance notes make the same distinction about recovered files and their checksums. A manifest created from an archive can be internally consistent without independently proving the archive matches the original mailbox.

The redaction file provides a narrow receipt. It lists each changed line and SHA-256 value for the unredacted original. One profane student-era output line was removed from the public drinking-game copy. The code is not relicensed as Steven's individual work. The four group files are reference material, with no license. See [the redaction record](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/group-work-names-redacted/REDACTIONS.md) and [provenance notes](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/PROVENANCE.md).

There is a technical failure in the group drinking game too. The assessment reports pointer-array overflow at 1002 players, a name-buffer overflow, an uninitialized `free()` path when quitting immediately, and an alcohol calculation that is nonsense. It should not be used as health guidance. The phrase sounds ridiculous because it is ridiculous, which is one of C's more efficient teaching methods.

## 5. Before the vibes, after the receipts

The title points at a modern anxiety. AI-assisted software can make competent-looking output cheap. That makes older evidence of learning tempting to use as a purity certificate. This repo refuses that game.

Here are some early files. Some work. Some fail. Some are group work. A finished project is remembered but missing. The originals are preserved. Any new repair belongs in `reconstructions-2026/` and must identify itself as new work. That rule keeps history from being quietly rewritten by a cleaner 2026 version.

The transferable payoff is simple. Preserve provenance. Label reconstruction. Separate what source files show from what a person remembers. Keep other people's names and credit out of public storytelling unless the record supports it. And when a thing is embarrassing, consider leaving it intact. The embarrassment may be the most trustworthy part.

You can see a beginner trying things, finishing some small programs, and leaving enough artifacts for a later reader to see the real climb. The code has no vibes. It has braces, buffer overflows, and receipts. That's plenty.

## Why the repair gets a different folder

The design decision in 2026 was what to preserve and how to label it. Keep individual originals byte for byte against the recovered archive. Put redacted group copies beside a separate change record. Put any later repairs in the reconstruction area with their own dates. A future reader can then decide which era produced the ugly bit of C they're looking at.

Checksums make that decision inspectable. The four originals and four redacted group copies matched their published manifests in the Nov 29 check for this edition. The source still traces to a recovered archive and the author's account of the mail. The checksum answers whether these bytes match that record. To answer who wrote a line, you'd need an entirely different piece of evidence, possibly from someone who remembers a room nobody wants to go back to. [Provenance and preservation rule](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/PROVENANCE.md)

## Receipts

- Direct source: [README at `7ca4255`](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/README.md), including the project scope, word-search caveat, group-work attribution, and file list.
- Direct source: [assessment at `7ca4255`](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/ASSESSMENT.md), including reported build and runtime results plus code-level failures.
- Direct source: [provenance at `7ca4255`](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/PROVENANCE.md) and [redactions at `7ca4255`](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/group-work-names-redacted/REDACTIONS.md).
- Direct source: [the pinned clarification commit](https://github.com/stevenammer/before-the-vibes/commit/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a).
- Reported and not independently verified for this book: the original-email recovery, searches for the finished word search, the claimed 2014 finished build, and the assessment's compiler, runtime, and sanitizer results.
