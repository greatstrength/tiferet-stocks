# Core Domain Distillation - Tiferet Stocks

**Status:** Draft - **Domain:** Market Data for Symbols
**Companion:** docs/domain-vision.md

> This document describes the beta prototype. Parts marked **intended** are agreed and implemented on the build line, but not yet in the prototype.

## 1. Purpose of this document

The vision statement says what Tiferet Stocks is for. This document says how the domain works: its vocabulary, its behaviors, the rules between its parts, and the seams where the design bends.

The whole package is one core domain. Read this before proposing a change, before judging whether a feature belongs here, in tiferet-ledger or in tiferet core, and before adding a provider or an exchange.

Sections of this document are numbered so that other documents can cite a specific claim by its number. This document never cites those other documents back.

Parts marked **intended** describe how the domain should work, as agreed, and are not yet in the prototype. Every other behavior describes the domain as it works in the prototype today. The agreements marked intended are: symbol aliases, and the named not-found error when one requested symbol is unknown (5.1 to 5.4); the quote list, and quotes for a whole list in one request (5.3); creating a missing watchlist while adding a symbol to it (5.6); and the command line working without a settings file (5.7). Open directions are listed in Section 10.

## 2. The core domain, restated precisely

Tiferet Stocks' core domain is **answering what a symbol is and what it is worth, in the library's own provider-neutral vocabulary, from a market data provider chosen in configuration, and keeping named, ordered watchlists of symbol ids**.

Three rules shape everything else. First, the domain is read-only except for watchlists: quotes, history, symbol lookups and the exchange list are returned to the caller and never saved as market data. Second, provider vocabulary stops at the provider: the provider's exchange and instrument codes are translated into domain terms before any symbol is described. **Intended:** the symbol alias is the one place that records a provider's own spelling of a ticker; it records no exchange or instrument code. Third, nothing requested is silently dropped: every symbol a caller asks about comes back as a result or as a named failure. **Intended:** when one request names the same symbol by both the library's ticker and the provider's ticker, it receives one answer under the library's ticker.

The domain has two fixed shapes:

> **Read:** request -> **resolve** any ticker alias (**intended**) -> **fetch** from the provider -> **translate** provider tickers and codes -> **answer** with results, warnings and failures

> **Watchlist change:** load -> **change** the watchlist -> **stamp** the change time -> **save** the whole watchlists file

It has four axes of variation:

1. **Market data provider** - where quotes, daily history and symbol details come from. The Yahoo provider is the default. Today it answers quotes, history and symbol details from its chart service, one ticker at a time. **Intended:** current quotes come from one request for the whole list, and history and symbol details from its chart service. A provider with fixed prices serves tests; further providers (a second public source, a paid feed) are later additions. Each brings its own sources, failure modes and code maps, and, as intended, its own ticker aliases.
2. **Listing vocabulary** - the set of exchanges and asset types the domain recognizes, and each provider's map onto them. In the first release the exchanges are NYSE, NASDAQ, NYSE Arca, Cboe BZX and NYSE American, and the asset types are equity, ETF, mutual fund and money market fund.
3. **Watchlist file format** - YAML or JSON, chosen by the file extension. The starter file is YAML.
4. **Caller surface** - a program calling the library directly, or the command line.

Everything else is identical across the axes.

## 3. Ubiquitous language

**Symbol** - one tradable or quotable instrument: its ticker (such as AAPL), exchange (optional), name, asset type and currency (default USD). There is no CUSIP. **Intended:** a symbol has at most one alias for each provider.

**Ticker** - the symbol's identity. Tickers are unique per exchange; the bare ticker is the first-release key, and a qualified key such as NASDAQ:AAPL is a possible future extension only. **Intended:** the library's ticker is the **canonical ticker**; the spelling a provider uses is the **provider ticker**.

