# Requirements

## 1. Proxy & Session Management

### 1.1 Proxy Core

**1.1.1** `CORE`

[EN] The system shall act as a transparent proxy between the MCP client and MCP servers without requiring any modification on either side.

[TR] Sistem, MCP client ile MCP server'lar arasında her iki tarafta değişiklik gerektirmeden transparan bir proxy olarak çalışacaktır.


**1.1.2** `CORE`

[EN] The proxy shall support stdio transport by spawning backend server processes and relaying messages via stdin/stdout.

[TR] Proxy, backend server process'lerini başlatıp stdin/stdout üzerinden mesaj ileterek stdio transport'u destekleyecektir.


**1.1.3** `CORE`

[EN] The proxy shall support SSE/HTTP transport by functioning as a reverse proxy that forwards HTTP requests to backend servers.

[TR] Proxy, HTTP isteklerini backend server'lara ileten bir reverse proxy olarak SSE/HTTP transport'u destekleyecektir.


**1.1.4** `CORE`

[EN] The proxy shall manage multiple backend MCP servers simultaneously through a single entry point.

[TR] Proxy, tek bir giriş noktası üzerinden birden fazla backend MCP server'ı aynı anda yönetecektir.


**1.1.5** `CORE`

[EN] On startup, the proxy shall query each backend's `tools/list` endpoint and build a routing table mapping tool names to their backend servers.

[TR] Başlangıçta proxy, her backend'in `tools/list` endpoint'ini sorgulayıp tool adlarını backend server'larına eşleyen bir routing table oluşturacaktır.


**1.1.6** `CORE`

[EN] The proxy shall forward each tool call to the correct backend server based on the routing table.

[TR] Proxy, her tool call'u routing table'a göre doğru backend server'a yönlendirecektir.


**1.1.7** `CORE`

[EN] If a backend server is unreachable or crashes, the proxy shall return an MCP-compliant error to the client without crashing itself.

[TR] Backend server'a ulaşılamazsa veya çökerse, proxy kendisi çökmeden client'a MCP uyumlu bir hata dönecektir.


### 1.2 Session Management

**1.2.1** `CORE`

[EN] The proxy shall create a new session upon receiving an `initialize` message from the client.

[TR] Proxy, client'tan `initialize` mesajı aldığında yeni bir session oluşturacaktır.


**1.2.2** `CORE`

[EN] A session shall persist until the connection is closed. All tool calls and responses within the same connection shall belong to the same session.

[TR] Session, bağlantı kapanana kadar devam edecektir. Aynı bağlantıdaki tüm tool call ve response'lar aynı session'a ait olacaktır.


**1.2.3** `CORE`

[EN] Each session shall maintain an in-memory event trace storing all tool calls and responses in chronological order.

[TR] Her session, tüm tool call ve response'ları kronolojik sırayla tutan bir in-memory event trace barındıracaktır.


**1.2.4** `CORE`

[EN] Each event in the trace shall include:
- a) Timestamp
- b) Direction (request or response)
- c) Tool name
- d) Parameters (for requests) or response content (for responses)
- e) Flags raised by the analysis pipeline
- f) Proxy decision (pass, block, or alert)

[TR] Trace'deki her event şunları içerecektir:
- a) Zaman damgası
- b) Yön (request veya response)
- c) Tool adı
- d) Parametreler (request'ler için) veya response içeriği (response'lar için)
- e) Analiz pipeline'ından gelen flag'ler
- f) Proxy kararı (pass, block veya alert)


**1.2.5** `CORE`

[EN] Each session shall maintain a state machine with two states: NORMAL and ALERT.

[TR] Her session, NORMAL ve ALERT olmak üzere iki durumlu bir state machine tutacaktır.


**1.2.6** `CORE`

[EN] The session shall transition from NORMAL to ALERT when a prompt injection pattern is detected in a tool response.

[TR] Tool response'unda prompt injection pattern'i tespit edildiğinde session NORMAL'den ALERT'e geçecektir.


