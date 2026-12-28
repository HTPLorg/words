# words

Word counting and reading time for HTPL programs.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install words
htpl pm install words@0.1.1
```

## Usage

```html
<import src="gadgets/words/gadget.htpl" />
```

## API

- `word_count(s: string) -> number` - Counts words: the trimmed string split on spaces; 0 for an empty string.
- `reading_time_minutes(s: string) -> number` - Reading time in minutes at 200 words per minute, rounded up.
- `sentence_count(s: string) -> number` - Counts sentences as the number of '.' characters in the string.

## License

MITNC-1.0. See [LICENSE](LICENSE).
