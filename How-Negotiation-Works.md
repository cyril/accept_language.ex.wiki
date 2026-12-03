Negotiation happens in three steps: the header is read into a set of *language ranges*, each language you support receives a *quality* from those ranges, and the best one is returned. This page walks through the rules in that order. The [specification](https://github.com/cyril/accept_language.ex/blob/main/SPECIFICATION.md) states them formally.

## 1. Reading the header

The header is a list of elements separated by commas. Each element is a language range, optionally followed by a weight:

```
fr-CH, fr;q=0.9, en;q=0.8, *;q=0.1
```

- A **language range** is a language tag such as `fr` or `fr-CH`, or the wildcard `*`.
- A **weight** is written `;q=` followed by a value from `0` to `1`, with at most three decimals. Without a weight, the range has the weight `1`.
- Spaces and tabs are allowed around the commas and the semicolon, and nowhere else.

A higher weight means a stronger preference, and `0` means "not acceptable":

```elixir
AcceptLanguage.negotiate("da, en-GB;q=0.8, en;q=0.7", [:en, :da])
# => :da  (1 beats 0.8)

AcceptLanguage.negotiate("da, en-GB;q=0.8, en;q=0.7", [:en, :"en-GB"])
# => :"en-GB"  (0.8 beats 0.7)
```

An element that does not follow this grammar is ignored on its own, and the rest of the header is still used. Real headers are sometimes sloppy, and one bad element should not cost the visitor their language:

```elixir
AcceptLanguage.negotiate("en;q=2, fr;q=0.5", [:en, :fr])
# => :fr  (a weight above 1 is invalid: "en" is ignored)

AcceptLanguage.negotiate("e n, fr;q=0.5", [:en, :fr])
# => :fr  ("e n" is not a spelling of "en")

AcceptLanguage.negotiate("en_US, fr;q=0.5", [:en, :fr])
# => :fr  ("en_US" is not a language range)
```

## 2. Which ranges match a language

A range matches a language tag when it is equal to the tag, or when it is a prefix of the tag that ends right before a hyphen. This rule is called Basic Filtering ([RFC 4647, Section 3.3.1](https://www.rfc-editor.org/rfc/rfc4647#section-3.3.1)). Case is ignored.

| Range | Tag | Match? | Why |
|---|---|---|---|
| `en` | `en` | yes | Equal |
| `en` | `en-US` | yes | `en` is followed by a hyphen |
| `en` | `en-Latn-US` | yes | Same, however many subtags follow |
| `en` | `eng` | no | `eng` is another language, not a kind of `en` |
| `en-US` | `en` | no | A range never matches a tag shorter than itself |
| `en-US` | `en-GB` | no | Different regions |
| `de-DE` | `de-Latn-DE` | no | `de-DE` is not a prefix of `de-Latn-DE` |
| `*` | anything | yes | The wildcard matches every tag |

The rule works in one direction only. A visitor who asks for `en` is happy with any English, so `en` covers `en-US`. A visitor who asks for `en-US` has not said they would take British English, so `en-US` covers neither `en-GB` nor plain `en`.

```elixir
AcceptLanguage.negotiate("zh", [:"zh-TW"])
# => :"zh-TW"

AcceptLanguage.negotiate("zh", [:zhx])
# => nil

AcceptLanguage.negotiate("zh-TW", [:zh])
# => nil
```

## 3. The quality of a language

Several ranges can match the same language. `fr-CH` is matched by `fr-CH`, by `fr` and by `*`. **The longest matching range decides**, because it is the most specific thing the visitor said about that language. The wildcard counts as the shortest range of all: it only speaks for the languages nothing else matches.

```elixir
AcceptLanguage.negotiate("en-US, en;q=0", [:"en-GB", :"en-US"])
# => :"en-US"  ("en-US" takes 1 from its own range, "en-GB" takes 0 from "en")

AcceptLanguage.negotiate("en;q=0.9, en-US;q=0.5", [:"en-US", :"en-GB"])
# => :"en-GB"  ("en-US" takes 0.5 from its own range, "en-GB" takes 0.9 from "en")

AcceptLanguage.negotiate("de, *;q=0.5", [:ja, :de])
# => :de  ("de" takes 1, "ja" takes 0.5 from the wildcard)
```

A language is **not acceptable**, and is never returned, in two cases:

- no range matches it, wildcard included;
- its quality is `0`.

```elixir
AcceptLanguage.negotiate("*, en;q=0", [:en, :"en-GB"])
# => nil  (English is excluded, with all its variants)

AcceptLanguage.negotiate("*, en;q=0", [:en, :ja])
# => :ja  (everything else is fine)

AcceptLanguage.negotiate("*, en;q=0, en-GB", [:en, :"en-GB"])
# => :"en-GB"  ("en-GB" has a range of its own, which takes over)

AcceptLanguage.negotiate("*;q=0, fr", [:en, :fr])
# => :fr  ("nothing but French")
```

## 4. Choosing among acceptable languages

The acceptable language with the highest quality wins. When several share the highest quality, two tie-breakers apply, in this order.

**First, the order of the header.** The language whose range comes first wins:

```elixir
AcceptLanguage.negotiate("en;q=0.8, fr;q=0.8", [:fr, :en])
# => :en  ("en" is declared first)

AcceptLanguage.negotiate("fr;q=0.8, en;q=0.8", [:en, :fr])
# => :fr  ("fr" is declared first)
```

More precisely, a language is ranked by the earliest range that matches it *with its quality*. Adding a more specific range for a language the visitor already prefers therefore never pushes that language back:

```elixir
AcceptLanguage.negotiate("en, fr, en-US", [:fr, :"en-US"])
# => :"en-US"  ("en-US" has quality 1, which "en" stated first)
```

**Then, the order of your list.** If the header cannot decide, the language you listed first wins:

```elixir
AcceptLanguage.negotiate("en", [:"en-GB", :"en-US"])
# => :"en-GB"

AcceptLanguage.negotiate("en", [:"en-US", :"en-GB"])
# => :"en-US"
```

## A worked example

Take this header, and an application that supports five languages:

```
fr-CH, fr;q=0.9, en;q=0.8, de;q=0, *;q=0.1
```

| Available tag | Matching ranges | Decided by | Quality | Ranked by |
|---|---|---|---|---|
| `de-CH` | `de`, `*` | `de` | 0, not acceptable | |
| `en-GB` | `en`, `*` | `en` | 0.8 | `en` |
| `fr-BE` | `fr`, `*` | `fr` | 0.9 | `fr` |
| `fr-CH` **(result)** | `fr-CH`, `fr`, `*` | `fr-CH` | 1 | `fr-CH` |
| `ja` | `*` | `*` | 0.1 | `*` |

`fr-CH` is matched by three ranges, and the longest one, `fr-CH` itself, gives it the quality 1. `fr-BE` only has `fr` to speak for it. `de-CH` is excluded through `de`: the wildcard matches it too, but `de` is the longer range. `ja` is matched by the wildcard alone.

## Ranges listed twice

HTTP gives no meaning to a range that appears more than once. A single occurrence is kept: an exclusion (`q=0`) if there is one, otherwise the highest weight. A language the visitor refused once is never served.

```elixir
AcceptLanguage.negotiate("en;q=0, fr, en", [:en, :fr])
# => :fr  (the exclusion of "en" wins)

AcceptLanguage.negotiate("en;q=0.5, fr;q=0.8, en;q=0.9", [:en, :fr])
# => :en  ("en" counts for 0.9)

AcceptLanguage.negotiate("*, *;q=0", [:fr])
# => nil
```

## Limits

Two limits bound the work done for a single header. They are far above anything a browser sends:

- a header longer than 4096 bytes is treated as absent, and the result is `nil`;
- only the first 50 elements of a header are considered.

See [Security and Robustness](Security-and-Robustness) for the reasons.