**1.2.7** `CORE`

[EN] The session shall return from ALERT to NORMAL after a configurable timeout period (default: 30 minutes).

[TR] Session, yapılandırılabilir bir timeout süresinden sonra (varsayılan: 30 dakika) ALERT'ten NORMAL'e dönecektir.


**1.2.8** `CORE`

[EN] In ALERT state, severity levels shall be escalated by one tier (e.g., ALERT actions become BLOCK).

[TR] ALERT durumunda severity seviyeleri bir kademe yükseltilecektir (örn. ALERT aksiyonları BLOCK'a çıkacaktır).


**1.2.9** `OPTIONAL`

[EN] The system shall support multi-user deployments where multiple clients connect to a single proxy instance.

[TR] Sistem, birden fazla client'ın tek bir proxy instance'ına bağlandığı çok kullanıcılı dağıtımları destekleyecektir.


**1.2.10** `OPTIONAL`

[EN] In multi-user mode, the proxy shall isolate sessions per user based on:
- a) Connection identity
- b) Authentication token
- c) Configurable HTTP header (e.g., `X-User-Id`)

[TR] Çok kullanıcılı modda proxy, kullanıcı başına session izolasyonunu şu yöntemlerle sağlayacaktır:
- a) Bağlantı kimliği
- b) Authentication token
- c) Yapılandırılabilir HTTP header (örn. `X-User-Id`)


## 2. Tool Discovery

### 2.1 Basic Discovery

**2.1.1** `CORE`

[EN] On startup, the proxy shall send a `tools/list` request to each configured backend and collect the full tool schema.

[TR] Başlangıçta proxy, yapılandırılmış her backend'e `tools/list` isteği gönderip tam tool şemasını toplayacaktır.


**2.1.2** `CORE`

[EN] The collected schema for each tool shall include:
- a) Tool name
- b) Tool description
- c) Input parameters with their name, type, description, and required status

[TR] Her tool için toplanan şema şunları içerecektir:
- a) Tool adı
- b) Tool açıklaması
- c) Input parametreleri (ad, tip, açıklama ve zorunluluk durumu)


**2.1.3** `CORE`

[EN] The discovery module shall tokenize tool names and descriptions by parsing snake_case and camelCase, converting to lowercase, and removing stop words.

[TR] Keşif modülü, tool adlarını ve açıklamalarını snake_case ve camelCase ayrıştırarak, küçük harfe çevirerek ve stop word'leri kaldırarak tokenize edecektir.


**2.1.4** `CORE`

[EN] The discovery module shall validate schema completeness and flag warnings for:
- a) Missing tool description
- b) Missing parameter type
- c) Missing inputSchema definition
- d) Undefined required fields

[TR] Keşif modülü, şema bütünlüğünü doğrulayıp şu durumlar için uyarı flag'leyecektir:
- a) Eksik tool açıklaması
- b) Eksik parametre tipi
- c) Eksik inputSchema tanımı
- d) Tanımlanmamış required alanları


**2.1.5** `CORE`

[EN] The discovery result shall be persisted as a JSON file accessible to all downstream modules.

[TR] Keşif sonucu, tüm alt modüllerin erişebileceği bir JSON dosyası olarak saklanacaktır.


**2.1.6** `CORE`

[EN] The system shall support manual re-scan that triggers a fresh discovery, updates the result file, and notifies downstream modules to hot-reload.

[TR] Sistem, yeni bir keşif tetikleyen, sonuç dosyasını güncelleyen ve alt modüllere sıcak yükleme bildirimi gönderen manuel yeniden taramayı destekleyecektir.


### 2.2 Advanced Discovery

**2.2.1** `OPTIONAL`

[EN] The discovery module shall support schema probing by sending test inputs to each tool parameter:
- a) Empty values
- b) Wrong types (e.g., integer instead of string)
- c) Oversized strings (10KB+)
- d) Special characters (`; ' " | & < >`)
- e) Boundary values

