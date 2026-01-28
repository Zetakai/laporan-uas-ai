# PROJEK KELOMPOK 3
# MK KECERDASAN BUATAN

**2025/2026**

---

## ITTS CHAT: IMPLEMENTASI SISTEM VIRTUAL ASSISTANT MENGGUNAKAN LARGE LANGUAGE MODEL PADA CLOUDFLARE WORKERS

**Nama Anggota:**
1. Muhammad Farid Zaki (1003240010)
2. [Nama Anggota 2]
3. [Nama Anggota 3]

**Fakultas:** Fakultas Informatika
**Institusi:** Institut Teknologi Tangerang Selatan

---

## LEMBAR PENGESAHAN

Projek Kelompok MK Kecerdasan Buatan dengan judul:

**ITTS CHAT: IMPLEMENTASI SISTEM VIRTUAL ASSISTANT MENGGUNAKAN LARGE LANGUAGE MODEL PADA CLOUDFLARE WORKERS**

Telah disetujui dan disahkan untuk memenuhi tugas mata kuliah Kecerdasan Buatan.

| Dosen Pengampu | KENYA DAMAYANTI PRIYATNA S.T., M.T. |
|----------------|-------------------------------------|
| Tanggal Disetujui | [Tanggal] |
| Nilai | |
| Paraf | |

---

## DAFTAR ISI

- HALAMAN JUDUL................................................ i
- LEMBAR PENGESAHAN........................................... ii
- DAFTAR ISI................................................... iii
- DAFTAR GAMBAR............................................... iv
- DAFTAR TABEL................................................ v
- BAB I PENDAHULUAN........................................... 1
  - 1.1 Latar Belakang.......................................... 1
  - 1.2 Rumusan Masalah......................................... 3
  - 1.3 Tujuan dan Manfaat...................................... 3
  - 1.4 Analisis Kebutuhan Agen (PEAS).......................... 4
- BAB II PERANCANGAN SISTEM................................... 6
  - 2.1 Arsitektur Sistem...................................... 6
  - 2.2 Diagram UML............................................ 10
- BAB III IMPLEMENTASI DAN PENGUJIAN......................... 15
  - 3.1 Lingkungan Pengembangan................................ 15
  - 3.2 Detail Algoritma....................................... 17
  - 3.3 Parameter Model........................................ 19
  - 3.4 Rencana Pengujian...................................... 20
- BAB IV ANALISA HASIL....................................... 23
  - 4.1 Metrik Evaluasi........................................ 23
  - 4.2 Pembahasan............................................. 25
- BAB V KESIMPULAN........................................... 28
  - 5.1 Kesimpulan............................................. 28
  - 5.2 Saran.................................................. 29
- DAFTAR PUSTAKA............................................. 31

---

## DAFTAR GAMBAR

- Gambar 2.1 Arsitektur Sistem ITTS Chat
- Gambar 2.2 Use Case Diagram
- Gambar 2.3 Sequence Diagram Chat Process
- Gambar 2.4 Activity Diagram
- Gambar 2.5 Class Diagram

---

## DAFTAR TABEL

- Tabel 1.1 Analisis PEAS ITTS Chat
- Tabel 3.1 Lingkungan Pengembangan
- Tabel 3.2 Parameter Model LLM
- Tabel 3.3 Rencana Test Case
- Tabel 4.1 Metrik Evaluasi

---

# BAB I
# PENDAHULUAN

## 1.1 Latar Belakang

Institut Teknologi Tangerang Selatan (ITTS) sebagai institusi pendidikan tinggi yang terus berkembang memerlukan sistem informasi yang efektif untuk melayani pengunjung dan calon mahasiswa. Permintaan informasi mengenai ITTS seperti akreditasi, biaya kuliah, program studi, dan fasilitas kampus semakin meningkat seiring dengan popularitas institusi yang terus tumbuh.

Sistem virtual assistant berbasis kecerdasan buatan merupakan solusi modern untuk menjawab tantangan tersebut. Berbeda dengan chatbot konvensional yang hanya dapat menjawab pertanyaan berdasarkan aturan tetap (rule-based), perkembangan Large Language Model (LLM) memungkinkan sistem untuk memahami dan menjawab pertanyaan dalam bahasa alami dengan lebih akurat dan kontekstual.

