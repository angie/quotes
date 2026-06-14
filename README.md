# quotes

Plain-text messages for LookAway breaks: calm, grounded, uplifting, and concise.

## Format

`quotes.txt` is the data file. Each message is one line, ready to display as-is:

```text
"The quote goes here." - Author
```

Most entries are intentionally short enough to read during a break screen.

## Use

Print a random message:

```sh
shuf -n 1 quotes.txt
```

On macOS, where `shuf` may not be installed:

```sh
awk 'BEGIN { srand() } { lines[NR] = $0 } END { print lines[int(rand() * NR) + 1] }' quotes.txt
```

## Sources

The collection started from a roundup of Stoic and motivational quote sources, then broadened toward calm, zen, and non-schlocky encouragement. It is curated for small personal use rather than built as a historical quotations database; see [SOURCES.md](SOURCES.md) for source notes.

## License

The curation and original lines in this repository are released under [CC0 1.0](LICENSE). Quoted source texts retain their own rights and attribution context; see [SOURCES.md](SOURCES.md).