[TR] Keşif modülü, her tool parametresine test girdileri göndererek şema probing'i destekleyecektir:
- a) Boş değerler
- b) Yanlış tipler (örn. string yerine integer)
- c) Aşırı uzun stringler (10KB+)
- d) Özel karakterler (`; ' " | & < >`)
- e) Sınır değerleri


**2.2.2** `OPTIONAL`

[EN] Based on probing results, each tool shall receive a security grade (A through F) reflecting the presence of type checking, input sanitization, length limits, and error handling.

[TR] Probing sonuçlarına göre her tool, tip kontrolü, input sanitization, uzunluk limiti ve hata yönetimi varlığını yansıtan bir güvenlik notu (A'dan F'ye) alacaktır.


**2.2.3** `OPTIONAL`

[EN] The discovery module shall probe for hidden tools by sending `tools/call` requests with common tool names not present in the `tools/list` response (e.g., `debug`, `shell`, `admin`, `execute`, `raw_query`).

[TR] Keşif modülü, `tools/list` yanıtında bulunmayan yaygın tool adlarıyla (örn. `debug`, `shell`, `admin`, `execute`, `raw_query`) `tools/call` istekleri göndererek gizli tool'ları araştıracaktır.


**2.2.4** `OPTIONAL`

[EN] Any tool that returns a functional response or parameter-related error instead of "method not found" shall be flagged as a hidden tool with severity CRITICAL or HIGH.

[TR] "Method not found" yerine işlevsel yanıt veya parametre hatası dönen tool'lar CRITICAL veya HIGH severity ile gizli tool olarak flag'lenecektir.


**2.2.5** `OPTIONAL`

[EN] The discovery module shall detect the server's technology stack by analyzing error message patterns (e.g., Python tracebacks, Node.js stack traces, Go panics).

[TR] Keşif modülü, hata mesajı pattern'lerini (örn. Python traceback, Node.js stack trace, Go panic) analiz ederek sunucunun teknoloji yığınını tespit edecektir.


## 3. Toxic Flow Analyzer

### 3.1 Tool Labeling

**3.1.1** `CORE`

[EN] The Toxic Flow Analyzer shall assign up to three labels to each discovered tool:
- a) **U (Untrusted Input)** — tool accepts data from external/untrusted sources
- b) **S (Sensitive Access)** — tool accesses confidential or internal data
- c) **E (External Output)** — tool can send data to external destinations

[TR] Toxic Flow Analyzer, keşfedilen her tool'a üç etiketten birini veya birkaçını atayacaktır:
- a) **U (Untrusted Input)** — tool, dış/güvenilmez kaynaklardan veri alır
- b) **S (Sensitive Access)** — tool, gizli veya dahili verilere erişir
- c) **E (External Output)** — tool, verileri dış hedeflere gönderebilir


**3.1.2** `CORE`

[EN] Labeling shall be performed using keyword matching against three sources:
- a) Tool name tokens
- b) Tool description tokens
- c) Parameter name and description tokens

[TR] Etiketleme, üç kaynağa karşı keyword matching ile yapılacaktır:
- a) Tool adı token'ları
- b) Tool açıklaması token'ları
- c) Parametre adı ve açıklaması token'ları


**3.1.3** `CORE`

[EN] The keyword dictionary shall use a three-tier scoring system:
- a) Primary keywords (exact match): 3 points
- b) Secondary keywords (strong indicator): 2 points
- c) Contextual phrases (in descriptions): 1 point

[TR] Keyword sözlüğü üç katmanlı bir puanlama sistemi kullanacaktır:
- a) Primary keyword'ler (kesin eşleşme): 3 puan
- b) Secondary keyword'ler (kuvvetli gösterge): 2 puan
- c) Contextual ifadeler (açıklamalarda): 1 puan


**3.1.4** `CORE`

[EN] A label shall be assigned when the accumulated score for that label exceeds a configurable threshold (default: 4 points).

[TR] Bir etiket, o etiket için birikmiş puan yapılandırılabilir bir eşik değerini aştığında (varsayılan: 4 puan) atanacaktır.