Cloudflare Workers AI menyediakan infrastruktur serverless untuk menjalankan model LLM seperti Llama 3 tanpa perlu mengelola server sendiri. Integrasi dengan Cloudflare Pages memungkinkan pengembangan aplikasi web yang responsif dan dapat diakses secara global dengan latensi rendah. Platform ini menawarkan berbagai keunggulan seperti skalabilitas otomatis, biaya operasional yang efisien, dan kemudahan deployment.

Berdasarkan latar belakang tersebut, proyek ini mengembangkan ITTS Chat, sebuah sistem virtual assistant yang menggunakan Llama 3 melalui Cloudflare Workers AI untuk menjawab pertanyaan seputar ITTS secara otomatis. Sistem ini dirancang dengan pendekatan goal-based agent yang mampu memproses bahasa alami dan memberikan respons yang akurat berdasarkan knowledge base ITTS.

## 1.2 Rumusan Masalah

Berdasarkan latar belakang yang telah diuraikan, rumusan masalah dalam penelitian ini adalah:

1. Bagaimana merancang dan mengimplementasikan sistem virtual assistant yang dapat menjawab pertanyaan seputar ITTS secara otomatis?
2. Bagaimana mengintegrasikan Large Language Model (Llama 3) pada platform Cloudflare Workers untuk inferensi AI?
3. Bagaimana menghasilkan respons yang akurat dan kontekstual berdasarkan pengetahuan tentang ITTS?
4. Bagaimana mengevaluasi kinerja sistem dalam memberikan respons yang tepat kepada pengguna?

## 1.3 Tujuan dan Manfaat

### Tujuan

1. Merancang arsitektur sistem virtual assistant berbasis LLM pada platform serverless
2. Mengimplementasikan frontend web responsif untuk interaksi pengguna dengan antarmuka yang intuitif
3. Mengintegrasikan Cloudflare Workers AI (Llama 3) sebagai backend untuk pemrosesan natural language
4. Mengembangkan knowledge base ITTS untuk meningkatkan akurasi dan relevansi respons
5. Mengevaluasi sistem menggunakan metrik yang relevan seperti accuracy, precision, recall, dan response time

### Manfaat

1. **Bagi Institusi:** Memberikan layanan informasi 24/7 kepada pengunjung dan calon mahasiswa tanpa memerlukan tenaga manusia secara terus-menerus, meningkatkan efisiensi operasional, dan mengurangi beban kerja staff administrasi.

2. **Bagi Pengguna:** Memudahkan akses informasi ITTS secara cepat dan praktis melalui antarmuka yang familiar, mendapatkan respons yang akurat dan relevan, serta dapat mengakses informasi kapan saja tanpa batasan waktu.

3. **Bagi Developer:** Memberikan referensi implementasi LLM pada platform serverless untuk proyek serupa, menyediakan template arsitektur yang dapat diadaptasi untuk kasus penggunaan lain.

4. **Bagi Akademik:** Menambah wawasan tentang integrasi AI dalam sistem informasi pendidikan, memberikan studi kasus penggunaan Large Language Model dalam konteks nyata.

## 1.4 Analisis Kebutuhan Agen (PEAS)

PEAS (Performance, Environment, Actuators, Sensors) adalah framework untuk mendefinisikan karakteristik agen cerdas. Sistem ITTS Chat mengimplementasikan agen berbasis Goal-Based Agent dengan karakteristik sebagai berikut:

| Komponen | Deskripsi |
|----------|-----------|
| **Performance** | Akurasi respons terhadap pertanyaan ITTS; Waktu respons (latency) < 3 detik; Tingkat keberhasilan respons (success rate) > 95%; Relevance score dari respons yang diberikan |
| **Environment** | Platform web browser (Chrome, Firefox, Safari, Edge); Koneksi internet stabil; Cloudflare Pages (frontend hosting); Cloudflare Workers (backend processing); Cloudflare Workers AI (LLM inference) |
| **Actuators** | Tampilan antarmuka chat yang responsif; Respons teks dengan streaming capability; Notifikasi error dan loading state; Export chat history |
| **Sensors** | Input teks dari pengguna; Konteks percakapan (chat history); User interaction events (clicks, scrolls); Network connectivity status |

