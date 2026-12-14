<a href="https://wavey.ai"><img src="banner.svg" width="100%" alt="wavey: patterns at the interface of ai and analogue"></a>

Pure-Rust audio, video, image, GIS, speech and media-transport engines, with WASM builds for the browser.

### Audio, video, image and codecs

| Repository | Description | Fact |
| --- | --- | --- |
| [**soundkit**](https://github.com/wavey-ai/soundkit) | Pure-Rust media toolkit: audio/video codecs, fMP4, AVIF/HEIF/RAW, photographic develop, linear-light image ops, OKLab palettes and print FX, native and WASM. | The MP3 decoder uses 2.17% less time per sample than minimp3 C over 60 files. Zero-copy Fast-Start MP4/MOV remux and CMAF fMP4 HLS included. |
| [**quadra-rs**](https://github.com/wavey-ai/quadra-rs) | Pure-Rust NETINT Quadra VPU userspace NVMe driver and hardware video decode, scale and encode SDK. | Zero C/C++ and zero `libxcoder`. |
| [**encodec-rs**](https://github.com/wavey-ai/encodec-rs) | EnCodec neural audio codec on WebGPU, WASM SIMD and Apple MLX. | Encodes 48 kHz stereo at 3, 6, 12 or 24 kbps. |
| [**mel-spec**](https://github.com/wavey-ai/mel-spec) | Whisper-compatible mel spectrograms, Kaldi filterbanks and a voice activity detector in Rust. | Whisper log-mel of 11 s of audio takes 1.97 ms on one M1 core. 1,682,115 downloads on crates.io. |
| [**stemsplits**](https://github.com/wavey-ai/stemsplits) | Four-stem HTDemucs music separation in Rust, with a WASM build. | One thread separates a 7.8 s segment in 12.6 s on Apple Silicon. ONNX Runtime on one thread takes 20.4 s. |
| [**mossnano-rs**](https://github.com/wavey-ai/mossnano-rs) | Rust and WASM tools for MOSS-Audio-Tokenizer-Nano token files. | One token frame is 3,840 samples, 80 ms at 48 kHz. |
| [**flac**](https://github.com/wavey-ai/flac) | Fast, pure-Rust FLAC encoding and decoding. | Zero C `libFLAC` dependency. |
| [**boxer**](https://github.com/wavey-ai/boxer) | Fragmented MP4 (fMP4) boxing for low-latency streaming. | Pure-Rust ISOBMFF/CMAF segment writer. |
| [**access-unit**](https://github.com/wavey-ai/access-unit) | Minimal structs and helpers for working with audio and video byte streams. | Shared framing primitive across Wavey codecs and transports. |
| [**au-tx**](https://github.com/wavey-ai/au-tx) | Rust library for Audio Unit Tx/Rx. | Bridges macOS AudioUnit streams directly into Rust pipelines. |

### Records and audio engines

| Repository | Description | Fact |
| --- | --- | --- |
| [**bitneedle**](https://github.com/wavey-ai/bitneedle) | Picture records: 576 × 576 PNG images that carry recoverable audio. | The programme band holds 20 bits of audio payload in each pixel. |
| [**record-player**](https://github.com/wavey-ai/record-player) | Rust audio engine for a record deck: platter, motor, slipmat, hand contact and scratching. | 156.6× realtime at 48 kHz, 0.6% of the audio callback budget. |
| [**beatmaker**](https://github.com/wavey-ai/beatmaker) | Shared Beatmaker record-sampling and composition engine in Rust. | Drives both native and browser sampling from one engine. |
| [**inscribe**](https://github.com/wavey-ai/inscribe) | Create Bitcoin ordinal inscriptions with a local key and public Esplora and ord endpoints. | Pure Rust signing and transaction construction. |

### Live media transport (Needletail)

| Repository | Description | Fact |
| --- | --- | --- |
| [**needletail**](https://github.com/wavey-ai/needletail) | Live media distribution mesh: a RaptorQ relay graph, regional edges and LL-HLS playback. | Ten nodes on GCP and Azure carried eight stereo tracks from London for 600 s. |
| [**wavey-theatre**](https://github.com/wavey-ai/wavey-theatre) | Ultra-low-latency player supporting WebTransport (QUIC UDP), unreliable WebRTC DataChannel UDP and Needletail LL-HLS. | Decodes 1 ms Opus Custom, lossless FLAC and PCM in the browser. |
| [**wavey-sdk**](https://github.com/wavey-ai/wavey-sdk) | Official public SDKs for Wavey and Needletail. | Targets Rust (native + browser WASM), Go, Node.js and Browser JavaScript. |
| [**web-services**](https://github.com/wavey-ai/web-services) | Rust server and proxy primitives for HTTP/1.1, HTTP/2, HTTP/3, WebSocket, WebTransport, SRT and RIST. | Four vCPUs served 269,074,634 HTTP/3 requests in one hour with 0 errors. |
| [**playlists**](https://github.com/wavey-ai/playlists) | Fixed-capacity caches and manifest rendering for LL-HLS playlists and media parts. | Eight workers on an M1 publish 109,083 complete playlist updates per second. |
| [**raptor-fec**](https://github.com/wavey-ai/raptor-fec) | RaptorQ forward error correction for low-latency datagram transports. | The same datagrams travel over WebTransport and WebRTC data channels. |
| [**rist-rs**](https://github.com/wavey-ai/rist-rs) | RIST protocol engine in Rust, with librist bindings and C interop tests. | Main-profile plaintext and SRP roles interoperate with librist 0.2.20 in both directions. |
| [**srt-mesh**](https://github.com/wavey-ai/srt-mesh) | SRT protocol mesh network for distributing live streams to geographic edge and VLAN nodes. | Pure-Rust SRT edge distribution. |
| [**av-mesh**](https://github.com/wavey-ai/av-mesh) | Cache mesh that replicates LL-HLS slots between regions over RaptorQ. | A recorded two-region run delivered 2,304,000 of 2,304,000 parts. |
| [**av-contrib**](https://github.com/wavey-ai/av-contrib) | Accepts contributor byte streams and terminates OBS-style RIST/SRT MPEG-TS and RTMP inputs into `av-mesh`. | Bridges standard broadcast encoders directly into RaptorQ mesh relays. |
| [**av-ingest**](https://github.com/wavey-ai/av-ingest) | Live audio/video ingest service for Wavey pipelines. | Terminates contributor streams into canonical media objects. |
| [**av-api**](https://github.com/wavey-ai/av-api) | Shared audio ingest and orchestration helpers for Wavey API services. | Common Rust service layer across ingest and relay workers. |
| [**av-llhls**](https://github.com/wavey-ai/av-llhls) | TypeScript LL-HLS client for SoundKit frames with Opus WASM decode. | Reads `/api/mesh` from seed nodes, scores the edges and tails the best one. |
| [**rtmp-ingress**](https://github.com/wavey-ai/rtmp-ingress) | Rust RTMP ingest server for live contribution streams. | Feeds RTMP publishers into the Needletail/AV pipeline. |
| [**whip-whep**](https://github.com/wavey-ai/whip-whep) | Rust WHIP/WHEP WebRTC ingest and egress signaling server. | Paired with [**wrtc**](https://github.com/wavey-ai/wrtc) for browser WebRTC media transport. |
| [**st2110-caption-gateway**](https://github.com/wavey-ai/st2110-caption-gateway) | Rust SMPTE ST 2110 caption gateway for broadcast workflows. | Bridges broadcast caption streams in pure Rust. |
| [**relay-session**](https://github.com/wavey-ai/relay-session) | RaptorQ relay sessions across a primary and a secondary parent. | Recovers an object across parents after five lost primary symbols. |
| [**media-object**](https://github.com/wavey-ai/media-object) | Canonical media-object key and binary envelope for relays. | Key: tenant / stream / track / epoch / group / object / version / SHA-256. |
| [**frame-header**](https://github.com/wavey-ai/frame-header) | Bit-packed headers for audio packets, in Rust and Objective-C. | A v1 header is 4 bytes. A v2 header is 8 bytes. |
| [**tcp-changes**](https://github.com/wavey-ai/tcp-changes) | TCP-based ordered changes feed in Rust. | Low-latency state replication between mesh and control nodes. |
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

### Storage, servers and infrastructure

| Repository | Description | Fact |
| --- | --- | --- |
| [**store-stream**](https://github.com/wavey-ai/store-stream) | Chunked object uploads with byte-range reads before the upload finishes. | Runs on S3, Google Cloud Storage or a local object store. |
| [**object-api**](https://github.com/wavey-ai/object-api) | S3 / MinIO object upload and management API in Rust. | Paired with [**object-store**](https://github.com/wavey-ai/object-store) and [**hyper-upload**](https://github.com/wavey-ai/hyper-upload). |
| [**media-api**](https://github.com/wavey-ai/media-api) | Rust API service for managing media assets and playback endpoints. | Core media-plane control surface. |
| [**zeroth**](https://github.com/wavey-ai/zeroth) | OIDC identity provider and social login broker for Cloudflare Workers and D1. | Passkeys, PKCE and ES256 tokens with key rotation, inside the 10 ms Workers Free CPU limit. |
| [**http-pack**](https://github.com/wavey-ai/http-pack) | Binary framing for HTTP/1.1, HTTP/2 and HTTP/3 messages (HPK1 format). | The receiver rebuilds HTTP/1.1 and streams the body with chunked encoding. |
| [**tls-helpers**](https://github.com/wavey-ai/tls-helpers) | Pure-Rust TLS certificate and rustls configuration helpers. | Shared across Wavey HTTP/3, WebTransport and relay services. |
| [**gen-id**](https://github.com/wavey-ai/gen-id) | Shardable snowflake ID generator in Rust. | Monotonic, distributed 64-bit identifiers. |
| [**gatekeeper**](https://github.com/wavey-ai/gatekeeper) | Rust edge access and authorization gatekeeper service. | Protects media ingest and control endpoints. |
| [**discovery**](https://github.com/wavey-ai/discovery) | Service and mesh node discovery in Rust. | Tracks healthy regional edges and relay parents. |
| [**gpu-workers**](https://github.com/wavey-ai/gpu-workers) | Rust GPU worker orchestration for ASR, stems and inference jobs. | Dispatches work across on-demand GPU pools. |
| [**linode**](https://github.com/wavey-ai/linode) | Rust client and API abstractions for Akamai / Linode infrastructure. | Provisions edge nodes and VLAN topologies programmatically. |
| [**pagekit**](https://github.com/wavey-ai/pagekit) | Static JSON pages with local admin editing and mobile media latch scrolling. | Lightweight static publishing runtime. |
| [**aws-mocks**](https://github.com/wavey-ai/aws-mocks) | Loopback-only AWS service mocks (Cognito, SQS, Transcribe, DynamoDB) for local stacks and tests. | Paired with [**s3-memory**](https://github.com/wavey-ai/s3-memory) for zero-cloud integration testing. |
