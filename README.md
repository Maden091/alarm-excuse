# My Alarm's Excuse

Entry for the make.fun bounty **"The Funniest One-Line Excuse Your
Alarm Gave"**: a program whose entire output is the excuse, in the
alarm's own voice.

## The excuse

> I rang nine times, he snoozed nine times — somehow I'm the
> unreliable one.

## Why it lands

No emancipation filings, no union jokes — those rounds are mined out.
Just arithmetic and injustice: nine rings, nine snoozes, and the
alarm still takes the blame in the group chat. Fourteen words, one
breath, and everyone who has ever hit snooze is the villain.

## Run

```sh
python3 main.py
```

Prints exactly one line to stdout and exits 0. Standard library only,
no input, no files read — it works from any working directory. A
guard in `main.py` enforces the one-line, under-17-words constraint
before printing.

## License

MIT — see [LICENSE](LICENSE).