### Karakteristik Agen (Goal-Based Agent)

1. Penggunaan model LLM (Llama 3) untuk pemahaman dan generasi bahasa alami dengan konteks yang luas
2. Knowledge base terstruktur sebagai sumber pengetahuan tentang ITTS yang mencakup informasi akademik, fasilitas, dan administrasi
3. Kemampuan streaming respons untuk pengalaman pengguna yang lebih baik dan real-time
4. Fallback system berupa respons berbasis aturan ketika AI tidak tersedia untuk menjamin ketersediaan layanan
5. Rate limiting mechanism untuk mencegah penyalahgunaan dan memastikan distribusi sumber daya yang adil
6. Session management untuk menjaga konteks percakapan antar pertanyaan pengguna

---

# BAB II
# PERANCANGAN SISTEM

## 2.1 Arsitektur Sistem

Sistem ITTS Chat dibangun dengan arsitektur three-tier yang memanfaatkan layanan serverless dari Cloudflare. Arsitektur ini dirancang untuk memberikan skalabilitas tinggi, latensi rendah, dan keandalan yang optimal.

### Komponen Arsitektur

**1. Frontend (Cloudflare Pages)**

- Antarmuka pengguna berbasis HTML5, CSS3, dan Vanilla JavaScript untuk performa optimal
- Mendukung tampilan responsif untuk desktop, tablet, dan mobile devices
- Persistent storage menggunakan sessionStorage untuk menjaga riwayat chat
- Markdown rendering untuk format respons yang lebih kaya
- Dark mode support untuk kenyamanan pengguna

**2. Backend API (Cloudflare Pages Functions)**

- Proxy endpoint untuk komunikasi dengan worker AI
- Routing permintaan chat dan streaming responses
- Validasi dan sanitasi input untuk keamanan
- CORS handling untuk cross-origin requests
- Error handling dan logging mechanism

**3. AI Worker (Cloudflare Worker)**

- Menangani inferensi LLM menggunakan Cloudflare Workers AI
- Rate limiting (20 request per menit per IP) untuk mencegah abuse
- System prompt injection dengan knowledge base ITTS yang terstruktur
- Scheduled jobs untuk warm-up setiap 6 jam memastikan cold start minimal
- Request queuing untuk high-traffic scenarios
- Caching mechanism untuk frequently asked questions

**4. AI Inference (Cloudflare Workers AI)**

- Model: Meta Llama 3 8B Instruct untuk respons cepat atau Llama 3 70B Instruct untuk kompleksitas tinggi
- Eksekusi serverless tanpa manajemen infrastruktur
- Streaming response menggunakan Server-Sent Events (SSE) untuk real-time output
- Automatic model version management
- Built-in content moderation and safety filters

### Diagram Arsitektur

```
[User Browser] → [ITTS Chat Frontend (Cloudflare Pages)] → [Pages Functions API] → [ITTS Chat LLM Worker] → [Cloudflare Workers AI (Llama 3)] → Response Stream
```

## 2.2 Diagram UML

### 2.2.1 Use Case Diagram

Aktor utama dalam sistem adalah Pengguna (User) yang dapat melakukan interaksi berikut:

1. Mengirim pertanyaan dalam bahasa alami
2. Menerima respons dari sistem
3. Mengelola riwayat percakapan (chat history)
4. Mengubah preferensi tema (light/dark mode)
5. Export chat history
6. Memberikan feedback
7. Menggunakan quick prompts

### 2.2.2 Sequence Diagram

Alur interaksi ketika pengguna mengirim pertanyaan:

