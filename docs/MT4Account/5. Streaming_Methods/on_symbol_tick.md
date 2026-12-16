# Symbol Tick Stream

> A live stream of tick (bid/ask) updates for one or more symbols.

**Check the first MT4 quote.** Match the exact broker symbol, including any suffix. For a bid of 1.08420, an ask of 1.08432 and a point size of 0.00001, the spread is 12 points. Convert both prices to integer points before subtracting (`108432 - 108420`).

The [offline Java example](https://github.com/MetaRPC/MetaRPC/blob/1ef1c6dbab8c80caa2a58cc87d8b22f184f969ae/quote-check/Main.java) uses a clock at 10,000 ms. A quote stamped 9,800 ms is 200 ms old. Change the timestamp to 7,999 ms to see `stale`. The two-second cutoff is just for this exercise. Compare timestamps on the same clock and in the same units.

[Watch the MT4 WebSocket walkthrough](https://mrpc.pro/tutorials/console/mt4-websocket?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quote_stream&utm_content=javamt4_en) to compare the subscription, incoming quotes and cleanup in the console. Use the SDK calls below in your application.

<details>
<summary>MT4 WebSocket walkthrough in 15 more languages</summary>
<p><a lang="es" hreflang="es" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_es">Español</a> · <a lang="pt" hreflang="pt" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_pt">Português</a> · <a lang="fr" hreflang="fr" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_fr">Français</a> · <a lang="ru" hreflang="ru" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_ru">Русский</a> · <a lang="zh" hreflang="zh" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_zh">中文</a> · <a lang="ja" hreflang="ja" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_ja">日本語</a> · <a lang="ko" hreflang="ko" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_ko">한국어</a> · <a lang="vi" hreflang="vi" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_vi">Tiếng Việt</a> · <a lang="id" hreflang="id" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_id">Bahasa Indonesia</a> · <a lang="th" hreflang="th" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_th">ไทย</a> · <a lang="tr" hreflang="tr" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_tr">Türkçe</a> · <a lang="ar" hreflang="ar" dir="rtl" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_ar">العربية</a> · <a lang="hi" hreflang="hi" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_hi">हिन्दी</a> · <a lang="bn" hreflang="bn" dir="ltr" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_bn">বাংলা</a> · <a lang="ur" hreflang="ur" dir="rtl" href="https://mrpc.pro/tutorials/console/mt4-websocket?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=javamt4_ur">اردو</a></p>
</details>

**API Information:**

* **Low-level API:** `MT4Account.onSymbolTick(List<String> symbols, Consumer<OnSymbolTickData> onData, Consumer<Throwable> onError)` (defined in [`MT4Account.java`](https://github.com/MetaRPC/JavaMT4/blob/main/src/main/java/pro/mrpc/mt4/MT4Account.java))
* **gRPC service:** `mt4_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream of OnSymbolTickReply`
* **Payload:** `OnSymbolTickData`

## 💬 Just the essentials

* **What it is.** A subscription that calls your `onData` with a tick every time the price of a subscribed symbol changes.
* **Why you need it.** To react to price in real time instead of polling [quote](../3.%20Symbols_Quotes/quote.md).
* **When to use.** Live strategies, dashboards, spread/price monitors. Close the `Subscription` to stop.

---

## 🎯 Purpose

* Live bid/ask per symbol
* Subscribe to several symbols in one stream
* Clean stop via `Subscription.close()`

---

## Method Signature

```java
public Subscription onSymbolTick(
        List<String> symbols,
        Consumer<OnSymbolTickData> onData,
        Consumer<Throwable> onError)
```

Returns a `MT4Account.Subscription` (`AutoCloseable`). Close it to stop the stream.

**Request message:**

```protobuf
message OnSymbolTickRequest {
  repeated string symbol_names = 1;
}
```

**Payload message (field numbers per our stub):**

```protobuf
message OnSymbolTickData {
  OnSymbolMqlTickInfo symbol_tick = 1;
  string terminal_instance_guid_id = 2;
}

message OnSymbolMqlTickInfo {
  Timestamp time = 1;
  double bid = 2;
  double ask = 3;
  double last = 4;
  uint64 volume = 5;
  int64 time_msc = 6;
  string symbol = 7;
  Timestamp time_utc = 8;
  int64 time_msc_utc = 9;
}
```

---

## 🔽 Input

| Parameter | Type | Description |
|-----------|------|-------------|
| `symbols` | `List<String>` | Symbols to subscribe to. |
| `onData` | `Consumer<OnSymbolTickData>` | Called for each tick. |
| `onError` | `Consumer<Throwable>` | Called on a terminal stream error (may be `null`). |

---

## ⬆️ Output — `onData` receives `OnSymbolTickData`

Each item has `getSymbolTick()` (`OnSymbolMqlTickInfo`):

| Field | Java getter | Description |
|-------|-------------|-------------|
| `symbol` | `getSymbol()` | Symbol |
| `bid` / `ask` | `getBid()` / `getAsk()` | Current bid / ask |
| `last` | `getLast()` | Last price (if provided) |
| `volume` | `getVolume()` | Tick volume |
| `time` / `time_utc` | `getTime()` / `getTimeUtc()` | Tick time (server / UTC) |

---

## 🧩 Notes & Tips

* **One callback per tick.** Each `onData` call is one tick for one of the subscribed symbols — check `tick.getSymbol()` to tell them apart.
* **Close to stop.** Use try-with-resources or call `subscription.close()`, otherwise the stream (and its reconnect loop) keeps running — see [Streams](../../All_Guides/STREAMS.md).
* **Auto-reconnect.** Transient gRPC drops are retried under the hood; your `onData` keeps firing across a reconnect.
* **No ticks on a closed market.** On weekends/holidays the stream stays open but delivers nothing.
* **For a one-shot price** use [quote](../3.%20Symbols_Quotes/quote.md); for several at once [quote_many](../3.%20Symbols_Quotes/quote_many.md).

---

## 🔗 Usage Examples

### 1) Stream N ticks then stop

```java
static void firstTicks(MT4Account account, String symbol, int n) throws InterruptedException {
    var latch = new CountDownLatch(n);
    try (var s = account.onSymbolTick(List.of(symbol), d -> {
            var t = d.getSymbolTick();
            System.out.printf(Locale.ROOT, "%s: bid=%.5f ask=%.5f%n", t.getSymbol(), t.getBid(), t.getAsk());
            latch.countDown();
        }, err -> { while (latch.getCount() > 0) latch.countDown(); })) {
        latch.await(20, TimeUnit.SECONDS);
    }   // close() cancels the stream
}
```

### 2) Keep the latest price per symbol

Maintain a live snapshot map you can read from elsewhere.

```java
static Map<String, double[]> livePrices(MT4Account account, List<String> symbols) {
    var latest = new ConcurrentHashMap<String, double[]>();
    account.onSymbolTick(symbols, d -> {
        var t = d.getSymbolTick();
        latest.put(t.getSymbol(), new double[]{t.getBid(), t.getAsk()});
    }, null);   // keep the Subscription if you want to close it later
    return latest;
}
```

### 3) Alert on a price level

Close the stream as soon as a target is hit.

```java
static boolean waitForPrice(MT4Account account, String symbol, double target, boolean above, long timeoutMs)
        throws InterruptedException {
    var hit = new CountDownLatch(1);
    try (var s = account.onSymbolTick(List.of(symbol), d -> {
            double bid = d.getSymbolTick().getBid();
            if ((above && bid >= target) || (!above && bid <= target)) {
                System.out.printf(Locale.ROOT, "%s hit %.5f (bid=%.5f)%n", symbol, target, bid);
                hit.countDown();
            }
        }, null)) {
        return hit.await(timeoutMs, TimeUnit.MILLISECONDS);
    }
}
```

---

## ⚠️ Pitfalls

* **No close = leak.** If you never close the `Subscription`, the stream and its reconnect loop run forever.
* **Blocking on a quiet market.** Closed sessions deliver no ticks — use a timeout when awaiting one.
* **Per-tick work must be fast.** Heavy processing inside `onData` backs up the stream — offload to a queue/executor.
* **Distinguish symbols.** With multiple symbols, always branch on `tick.getSymbol()`.

---

## 🧪 Testing Suggestions

* **Market open.** Subscribing to a liquid symbol delivers ticks within a second; `ask >= bid`.
* **Clean stop.** After `close()` the callback stops firing promptly without leaking threads.
* **Timeout path.** On a closed market, an awaited latch times out rather than hanging forever.

---

## 📚 See also

* [Quote](../3.%20Symbols_Quotes/quote.md)
* [Trade Events Stream](on_trade.md)
* [Streams](../../All_Guides/STREAMS.md)

* **Back to:** [Streaming Methods — Overview](Streaming_Methods.Overview.md) · [MT4Account — Master Overview](../MT4Account.Master.Overview.md)
