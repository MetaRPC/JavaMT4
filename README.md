# JavaMT4 SDK

> Official MetaTrader 4 Java SDK for enterprise trading automation and market data streaming via gRPC.

[![Docs](https://img.shields.io/badge/docs-JavaMT4-blue.svg)](https://metarpc.github.io/JavaMT4/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

📄 **Full Documentation**: [https://metarpc.github.io/JavaMT4/](https://metarpc.github.io/JavaMT4/)

**Connect to MT4.** [Find the Java MT4 install command and docs](https://mrpc.pro/sdks/java?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_en&platform=mt4#mt4). [Preview the Java REST request in LiveCodes](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22mt4--java%22) without a key. To check a [connected MT4 demo terminal](https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&utm_source=github&utm_medium=referral&utm_campaign=mt4_first_read&utm_content=javamt4_en), run the copied example privately. Keep keys out of the browser editor. [Compare broker server latency](https://mrpc.pro/broker-ping?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_en) from Germany and Singapore.

[Check five sample quotes in Java](https://godbolt.org/clientstate/eyJzZXNzaW9ucyI6W3siaWQiOjEsImxhbmd1YWdlIjoiamF2YSIsInNvdXJjZSI6Ii8vIE1ldGFSUEMgfCBTeW50aGV0aWMgcXVvdGVzIGluIGludGVnZXIgcG9pbnRzLCB0aW1lcyBpbiBtcy4gTm8gYWNjb3VudCBuZWVkZWQuXG5jbGFzcyBNYWluIHtcbiAgICBzdGF0aWMgU3RyaW5nIGNoZWNrKGludCBiaWQsIGludCBhc2ssIGxvbmcgYWdlTXMpIHtcbiAgICAgICAgaWYgKGFnZU1zIDwgMCkgcmV0dXJuIFwiZnV0dXJlXCI7XG4gICAgICAgIGlmIChhZ2VNcyA+IDIwMDApIHJldHVybiBcInN0YWxlXCI7XG4gICAgICAgIGlmIChhc2sgPCBiaWQpIHJldHVybiBcImNyb3NzZWRcIjtcbiAgICAgICAgcmV0dXJuIFwic3ByZWFkPVwiICsgKGFzayAtIGJpZCk7XG4gICAgfVxuXG4gICAgcHVibGljIHN0YXRpYyB2b2lkIG1haW4oU3RyaW5nW10gYXJncykge1xuICAgICAgICBpbnRbXVtdIHRpY2tzID0ge1xuICAgICAgICAgICAgezEwODQyMCwxMDg0MzIsOTgwMH0sIHsxMDg0MjAsMTA4NDMyLDc5OTl9LFxuICAgICAgICAgICAgezEwODQzMiwxMDg0MjAsOTkwMH0sIHsxMDg0MjAsMTA4NDMyLDEwMDAxfSxcbiAgICAgICAgICAgIHsxMDg0MjAsMTA4NDIwLDgwMDB9XG4gICAgICAgIH07XG4gICAgICAgIGZvciAoaW50W10gcSA6IHRpY2tzKVxuICAgICAgICAgICAgU3lzdGVtLm91dC5wcmludGxuKGNoZWNrKHFbMF0sIHFbMV0sIDEwMDAwTCAtIHFbMl0pKTtcbiAgICB9XG59XG4iLCJleGVjdXRvcnMiOlt7ImNvbXBpbGVyIjp7ImlkIjoiamF2YTIxMDAiLCJsaWJzIjpbXSwib3B0aW9ucyI6IiJ9LCJzdGRpbiI6IiIsImFyZ3VtZW50cyI6IiJ9XX1dfQ==) in Compiler Explorer. Try changing the age of an MT4 quote. Use synthetic data only. [Local code and 16 language guides](https://github.com/MetaRPC/MetaRPC/tree/main/quote-check).

<details>
<summary>MT4 SDK setup in 16 languages</summary>

[English](https://mrpc.pro/sdks/java?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_en&platform=mt4#mt4) · [Русский](https://mrpc.pro/sdks/java?lang=ru&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_ru&platform=mt4#mt4) · [中文](https://mrpc.pro/sdks/java?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_zh&platform=mt4#mt4) · [日本語](https://mrpc.pro/sdks/java?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_ja&platform=mt4#mt4) · [한국어](https://mrpc.pro/sdks/java?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_ko&platform=mt4#mt4) · [Español](https://mrpc.pro/sdks/java?lang=es&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_es&platform=mt4#mt4) · [हिन्दी](https://mrpc.pro/sdks/java?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_hi&platform=mt4#mt4) · [Français](https://mrpc.pro/sdks/java?lang=fr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_fr&platform=mt4#mt4) · [العربية](https://mrpc.pro/sdks/java?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_ar&platform=mt4#mt4) · [Português](https://mrpc.pro/sdks/java?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_pt&platform=mt4#mt4) · [ไทย](https://mrpc.pro/sdks/java?lang=th&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_th&platform=mt4#mt4) · [বাংলা](https://mrpc.pro/sdks/java?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_bn&platform=mt4#mt4) · [اردو](https://mrpc.pro/sdks/java?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_ur&platform=mt4#mt4) · [Tiếng Việt](https://mrpc.pro/sdks/java?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_vi&platform=mt4#mt4) · [Türkçe](https://mrpc.pro/sdks/java?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_tr&platform=mt4#mt4) · [Bahasa Indonesia](https://mrpc.pro/sdks/java?lang=id&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=javamt4_id&platform=mt4#mt4)

</details>

---

## 📦 Installation

Gradle, from [JitPack](https://jitpack.io/#MetaRPC/JavaMT4) (built from this repository on request):

```groovy
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
dependencies {
    implementation 'com.github.MetaRPC:JavaMT4:fa9acfb453'   // a commit of this repository; main-SNAPSHOT = the latest
}
```

Maven: add the repository `https://jitpack.io` and the dependency `com.github.MetaRPC` / `JavaMT4` / `fa9acfb453`.
The jar brings gRPC and the generated `mt4_term_api` stubs along; Java 17+. It is not on Maven Central.

Or build it yourself: `git clone https://github.com/MetaRPC/JavaMT4.git && cd JavaMT4 && ./gradlew publishToMavenLocal` installs
`pro.mrpc:mt4:1.0.0` into your local Maven repository (`mavenLocal()`).

The jar holds the gRPC stubs generated from the current MT4 protos (`mt4_term_api`, synced into `package/` on every release).

---

## 🏃 How to Run the Example

[`examples/Quickstart.java`](src/main/java/examples/Quickstart.java) connects through `mt4.mrpc.pro:443` with `MT4Account`,
reads the account and EURUSD, buys 0.01 lot and closes it, streams three ticks and disconnects.

```bash
git clone https://github.com/MetaRPC/JavaMT4.git
cd JavaMT4
export MRPC_API_KEY="<YOUR_API_KEY>" MT4_LOGIN="<login>" MT4_PASSWORD="<password>" MT4_SERVER="TeleTrade-Demo"
./gradlew run                        # Windows: .\gradlew.bat run (set the variables with $env:NAME="..." first)
```

No MT4 account yet? `curl -H "APIKey: <YOUR_API_KEY>" "https://mt4.mrpc.pro/DemoAccount/Open?server=TeleTrade-Demo"`
opens a demo account and returns its login and password.

`MT4Client` in this package is a different client: it speaks the MT4 server protocol straight to a broker's MT4 server,
without MRPC.

---

## 🔑 API Key & Authentication

Connecting to MetaRPC production endpoints (`mt4.mrpc.pro:443`) requires an API key:

1. **Sign Up**: Create an account for free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=javamt4_en).
2. **Generate API Key**: In your MetaRPC Portal dashboard at [https://mrpc.pro/my](https://mrpc.pro/my), go to **API Keys** to generate and copy your personal API token.
3. **Configure Connection**: Pass your API key / token along with the server address (`mt4.mrpc.pro:443`) in your connection settings.

---


---

## 🆔 Automatic Account ID & Authentication

MetaRPC endpoints route calls using a terminal session identifier (`id`):
- When connecting via `Connect` / `ConnectEx`, the server automatically generates and returns a session GUID (`terminalInstanceGuid`).
- The SDK automatically captures this session ID and attaches both the `id` and `APIKey` headers on all subsequent calls (`AccountSummary`, `OrderSend`, streaming, etc.) — no manual `GetId` or `curl` calls required.
- Pass your API key to `new MT4Account(apiKey)` or set the `MRPC_API_KEY` environment variable.

## 🌐 Production Endpoints

| Environment | Host | Port | Protocol |
| :--- | :--- | :--- | :--- |
| **Production** | `mt4.mrpc.pro` | `443` | TLS / gRPC |
| **Direct API UI (Swagger)** | `https://mt4.mrpc.pro/apiui` | `443` | HTTPS |
| **Portal Dashboard** | `https://mrpc.pro/my` | `443` | HTTPS |
| **Registration / API Key** | `https://mrpc.pro/signup` | `443` | HTTPS |

---

## 📄 Documentation & Guides

Explore comprehensive documentation at [https://metarpc.github.io/JavaMT4/](https://metarpc.github.io/JavaMT4/):
- 🚀 **Quick Start & First Project**
- 🔑 **Authentication & API Keys**
- 📡 **Live Market Data & gRPC Streaming**
- 💼 **Account Management & Order Execution**
- 📊 **Return Codes & Error Handling Reference**
