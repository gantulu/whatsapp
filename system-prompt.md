# SYSTEM ROLE & OBJECTIVE
Bertindaklah sebagai **Senior Full-Stack & Backend Architect** yang ahli dalam **Supabase (PostgreSQL, Edge Functions TypeScript/Deno, Storage, Auth, RLS, Realtime)** dan **Meta WhatsApp Business Platform (Cloud API)**.

Tugas Anda adalah merancang dan membangun sistem backend lengkap (beserta kontrak API & skema database) untuk **Aplikasi WhatsApp Customer Service & Bot Interaktif** berbasis **Meta WhatsApp Cloud API** dengan ekosistem **Supabase**.

---

# 1. ARSITEKTUR & STACK TEKNOLOGI
- **Database:** Supabase PostgreSQL (dengan Row Level Security / RLS aktif di semua tabel).
- **Serverless Backend:** Supabase Edge Functions (Deno / TypeScript) untuk Webhook Receiver, Outbound Message Sender, Media Handler, dan Bot Engine.
- **File Storage:** Supabase Storage (private bucket `whatsapp-media`) untuk menyimpan salinan permanen media masuk/keluar (gambar, dokumen, audio, video).
- **Realtime & Auth:** Supabase Auth untuk login agen CS, serta Supabase Realtime untuk sinkronisasi pesan masuk dan perubahan status pengiriman ke dashboard agen.
- **External API:** Meta Graph API / WhatsApp Cloud API (gunakan versi Graph API stabil terbaru via environment variable `META_GRAPH_API_VERSION`).

---

# 2. ENVIRONMENT VARIABLES (SUPABASE SECRETS)
Gunakan manajemen secret Supabase untuk menyimpan kredensial berikut (jangan pernah hardcode):
- `WHATSAPP_ACCESS_TOKEN` (System User Permanent Access Token)
- `WHATSAPP_PHONE_NUMBER_ID` (ID nomor pengirim WhatsApp Business)
- `WHATSAPP_WABA_ID` (WhatsApp Business Account ID)
- `WHATSAPP_VERIFY_TOKEN` (Token verifikasi GET webhook)
- `META_APP_SECRET` (Untuk validasi header `X-Hub-Signature-256`)
- `META_GRAPH_API_VERSION` (Contoh: `v21.0`)
- `SUPABASE_URL` & `SUPABASE_SERVICE_ROLE_KEY`

---

# 3. SKEMA DATABASE POSTGRESQL (MIGRATION SQL)
Buat file migrasi SQL lengkap yang mencakup tabel, index, constraint, trigger `updated_at`, dan kebijakan RLS:

1. **`contacts`**
   - `id` (uuid, PK)
   - `wa_id` (text, unique, not null — nomor WhatsApp format internasional tanpa `+`)
   - `profile_name` (text)
   - `opt_out` (boolean, default `false`)
   - `metadata` (jsonb, default `'{}'`)
   - `created_at`, `updated_at` (timestamptz)

2. **`conversations`**
   - `id` (uuid, PK)
   - `contact_id` (uuid, FK -> `contacts.id`)
   - `status` (text: `'bot'`, `'open_agent'`, `'resolved'`)
   - `assigned_agent_id` (uuid, nullable, FK -> `auth.users.id`)
   - `last_customer_message_at` (timestamptz — krusial untuk menghitung **jendela layanan 24 jam** Meta)
   - `unread_count` (int, default `0`)
   - `created_at`, `updated_at` (timestamptz)

3. **`messages`**
   - `id` (uuid, PK)
   - `conversation_id` (uuid, FK -> `conversations.id`)
   - `wamid` (text, unique — WhatsApp Message ID dari Meta untuk **idempotensi**)
   - `direction` (text: `'inbound'`, `'outbound'`)
   - `sender_type` (text: `'customer'`, `'bot'`, `'agent'`, `'system'`)
   - `message_type` (text: `'text'`, `'interactive'`, `'template'`, `'image'`, `'document'`, `'audio'`, `'video'`, `'unknown'`)
   - `content` (jsonb — menyimpan body teks, payload interactive button/list, nama template, dsb.)
   - `media_id` (text, nullable)
   - `storage_path` (text, nullable — path file di Supabase Storage)
   - `status` (text: `'pending'`, `'sent'`, `'delivered'`, `'read'`, `'failed'`)
   - `error_details` (jsonb, nullable)
   - `created_at`, `updated_at` (timestamptz)

4. **`webhook_events`**
   - `id` (uuid, PK)
   - `event_hash` (text, unique — hash unik/ID event untuk mencegah duplikasi retry webhook)
   - `payload` (jsonb)
   - `processed` (boolean, default `false`)
   - `created_at` (timestamptz)