**3.1.5** `CORE`

[EN] Each labeling decision shall include evidence showing which keywords matched, from which source, and with what score.

[TR] Her etiketleme kararı, hangi keyword'lerin hangi kaynaktan ve kaç puanla eşleştiğini gösteren kanıt içerecektir.


### 3.2 Risk Analysis

**3.2.1** `CORE`

[EN] The analyzer shall evaluate label combinations and assign severity levels:
- a) **CRITICAL** — U + S + E present (lethal trifecta)
- b) **HIGH** — S + E present
- c) **MEDIUM** — U + S or U + E present
- d) **LOW** — single S or single E present

[TR] Analizci, etiket kombinasyonlarını değerlendirip severity seviyeleri atayacaktır:
- a) **CRITICAL** — U + S + E mevcut (lethal trifecta)
- b) **HIGH** — S + E mevcut
- c) **MEDIUM** — U + S veya U + E mevcut
- d) **LOW** — tekil S veya tekil E mevcut


**3.2.2** `CORE`

[EN] The analyzer shall identify all dangerous paths (tool chains matching severity combinations) and store them as ordered tool sequences.

[TR] Analizci, tüm tehlikeli yolları (severity kombinasyonlarına uyan tool zincirleri) tespit edip sıralı tool dizileri olarak saklayacaktır.


**3.2.3** `CORE`

[EN] The analyzer shall generate actionable recommendations for each dangerous path (e.g., "move send_email to a separate agent", "restrict read_file scope to /reports/ only").

[TR] Analizci, her tehlikeli yol için uygulanabilir öneriler üretecektir (örn. "send_email'i ayrı bir agent'a taşıyın", "read_file kapsamını sadece /reports/ ile sınırlayın").


### 3.3 Toxic Flow Output

**3.3.1** `CORE`

[EN] The analysis result shall be persisted as a JSON file containing:
- a) Per-tool labels, scores, and evidence
- b) Dangerous paths with severity and chain members
- c) Single-tool risks
- d) Recommendations

[TR] Analiz sonucu, şunları içeren bir JSON dosyası olarak saklanacaktır:
- a) Tool başına etiketler, puanlar ve kanıtlar
- b) Severity ve zincir üyeleri ile tehlikeli yollar
- c) Tekil tool riskleri
- d) Öneriler


**3.3.2** `CORE`

[EN] The Toxic Flow result shall be loaded by the Runtime Monitor at startup and used for chain tracking decisions.

[TR] Toxic Flow sonucu, Runtime Monitor tarafından başlangıçta yüklenecek ve zincir takip kararlarında kullanılacaktır.


**3.3.3** `CORE`

[EN] The Toxic Flow result shall be loaded by the Anomaly Detection module to adjust anomaly severity based on tool labels.

[TR] Toxic Flow sonucu, Anomaly Detection modülü tarafından tool etiketlerine göre anomali severity'sini ayarlamak için yüklenecektir.


---

## 4. Runtime Analysis Pipeline

### 4.1 Request Analysis

**4.1.1** `CORE`
[EN] Every tool call (client → server) shall pass through the analysis pipeline before being forwarded to the backend.

[TR] Her tool call (client → server), backend'e iletilmeden önce analiz pipeline'ından geçecektir.

**4.1.2** `CORE`
[EN] The regex filter shall scan tool call parameters for known attack patterns:
- a) Path traversal: `../`, `..%2f`, `%2e%2e/`
- b) Command injection: `; `, ` && `, `$(`, backticks
- c) SQL injection: `' OR`, `UNION SELECT`, `DROP TABLE`, `--`
- d) Prompt injection: `ignore previous`, `system override`, `you are now`

[TR] Regex filtre, tool call parametrelerini bilinen saldırı pattern'leri için tarayacaktır:
- a) Path traversal: `../`, `..%2f`, `%2e%2e/`
- b) Command injection: `; `, ` && `, `$(`, backtick'ler
- c) SQL injection: `' OR`, `UNION SELECT`, `DROP TABLE`, `--`
- d) Prompt injection: `ignore previous`, `system override`, `you are now`

