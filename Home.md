**AcceptLanguage** picks, among the languages your application supports, the one a visitor prefers, from the `Accept-Language` header their browser sends.

```elixir
AcceptLanguage.negotiate("fr-CH, fr;q=0.9, en;q=0.8", [:en, :fr])
# => :fr  (no Swiss French here, so French)
```

It is one function, with no dependencies and no state. The header comes from the client, so it is read as untrusted input from the first byte to the last.

## What the header says

```
Accept-Language: fr-CH, fr;q=0.9, en;q=0.8, *;q=0.1
```

This reads: "Swiss French if you have it, otherwise any French, otherwise English, and anything else as a last resort." Each item is a *language range*, and the optional `q` is its weight, from `0` (never) to `1` (preferred, the default).

Doing this properly takes more than splitting on commas: weights, prefixes such as `fr` covering `fr-CH`, the wildcard `*`, exclusions with `q=0`, and all the malformed headers found in the wild. That is the job of this library.

## Pages

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Installation, the first call, default language, argument types |
| [How Negotiation Works](How-Negotiation-Works) | The rules, one by one, with a worked example |
| [Language Tags](Language-Tags) | A short guide to BCP 47 tags, and how to name the languages you support |
| [Integration Guide](Integration-Guide) | Plug, Phoenix, LiveView and Gettext |
| [Security and Robustness](Security-and-Robustness) | What the library guarantees on hostile input, and what stays in your hands |
| [Frequently Asked Questions](Frequently-Asked-Questions) | The surprises people run into, and why they happen |
| [Upgrading](Upgrading) | What changes when you move to version 0.2 |

## Two implementations, one behavior

This library has a twin written in Ruby: [accept_language.rb](https://github.com/cyril/accept_language.rb) ([wiki](https://github.com/cyril/accept_language.rb/wiki)). Both follow the same [specification](https://github.com/cyril/accept_language.ex/blob/main/SPECIFICATION.md) and pass the same [test vectors](https://github.com/cyril/accept_language.ex/blob/main/test/vectors.tsv), so the same header and the same list of languages give the same answer in both.

## Standards

| Specification | Used for |
|---|---|
| [RFC 9110, Section 12.5.4](https://www.rfc-editor.org/rfc/rfc9110#section-12.5.4) | The `Accept-Language` header field |
| [RFC 9110, Section 12.4.2](https://www.rfc-editor.org/rfc/rfc9110#section-12.4.2) | Quality values |
| [RFC 4647, Section 3.3.1](https://www.rfc-editor.org/rfc/rfc4647#section-3.3.1) | Basic Filtering, the matching scheme |
| [BCP 47](https://www.rfc-editor.org/info/bcp47) | The structure of language tags |

## Links

- [Source code](https://github.com/cyril/accept_language.ex) and [README](https://github.com/cyril/accept_language.ex#readme)
- [API documentation](https://hexdocs.pm/accept_language)
- [Package on Hex](https://hex.pm/packages/accept_language)
- [Changelog](https://github.com/cyril/accept_language.ex/blob/main/CHANGELOG.md)
- [Report an issue](https://github.com/cyril/accept_language.ex/issues)