**Symbol alias** - **intended:** a correspondence, for one provider, between a canonical ticker (such as BRK.B) and that provider's ticker (such as BRK-B). A symbol has at most one alias per provider, and one provider ticker stands for only one symbol. A conflicting alias is refused with an error naming the ticker, the provider and both symbols. The library supplies one default Yahoo alias, for BRK.B; a person may add or override aliases, and the person's alias wins. A ticker with no alias is sent to the provider unchanged.

**Exchange** - one value from the recognized list: NYSE, NASDAQ, NYSE Arca, Cboe BZX, NYSE American. A symbol has at most one.

**Asset type** - one value from the recognized list: equity, ETF, mutual fund, money market fund. An **ETF** is a symbol whose asset type is ETF; there is no separate ETF object. A **fund** here means a mutual fund or money market fund; funds have no exchange by rule.

**Provider code** - a provider's own label for an exchange or instrument type, such as Yahoo's NYQ or EQUITY. Provider codes exist only inside the provider. **Intended:** a provider ticker is a different thing from a provider code, and only a symbol alias records it.

**Code map** - a provider's translation from provider codes to exchanges or asset types.

**Symbol warning** - a soft notice attached to a result (symbol, reason, detail). The reason unmapped exchange means the provider code had no entry in the code map; its detail carries the raw code. The symbol is still returned.

**Quote** - the latest price for a symbol: price, previous close and change percent (both optional), market time, currency and the provider that returned it.

**Price bar** - one day of history for a symbol: date, open, high, low, close, and optional adjusted close and volume.

**Price history** - one history call's answer for one symbol: the requested first and last days and the daily price bars, oldest first, or the reason the provider gave no history.

**Quote failure** - a named reason a symbol produced no result: not found, HTTP error, timeout, bad payload or symbol mismatch, with detail and the number of attempts. Only symbol lookup reports symbol mismatch, when the symbol exists but its ticker or exchange differs from the expected one; detail carries the expected and actual values. **Intended:** the comparison happens after a provider ticker has been translated back to the canonical ticker. The quote path never reports it.

**Quote list** - one quote call's answer. Today the prototype answers with quotes by symbol id, plus symbols filled from the same response, warnings, failures and the fetch time. **Intended:** the quotes are a list in the order the symbols were requested, at most one per symbol, with a named failure for every requested symbol that produced no quote; the same symbols, warnings and fetch time accompany them. The quote for one symbol can be found in that list.

**Symbol lookup** - one lookup call's answer: symbols by id, warnings and failures. **Intended:** every id is a canonical ticker.

**Watchlist** - a named, ordered list of symbol ids: id, name, optional description, when it was created, when it was last changed, and its symbols. It holds ids only, each at most once.

**Watchlists file** - the one file holding every watchlist, keyed by watchlist id. It is the only user data the domain writes.

**Symbols file** - **intended:** an optional collection of aliases kept by the person, each naming a provider, its ticker and the canonical ticker. The library reads it and never writes it.

**Index** - a 0-based position in a watchlist. -1 means the end and is the default; a position past the end also means the end; -2 or lower is an error.

**Upsert** - the step that stamps a change: it sets the change time, and sets the creation time too when it is still empty. Both are dates and times with a UTC offset.

**Command line** - the package's command line for reporting and watchlist edits.

## 4. What the domain reads and operates on

The domain operates on four inputs today, and on a fifth as intended.

**Requests**: questions about one or more tickers, optionally with an expected exchange per ticker or a date range, from a program or the command line. **Intended:** a ticker may be given as the canonical ticker or the provider ticker. Change requests name one watchlist and one operation.

**Provider responses**: the source's answers. Today the Yahoo chart response carries currency, exchange, instrument type and names, with prices. **Intended:** current quotes for the whole list come back together, each with price, previous close, market time, currency, exchange, instrument type and name; a ticker the provider leaves out is reported by the library as not found. History and symbol details still come one ticker at a time. Responses are read once per call and discarded.

**The watchlists file**: YAML or JSON. The format is chosen by the file extension. A watchlist's id is its key in the file. Each save writes the whole file.