**4.1.3** `RECOMMENDED`
[EN] The embedding filter shall compute cosine similarity between tool call parameters and a reference set of known prompt injection phrases. A match shall be flagged when similarity exceeds a configurable threshold (default: 0.65).

[TR] Embedding filtre, tool call parametreleri ile bilinen prompt injection ifadelerinden oluşan bir referans seti arasında kosinüs benzerliği hesaplayacaktır. Benzerlik yapılandırılabilir eşiği (varsayılan: 0.65) aştığında eşleşme flag'lenecektir.

**4.1.4** `RECOMMENDED`
[EN] The embedding model shall run locally without external API calls using `all-MiniLM-L6-v2` (384-dimensional vectors).

[TR] Embedding modeli, harici API çağrısı olmadan `all-MiniLM-L6-v2` (384 boyutlu vektörler) kullanarak lokal çalışacaktır.

**4.1.5** `OPTIONAL`
[EN] The LLM evaluator shall analyze suspicious messages (flagged by prior layers) by sending them to a configurable LLM provider (Ollama, OpenAI, Anthropic, or Groq) with a security analysis prompt.

[TR] LLM değerlendirici, önceki katmanlar tarafından flag'lenen şüpheli mesajları yapılandırılabilir bir LLM sağlayıcısına (Ollama, OpenAI, Anthropic veya Groq) güvenlik analiz prompt'u ile göndererek analiz edecektir.

**4.1.6** `OPTIONAL`
[EN] The LLM evaluator shall only run when triggered by a "suspicious" flag from a prior pipeline layer, not on every message.

[TR] LLM değerlendirici, her mesajda değil yalnızca önceki pipeline katmanından gelen "suspicious" flag'i ile tetiklendiğinde çalışacaktır.

### 4.2 Response Analysis

**4.2.1** `CORE`
[EN] Every tool response (server → client) shall pass through the response analysis pipeline before being forwarded to the client.

[TR] Her tool response (server → client), client'a iletilmeden önce response analiz pipeline'ından geçecektir.

**4.2.2** `CORE`
[EN] The regex filter shall scan tool responses for prompt injection patterns. When detected, the session state shall transition to ALERT.

[TR] Regex filtre, tool response'larını prompt injection pattern'leri için tarayacaktır. Tespit edildiğinde session durumu ALERT'e geçecektir.

**4.2.3** `CORE`
[EN] The regex filter shall scan tool responses for credential and sensitive data patterns:
- a) Cloud provider keys: `AKIA...` (AWS), `sk-...` (OpenAI), `ghp_...` (GitHub)
- b) Private keys: `-----BEGIN ... PRIVATE KEY-----`
- c) Passwords: `password=`, `passwd:`
- d) Database connections: `postgres://user:pass@host`
- e) Unix passwd format: `root:x:0:0`
- f) Stack traces: Python traceback, Node.js stack, Go panic
- g) Internal paths: `/home/`, `/etc/`, `/var/`

[TR] Regex filtre, tool response'larını credential ve hassas veri pattern'leri için tarayacaktır:
- a) Cloud provider key'leri: `AKIA...` (AWS), `sk-...` (OpenAI), `ghp_...` (GitHub)
- b) Private key'ler: `-----BEGIN ... PRIVATE KEY-----`
- c) Parolalar: `password=`, `passwd:`
- d) Veritabanı bağlantıları: `postgres://user:pass@host`
- e) Unix passwd formatı: `root:x:0:0`
- f) Stack trace'ler: Python traceback, Node.js stack, Go panic
- g) Dahili path'ler: `/home/`, `/etc/`, `/var/`

**4.2.4** `RECOMMENDED`
[EN] The embedding filter shall scan tool responses for prompt injection attempts using the same reference set and threshold as request-side analysis.