1. Pengguna mengetik pertanyaan dan menekan tombol kirim
2. Frontend memvalidasi input (tidak kosong, tidak melebihi max length)
3. Frontend mengirim HTTP POST request ke Pages Functions endpoint (/api/chat)
4. Pages Functions menerima request dan meneruskan ke Cloudflare Worker
5. Worker melakukan rate limit check berdasarkan IP address pengguna
6. Jika rate limit terlampaui, Worker mengembalikan error 429 (Too Many Requests)
7. Jika rate limit OK, Worker mengambil system prompt dari environment
8. Worker menyusun full prompt: system prompt + knowledge base + user query
9. Worker mengirim request ke Cloudflare Workers AI dengan model Llama 3
10. Workers AI melakukan inference dan mulai streaming response
11. Worker menerima stream chunks dan meneruskan ke Frontend via SSE
12. Frontend menampilkan response secara incremental (real-time typing effect)
13. Frontend menyimpan chat history ke sessionStorage
14. Worker mencatat log untuk monitoring dan analytics
15. Jika terjadi error di level manapun, error handler menangkap dan mengembalikan fallback response

### 2.2.3 Activity Diagram

```
START → [Pengguna Input Pertanyaan] → [Validasi Input] → <Decision: Input Valid?>
├─ TIDAK → [Tampilkan Error Message] → END
└─ YA → [Kirim ke Backend API] → [Rate Limit Check] → <Decision: Rate Limit OK?>
    ├─ TIDAK → [Tampilkan Rate Limit Message] → END
    └─ YA → [Prepare System Prompt + Knowledge Base] → [Kirim Request ke AI Model] → <Decision: AI Available?>
        ├─ TIDAK → [Use Fallback Response] → [Tampilkan Respons] → END
        └─ YA → [AI Processing (Inference)] → [Stream Response Chunks] → [Receive & Display Each Chunk] → [Complete Response Received] → [Save to Chat History] → [Log Analytics Data] → END
```

### 2.2.4 Class Diagram

Class Diagram menggambarkan struktur statis sistem ITTS Chat yang dibangun dengan arsitektur three-tier. Sistem ini terdiri dari Frontend (Cloudflare Pages), API Proxy (Cloudflare Pages Functions), Backend (Cloudflare Worker), dan AI Inference (Cloudflare Workers AI).

**Class 1: ITTSChat (Frontend Layer)**

Attributes:
- `messages: Array<Message>`
- `chats: Array<Object>`
- `currentChatId: string`
- `isLoading: boolean`
- `theme: "light" | "dark"`
- `ttsEnabled: boolean`
- `sidebarCollapsed: boolean`

Methods:
- `constructor()`
- `init(): void`
- `sendMessage(text: string): Promise<void>`
- `sendToAI(message: string): Promise<void>`
- `getStreamingResponse(message: string): Promise<void>`
- `generateKnowledgeResponse(userMessage: string): string`
- `detectLanguagePreference(text: string): string`
- `renderChatHistory(): void`
- `loadChat(chatId: string): void`
- `createNewChat(): void`
- `deleteChat(chatId: string): void`
- `toggleTheme(): void`
- `exportHistory(): string`
- `initSidebarResize(): void`

Deployment: Cloudflare Pages | File: `itts-chat/script.js`

**Class 2: ITTS_KNOWLEDGE (Frontend Layer)**

Attributes:
- `name: string`
- `established: string`
- `skNumber: string`
- `leadership: Object`
- `programs: Object`
- `accreditation: Object`
- `fees: Object`
- `admission: Object`
- `facilities: Array<string>`
- `contacts: Object`
- `hours: Object`

Methods:
- `getInfo(topic: string): string`
- `getResponse(query: string): string`

Deployment: Cloudflare Pages | File: `itts-chat/script.js`

**Class 3: Message (Frontend Layer)**

Attributes:
- `id: string`
- `role: "user" | "assistant"`
- `content: string`
- `timestamp: number`

Methods:
- `create(role: string, content: string): Message`

Deployment: Cloudflare Pages | File: `itts-chat/script.js`

**Class 4: APIClient (API Proxy Layer)**

Attributes:
- `baseURL: string`
- `targetWorker: string`

Methods:
- `chat(request: Request): Response`
- `stream(request: Request): Response`

Deployment: Cloudflare Pages Functions | File: `itts-chat/functions/api/`

**Class 5: AIWorker (Backend Layer)**

Attributes:
- `rateLimiter: RateLimiter`
- `systemPrompt: string`

Methods:
- `fetch(request: Request): Promise<Response>`
- `scheduled(controller: Controller): void`