**The symbols file** - **intended:** an optional collection of aliases. A missing file means no additional aliases. The library never creates or writes it. The aliases a person supplies are combined with the library's default aliases, and a person's alias replaces a default for the same provider ticker or the same canonical ticker.

**Configuration**: which provider answers, which commands are offered and how failures are worded. Today the command line needs a settings file. **Intended:** the library comes with working defaults, and a person's optional settings take precedence over them.

## 5. The behaviors

### 5.1 Symbol lookup and resolve

*Ask the provider what each ticker is, and check the answer against what the caller expected.*

The domain looks up one ticker, resolves many (for example a watchlist's symbols), and lists the recognized exchanges. Resolving compares each result with the requested ticker and with an expected exchange when the caller supplies one, and reports a mismatch or an unresolved ticker as a failure. Nothing is stored or overwritten.

**Intended:** before asking the provider, a lookup translates the requested ticker to the provider's ticker. Every returned symbol, warning and failure is expressed under the canonical ticker before the mismatch check. When one ticker is requested and the provider does not know it, the lookup ends with a named not-found error. Timeouts, other provider failures and mismatches remain failures within the answer. Resolving many tickers always reports each miss within the answer.

**Agnostic or variable:** agnostic in the steps; variable on axis 1 (who answers) and axis 2 (which exchanges are possible).

### 5.2 Translation of provider codes

*Turn provider codes into exchanges and asset types, and, as intended, provider tickers into canonical tickers.*

This lives inside the provider, not the rest of the domain. The Yahoo code map is: NYQ to NYSE; NMS, NGM and NCM to NASDAQ; PCX to NYSE Arca; BTS to Cboe BZX; ASE to NYSE American. Instrument types map EQUITY to equity, ETF to ETF, MONEYMARKET to money market fund and MUTUALFUND to mutual fund; the MUTUALFUND label is expected but has not been observed live. Funds get an empty exchange by rule and no warning, even when the provider reports a code (Yahoo labels a money market fund NAS). Any other unmapped exchange code leaves the exchange empty and adds an unmapped-exchange warning carrying the raw code; it is never an error. An unmapped instrument type leaves the asset type empty with a warning.

**Intended:** ticker aliases are applied by the symbol, quote and history behaviors around the provider, not by the provider itself. A program that calls a provider directly uses that provider's own ticker.

**Agnostic or variable:** variable on axes 1 and 2; this is the edge of the domain by design.

### 5.3 Current quotes

*Return the latest quote for each requested ticker, with every miss named.*

Today the default provider tries each ticker separately, retries once on failure, and records a quote or a quote failure. The whole call is an error only when every ticker fails; a partial failure is part of the answer. Symbols in the same response are filled into the answer, which keeps its quotes by symbol id.

**Intended:** the default provider asks for all distinct requested tickers in one request, tries the whole request once more after a temporary failure, and returns a quote list. A ticker the provider leaves out is not found; a quote without a usable price is a bad response; if the whole request still fails, every ticker carries that failure. A request refused because too many requests were made is not retried within that call. An empty request asks the provider nothing. Quotes use the same aliases as symbol lookup and answer under canonical tickers only.

**Agnostic or variable:** agnostic in the steps and in failure reporting; variable on axis 1.

### 5.4 Daily price history

*Return daily price bars for one ticker between two inclusive dates, oldest first.*

The default provider reads daily history from its chart service. It takes a single symbol: when the provider fails for that symbol (not found, a request error or a malformed payload) it ends with a named history-unavailable error, and a valid date range with no trading days returns an empty list. A date range that is malformed or ends before it starts is refused as an invalid range. **Intended:** history applies the symbol's alias and returns the bars under the canonical ticker. It stores nothing.

**Agnostic or variable:** agnostic in the steps; variable on axis 1.

### 5.5 Watchlist reads

*Return one watchlist by id, or all of them.*

An unknown id is refused with a named not-found error. Reads never change timestamps and leave the file untouched.

**Agnostic or variable:** agnostic; variable only on axis 3, in storage.

### 5.6 Watchlist changes

*Create, update, delete a watchlist, or add, remove or move one of its symbols.*

Creating a watchlist refuses an id that is already taken, and refuses repeated initial symbols. Updating changes the name and description; this is the rename. Deleting, removing and moving refuse an unknown watchlist or symbol. Adding refuses a symbol already present, and refuses an index below -1. "Move to index i" means the symbol sits at i afterward. Every change except delete stamps the change time and saves. Adding a symbol does not look it up; a caller that wants a checked ticker looks it up first.

**Intended:** the caller may ask to create a missing watchlist in the same step that adds a symbol to it; the new watchlist is named after its id. Without that request, adding to a missing watchlist still fails and nothing is saved.

Not in the first release: moving a symbol up or down by one step, an icon, copying or merging across watchlists, and any store other than the watchlists file.

**Agnostic or variable:** agnostic in rules; variable on axis 3 in storage only.

### 5.7 The command line

*Expose the reads as reporting commands, and the watchlist changes as thin wrappers.*

The command line is mostly reporting: quotes, daily history, one symbol, several symbols, the exchange list, and the watchlists. It also carries watchlist create, update, delete, add, remove and move, each a thin wrapper over the matching change. Today it needs a settings file.

**Intended:** the command line works after installation without a settings file, using the commands and defaults that come with the library. A settings file is optional; its choices override those defaults, and it may replace or add commands. If a person names a settings file that does not exist, the command ends with a named not-found error. Asking the command line about one unknown symbol ends with a named not-found error, and adding a symbol may create a missing watchlist when the person asks for that. The command line changes no user data except through watchlist changes; it may load its built-in settings when it starts.

**Agnostic or variable:** variable on axis 4; it adds no rules of its own.

## 6. How the behaviors compose

A read asks a provider and returns. A change loads the watchlist, applies one change, stamps it and saves it in one call. The command line and a direct program call reach the same behaviors.

```mermaid
flowchart LR
    A[Program or command line] --> C[Read question]
    C --> X[Resolve ticker alias - intended]
    X --> D[Provider]
    D --> E[Translate provider tickers and codes]
    E --> F[Symbols, quote list, price history, warnings, failures]
    F --> A
    A --> G[Watchlist change]
    G --> H[Load the watchlists file]
    H --> I[Change and stamp]
    I --> J[Save the watchlists file]
```

No read path writes storage or saves market data. **Intended:** a read may consult the symbols file to find aliases.

## 7. Relationships and cross-boundary rules

Quotes, bars, failures, warnings and watchlists refer to a symbol only by ticker; what a symbol is always comes from a fresh lookup. **Intended:** every answer uses the canonical ticker. A watchlist keeps the ticker as it was added and does not rewrite it. So each fact has one source, and a watchlist cannot disagree with a symbol, because it stores nothing about one.

A symbol's exchange must be one of the recognized exchanges or empty. An empty exchange means one of two things: a fund (asset type is a fund type, no warning) or an unmapped listing (asset type equity or ETF, with an unmapped-exchange warning). The symbol itself carries no raw code, so telling them apart needs the warning and the asset type together.

Toward tiferet-ledger: ledger depends on this package, never the reverse. Ledger records refer to symbols by the library's own ticker. Which ETF stands for which market sector (the benchmark map) is portfolio bookkeeping and belongs in ledger; this package only resolves and quotes benchmark ETFs like any other symbol, and a benchmarks watchlist is ordinary watchlist data.

Toward tiferet core: this domain relies on tiferet core to receive questions, load settings, connect providers and word failures. Today the prototype supports tiferet 2.2.0 and later 2.2 releases. **Intended:** it requires tiferet 2.2.3 or a later 2.2 release. It does not use core's database machinery.

## 8. The agnostic core and the variable edge

Built once:
- The read path and its failure reporting: every requested ticker is a result or a named failure.
- The translation rule: provider codes stop at the provider; unmapped exchange codes give an empty exchange plus a warning. **Intended:** provider tickers are translated through symbol aliases, and every answer uses canonical tickers.
- The watchlist rules: ordering, uniqueness, index handling and the change stamp.
- The named errors and the command line's use of the same behaviors as a direct call.

Varies per case:
- Providers, their sources, retries and code maps, and (**intended**) ticker aliases (axis 1).
- The exchange and asset-type lists and each provider's map onto them (axis 2).
- The watchlists file format (axis 3) and the caller surface (axis 4).

Entanglements, honestly stated:
- A refused watchlist change, such as a duplicate symbol or a bad index, must be reported as a named error. The check belongs with the change itself, so the person sees the named error rather than a crash.
- A watchlists file with an unrecognized extension is a configuration fault, and it surfaces as a crash rather than a named error. That is acceptable, but it should be known.
- Every save rewrites the whole watchlists file, with no lock, so two writers can lose a change. Saving also drops comments from a hand-edited starter file.
- The price provider and the provider of symbol details are chosen separately. Today one Yahoo provider answers both from its chart service. **Intended:** Yahoo quotes come from one source and Yahoo symbol details and history from another, and ticker aliases are a third, independent choice. Changing one does not change the others, so a person switching providers must change them together or deliberately keep them apart.
- Adding an exchange is a change to the library and a release, never a setting. That is intended, but it ties the listing vocabulary to the release cycle.
- An empty exchange means either a fund or an unmapped listing. The warning is the only carrier of the raw code, and it lives in the call's answer, not on the symbol; a consumer that keeps symbols but drops warnings loses the distinction.
- Prices must stay numbers. A price that arrives as text is a defect in the provider's answer, not a price.
- The watchlist timestamps and the rule that stamps them belong to this package; the framework has no timestamp convention of its own.
- Today the Yahoo chart service is unofficial; only recorded-response tests and an opt-in live check guard against format drift. **Intended:** both Yahoo's combined quote source and its chart service are unofficial and may change without notice. Combined quotes depend on an anonymous session with Yahoo, which can refuse requests when there are too many. When one combined request fails, every symbol in it fails together.
- **Intended:** only BRK.B has a default alias. Other share classes, such as BRK.A, BF.A and BF.B, need aliases supplied by the person.

## 9. Boundaries

Inside the domain: the vocabulary in section 3, market data providers, translation of provider codes, **intended** symbol aliases, reading symbols, quotes, history and watchlists, changing watchlists, and the command line.

Outside the domain:
- Accounts, holdings, tax lots, cash, balances, performance, policy rules, decision records, sector and industry classification, the benchmark map, and any security identifiers beyond the ticker: tiferet-ledger. **Intended:** translating a ticker to and from a provider's spelling stays in this domain; it is not a new security identifier.
- Accuracy, completeness and availability of prices, history and symbol details: the quote provider.
- Receiving questions, connecting providers, loading settings, wording failures and running the command line: tiferet core.
- Storing or caching prices, quotes, history or lookups: not done anywhere in this domain.
- Trading, order placement, fundamentals and news: not in the first release, and owned by no part of this package.
- Package hosting and release approval: the package index and the repository's maintainers.

## 10. Where this leads

The original behaviors are in the prototype: symbols and exchanges, quotes and daily price history, the Yahoo and fixed-price providers, watchlists, and the command line. The settled changes marked **intended** are symbol aliases, the quote list and combined quote request, the command line without a settings file, creating a watchlist while adding to it, and requiring tiferet 2.2.3.

Open directions:

1. Further default aliases for share classes such as BRK.A, BF.A and BF.B, or a general rule for dotted tickers.
2. A symbol identity qualified by exchange, such as NASDAQ:AAPL.
3. Additional market data providers and additional exchanges.
