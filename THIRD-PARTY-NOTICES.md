# Componentes de terceros

Lockbay Portable incluye o enlaza los siguientes componentes. Cada uno conserva su licencia.

## Bibliotecas y recursos incluidos

| Componente | Uso | Licencia |
|---|---|---|
| [Tauri](https://tauri.app) | Ventana y puente con la interfaz | MIT o Apache-2.0 |
| WebView2Loader.dll (Microsoft Edge WebView2 SDK) | Carga del motor de la interfaz | [Licencia del SDK de WebView2](https://www.nuget.org/packages/Microsoft.Web.WebView2/License) (redistribuible) |
| [IBM Plex Sans y Plex Mono](https://github.com/IBM/plex) | Tipografías | SIL Open Font License 1.1 |
| [Lucide](https://lucide.dev) | Iconos | ISC |
| [zxcvbn](https://crates.io/crates/zxcvbn) | Medición de la fuerza | MIT |
| Diccionario español y palabras para frases | Derivados de `commonWords.json` de [@zxcvbn-ts/language-es-es](https://github.com/zxcvbn-ts/zxcvbn) | MIT |
| Palabras inglesas para frases | [EFF Long Wordlist](https://www.eff.org/dice) (drop-down, felt-tip y t-shirt sin guion; yo-yo sustituido por yokel) | CC BY 3.0 US |

Aviso original de los datos de zxcvbn-ts, que debe conservarse:

```
This package includes data derived from OpenSubtitles via OPUS in commonWords.json
(https://opus.nlpl.eu/).

Source dataset: OpenSubtitles 2024
Provider: Helsinki-NLP / OPUS

License: ODC-BY (Open Data Commons Attribution License)

Original data is attributed to subtitle contributors and rights holders.
This package contains a processed derivative:
- tokenized text
- frequency aggregation
- normalization and filtering

Any redistribution of this package must retain this notice.
```

El filtrado de las palabras para frases usó el diccionario ortográfico de LibreOffice (`dictionary-es`) y `wordlist-english` (SCOWL, MIT) solo como filtro; no se incluyen.

## Crates de Rust (325)

Lista generada desde `Cargo.lock` para el ejecutable de Windows, agrupada por licencia. El texto de cada licencia está en la página del crate en [crates.io](https://crates.io).

<details><summary><strong>MIT OR Apache-2.0</strong> (163)</summary>

`aead 0.5.2`, `anyhow 1.0.105`, `arboard 3.7.0`, `argon2 0.5.3`, `base64 0.22.1`, `base64 0.23.1`, `bitflags 2.13.2`, `blake2 0.10.6`, `block-buffer 0.10.4`, `block-buffer 0.12.1`, `camino 1.2.6`, `cargo-platform 0.1.9`, `cfg-if 1.0.5`, `chacha20 0.10.2`, `chrono 0.4.45`, `cipher 0.4.4`, `cookie 0.18.3`, `cpufeatures 0.2.17`, `cpufeatures 0.3.1`, `crc32fast 1.5.5`, `crossbeam-channel 0.5.17`, `crossbeam-utils 0.8.23`, `crypto-common 0.1.7`, `crypto-common 0.2.2`, `deranged 0.5.9`, `derive_builder 0.20.2`, `derive_builder_core 0.20.2`, `derive_builder_macro 0.20.2`, `digest 0.10.7`, `digest 0.11.3`, `dirs 7.0.0`, `dirs-sys 0.5.0`, `displaydoc 0.2.7`, `dtoa 1.0.11`, `dyn-clone 1.0.20`, `either 1.19.0`, `erased-serde 0.4.11`, `fdeflate 0.3.7`, `flate2 1.1.11`, `form_urlencoded 1.2.3`, `futures-channel 0.3.34`, `futures-core 0.3.34`, `futures-io 0.3.34`, `futures-macro 0.3.34`, `futures-sink 0.3.34`, `futures-task 0.3.34`, `futures-util 0.3.34`, `getrandom 0.2.17`, `getrandom 0.3.4`, `getrandom 0.4.3`, `glob 0.3.4`, `hashbrown 0.12.3`, `hashbrown 0.17.2`, `heck 0.5.0`, `hex 0.4.3`, `hmac 0.12.1`, `html5ever 0.39.0`, `http 1.5.0`, `httparse 1.10.1`, `hybrid-array 0.4.15`, `idna 1.1.0`, `inout 0.1.4`, `ipnet 2.12.2`, `itertools 0.14.0`, `itoa 1.0.19`, `jsonptr 0.7.1`, `keyboard-types 0.8.3`, `lazy_static 1.5.1`, `libc 0.2.191`, `lock_api 0.4.14`, `log 0.4.35`, `markup5ever 0.39.0`, `mime 0.3.18`, `num-conv 0.2.2`, `num-traits 0.2.19`, `once_cell 1.21.4`, `opaque-debug 0.3.1`, `parking_lot 0.12.5`, `parking_lot_core 0.9.12`, `password-hash 0.5.0`, `percent-encoding 2.3.2`, `png 0.18.1`, `powerfmt 0.2.1`, `ppv-lite86 0.2.21`, `proc-macro2 1.0.107`, `quinn 0.11.12`, `quinn-proto 0.11.19`, `quinn-udp 0.5.16`, `quote 1.0.47`, `rand 0.10.4`, `rand 0.8.8`, `rand_chacha 0.3.1`, `rand_core 0.10.1`, `rand_core 0.6.4`, `rand_pcg 0.10.3`, `ref-cast 1.0.27`, `ref-cast-impl 1.0.27`, `regex 1.13.2`, `regex-automata 0.4.19`, `regex-syntax 0.8.12`, `reqwest 0.12.28`, `rustls-pki-types 1.16.0`, `scopeguard 1.2.0`, `semver 1.0.28`, `serde 1.0.229`, `serde-untagged 0.1.9`, `serde_core 1.0.229`, `serde_derive 1.0.229`, `serde_derive_internals 0.29.1`, `serde_json 1.0.154`, `serde_repr 0.1.21`, `serde_spanned 1.1.3`, `serde_with 3.25.0`, `serde_with_macros 3.25.0`, `serialize-to-javascript 0.1.2`, `serialize-to-javascript-impl 0.1.2`, `servo_arc 0.4.3`, `sha1 0.10.7`, `sha2 0.10.9`, `sha2 0.11.1`, `siphasher 1.0.4`, `smallvec 1.16.6`, `socket2 0.6.5`, `softbuffer 0.4.8`, `stable_deref_trait 1.2.1`, `string_cache 0.9.0`, `syn 2.0.119`, `syn 3.0.10`, `tendril 0.5.1`, `thiserror 2.0.21`, `thiserror-impl 2.0.21`, `time 0.3.55`, `time-core 0.1.9`, `time-macros 0.2.32`, `tokio-rustls 0.26.6`, `toml 1.2.2+spec-1.1.0`, `toml_datetime 1.1.3+spec-1.1.0`, `toml_parser 1.1.6+spec-1.1.0`, `toml_writer 1.2.0+spec-1.1.0`, `tray-icon 0.25.1`, `typeid 1.0.3`, `typenum 1.20.1`, `unicode-segmentation 1.13.3`, `universal-hash 0.5.1`, `url 2.5.9`, `web-time 1.1.0`, `web_atoms 0.2.6`, `windows 0.62.2`, `windows-collections 0.3.2`, `windows-core 0.62.2`, `windows-future 0.3.2`, `windows-implement 0.60.2`, `windows-interface 0.59.3`, `windows-link 0.2.1`, `windows-numerics 0.3.1`, `windows-result 0.4.1`, `windows-strings 0.5.1`, `windows-sys 0.59.0`, `windows-sys 0.61.2`, `windows-targets 0.52.6`, `windows-threading 0.2.1`, `windows-version 0.1.7`, `windows_x86_64_gnu 0.52.6`

</details>

<details><summary><strong>MIT</strong> (57)</summary>

`bytes 1.12.2`, `cargo_metadata 0.19.2`, `cfb 0.14.0`, `darling 0.20.11`, `darling 0.24.1`, `darling_core 0.20.11`, `darling_core 0.24.1`, `darling_macro 0.20.11`, `darling_macro 0.24.1`, `derive_more 2.1.1`, `derive_more-impl 2.1.1`, `dom_query 0.28.0`, `fancy-regex 0.18.0`, `generic-array 0.14.7`, `http-body 1.1.0`, `http-body-util 0.1.5`, `hyper 1.12.0`, `hyper-util 0.1.21`, `ico 0.6.0`, `infer 0.22.0`, `mio 1.2.5`, `new_debug_unreachable 1.0.6`, `phf 0.13.1`, `phf_generator 0.13.1`, `phf_macros 0.13.1`, `phf_shared 0.13.1`, `plist 1.10.4`, `precomputed-hash 0.1.1`, `quick-xml 0.42.0`, `rfd 0.17.2`, `schannel 0.1.30`, `schemars 0.8.22`, `schemars 0.9.0`, `schemars 1.2.3`, `schemars_derive 0.8.22`, `simd-adler32 0.3.10`, `slab 0.4.12`, `strsim 0.11.1`, `synstructure 0.14.0`, `tokio 1.54.1`, `tokio-macros 2.7.2`, `tower 0.5.3`, `tower-http 0.6.11`, `tower-layer 0.3.3`, `tower-service 0.3.3`, `tracing 0.1.44`, `tracing-attributes 0.1.31`, `tracing-core 0.1.36`, `try-lock 0.2.5`, `urlpattern 0.6.0`, `want 0.3.2`, `webview2-com 0.39.1`, `webview2-com-macros 0.8.1`, `webview2-com-sys 0.39.1`, `winnow 1.0.5`, `zmij 1.0.23`, `zxcvbn 3.1.1`

</details>

<details><summary><strong>Apache-2.0 OR MIT</strong> (33)</summary>

`atomic-waker 1.1.2`, `base64ct 1.8.3`, `bit-set 0.8.0`, `bit-vec 0.8.0`, `chacha20 0.9.1`, `chacha20poly1305 0.10.1`, `const-oid 0.10.3`, `ctor 1.0.14`, `equivalent 1.0.3`, `fastrand 2.5.0`, `idna_adapter 1.2.2`, `indexmap 1.9.3`, `indexmap 2.14.2`, `muda 0.20.0`, `pin-project-lite 0.2.18`, `poly1305 0.8.0`, `rustc-hash 2.1.3`, `tauri 2.12.7`, `tauri-codegen 2.7.6`, `tauri-macros 2.7.6`, `tauri-plugin-dialog 2.8.4`, `tauri-plugin-fs 2.7.1`, `tauri-plugin-single-instance 2.5.5`, `tauri-runtime 2.12.4`, `tauri-runtime-wry 2.12.5`, `tauri-utils 2.10.4`, `utf8_iter 1.1.0`, `utf_types 1.0.0`, `uuid 1.29.3`, `window-vibrancy 0.8.1`, `wry 0.57.3`, `zeroize 1.9.2`, `zeroize_derive 1.5.0`

</details>

<details><summary><strong>Unicode-3.0</strong> (18)</summary>

`icu_collections 2.4.0`, `icu_locale_core 2.4.0`, `icu_normalizer 2.4.0`, `icu_normalizer_data 2.4.0`, `icu_properties 2.4.0`, `icu_properties_data 2.4.0`, `icu_provider 2.4.0`, `litemap 0.8.3`, `potential_utf 0.1.6`, `tinystr 0.8.5`, `writeable 0.6.4`, `yoke 0.8.4`, `yoke-derive 0.8.4`, `zerofrom 0.1.8`, `zerofrom-derive 0.1.8`, `zerotrie 0.2.5`, `zerovec 0.11.9`, `zerovec-derive 0.11.7`

</details>

<details><summary><strong>Unlicense OR MIT</strong> (12)</summary>

`aho-corasick 1.1.5`, `byteorder 1.5.0`, `jiff 0.2.46`, `jiff 1.0.2`, `jiff-core 0.1.8`, `jiff-core 1.0.1`, `jiff-tzdb 0.1.10`, `jiff-tzdb 1.0.0`, `jiff-tzdb-platform 0.1.3`, `jiff-tzdb-platform 1.0.0`, `memchr 2.8.3`, `winapi-util 0.1.11`

</details>

<details><summary><strong>MPL-2.0</strong> (5)</summary>

`cssparser 0.37.0`, `cssparser-macros 0.7.1`, `dtoa-short 0.3.5`, `option-ext 0.2.0`, `selectors 0.38.0`

</details>

<details><summary><strong>Unlicense/MIT</strong> (4)</summary>

`csv 1.4.0`, `csv-core 0.1.13`, `same-file 1.0.6`, `walkdir 2.5.1`

</details>

<details><summary><strong>MIT/Apache-2.0</strong> (4)</summary>

`bs58 0.5.1`, `ident_case 1.0.1`, `json-patch 4.2.0`, `serde_urlencoded 0.7.1`

</details>

<details><summary><strong>Apache-2.0 OR ISC OR MIT</strong> (3)</summary>

`hyper-rustls 0.27.10`, `rustls 0.23.46`, `rustls-native-certs 0.8.5`

</details>

<details><summary><strong>BSD-3-Clause</strong> (3)</summary>

`alloc-no-stdlib 3.0.0`, `alloc-stdlib 0.3.0`, `subtle 2.6.1`

</details>

<details><summary><strong>Zlib</strong> (2)</summary>

`foldhash 0.2.0`, `zlib-rs 0.6.8`

</details>

<details><summary><strong>Apache-2.0</strong> (2)</summary>

`sync_wrapper 1.0.2`, `tao 0.37.3`

</details>

<details><summary><strong>BSL-1.0</strong> (2)</summary>

`clipboard-win 5.4.3`, `error-code 3.4.0`

</details>

<details><summary><strong>ISC</strong> (2)</summary>

`rustls-webpki 0.103.17`, `untrusted 0.9.0`

</details>

<details><summary><strong>MIT OR Apache-2.0 OR Zlib</strong> (2)</summary>

`lru-slab 0.1.3`, `raw-window-handle 0.6.2`

</details>

<details><summary><strong>MIT OR Zlib OR Apache-2.0</strong> (2)</summary>

`miniz_oxide 0.8.9`, `miniz_oxide 0.9.1`

</details>

<details><summary><strong>CC0-1.0 OR MIT-0 OR Apache-2.0</strong> (1)</summary>

`dunce 1.0.5`

</details>

<details><summary><strong>BSD-3-Clause/MIT</strong> (1)</summary>

`brotli-decompressor 6.3.2`

</details>

<details><summary><strong>Zlib OR Apache-2.0 OR MIT</strong> (1)</summary>

`tinyvec 1.13.3`

</details>

<details><summary><strong>0BSD OR MIT OR Apache-2.0</strong> (1)</summary>

`adler2 2.0.1`

</details>

<details><summary><strong>BSD-2-Clause OR Apache-2.0 OR MIT</strong> (1)</summary>

`zerocopy 0.8.64`

</details>

<details><summary><strong>Apache-2.0 OR BSL-1.0</strong> (1)</summary>

`ryu 1.0.23`

</details>

<details><summary><strong>Apache-2.0 AND MIT</strong> (1)</summary>

`dpi 0.1.2`

</details>

<details><summary><strong>Apache-2.0 / MIT</strong> (1)</summary>

`fnv 1.0.7`

</details>

<details><summary><strong>Apache-2.0 AND ISC</strong> (1)</summary>

`ring 0.17.14`

</details>

<details><summary><strong>BSD-3-Clause AND MIT</strong> (1)</summary>

`brotli 9.1.3`

</details>

<details><summary><strong>(MIT OR Apache-2.0) AND Unicode-3.0</strong> (1)</summary>

`unicode-ident 1.0.27`

</details>