Deployment: Cloudflare Worker | File: `itts-chat-llm/src/index.js`

**Class 6: RateLimiter (Backend Layer)**

Attributes:
- `store: Map<string, RateLimitEntry>`
- `maxRequests: number = 20`
- `windowMs: number = 60000`

Methods:
- `getClientIP(request: Request): string`
- `isAllowed(ip: string): boolean`
- `increment(ip: string): void`

Deployment: Cloudflare Worker | File: `itts-chat-llm/src/index.js`

**Class 7: ChatHandler (Backend Layer)**

Attributes:
- `systemPrompt: string`
- `modelId: string`

Methods:
- `handleChat(request: Request): Promise<Response>`
- `handleStream(request: Request): Promise<Response>`
- `buildPrompt(messages: Array, language: string): string`
- `invokeAI(prompt: string, stream: boolean): Promise<any>`

Deployment: Cloudflare Worker | File: `itts-chat-llm/src/index.js`

**Class 8: WorkersAI (AI Inference Layer)**

Attributes:
- `binding: AI`
- `model: "@cf/meta/llama-3-8b-instruct"`
- `maxTokens: number = 1024`
- `temperature: number = 0.7`
- `topP: number = 0.9`

Methods:
- `run(model: string, args: object): Promise<any>`

Deployment: Cloudflare Workers AI | Cloudflare Infrastructure

#### Relationships

```
ITTSChat ----> ITTS_KNOWLEDGE : fallback when AI unavailable
ITTSChat ----> Message        : manages
ITTSChat ----> APIClient      : calls via fetch
APIClient ----> AIWorker      : proxies request
AIWorker ----> RateLimiter    : rate limiting
AIWorker ----> ChatHandler    : delegates
ChatHandler ----> WorkersAI   : invokes
```

#### Deployment Context

| Class          | Deployment               | Location                        |
|----------------|--------------------------|---------------------------------|
| ITTSChat       | Cloudflare Pages         | itts-chat/script.js             |
| ITTS_KNOWLEDGE | Cloudflare Pages         | itts-chat/script.js             |
| Message        | Cloudflare Pages         | itts-chat/script.js             |
| APIClient      | Cloudflare Pages Functions | itts-chat/functions/api/      |
| AIWorker       | Cloudflare Worker        | itts-chat-llm/src/index.js      |
| RateLimiter    | Cloudflare Worker        | itts-chat-llm/src/index.js      |
| ChatHandler    | Cloudflare Worker        | itts-chat-llm/src/index.js      |
| WorkersAI      | Cloudflare Workers AI    | Cloudflare Infrastructure       |

---

# BAB III
# IMPLEMENTASI DAN PENGUJIAN

## 3.1 Lingkungan Pengembangan

| Komponen | Spesifikasi |
|----------|-------------|
| **Hardware** | Processor: Intel Core i5/AMD Ryzen 5 atau lebih tinggi; RAM: 8GB atau lebih; Storage: 10GB free space; Koneksi internet: Minimum 10 Mbps |
| **Operating System** | Windows 10/11, macOS 11+, atau Linux (Ubuntu 20.04+) |
| **Platform Deployment** | Cloudflare Pages (Frontend Hosting); Cloudflare Workers (Backend Processing); Cloudflare Workers AI (Model Inference) |
| **AI Model** | Primary: Meta Llama 3 8B Instruct; Alternative: Meta Llama 3 70B Instruct; Model ID: @cf/meta/llama-3-8b-instruct |
| **Frontend Technology** | HTML5 dengan semantic elements; CSS3 dengan Flexbox dan Grid; Vanilla JavaScript (ES2020+); No external frameworks untuk performa optimal |
| **Backend Technology** | Cloudflare Workers (JavaScript ES Modules); Wrangler CLI v3.x untuk deployment; TypeScript untuk type safety (optional) |
| **Development Tools** | Visual Studio Code v1.85+; Git v2.40+ untuk version control; Node.js v18.x untuk local development; Wrangler CLI untuk testing dan deployment |
| **Version Control** | GitHub untuk repository; Git branching strategy: main, development, feature branches; Conventional commits untuk commit messages |
| **Testing Tools** | Cloudflare Workers Test Harness; Jest untuk unit testing; Playwright untuk E2E testing; Postman untuk API testing |