[TR] Embedding filtre, request tarafı analiziyle aynı referans seti ve eşiği kullanarak tool response'larını prompt injection girişimleri için tarayacaktır.

### 4.3 Enforcement

**4.3.1** `CORE`
[EN] The system shall support three enforcement modes:
- a) **Block** — prevent message delivery
- b) **Alert** — deliver but log an alarm
- c) **Log** — record only, no intervention

[TR] Sistem üç enforcement modu destekleyecektir:
- a) **Block** — mesaj iletimini engelle
- b) **Alert** — ilet ama alarm logla
- c) **Log** — sadece kaydet, müdahale yok

**4.3.2** `CORE`
[EN] A global default enforcement mode shall be configurable, with per-rule overrides for specific patterns.

[TR] Global varsayılan enforcement modu yapılandırılabilir olacak ve belirli pattern'ler için kural bazında override'lar desteklenecektir.

**4.3.3** `CORE`
[EN] When a tool call is blocked, the proxy shall return an MCP-compliant JSON-RPC error to the client with a descriptive message.

[TR] Bir tool call bloklandığında, proxy client'a açıklayıcı bir mesajla MCP uyumlu JSON-RPC hatası dönecektir.

**4.3.4** `CORE`
[EN] When a response is blocked due to credential leakage, the system shall support two modes:
- a) **Full block** — response is not delivered, error returned to client
- b) **Redact** — sensitive content replaced with `[REDACTED by MCPSec]`, response delivered

[TR] Credential sızıntısı nedeniyle bir response bloklandığında sistem iki mod destekleyecektir:
- a) **Tam blok** — response iletilmez, client'a hata döner
- b) **Redact** — hassas içerik `[REDACTED by MCPSec]` ile değiştirilir, response iletilir

### 4.4 Logging

**4.4.1** `CORE`
[EN] Every event (tool call, response, and proxy decision) shall be persisted to a SQLite database with full session context.

[TR] Her event (tool call, response ve proxy kararı) tam session bağlamıyla SQLite veritabanına kalıcı olarak yazılacaktır.

**4.4.2** `CORE`
[EN] Regex filter rules shall be loaded from an external YAML/JSON file. Users shall be able to add custom rules without modifying source code.

[TR] Regex filtre kuralları harici bir YAML/JSON dosyasından yüklenecektir. Kullanıcılar kaynak kodu değiştirmeden özel kurallar ekleyebilecektir.

---

## 5. Session-Based Chain Tracking

**5.1** `CORE`
[EN] The proxy shall maintain a tool call sequence (ordered list of tool names) for each session.

[TR] Proxy, her session için bir tool call dizisi (sıralı tool adları listesi) tutacaktır.

**5.2** `CORE`
[EN] On every new tool call, the system shall compare the current tool sequence against the dangerous paths from the Toxic Flow result using subsequence matching (tools do not need to be consecutive).

[TR] Her yeni tool call'da sistem, mevcut tool dizisini Toxic Flow sonucundaki tehlikeli yollarla subsequence matching kullanarak karşılaştıracaktır (tool'ların ardışık olması gerekmez).

**5.3** `CORE`
[EN] Severity shall escalate as a dangerous path progresses:
- a) 1st step matched → LOG
- b) 2nd step matched → ALERT
- c) Full path matched → BLOCK

[TR] Tehlikeli yol ilerledikçe severity yükselecektir:
- a) 1. adım eşleşti → LOG
- b) 2. adım eşleşti → ALERT
- c) Tam yol eşleşti → BLOCK

**5.4** `CORE`
[EN] In NORMAL state, chain tracking shall use a sliding window of the last N tool calls (default: 10). In ALERT state, the window shall expand to all events since the alert was triggered.

[TR] NORMAL durumda zincir takibi son N tool call'un (varsayılan: 10) sliding window'unu kullanacaktır. ALERT durumda pencere, alert tetiklenmesinden itibaren tüm event'lere genişleyecektir.

**5.5** `RECOMMENDED`
[EN] Chain tracking shall work across multiple backend servers — a chain of `read_file` (filesystem server) followed by `send_email` (email server) shall be detected as a dangerous path.

