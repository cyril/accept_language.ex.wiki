The languages in the header, and the languages you support, are written as *language tags*, defined by [BCP 47](https://www.rfc-editor.org/info/bcp47). This page explains how they are built, and how to name your own languages so that negotiation gives the results you expect.

## Anatomy of a tag

A tag is a sequence of *subtags* separated by hyphens, from the most general to the most specific:

```
zh-Hant-TW
│  │    └─ region: Taiwan
│  └────── script: Traditional Chinese characters
└───────── language: Chinese
```

| Subtag | Form | Examples |
|---|---|---|
| Language | 2 or 3 letters | `en`, `fr`, `zh`, `ast` |
| Script | 4 letters | `Latn`, `Cyrl`, `Hans`, `Hant` |
| Region | 2 letters, or 3 digits | `US`, `CH`, `BR`, `419` (Latin America) |
| Variant | 5 to 8 characters, or 4 starting with a digit | `1996` (German spelling reform), `valencia` |

Only the language is required. Everything else narrows it down: `sr-Latn` is Serbian in Latin script, `es-419` is Latin American Spanish, `de-CH-1996` is Swiss German in the 1996 orthography.

The capitalization (`zh-Hant-TW`) is a convention and carries no meaning. Matching ignores it.

## What visitors send

A language range in the header is a tag, usually a short one, or `*`. Browsers build the header from the languages chosen in their settings, and generally list a regional tag followed by its language, with decreasing weights:

```
en-US,en;q=0.9
fr-CH,fr;q=0.9,en;q=0.8,de;q=0.7,*;q=0.5
zh-TW,zh;q=0.9,en-US;q=0.8,en;q=0.7
```

The generic range that follows each regional one (`en` after `en-US`) is what lets a visitor fall back to another variety of their language.

## Naming the languages you support

A range matches the tags it equals or prefixes (see [How Negotiation Works](How-Negotiation-Works)). Two consequences guide how to name your languages.

**Name a language by what it really is, no more.** If you have one English translation, call it `en`, not `en-US`: a visitor who asks for `en-GB, en;q=0.9` is matched by `en`, but would not be matched by `en-US`.

```elixir
AcceptLanguage.negotiate("en-GB, en;q=0.9", [:en, :fr])
# => :en  (one English for everybody)

AcceptLanguage.negotiate("en-GB", [:"en-US", :fr])
# => nil  (British English asked, only American English offered)
```

**Add regional tags only for content that is really regional.** When you have both, list both. Visitors who name their region get it, and the others get the first variety you list:

```elixir
AcceptLanguage.negotiate("pt-BR, pt;q=0.9", [:"pt-PT", :"pt-BR"])
# => :"pt-BR"

AcceptLanguage.negotiate("pt", [:"pt-PT", :"pt-BR"])
# => :"pt-PT"  (no region asked: your first Portuguese)
```

**Mind the script subtag.** `zh-TW` and `zh-Hant` both mean Traditional Chinese to a reader, but neither is a prefix of the other, so one does not match the other. Browsers that send `zh-TW` usually send `zh` as well, which matches any Chinese you offer. If Traditional and Simplified Chinese are separate translations, offer them under the tags visitors actually send, for instance `zh-TW` and `zh-CN`, or list several tags for the same translation and map them yourself.

```elixir
AcceptLanguage.negotiate("zh-TW, zh;q=0.9", [:"zh-Hans", :"zh-Hant"])
# => :"zh-Hans"  ("zh-TW" matches neither, "zh" matches both: the first one listed)

AcceptLanguage.negotiate("zh-TW, zh;q=0.9", [:"zh-CN", :"zh-TW"])
# => :"zh-TW"
```

## Tags are not validated

The languages you pass are compared as they are. The library does not check that they are well-formed, and it never rejects them.

This matters for locale names that are not language tags. A name with an underscore, such as `pt_BR`, is a single subtag as far as matching goes: no range can equal it or prefix it, so only the wildcard reaches it.

```elixir
AcceptLanguage.negotiate("pt-BR, pt;q=0.9", ["en", "pt_BR"])
# => nil

AcceptLanguage.negotiate("pt-BR, pt;q=0.9", ["en", "pt-BR"])
# => "pt-BR"
```

Gettext names its locales that way. To negotiate with them, convert the names to tags for the call, and back afterwards:

```elixir
locales = Gettext.known_locales(MyAppWeb.Gettext)
tags = Enum.map(locales, &String.replace(&1, "_", "-"))

tag = AcceptLanguage.negotiate(header, tags)
locale = tag && String.replace(tag, "-", "_")
```

## Further reading

- [BCP 47](https://www.rfc-editor.org/info/bcp47), the standard itself
- [IANA Language Subtag Registry](https://www.iana.org/assignments/language-subtag-registry), the list of every valid subtag
- [Language tags in HTML and XML](https://www.w3.org/International/articles/language-tags/), an introduction by the W3C