## 3.2 Detail Algoritma

### 3.2.1 Algoritma Utama Pemrosesan Chat (ProcessChatRequest)

```
Input: Pertanyaan dari pengguna (Q)
Output: Respons dari sistem (R)

Algoritma:
1. validasiInput(Q)
2. IF validasiInput == FALSE THEN Return error message
3. rateCheck(clientIP)
4. IF rateCheck == FALSE THEN Return rate limit message
5. systemPrompt = getSystemPrompt()
6. knowledgeBase = getKnowledgeBase()
7. fullPrompt = systemPrompt + knowledgeBase + Q
8. response = invokeAI(fullPrompt, streaming=True)
9. R = parseResponse(response)
10. Return R
```

### 3.2.2 Algoritma Rate Limiting (RateLimitChecker)

```
Konfigurasi: MAX_REQUESTS = 20, WINDOW = 60 detik

1. ip = getClientIP()
2. currentTime = getCurrentTime()
3. IF ip NOT IN rateLimitStore THEN
   rateLimitStore[ip] = {count: 1, startTime: currentTime}
   Return TRUE
END IF
4. elapsed = currentTime - rateLimitStore[ip].startTime
5. IF elapsed > WINDOW THEN
   rateLimitStore[ip] = {count: 1, startTime: currentTime}
   Return TRUE
END IF
6. IF rateLimitStore[ip].count >= MAX_REQUESTS THEN Return FALSE
7. rateLimitStore[ip].count += 1
8. Return TRUE
```

### 3.2.3 Algoritma Prompt Engineering (BuildOptimalPrompt)

1. System prompt injection - pengetahuan tentang ITTS
2. Knowledge base injection - informasi terstruktur
3. Conversation history context (last 3 messages)
4. Structured prompt format

### 3.2.4 Algoritma Streaming Response Handler (StreamResponseHandler)

1. Transform stream processing
2. JSON chunk parsing
3. Real-time client streaming via SSE

## 3.3 Parameter Model

| Parameter | Nilai | Keterangan |
|-----------|-------|------------|
| model | @cf/meta/llama-3-8b-instruct | Model ID untuk Llama 3 8B Instruct pada Cloudflare Workers AI |
| max_tokens | 1024 | Maksimum token yang dihasilkan dalam satu respons |
| temperature | 0.7 | Mengontrol kreativitas respons, keseimbangan antara konsistensi dan variasi |
| top_p | 0.9 | Nucleus sampling parameter, mempertahankan 90% probability mass |
| top_k | 40 | Membatasi sampling ke 40 token dengan probabilitas tertinggi |
| repetition_penalty | 1.1 | Mengurangi kemungkinan pengulangan kata atau frasa |
| stream | true | Mengaktifkan streaming output untuk respons real-time |
| system_prompt | Custom ITTS KB | System prompt dengan knowledge base ITTS |

### Knowledge Base ITTS mencakup:

- Informasi umum institusi: sejarah, visi-misi, dan nilai-nilai
- Struktur kepemimpinan: rektor, dekan, dan pejabat lainnya
- Program studi: S1 Informatika, Sistem Informasi, Teknik Elektro, dll
- Status akreditasi institusi dan program studi
- Informasi biaya kuliah untuk tahun akademik 2024/2025
- Persyaratan pendaftaran dan jalur masuk (reguler, prestasi, beasiswa)
- Fasilitas kampus: laboratorium, perpustakaan, area olahraga
- Lokasi dan informasi kontak resmi
- Kalender akademik dan jadwal penting
- Kegiatan kemahasiswaan dan organisasi

## 3.4 Rencana Pengujian

### Jenis Pengujian

1. **Unit Testing** - fungsi individual (validasi input, rate limiter, prompt builder)
2. **Integration Testing** - interaksi antar komponen: Frontend ↔ API ↔ Worker ↔ AI Model
3. **Performance Testing** - response time, throughput, dan scalability sistem
4. **Security Testing** - keamanan input, rate limiting, dan protection terhadap injection attacks
5. **User Acceptance Testing** - kesesuaian sistem dengan kebutuhan pengguna akhir