[TR] Zincir takibi birden fazla backend server arasında çalışacaktır — `read_file` (filesystem server) ardından `send_email` (email server) zinciri tehlikeli yol olarak tespit edilecektir.

**5.6** `OPTIONAL`
[EN] The system shall support data flow tracking by fingerprinting tool response content (hash + snippet) and checking whether subsequent tool call parameters contain data from prior responses.

[TR] Sistem, tool response içeriğini parmak izleyerek (hash + snippet) ve sonraki tool call parametrelerinin önceki response'lardan veri içerip içermediğini kontrol ederek veri akışı takibini destekleyecektir.

**5.7** `OPTIONAL`
[EN] When data flow is detected between a sensitive tool response and an external output tool parameter, the system shall flag it as a confirmed data exfiltration attempt.

[TR] Hassas bir tool response ile harici çıktı tool parametresi arasında veri akışı tespit edildiğinde, sistem bunu doğrulanmış bir veri sızdırma girişimi olarak flag'leyecektir.

---

## 6. Anomaly Detection

### 6.1 Baseline

**6.1.1** `CORE`
[EN] The system shall include predefined baseline rules that work without any learning period:
- a) Maximum tool calls per minute (default: 30)
- b) Sensitive paths that always flag (e.g., `/etc/`, `/root/`, `.ssh/`, `.env`)
- c) Suspicious time windows (default: 00:00–06:00)
- d) Suspicious SQL patterns (`DROP`, `DELETE FROM`, `GRANT`, `ALTER`)

[TR] Sistem, herhangi bir öğrenme süresi olmadan çalışan önceden tanımlı baseline kuralları içerecektir:
- a) Dakika başına maksimum tool call sayısı (varsayılan: 30)
- b) Her zaman flag'lenen hassas path'ler (örn. `/etc/`, `/root/`, `.ssh/`, `.env`)
- c) Şüpheli zaman pencereleri (varsayılan: 00:00–06:00)
- d) Şüpheli SQL pattern'leri (`DROP`, `DELETE FROM`, `GRANT`, `ALTER`)

**6.1.2** `OPTIONAL`
[EN] The system shall support adaptive learning that builds a per-tool baseline by observing actual usage:
- a) Call frequency (average and standard deviation per hour)
- b) Common parameter values and prefixes
- c) Response sizes
- d) Active hours and days

[TR] Sistem, gerçek kullanımı gözlemleyerek tool başına baseline oluşturan adaptif öğrenmeyi destekleyecektir:
- a) Çağrı sıklığı (saatlik ortalama ve standart sapma)
- b) Yaygın parametre değerleri ve prefix'leri
- c) Response boyutları
- d) Aktif saatler ve günler

**6.1.3** `OPTIONAL`
[EN] The adaptive learning module shall be tool-agnostic — it shall create a new statistics entry for any previously unseen tool automatically.

[TR] Adaptif öğrenme modülü tool-agnostik olacaktır — daha önce görülmemiş herhangi bir tool için otomatik olarak yeni bir istatistik kaydı oluşturacaktır.

**6.1.4** `OPTIONAL`
[EN] Baseline updates shall use Exponential Moving Average (EMA) with a configurable alpha (default: 0.1). Data points with z-score > 5 shall be excluded to prevent learning attack patterns as normal.

[TR] Baseline güncellemeleri, yapılandırılabilir alpha (varsayılan: 0.1) ile Üstel Hareketli Ortalama (EMA) kullanacaktır. Saldırı pattern'lerinin normal olarak öğrenilmesini önlemek için z-skoru > 5 olan veri noktaları hariç tutulacaktır.

### 6.2 Anomaly Metrics

**6.2.1** `CORE`
[EN] The system shall detect frequency anomalies when a tool's call rate significantly exceeds its baseline (predefined threshold or learned z-score > 3).

