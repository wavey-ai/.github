<a href="https://wavey.ai"><img src="banner.svg" width="100%" alt="wavey: patterns at the interface of ai and analogue"></a>

Pure-Rust audio, video, image, GIS, speech and media-transport engines, with WASM builds for the browser.

[wavey.ai](https://wavey.ai) · [yl.vin](https://yl.vin) · [Hush](https://wavey.ai/code/hush/) · [EnCodec in the browser](https://wavey.ai/code/encodec-rs/browser-smoke/) · [Folio](https://folio.wavey.ai) · [Needletail](https://needletail.wavey.ai)

### Audio, video, image and codecs

| Repository | Description | Fact |
| --- | --- | --- |
| [**soundkit**](https://github.com/wavey-ai/soundkit) | Pure-Rust media toolkit: audio/video codecs, fMP4, AVIF/HEIF/RAW, photographic develop, linear-light image ops, OKLab palettes and print FX, native and WASM. | The MP3 decoder uses 2.17% less time per sample than minimp3 C over 60 files. Zero-copy Fast-Start MP4/MOV remux and CMAF fMP4 HLS included. |
| [**quadra-rs**](https://github.com/wavey-ai/quadra-rs) | Pure-Rust NETINT Quadra VPU userspace NVMe driver and hardware video decode, scale and encode SDK. | Zero C/C++ and zero `libxcoder`. |
| [**encodec-rs**](https://github.com/wavey-ai/encodec-rs) | EnCodec neural audio codec on WebGPU, WASM SIMD and Apple MLX. | Encodes 48 kHz stereo at 3, 6, 12 or 24 kbps. |
| [**mel-spec**](https://github.com/wavey-ai/mel-spec) | Whisper-compatible mel spectrograms, Kaldi filterbanks and a voice activity detector in Rust. | Whisper log-mel of 11 s of audio takes 1.97 ms on one M1 core. 1,682,115 downloads on crates.io. |
| [**stemsplits**](https://github.com/wavey-ai/stemsplits) | Four-stem HTDemucs music separation in Rust, with a WASM build. | One thread separates a 7.8 s segment in 12.6 s on Apple Silicon. ONNX Runtime on one thread takes 20.4 s. |
| [**mastering-engine**](https://github.com/wavey-ai/mastering-engine) | Model-free Rust mastering engine with explicit intent, deterministic DSP and measured preservation constraints. | Measures the mix, proposes a bounded change, renders it, then keeps or rejects the change. |
| [**mossnano-rs**](https://github.com/wavey-ai/mossnano-rs) | Rust and WASM tools for MOSS-Audio-Tokenizer-Nano token files. | One token frame is 3,840 samples, 80 ms at 48 kHz. |

### Records, studio and release infrastructure

| Repository | Description | Fact |
| --- | --- | --- |
| [**bitneedle**](https://github.com/wavey-ai/bitneedle) | Picture records: 576 × 576 PNG images that carry recoverable audio. | The programme band holds 20 bits of audio payload in each pixel. |
| [**bitneedle-app**](https://github.com/wavey-ai/bitneedle-app) | Native iOS and browser application for cutting, inspecting and playing BITNEEDLE releases. | Shares one Rust core across iOS C ABI and browser WASM. |
| [**record-player**](https://github.com/wavey-ai/record-player) | Rust audio engine for a record deck: platter, motor, slipmat, hand contact and scratching. | 156.6× realtime at 48 kHz, 0.6% of the audio callback budget. |
| [**beatmaker**](https://github.com/wavey-ai/beatmaker) | Shared Beatmaker record-sampling and composition engine in Rust. | Drives both native and browser sampling from one engine. |
| [**baby**](https://github.com/wavey-ai/baby) | Saved Timelines buffered loop player, Audio + Image + CinemaScope FX remastering studio and master exporter. | Runs SoundKit and mastering passes directly in the browser. |
| [**daw-nexus**](https://github.com/wavey-ai/daw-nexus) | Localhost services for syncing AudioUnit outputs. | Pairs with [**au-tx**](https://github.com/wavey-ai/au-tx) for low-latency AudioUnit Tx/Rx. |
| [**gs1uk**](https://github.com/wavey-ai/gs1uk) | GTIN allocation and My Numberbank automation for GS1 UK releases. | Issues deterministic EAN/GTIN identifiers for physical and digital pressings. |
| [**inscribe**](https://github.com/wavey-ai/inscribe) | Create Bitcoin ordinal inscriptions with a local key and public Esplora and ord endpoints. | Pure Rust signing and transaction construction. |

### Live media transport (Needletail)

| Repository | Description | Fact |
| --- | --- | --- |
| [**needletail**](https://github.com/wavey-ai/needletail) | Live media distribution mesh: a RaptorQ relay graph, regional edges and LL-HLS playback. | Ten nodes on GCP and Azure carried eight stereo tracks from London for 600 s. |
| [**needletail-cloud**](https://github.com/wavey-ai/needletail-cloud) | Wavey Cloud / Needletail on-demand orchestration API, dashboard, CLI, SDKs and `wavey-agent`. | Provisions and orchestrates regional edge topologies on demand. |
| [**wavey-theatre**](https://github.com/wavey-ai/wavey-theatre) | Ultra-low-latency player supporting WebTransport (QUIC UDP), unreliable WebRTC DataChannel UDP and Needletail LL-HLS. | Decodes 1 ms Opus Custom, lossless FLAC and PCM in the browser. |
| [**wavey-sdk**](https://github.com/wavey-ai/wavey-sdk) | Official public SDKs for Wavey and Needletail. | Targets Rust (native + browser WASM), Go, Node.js and Browser JavaScript. |
| [**web-services**](https://github.com/wavey-ai/web-services) | Rust server and proxy primitives for HTTP/1.1, HTTP/2, HTTP/3, WebSocket, WebTransport, SRT and RIST. | Four vCPUs served 269,074,634 HTTP/3 requests in one hour with 0 errors. |
| [**playlists**](https://github.com/wavey-ai/playlists) | Fixed-capacity caches and manifest rendering for LL-HLS playlists and media parts. | Eight workers on an M1 publish 109,083 complete playlist updates per second. |
| [**raptor-fec**](https://github.com/wavey-ai/raptor-fec) | RaptorQ forward error correction for low-latency datagram transports. | The same datagrams travel over WebTransport and WebRTC data channels. |
| [**rist-rs**](https://github.com/wavey-ai/rist-rs) | RIST protocol engine in Rust, with librist bindings and C interop tests. | Main-profile plaintext and SRP roles interoperate with librist 0.2.20 in both directions. |
| [**av-mesh**](https://github.com/wavey-ai/av-mesh) | Cache mesh that replicates LL-HLS slots between regions over RaptorQ. | A recorded two-region run delivered 2,304,000 of 2,304,000 parts. |
| [**av-contrib**](https://github.com/wavey-ai/av-contrib) | Accepts contributor byte streams and terminates OBS-style RIST/SRT MPEG-TS and RTMP inputs into `av-mesh`. | Bridges standard broadcast encoders directly into RaptorQ mesh relays. |
| [**relay-session**](https://github.com/wavey-ai/relay-session) | RaptorQ relay sessions across a primary and a secondary parent. | Recovers an object across parents after five lost primary symbols. |
| [**media-object**](https://github.com/wavey-ai/media-object) | Canonical media-object key and binary envelope for relays. | Key: tenant / stream / track / epoch / group / object / version / SHA-256. |
| [**frame-header**](https://github.com/wavey-ai/frame-header) | Bit-packed headers for audio packets, in Rust and Objective-C. | A v1 header is 4 bytes. A v2 header is 8 bytes. |
| [**shared-rb-js**](https://github.com/wavey-ai/shared-rb-js) | Multi-producer, multi-consumer ring buffer of typed-array frames on a SharedArrayBuffer. | 3,958,511 writes per second in the README benchmark. |

### Data, geospatial, speech and vision

| Repository | Description | Fact |
| --- | --- | --- |
| [**gis**](https://github.com/wavey-ai/gis) | Pure-Rust GIS suite: GeoJSON/WKT, 64-bit `i_overlay` boolean ops, `make_valid`, STR R-tree, Krüger UTM/Albers/WebMercator projections, MVT v2.1 + PMTiles v3, headless PNG/SVG render, KML/KMZ and WASM. | Zero C/C++ dependencies (`GDAL`, `GEOS`, `PROJ`, `Cairo` and `protoc` not required); compiles to `wasm32-unknown-unknown`. |
| [**folio**](https://github.com/wavey-ai/folio) | Data lake for large document ETL: JSON, XML and CSV to SQL reports in the browser. | On a 20-million-row table in PostgreSQL 18, a top-100 sort on any field takes 14 ms in `json2Leaf` rows. |
| [**asr-api**](https://github.com/wavey-ai/asr-api) | Speech recognition service with a Deepgram-compatible `/v1/listen` API. | One RTX 4000 Ada processed 42.4 hours of cached 16 kHz audio at 78.37× realtime. |
| [**hush**](https://github.com/wavey-ai/hush) | Mel spectrogram, voice detection and Whisper transcription in the browser. | The audio stays in the browser. |
| [**cutout**](https://github.com/wavey-ai/cutout) | Background removal with BiRefNet_lite in Rust and WASM. | A 1024 × 1024 mask takes 6.6 s on eight M1 threads. PyTorch on the CPU takes 11.5 s. |
| [**llm-worker**](https://github.com/wavey-ai/llm-worker) | Local LLM inference worker with an OpenAI-compatible `/v1/chat/completions` endpoint. | Qwen3.5-0.8B on an M1 Air: 124.6 tokens per second across 32 slots. |
| [**llm-style-guide**](https://github.com/wavey-ai/llm-style-guide) | LPS-100: single-document plain prose specification for language models, modeled on ASD-STE100. | Self-contained style standard used across Wavey docs and prompts. |

### Storage, servers, identity and ops

| Repository | Description | Fact |
| --- | --- | --- |
| [**store-stream**](https://github.com/wavey-ai/store-stream) | Chunked object uploads with byte-range reads before the upload finishes. | Runs on S3, Google Cloud Storage or a local object store. |
| [**object-api**](https://github.com/wavey-ai/object-api) | S3 / MinIO object upload and management API in Rust. | Paired with [**object-store**](https://github.com/wavey-ai/object-store) and [**hyper-upload**](https://github.com/wavey-ai/hyper-upload). |
| [**zeroth**](https://github.com/wavey-ai/zeroth) | OIDC identity provider and social login broker for Cloudflare Workers and D1. | Passkeys, PKCE and ES256 tokens with key rotation, inside the 10 ms Workers Free CPU limit. |
| [**http-pack**](https://github.com/wavey-ai/http-pack) | Binary framing for HTTP/1.1, HTTP/2 and HTTP/3 messages (HPK1 format). | The receiver rebuilds HTTP/1.1 and streams the body with chunked encoding. |
| [**tls-certs**](https://github.com/wavey-ai/tls-certs) | SSL/TLS certificate management for all Wavey domains. | Paired with [**tls-helpers**](https://github.com/wavey-ai/tls-helpers) for Rust services. |
| [**aws-mocks**](https://github.com/wavey-ai/aws-mocks) | Loopback-only AWS service mocks (Cognito, SQS, Transcribe, DynamoDB) for local stacks and tests. | Paired with [**s3-memory**](https://github.com/wavey-ai/s3-memory) for zero-cloud integration testing. |
| [**lastcommit**](https://github.com/wavey-ai/lastcommit) | Cloudflare Worker that makes chosen private repositories public after a set time with no maintainer commits. | Dry run is the default. Repositories change only when `LASTCOMMIT_ARMED` is true. |

### More core crates and services

[flac](https://github.com/wavey-ai/flac) · [boxer](https://github.com/wavey-ai/boxer) · [access-unit](https://github.com/wavey-ai/access-unit) · [web-audio-mixer](https://github.com/wavey-ai/web-audio-mixer) · [au-tx](https://github.com/wavey-ai/au-tx) · [rtmp-ingress](https://github.com/wavey-ai/rtmp-ingress) · [srt-mesh](https://github.com/wavey-ai/srt-mesh) · [av-ingest](https://github.com/wavey-ai/av-ingest) · [av-api](https://github.com/wavey-ai/av-api) · [av-llhls](https://github.com/wavey-ai/av-llhls) · [whip-whep](https://github.com/wavey-ai/whip-whep) · [wrtc](https://github.com/wavey-ai/wrtc) · [transport-bench](https://github.com/wavey-ai/transport-bench) · [tcp-changes](https://github.com/wavey-ai/tcp-changes) · [st2110-caption-gateway](https://github.com/wavey-ai/st2110-caption-gateway) · [media-api](https://github.com/wavey-ai/media-api) · [gen-id](https://github.com/wavey-ai/gen-id) · [gatekeeper](https://github.com/wavey-ai/gatekeeper) · [discovery](https://github.com/wavey-ai/discovery) · [gpu-workers](https://github.com/wavey-ai/gpu-workers) · [asr-onnx](https://github.com/wavey-ai/asr-onnx) · [asr-torch](https://github.com/wavey-ai/asr-torch) · [asr-load](https://github.com/wavey-ai/asr-load) · [zeroth-wavey-io](https://github.com/wavey-ai/zeroth-wavey-io) · [shared-infra](https://github.com/wavey-ai/shared-infra) · [linode](https://github.com/wavey-ai/linode) · [kubeadm-cluster](https://github.com/wavey-ai/kubeadm-cluster) · [lke-cluster-config](https://github.com/wavey-ai/lke-cluster-config) · [pagekit](https://github.com/wavey-ai/pagekit) · [wavey-platform](https://github.com/wavey-ai/wavey-platform)
