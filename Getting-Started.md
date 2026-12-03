This page takes you from installation to a working call in a few minutes.

## Installation

Add the package to the dependencies in `mix.exs`, then run `mix deps.get`:

```elixir
def deps do
  [
    {:accept_language, "~> 0.2.0"}
  ]
end
```

Elixir 1.16 or later is required. The package has no dependencies of its own.

## Your first negotiation

`AcceptLanguage.negotiate/2` takes two arguments: the value of the `Accept-Language` header, and the list of languages your application supports. It returns the supported language the visitor prefers.

```elixir
AcceptLanguage.negotiate("fr-CH, fr;q=0.9, en;q=0.8", [:en, :fr, :de])
# => :fr

AcceptLanguage.negotiate("fr-CH, fr;q=0.9, en;q=0.8", [:en, :fr, :"fr-CH"])
# => :"fr-CH"

AcceptLanguage.negotiate("ja, zh;q=0.9", [:en, :fr, :de])
# => nil
```

In the first call the visitor asks for Swiss French first. The application does not have it, so plain French, the next preference, wins. In the second call it does. In the third, nothing the visitor accepts is available, and the result is `nil`.

## The result is always one of your languages

The result is one element of the list you passed, exactly as you wrote it, or `nil`. It is never a piece of the header. Whatever a client sends, you can use the result as a locale, in a file name or in a URL without checking it again.

Matching ignores case, and the result keeps your spelling:

```elixir
AcceptLanguage.negotiate("EN-gb", [:"en-GB", :fr])
# => :"en-GB"
```

## Falling back to a default language

A `nil` result means "none of your languages is acceptable to this visitor". The usual answer is to serve your default language:

```elixir
locale = AcceptLanguage.negotiate(header, ["en", "fr", "de"]) || "en"
```

A request may carry no `Accept-Language` header at all. Pass `nil` in that case: the visitor has stated no preference, the result is `nil`, and the same fallback applies.

```elixir
AcceptLanguage.negotiate(nil, [:en, :fr, :de])
# => nil
```

## Where the header comes from

With Plug and Phoenix, read the header from the connection. A request may carry the header on several lines, so join them with commas:

```elixir
header = conn |> Plug.Conn.get_req_header("accept-language") |> Enum.join(",")
```

When the header is absent this gives an empty string, which behaves like `nil`. The [Integration Guide](Integration-Guide) has a complete plug.

## Atoms or strings

The languages you support can be atoms, strings, or a mix of both. Strings are convenient with Gettext, whose locales are strings:

```elixir
AcceptLanguage.negotiate("da, en-GB;q=0.8, en;q=0.7", ["en", "da"])
# => "da"

AcceptLanguage.negotiate("da, en-GB;q=0.8, en;q=0.7", [:en, :da])
# => :da
```

## When the arguments are wrong

Arguments of the wrong type are programming mistakes, and are reported at once, on every call, even when the header is absent. A typo in your list of languages therefore shows up on the first request, not on the first request that happens to carry a header.

| Mistake | Exception |
|---|---|
| The header is neither a string nor `nil` | `ArgumentError` |
| A language is neither an atom nor a string, or is `nil` | `ArgumentError` |
| The languages are not a list | `FunctionClauseError` |

A malformed *header* is never an error: it comes from the client, and the parts of it that make no sense are simply ignored.

## Quick reference

```elixir
AcceptLanguage.negotiate("en, fr;q=0.8", [:fr, :en])
# => :en  (the highest weight wins)

AcceptLanguage.negotiate("en", [:"en-US", :"en-GB"])
# => :"en-US"  ("en" covers every English, the first one you list wins)

AcceptLanguage.negotiate("en-US", [:en])
# => nil  (a specific range does not cover a general tag)

AcceptLanguage.negotiate("de, *;q=0.5", [:ja])
# => :ja  (the wildcard covers everything else)

AcceptLanguage.negotiate("*, en;q=0", [:en, :fr])
# => :fr  (English is excluded)

AcceptLanguage.negotiate("en-US, en;q=0", [:"en-GB", :"en-US"])
# => :"en-US"  (American English, and no other English)
```

## Where to go next

- [How Negotiation Works](How-Negotiation-Works) explains each of these results.
- [Language Tags](Language-Tags) helps you name the languages you support.
- [Integration Guide](Integration-Guide) wires the call into a web application.