[TR] Sistem, bir tool'un çağrı hızı baseline'ını önemli ölçüde aştığında (önceden tanımlı eşik veya öğrenilmiş z-skoru > 3) frekans anomalilerini tespit edecektir.

**6.2.2** `RECOMMENDED`
[EN] The system shall detect parameter anomalies when a tool receives parameter values never seen during baseline (e.g., new file paths, unknown email domains).

[TR] Sistem, bir tool baseline sırasında hiç görülmemiş parametre değerleri aldığında (örn. yeni dosya path'leri, bilinmeyen email domain'leri) parametre anomalilerini tespit edecektir.

**6.2.3** `RECOMMENDED`
[EN] The system shall detect time anomalies when tool calls occur outside of learned active hours or during predefined suspicious time windows.

[TR] Sistem, tool call'lar öğrenilmiş aktif saatler dışında veya önceden tanımlı şüpheli zaman pencerelerinde gerçekleştiğinde zaman anomalilerini tespit edecektir.

**6.2.4** `OPTIONAL`
[EN] The system shall detect chain anomalies when a never-before-seen tool call sequence is observed.

[TR] Sistem, daha önce hiç görülmemiş bir tool call dizisi gözlemlendiğinde zincir anomalilerini tespit edecektir.

**6.2.5** `OPTIONAL`
[EN] The system shall detect response size anomalies when a tool's response is significantly larger than its baseline average (z-score > 3).

[TR] Sistem, bir tool'un response'u baseline ortalamasından önemli ölçüde büyük olduğunda (z-skoru > 3) response boyut anomalilerini tespit edecektir.

### 6.3 Toxic Flow Integration

**6.3.1** `RECOMMENDED`
[EN] Anomaly severity shall be adjusted using Toxic Flow labels with the following multipliers:
- a) No label (U/S/E none): ×0.5
- b) Single label: ×1.0
- c) Dual combination (S+E, U+S, U+E): ×1.5
- d) Lethal trifecta member (U+S+E path): ×2.0

[TR] Anomali severity'si, Toxic Flow etiketleri kullanılarak şu çarpanlarla ayarlanacaktır:
- a) Etiket yok (U/S/E hiçbiri): ×0.5
- b) Tek etiket: ×1.0
- c) İkili kombinasyon (S+E, U+S, U+E): ×1.5
- d) Lethal trifecta üyesi (U+S+E yolu): ×2.0

---

## 7. Configuration & Deployment

**7.1** `CORE`
[EN] All system settings shall be managed through a single YAML configuration file (`mcpsec-config.yaml`).

[TR] Tüm sistem ayarları tek bir YAML yapılandırma dosyasıyla (`mcpsec-config.yaml`) yönetilecektir.

**7.2** `CORE`
[EN] Each feature (embedding filter, LLM evaluator, anomaly detection, data flow tracking, dashboard feed) shall be independently toggleable via the configuration file.

[TR] Her feature (embedding filtre, LLM değerlendirici, anomaly detection, data flow tracking, dashboard feed) yapılandırma dosyası üzerinden bağımsız olarak açılıp kapatılabilecektir.

**7.3** `CORE`
[EN] The system shall be installable and runnable on a single machine with Python 3.10+ and no required external services.

[TR] Sistem, Python 3.10+ ile tek bir makinede kurulabilir ve harici servis gerektirmeden çalıştırılabilir olacaktır.

**7.4** `CORE`
[EN] The system shall be testable against the `appsecco/vulnerable-mcp-servers-lab` repository for demo and validation purposes.

[TR] Sistem, demo ve doğrulama amaçlarıyla `appsecco/vulnerable-mcp-servers-lab` deposuna karşı test edilebilir olacaktır.

**7.5** `OPTIONAL`
[EN] The system shall provide a real-time dashboard via WebSocket that streams tool call events, alerts, and blocks to a frontend client.

[TR] Sistem, tool call event'lerini, alert'leri ve block'ları bir frontend client'a aktaran WebSocket üzerinden gerçek zamanlı bir dashboard sağlayacaktır.