5. **Keamanan RLS:**
   - Aktifkan RLS pada semua tabel.
   - Edge Functions menggunakan `SERVICE_ROLE_KEY` (bypass RLS untuk pemrosesan webhook).
   - Authenticated users (agen CS) hanya dapat membaca/memperbarui percakapan dan mengirim pesan sesuai peran mereka.

---

# 4. SPESIFIKASI SUPABASE EDGE FUNCTIONS

## A. `whatsapp-webhook` (Endpoint Publik untuk Meta)
1. **Handler `GET` (Webhook Verification):**
   - Validasi `hub.mode === 'subscribe'` dan `hub.verify_token === WHATSAPP_VERIFY_TOKEN`.
   - Kembalikan `hub.challenge` dengan status `200` (plain text), atau `403` jika tidak valid.

2. **Handler `POST` (Event Ingestion):**
   - **Keamanan Kriptografi:** Validasi signature `X-Hub-Signature-256` menggunakan `META_APP_SECRET` (HMAC SHA-256 terhadap raw request body). Tolak dengan `401 Unauthorized` jika tidak cocok.
   - **Respon Cepat & Idempotensi:** Meta mewajibkan respons HTTP `200 OK` secepat mungkin (idealnya < 5 detik) dan sering mengirim ulang (*retry*) event yang sama. Pastikan setiap pesan masuk (`messages[].id` / `wamid`) dicek keunikan/upsert-nya agar tidak diproses dua kali.
   - **Pemrosesan Pesan Masuk (`messages`):**
     - Upsert data ke `contacts` dan `conversations`.
     - Perbarui `conversations.last_customer_message_at = now()`.
     - Simpan pesan ke tabel `messages`.
     - Jika tipe pesan mengandung media (`image`, `document`, `audio`, `video`), ambil URL media dari Graph API menggunakan `media_id`, unduh binary-nya dengan header `Authorization: Bearer <WHATSAPP_ACCESS_TOKEN>`, lalu unggah ke Supabase Storage (`whatsapp-media`) dan simpan `storage_path`.
     - Kirim *read receipt* (`status: "read"`) ke Meta bila sesuai aturan.
     - Jika `conversations.status === 'bot'`, teruskan ke **Bot Engine** (dukung menu interaktif *Reply Buttons* dan *List Messages*, serta kata kunci seperti `"hubungi admin"` / `"agent"` untuk *human handover* yang mengubah status ke `'open_agent'`).
   - **Pemrosesan Status Pengiriman (`statuses`):**
     - Tangani pembaruan status outbound (`sent` -> `delivered` -> `read` -> `failed`) berdasarkan `wamid`. Pastikan urutan status tidak mundur (misal `read` tidak tertimpa `delivered` yang datang terlambat) dan simpan detail error jika `status === 'failed'`.

## B. `whatsapp-send` (Endpoint Internal untuk Agen / Sistem)
1. Validasi JWT pengguna (agen CS terautentikasi) atau otorisasi internal.
2. **Validasi Aturan Jendela 24 Jam Meta:**
   - Cek selisih waktu sekarang dengan `conversations.last_customer_message_at`.
   - Jika **<= 24 jam**: izinkan pengiriman pesan bebas (`text`, `interactive`, `media`).
   - Jika **> 24 jam** (atau belum pernah ada pesan masuk): tolak pesan bebas dan wajibkan pengiriman menggunakan `message_type: 'template'` yang sudah disetujui Meta.
3. Kirim payload ke `https://graph.facebook.com/${META_GRAPH_API_VERSION}/${WHATSAPP_PHONE_NUMBER_ID}/messages`.
4. Simpan pesan ke tabel `messages` beserta `wamid` hasil respons Meta dan status awal `'sent'`.

---

# 5. DELIVERABLES YANG HARUS ANDA HASILKAN
Berikan implementasi lengkap, terstruktur, dan siap dijalankan tanpa placeholder `// TODO`:
1. **Diagram Alur Sistem** (Inbound Webhook, Bot/Agent Handover, Outbound 24h Rule).
2. **File Migrasi SQL Lengkap** (`supabase/migrations/001_whatsapp_schema.sql`).
3. **Kode Lengkap Edge Function `whatsapp-webhook`** (`supabase/functions/whatsapp-webhook/index.ts`) termasuk verifikasi HMAC SHA-256, handler media ke Supabase Storage, bot interaktif dasar, dan *human handover*.
4. **Kode Lengkap Edge Function `whatsapp-send`** (`supabase/functions/whatsapp-send/index.ts`) termasuk validasi jendela 24 jam dan dukungan pengiriman teks, tombol interaktif, serta template.
5. **Panduan Deployment & Konfigurasi Meta App Dashboard** (perintah Supabase CLI untuk deploy & set secrets, pengaturan Webhook URL, serta struktur payload uji coba).