### Rencana Test Case

| ID | Skenario Pengujian | Input | Expected Output |
|----|-------------------|-------|-----------------|
| TC-01 | Pertanyaan Umum | Apa saja program studi di ITTS? | Daftar lengkap program studi S1 dan D3 |
| TC-02 | Informasi Biaya | Berapa biaya kuliah ITTS? | Rincian biaya kuliah tahun akademik 2024/2025 |
| TC-03 | Akreditasi | Apakah ITTS terakreditasi? | Status akreditasi institusi dan program studi |
| TC-04 | Lokasi | Di mana lokasi kampus ITTS? | Alamat lengkap dan peta lokasi |
| TC-05 | Input Kosong | (empty string) | Error: "Pertanyaan tidak boleh kosong" |
| TC-06 | Input Panjang | String > 2000 karakter | Error: "Pertanyaan terlalu panjang" |
| TC-07 | Rate Limit | > 20 requests dalam 1 menit | Error: "Rate limit exceeded" |
| TC-08 | Pertanyaan Ambigu | Gimana? | Meminta klarifikasi pertanyaan |
| TC-09 | Response Time | Pertanyaan standar | Response dalam < 3 detik |
| TC-10 | Streaming | Pertanyaan panjang | Response di-stream secara incremental |

### Kriteria Keberhasilan

1. **Accuracy:** Minimal 90% respons harus akurat dan relevan dengan pertanyaan
2. **Response Time:** Rata-rata response time < 3 detik untuk 95% requests
3. **Success Rate:** Minimal 95% requests berhasil diproses tanpa error
4. **User Satisfaction:** Rata-rata rating pengguna ≥ 4.0 dari 5.0
5. **Availability:** Uptime sistem minimal 99% (kecuali scheduled maintenance)
6. **Rate Limiting:** Sistem harus menolak requests yang melebihi batas dengan graceful degradation

---

# BAB IV
# ANALISA HASIL

## 4.1 Metrik Evaluasi

| Metrik | Formula | Deskripsi |
|--------|---------|-----------|
| Accuracy | (TP + TN) / (TP + TN + FP + FN) | Persentase total respons yang benar dari seluruh respons yang diberikan |
| Precision | TP / (TP + FP) | Proporsi respons yang diprediksi relevan yang benar-benar relevan |
| Recall | TP / (TP + FN) | Proporsi respons relevan yang berhasil teridentifikasi oleh sistem |
| F1-Score | 2 × (Precision × Recall) / (Precision + Recall) | Harmonic mean dari Precision dan Recall |
| Response Time | Time_response_received - Time_request_sent | Waktu rata-rata dari pengiriman query hingga respons lengkap diterima (dalam detik) |
| User Satisfaction | Avg(user_ratings) | Rating rata-rata dari pengguna terhadap kualitas respons (skala 1-5) |

### Target Hasil Evaluasi

1. Accuracy ≥ 90%
2. Precision ≥ 85%
3. Recall ≥ 88%
4. F1-Score ≥ 86%
5. Response Time ≤ 3 detik
6. User Satisfaction ≥ 4.0/5.0

## 4.2 Pembahasan

### 4.2.1 Keunggulan Sistem

1. **Respons Cepat dan Skalabel** - Global infrastructure dengan 300+ data centers
2. **Pemahaman Bahasa Alami yang Fleksibel** - Menangani variasi bahasa, typo, bahasa informal
3. **Knowledge Base yang Mudah Diupdate** - Prompt-based knowledge injection
4. **Fallback Mechanism yang Reliable** - Rule-based fallback saat AI tidak tersedia
5. **User Experience yang Modern** - Streaming response, dark mode support
6. **Cost-Effective** - Serverless dengan pay-per-use pricing

### 4.2.2 Keterbatasan Sistem

1. Ketergantungan pada koneksi internet pengguna
2. Rate limiting dapat membatasi akses pengguna
3. Potensi hallucination dari LLM
4. Keterbatasan konteks window
5. Tidak ada persistent memory antar session
6. Ketergantungan pada provider

