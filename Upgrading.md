Version 0.2 keeps the same function, `AcceptLanguage.negotiate/2`, and changes what it answers in a few corner cases. This page lists what to check when you upgrade from 0.1. The [changelog](https://github.com/cyril/accept_language.ex/blob/main/CHANGELOG.md) has the complete list.

## Requirements

Elixir 1.16 or later is required. Elixir 1.14 and 1.15 no longer receive security patches and are not supported anymore.

```elixir
{:accept_language, "~> 0.2.0"}
```

## What you can simplify

**Strings are accepted.** The available languages can be strings as well as atoms, and the result is the element you passed. If you were converting Gettext locales to atoms for the call and back to strings afterwards, both conversions can go:

```elixir
# 0.1
locales = Enum.map(Gettext.known_locales(MyAppWeb.Gettext), &String.to_atom/1)
locale = AcceptLanguage.negotiate(header, locales) || :en
Gettext.put_locale(MyAppWeb.Gettext, Atom.to_string(locale))

# 0.2
locales = Gettext.known_locales(MyAppWeb.Gettext)
locale = AcceptLanguage.negotiate(header, locales) || "en"
Gettext.put_locale(MyAppWeb.Gettext, locale)
```

**Join the header lines.** If you read the header with `List.first/1`, switch to `Enum.join/2`, so that a header sent on several lines is read in full:

```elixir
header = conn |> Plug.Conn.get_req_header("accept-language") |> Enum.join(",")
```

## Results that change

Negotiation gives the same result as before for the headers browsers send. It differs for some headers written by hand or by unusual clients:

| Header | Available | 0.1 | 0.2 |
|---|---|---|---|
| `en-US, en;q=0` | `en-US en-GB` | `nil` | `:"en-US"` |
| `en;q=0.9, en-US;q=0.5` | `en-US en-GB` | `:"en-US"` | `:"en-GB"` |
| `*, *;q=0` | `fr` | `:fr` | `nil` |
| `e n, fr;q=0.5` | `en fr` | `:en` | `:fr` |
| `en;q=1., fr;q=0.5` | `en fr` | `:fr` | `:en` |

The reasons, in the same order:

1. **The longest range decides.** `en-US` has a range of its own, so the exclusion of `en` no longer applies to it.
2. **Same rule.** `en-US` keeps its own, lower weight, and is no longer lifted by `en`.
3. **An exclusion wins over a repetition.** A range listed twice keeps its `q=0`, the wildcard included.
4. **Whitespace is strict.** Spaces and tabs are accepted around `,` and `;` only. `e n` used to be read as `en`.
5. **A trailing dot is valid.** `q=1.` and `q=0.` are allowed by the grammar and used to be rejected.

[How Negotiation Works](How-Negotiation-Works) explains the rules behind the new results.

## New limits

A header longer than 4096 bytes is now treated as absent, and only the first 50 elements of a header are considered. No browser comes near these limits. See [Security and Robustness](Security-and-Robustness#the-work-is-bounded).

## Stricter argument checks

The available languages are now checked on every call, including when the header is `nil`. Code that passed something other than a list of atoms or strings, and went unnoticed because requests without a header returned `nil` early, now raises on the first call. That is the intent: see [Getting Started](Getting-Started#when-the-arguments-are-wrong).

## A quick check after upgrading

Run your test suite, then try a few headers by hand. If your application has tests that assert a precise result for an unusual header, compare them with the table above.

```elixir
AcceptLanguage.negotiate("fr-CH, fr;q=0.9, en;q=0.8", [:en, :fr])
# => :fr

AcceptLanguage.negotiate("*, en;q=0", [:en, :fr])
# => :fr

AcceptLanguage.negotiate(nil, [:en, :fr])
# => nil
```
