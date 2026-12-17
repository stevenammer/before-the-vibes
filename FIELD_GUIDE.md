# Before the Vibes: a field guide

*Updated December 17, 2026. Written with AI help, in my voice, from my newsletters and the files in this repo. Where something is only my memory, I say so.*

## The short version

This is the C code I wrote in college in 2013 and 2014, bugs and all. I put it up so you can see what I could do before AI, and how rough it was. It's not a portfolio. It's a baseline.

## How it turned up

I had a little imposter syndrome going while I wrote [Issue 3 of my newsletter](https://github.com/stevenammer/if-i-could-would-you/blob/main/issues/issue-03.md). So I asked ChatGPT to dig my old code out of my Gmail. It found it right away. Reading through it, I remembered why I fell in love with this stuff in the first place.

I had a great professor at a little community college who taught me my first loop. He also taught me that computers do exactly what you tell them. Mess up the instruction and they'll mess up the job. To a guy who spent his whole career trying to figure out why this caller hung up and that one gave me the card, that kind of honesty was therapeutic.

## The word search that got away

Our group's final project was a word search generator. My account is that I built the finished version on my own in 2014, writing a lot of it in a text editor at work while I sold vacation packages at night, and debugging it at home.

Here's the problem. I can't find it. I searched my mail and my computers in November 2026. The only copy that survives is a snapshot from February 6, 2014, sent with the note "This is what I got so far." And that snapshot doesn't work.

The bug is one character. `while (doesItFit = 'N')`. That's an `=` where a `==` belongs, so the loop sets the value instead of checking it and runs forever. Seven of the eight direction functions are empty too. The grid never gets printed.

So the archive can prove a rough draft exists. It can't prove the finished one ever did. I'm leaving it that way. If the real one turns up, it goes in with its date.

## What actually works

- **Roman numerals.** Tested against every number from 1 to 1000 with no errors. It still accepts zero and prints nothing, and it loops forever if you type a letter.
- **Strings.** Works for normal input. Uses a Windows-only function, and the triangle option reads past the end of the string.
- **Structs.** Reads and prints a person record. A long name can overflow the buffer, and two labels are copy-pasted wrong.

The [assessment](ASSESSMENT.md) does see real progress across the files: small named functions early, then structs, pointers, and sorting by swapping pointers. That's curiosity and follow-through. It isn't professional engineering. There are no tests, no version control and nothing at scale.

## The group work stays group work

The group assignments are in their own folder with classmates' names removed. I remember doing a lot of the coding on some of them, but that's memory. The files can't tell you who typed which line, and I won't pretend they do. If a former teammate remembers it differently, I want to hear it.

One file is a student-era drinking game. Its alcohol math is wrong, so please don't use it for anything. One profane line is redacted, and the [redaction record](group-work-names-redacted/REDACTIONS.md) lists every change.

## Why repairs get their own folder

Any fix I make now goes in `reconstructions-2026/`, labeled as new work. The originals stay byte for byte, with checksums. That way nobody, including me, can quietly swap a cleaner 2026 version into the 2014 record.

## What to take from it

Keep the original. Label anything you rebuilt. Separate what the files show from what you remember. And when something's embarrassing, think about leaving it in. It might be the most trustworthy part.

## Receipts

- [README](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/README.md): scope, the word search caveat and the file list.
- [Assessment](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/ASSESSMENT.md): the line-by-line review, with build and run results.
- [Provenance](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/PROVENANCE.md) and [redactions](https://github.com/stevenammer/before-the-vibes/blob/7ca42554bf6a4c9abb598fd1e2534fba0f55e83a/group-work-names-redacted/REDACTIONS.md).
- My own account, not independently checked: the mail recovery, the search for the finished word search, and the 2014 finished build.
