The call itself is one line. This page is about what surrounds it in a web application: where the header comes from, what takes priority over it, and what to tell caches.

## Plug and Phoenix

A module plug reads the header, negotiates, and sets the locale for the rest of the request:

```elixir
# lib/my_app_web/plugs/locale.ex
defmodule MyAppWeb.Plugs.Locale do
  import Plug.Conn

  @locales Gettext.known_locales(MyAppWeb.Gettext)

  def init(default), do: default

  def call(conn, default) do
    locale = negotiated(conn) || default

    Gettext.put_locale(MyAppWeb.Gettext, locale)
    assign(conn, :locale, locale)
  end

  defp negotiated(conn) do
    # A request may carry the header on several lines: join them with commas.
    header = conn |> get_req_header("accept-language") |> Enum.join(",")

    AcceptLanguage.negotiate(header, @locales)
  end
end
```

Add it to the pipeline, with the default locale as its option:

```elixir
# lib/my_app_web/router.ex
pipeline :browser do
  plug :accepts, ["html"]
  plug :fetch_session
  plug :fetch_live_flash
  plug :put_root_layout, html: {MyAppWeb.Layouts, :root}
  plug :protect_from_forgery
  plug :put_secure_browser_headers
  plug MyAppWeb.Plugs.Locale, "en"
end
```

The list of locales is read from Gettext when the module is compiled, so a new translation becomes negotiable without touching the plug. The plug only needs `Plug.Conn`: it works in any Plug application, with or without Phoenix.

Gettext names some locales with an underscore (`pt_BR`), which is not a language tag. See [Language Tags](Language-Tags#tags-are-not-validated) for the two-line conversion.

## Letting visitors choose

The header is a good first guess, not a decision. A visitor may be using someone else's computer, or may simply prefer to read your site in another language. Give them a way to choose, and let that choice win. A common order of priority is:

1. an explicit choice, such as `?locale=fr`, remembered in the session;
2. the `Accept-Language` header;
3. your default language.

```elixir
def call(conn, default) do
  conn = remember(conn, conn.params["locale"])
  locale = known(get_session(conn, :locale)) || negotiated(conn) || default

  Gettext.put_locale(MyAppWeb.Gettext, locale)
  assign(conn, :locale, locale)
end

# A choice made with ?locale=fr is kept in the session.
defp remember(conn, locale) when locale in @locales, do: put_session(conn, :locale, locale)
defp remember(conn, _other), do: conn

# A stored choice counts only while it is one of the known locales.
defp known(locale) when locale in @locales, do: locale
defp known(_other), do: nil
```

The explicit choice comes from the visitor too, so it is checked against the known locales before it is used. Comparing strings, as the guards do, never turns what the visitor sent into an atom.

This version reads the parameters and the session, so the plug has to come after `fetch_session`, as in the pipeline above.

## LiveView

A LiveView runs in its own process, which does not see the request headers and has its own Gettext locale. Hand it the locale the plug resolved, and set it again when the LiveView mounts:

```elixir
# In MyAppWeb.Plugs.Locale
def live_session(conn), do: %{"locale" => conn.assigns.locale}

def on_mount(:default, _params, %{"locale" => locale}, socket) do
  Gettext.put_locale(MyAppWeb.Gettext, locale)

  {:cont, Phoenix.Component.assign(socket, :locale, locale)}
end
```

```elixir
# lib/my_app_web/router.ex
live_session :default,
  session: {MyAppWeb.Plugs.Locale, :live_session, []},
  on_mount: MyAppWeb.Plugs.Locale do
  live "/", HomeLive
end
```

## Telling caches and clients

Two response headers describe what you did.

`Content-Language` states the language of the response. `Vary: Accept-Language` tells caches that the same URL can produce different responses depending on that request header. Without it, a shared cache may serve the French page to the next visitor, whatever their language. Send `Vary` only where the response really depends on the header: a page whose language is in its URL (`/fr/pricing`) does not need it.

```elixir
conn
|> put_resp_header("content-language", locale)
|> update_resp_header("vary", "accept-language", &(&1 <> ", accept-language"))
```

`Content-Language` takes a language tag: if your Gettext locale is `pt_BR`, send `pt-BR`.

## When nothing matches

When the result is `nil`, HTTP lets a server either ignore the header or answer `406 Not Acceptable`. Serve your default language. A page in a language the visitor did not ask for is far more useful than an error page, and it still lets them find the language switcher.

## Testing

Test the wiring, not the negotiation rules: the library has its own tests for those. Two cases are usually enough, a header that matches and one that does not.

These tests assume that `en` and `fr` are among your Gettext locales, and that the plug is given `"en"` as its default:

```elixir
test "negotiates the locale from the header", %{conn: conn} do
  conn =
    conn
    |> put_req_header("accept-language", "fr-CH, fr;q=0.9, en;q=0.8")
    |> get(~p"/")

  assert conn.assigns.locale == "fr"
end

test "falls back to the default locale", %{conn: conn} do
  conn =
    conn
    |> put_req_header("accept-language", "ja")
    |> get(~p"/")

  assert conn.assigns.locale == "en"
end
```

To try a header by hand:

```sh
curl -s -D - -o /dev/null -H "Accept-Language: fr-CH, fr;q=0.9" http://localhost:4000/
```