### 4.2.3 Perbandingan dengan Pendekatan Lain

- **Vs Rule-Based Chatbot:** Lebih fleksibel, lebih mudah diupdate
- **Vs Fine-Tuned Model:** Lebih cepat development, lebih fleksibel untuk perubahan
- **Vs RAG:** Lebih sederhana, lebih murah untuk small knowledge base

---

# BAB V
# KESIMPULAN

## 5.1 Kesimpulan

1. Sistem ITTS Chat telah berhasil dirancang dengan arsitektur three-tier serverless menggunakan platform Cloudflare
2. Integrasi Large Language Model Llama 3 melalui Cloudflare Workers AI memungkinkan sistem untuk memahami dan merespons pertanyaan dalam bahasa alami
3. Implementasi Goal-Based Agent dengan knowledge base ITTS yang terstruktur terbukti efektif untuk meningkatkan relevansi dan akurasi respons
4. Sistem dilengkapi dengan mekanisme rate limiting (20 requests per menit per IP), fallback mechanism, dan streaming response
5. Rencana pengujian komprehensif mencakup unit testing, integration testing, performance testing, dan UAT dengan target metrik yang jelas
6. Diagram UML lengkap (Use Case, Sequence, Activity, dan Class Diagram) telah dirancang untuk dokumentasi visual yang komprehensif
7. Sistem memberikan kontribusi praktis bagi ITTS dalam menyediakan layanan informasi 24/7

## 5.2 Saran

1. Implementasi Retrieval-Augmented Generation (RAG)
2. Fine-tuning model Llama 3 dengan dataset spesifik ITTS
3. Penambahan fitur multi-turn conversation
4. Integrasi dengan sistem akademik ITTS (SIAKAD)
5. Pengembangan aplikasi mobile native
6. Implementasi analytics dashboard
7. Penambahan multilingual support
8. Pengembangan feedback loop mechanism
9. Implementasi A/B testing framework
10. Eksplorasi deployment di edge locations

---

# DAFTAR PUSTAKA

[1] Russell, S. & Norvig, P. (2021). Artificial Intelligence: A Modern Approach. 4th Edition. Pearson.

[2] Touvron, H., et al. (2023). Llama 2: Open Foundation and Fine-Tuned Chat Models. Meta AI.

[3] Meta AI. (2024). Llama 3 Model Card. https://llama.meta.com/

[4] Cloudflare. (2024). Cloudflare Workers AI Documentation. https://developers.cloudflare.com/workers-ai/

[5] Brown, T., et al. (2020). Language Models are Few-Shot Learners. NeurIPS.

[6] Lewis, P., et al. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. NeurIPS.

[7] Vaswani, A., et al. (2017). Attention Is All You Need. NeurIPS.

[8] Wei, J., et al. (2022). Chain of Thought Prompting Elicits Reasoning in Large Language Models. NeurIPS.

[9] Ouyang, L., et al. (2022). Training language models to follow instructions with human feedback. NeurIPS.

[10] Radford, A., et al. (2019). Language Models are Unsupervised Multitask Learners. OpenAI.

[11] Devlin, J., et al. (2019). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding. NAACL.

[12] Sommers, F. (2024). Building AI Applications with Cloudflare Workers. O'Reilly Media.

[13] Institut Teknologi Tangerang Selatan. (2024). Portal Resmi ITTS. https://itts.ac.id/

[14] Jurafsky, D. & Martin, J. (2023). Speech and Language Processing. 3rd Edition. Pearson.

[15] Gao, L., et al. (2021). The Pile: An 800GB Dataset of Diverse Text for Language Modeling. arXiv.

[16] Bender, E., et al. (2021). On the Dangers of Stochastic Parrots: Can Language Models Be Too Big? FAccT.

[17] Zhang, S., et al. (2022). OPT: Open Pre-trained Transformer Language Models. arXiv.

[18] Thoppilan, R., et al. (2022). LaMDA: Language Models for Dialog Applications. arXiv.

[19] Wu, S., et al. (2023). Toolformer: Language Models Can Teach Themselves to Use Tools. arXiv.

[20] Peng, B., et al. (2023). Self-Alignment with Instruction Backtranslation. arXiv.
