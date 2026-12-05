# ADR-023 — LIFFY satış çekirdeğinin LEENA'ya birleşmesi

Tarih: 2026-11-05 · Durum: KABUL (Suer; Sentez direktifi v3) · KB @ 02166e0

> **Ölçülen alanlar (CC, 5 Kas, Prompt 1):** LEENA `main` `5c4c34b` (canlı, donuk) · birleşme dalı `eliza-next` `8161678` (main'i
> içeren merge) → P4-KAPANIŞ `05bd86f` → B1-a `222ac41` · liffyv1 `10047ee` · liffy-ui `b78231b` · ell-docs taban `02166e0`.
> Envanter (`docs/audits/LIFFY_ENVANTER_2026-11-05.md`): LIFFY 36 canlı tablo (satış çekirdeği 7 · ortak 5 · madencilik-kampanya 24) ·
> 34 rota dosyası (satış çekirdeği 1: `quotes.js`, 31 uç) · 31 ekran (satış çekirdeği 2) · 3 kullanıcı · 3 teklif · son 90 günde
> kampanya 0, madencilik koşusu 0 · 80.855 kişi (taşınmaz).

Bağlam: 19 Haz 2026 kararı LIFFY'yi dış halka (satış/freelancer izolasyonu) olarak ayrı
DB + ayrı servis tutuyordu; LIFFY ↔ LEENA tek cross-DB sınırdı. Paket 3–4 sonunda köprü
(HMAC servis kimliği, outbox, convert_requests, fuar yayını) kuruldu ve maliyeti ölçüldü:
iki kimlik sistemi, iki katalog, iki yetki modeli, her yeni akış için yeni köprü.

Karar: LIFFY'nin satış çekirdeği (teklif, takip, e-posta alıp verme, kontrata çevirme,
katalog, müşteri/kişi) LEENA/ui2'ye taşınır. Madencilik, benzer firma bulma, kampanya
motoru, 80K kişi verisi bu adımda taşınmaz; LIFFY geçici madencilik/kampanya aracıdır.
Nihai kaderi envanter (LIFFY_ENVANTER) sonrası karar: içeri alınır ya da emekli edilir;
kalıcı olarak ayrı DB'de kalmaz, yeni köprü kurulmaz. Dış kullanıcı (freelancer, dış
acente) LEENA'ya girer: kapsam kendi/ekip/ofis/hepsi + finans görünmez — tek duvar budur,
testli (kriter: Sentez, B2).

Gerekçe: (a) e-posta itibarı ayrı uygulama/DB gerektirmez (tek uygulama, birden çok
SendGrid hesabı); (b) güven izolasyonu yetki matrisi + kapsamla sağlanır (B21–B42, YET);
(c) kod ayrılığı mimari gerekçe değildir.

Sonuçlar: çalışma biçimi YON-16 (staging-only; canlı donuk 5c4c34b; hotfix sınırı) ·
prompt planı: Prompt 1 = Paket 0 + B1 → Prompt 2 = B2 + B3 → Prompt 3 = Paket 5 →
kesim provası ×2 → kesim (kaba ufuk 4–6 hafta; B1 raporuyla düzeltilir) · DENEME-0
iptal; Elahe B1 kabul turuna katılır · tek giriş ve UI-1 ayrı iş olarak iptal ·
tasarım fazı kesimden sonra · SUPERSEDED: defter 19 Haz bloğu, yol haritası v5
§1.2–1.3, konsolide §1.1, bilgi mimarisi v3 LIFFY sahiplik satırları (v4'te
"kesime kadar") · köprü kodu kesime kadar durur, kesimde sökülür.

Kesim tasarımı (prova ile olgunlaşır): staging'i canlıdan tazele → prova → export
(YON-12) → merge → migration zinciri → ZOHO FARK PARTİSİ (4 Kas'tan kesime kadar
Zoho'ya girenler: yeni çekim + Paket 4 runner'ı artımlı koşu — SAPMA 14 tasarımı,
canlıda hiç koşulmadı, provada ölçülür; mutabakat) → deploy → doğrulama (TABAN'lar) →
LIFFY kapat. Teklif/AF dizisi LIFFY'nin son numarasının üstüne alınır. Geri alma:
Faz A restore + rollback.js. Prova ≥ 2 kez, canlının taze kopyasında.

> **Uygulama notu (CC, 5 Kas):** Prompt 1'in B1'i promptun kendi "SIĞMAZSA" kuralıyla bölündü — B1-a (katalog + müşteri) bu
> oturumda; B1b (teklif · send · sign · çevirme · kuyruk) Prompt 1b'de. LIFFY dizisinin canlı son değeri 100002 (envanter §8).
>
> **Kesim maddesi TEYİT (Sentez 5 Kas, karar 2 — B1-b, LEENA `c5ad2ee`):** "Teklif/AF dizisi LIFFY'nin son numarasının üstüne
> alınır" maddesi geçerli. LEENA dizisi kiracı başına sayaç satırıdır (`quote_sequences.last_value`, ilk numara 200000; biçim
> `Q<ofis ISO>-<dizi>`, AF = Q → A). Kesim adımı (migration zincirinden sonra, LIFFY kapanmadan önce, provada ölçülür):
> `UPDATE quote_sequences SET last_value = GREATEST(last_value, <LIFFY quote_af_seq son değeri>)` — LEENA'da o ana kadar açılmış
> numara varsa GREATEST onu korur. LIFFY tarihçesi LEENA `quotes` tablosuna taşınırsa kimlik uuid olduğundan çakışmaz (karar 3).

> **Kesim maddeleri (Sentez 5 Kas, Prompt 1b karar 5 = a + Prompt 2 REF-01 — CC, LEENA `b67b9fc`):**
> - **LIFFY tarihçesi içeri alınırsa eşleme:** iç yolda doğan kontratlarda `contracts.sales_owner_user_id` ve `company_id` (LIFFY soft-ref
>   uuid'leri) BOŞ kalır; sahip `source_quote_id → quotes.owner_user_id` ile türetilir (D2). LIFFY teklif tarihçesi LEENA `quotes`'a
>   taşınırsa: LIFFY kullanıcı → LEENA `users` (e-posta eşleşmesi, tekil olmayan elle) ve LIFFY firma adı → LEENA `companies` eşlemesi
>   kesim tasarımının ayrı adımıdır; eşleşmeyen satır sayacı mutabakata girer (RAP-02).
> - **ELIZA `core_*` kopyası kesimde EMEKLİ (REF-01):** referans verinin kanonik kaynağı LEENA tablolarıdır (`core_countries` ·
>   `core_sectors` · `languages` · `currencies` · `product_categories` · gider / gelir kategorileri). eliza-legacy'nin core_* kopyaları
>   kesimden sonra okunmaz (Paket 6 kapatma ile birlikte). Not: ADR-005 (ELIZA write policy) zaten SUPERSEDED; ADR-016 core_* ile
>   ilgisizdir (kampanya alıcı tamamlama) — Sentez'in "ADR-005/016" atfı 🔶 olarak soruldu.
>
> **Kesim maddesi (Suer 6 Kas — 061 ve büyük `email_queue`):** 061 `email_queue`'ya iki NULLABLE kolon (`reply_to`,
> `attachment_document_id` + `quote_documents` FK) ekler. Canlıda tablo büyük (Suer: ~570k satır / ~16 GB — bu turda canlı
> boyut CC tarafından ÖLÇÜLMEDİ). Staging ölçümü (6 Kas, salt okuma): 570.815 satır · toplam 3.123 MB (heap 115 MB; gerisi TOAST
> `html_content`) · FK `convalidated = true` · 059-061 tek runner işleminde (süre ölçülmedi). Kesimde: ADD COLUMN nullable (yalnız
> katalog) + FK doğrulama taraması (heap üzerinden; tablo kilidi ShareRowExclusive — worker yazımını o süre bekletir) süresi PROVADA
> ölçülür; uzunsa FK `NOT VALID` eklenir, `VALIDATE CONSTRAINT` ayrı adımda (kilit daha hafif) koşulur. Karar provada.
> **Teyit (Sentez 6 Kas, Prompt 3 KESİM NOTU):** provada süre ölçülür; **> 60 sn ise** FK `NOT VALID` + `VALIDATE CONSTRAINT` ayrı adım.
> **Prova raporunda ZORUNLU satır:** "061 `email_queue` FK süresi: … sn (karar: tek adım | NOT VALID + VALIDATE)".
>
> **Kesim maddesi (Sentez 6 Kas, Prompt 3 karar 3 = a):** klasik (organizer token'lı) giriş kullanıcıları kesimde ui2 girişine (`users`)
> geçer (SEM-05). Kesim tasarımına adım: **"klasik token'lı kullanıcı listesi + geçiş günü"** — kesimden önce canlıda klasik girişle
> çalışan kişilerin listesi (ad · e-posta · kullandığı ekranlar), her biri için `users` daveti + şablon, ve geçiş günü (o günden sonra
> klasik giriş yalnız EMS köprüsü — YET-02). Liste provada çıkarılır.
>
> **Karar 6 cevabı (Sentez 6 Kas):** core_* emekliliği yalnız **ADR-005**'i ilgilendirir; ADR-016'ya DOKUNULMAZ. "ADR-005/016" ifadesi
> Sentez hatasıydı (ölçülmeden ELIZA chat'ten alındı). Yukarıdaki maddedeki 🔶 kapandı.
>
> **Kesim notu (Prompt 3 — 062 / 063, CC, 6 Kas):** 062 yalnız kayıt defteri + sistem şablonu SATIRI ekler (veri değiştirmez). 063
> `email_queue`'ya `from_name text` (NULLABLE, varsayılansız, FK'sız → yalnız katalog; tarama yok) ekler; `quotes` / `contracts` /
> `accounts` / `offices`'e NULLABLE FK kolonları (yeni kolon tamamen NULL → doğrulama taraması tablo boyutunca, `email_queue`'ya FK YOK).
> Canlı `contracts` boyutu bu turda ölçülmedi (staging 3.934 satır).

>
> **Kesim maddeleri (Sentez 10 Kas — GUV, olay GUV-01; CC, eliza-next):**
> - **GUV-04 erişim logu + giriş kilidi (069) — kesim ÖNCESİ dilim, zincirle canlıya:** `access_log` · `auth_failures` · `security_events` (+2 tetikleyici)
>   + `security.read` (şablonsuz → Owner). 069 YALNIZ yeni tablo / tetikleyici / kayıt defteri satırı ekler; mevcut satıra dokunmaz (tarama yok). Yazım
>   web süreci içinde asenkron (log hatası isteği düşürmez); saklama (90 gün) + bildirimler `leena-email-worker`'da (worker `main`'den gelir → kesim
>   push'uyla başlar). Kesim günü env: `SECURITY_ALERT_EMAILS` worker servisinde (G34; tanımsızsa aktif Owner'lar alır). Yük ve büyüme PROVA-1
>   raporunda (canlı kopyadan).
> - **`JWT_SECRET` yenileme (kesim günü, Suer):** klasik organizer token'ı DB'ye bakılmadan doğrulanır → 17 Eyl–kesim arasında verilmiş her token (dış
>   hesap dahil, GUV-01) süresi dolana kadar (30 gün) geçerli kalır. Kesimde `JWT_SECRET` yenilenir → tüm oturumlar kapanır, herkes yeniden girer
>   (ui2 davetleri zaten kesim günü listesinde). Abonelikten çıkış imzası JWT'den bağımsız (SEM-07) → gönderilmiş e-postalardaki çıkış linkleri bozulmaz.
>   Faz A'da (21 Eki) bir kez yapıldı; aynı yol.
> - **GUV-02:** eliza-next'te `POST /api/auth/register` KALDIRILDI (404); canlıda hotfix 4'ün 403'ü kesime kadar kalır (SAPMA, defter). Yeni kiracı
>   yalnız Owner davetiyle (Admin › Organizations).
>
> **Kesim maddeleri (Sentez 11 Kas — UI-ÖNCE fazı, PAKET UI-TAM; CC, eliza-next):**
> - **070 + Y5 + YET-25 canlı davranışı kesimde DEĞİŞTİRİR:** (a) Project şablonu `contracts.read` (all) alır — Project kullanıcıları kontratları
>   görür (komisyon bölümü gizli kalır, ödeme yazamaz). (b) EMS / ziyaretçi uçları iç kullanıcıdan `operations.read` ister
>   (`middleware/emsGate.js`, `index.js` bağlamaları): kesimden sonra ui2 hesabıyla klasik EMS ekranlarını açan **Finance · Sales · Sales Operations**
>   şablonlu kullanıcı 409 alır — EMS kullanacak kişiye Project / Office Manager şablonu ya da `operations.read` ezmesi kesim günü davet listesinde
>   verilir. **Klasik organizer token'ı ETKİLENMEZ** (kanıt: `tests/test_ui_tam_access.js` G3 — kapılı uç kapısız ikiziyle aynı durum + aynı gövde;
>   G4 — anahtar / kimliksiz / bozuk token yolları aynen) → paylaşılan klasik hesap ve terminal akışı kesimde değişmeden çalışır.
>   070 yalnız 1 kayıt defteri satırı + 1 şablon satırı + `users.ui_theme` kolonu ekler (NULLABLE, varsayılansız — tablo taraması yok).
> - **Prototip katmanı kesimden ÖNCE kalkar:** `/design-preview/` bağlaması (`index.js`) + `design-preview/` dizini + ui2 kapı sayfası + `nav.json`
>   `topbar` öğesi faz sonunda silinir; kesim provası listesine "prototip yok" denetimi (canlıya gitmez — Sentez 11 Kas Y3).
>
> **Kesim maddeleri (Sentez 11 Kas — PAKET UI-TAM-2 + EK-1; CC, eliza-next):**
> - **Exhibitor e-posta zinciri VARSAYILAN KAPALI (kütük EXH-16 — EK-1 madde 2):** otomatik gönderim fuar başına AÇIKÇA açılır; migration hiçbir fuar /
>   kontrat için zincir başlatmaz; planlı tarihi geçmiş satır kendiliğinden gitmez (Send now + önizleme). Kesimde göçmüş fuar / kontratlara toplu
>   e-posta GİTMEZ; zincirin hangi fuarda açılacağı kesim günü listesine fuar fuar yazılır.
> - **071 + 072 (1. parça):** 071 yetkiyi DEĞİŞTİRİR — EMS / ziyaretçi uçlarında YAZMA artık `operations.write` ister (Project · Office Manager şablonlarında
>   var); kesimden sonra yalnız `operations.read` ezmesi verilmiş bir ui2 kullanıcısı EMS'te yazamaz (kesim günü davet listesinde yazacak kişiye şablon ya
>   da `operations.write` ezmesi). **Klasik organizer token'ı ve terminal akışı ETKİLENMEZ** (kanıt: `tests/test_ui_tam2.js` Y2 — kapılı uç kapısız ikiziyle
>   aynı durum + aynı gövde; `tests/test_ui_tam_access.js` G3 / G4). 072 yalnız şema ekler: `contracts`'a 4 NULLABLE, varsayılansız kolon (tablo taraması yok)
>   + yeni tablolar + iki referans tohumu; hiçbir fuar için anahtar / kural / zincir yaratmaz.
> - **Exhibitor Page (2. parça; 073):** (a) **sayfa anahtarı sırrı** — canlıda İLK anahtar doğmadan ayrı ortam değişkeni tanımlanır (yoksa oturum sırrından türer;
>   sır sonradan değişirse bütün linkler ölür); (b) **tıklama izleme** — exhibitor e-postalarında KAPALI olmalı (izleme linki sayfa anahtarını üçüncü tarafa taşır;
>   izleme linkinin adres parçasını koruyup korumadığı ÖLÇÜLMEDİ); (c) **dosya saklama** — exhibitor dosyaları veritabanında (tek dosya 15 MB · kontrat 150 MB);
>   tahmini büyüme yılda ~3–4 GB, tavanla ~45 GB → kesimden önce disk / saklama kararı; (d) **rozet formu** — her fuar için exhibitor rozet formu Expo settings'te
>   elle bağlanır (073 hiçbir fuara bağlamaz); bağlanmamış fuarda Badges bölümü kapalıdır; (e) canlıda echo bayrağı YOK → rozet QR e-postası klasik akışla gerçekten
>   gider, sistem e-postaları worker'la gider; (f) 073 yalnız NULLABLE bir kolon ekler.
> - **Sipariş + Payment (3. parça; 074):** (a) **sipariş kapıları** — extra equipment siparişi çekirdeğin kapılarından geçer: fuar SATIŞA AÇIK olmalı, ana kontratın
>   ofisi çözülmeli, bölge izin vermeli; kesimde satışa açılmayan fuarın exhibitor'ı sayfadan sipariş veremez; (b) **team kaydı** — aktif "team" temsilci kaydı ve
>   varsayılan oranı canlıda VAR olmalı (yoksa sipariş kapalı); (c) **banka bloğu** — Payment bölümü kontratın tüzel kişisinin "belgede göster" hesabını gösterir;
>   tüzel kişisi / belge hesabı olmayan kontratta banka görünmez (göçmüş kontratların tüzel kişi doluluğu kesimde ölçülür); (d) **kod** — canlıda echo bayrağı
>   yok: kod yalnız e-postayla gider → worker + gönderen doğrulaması şart; (e) 074 convert günlüğünün iki kısıtını genişletir (yeni adlar "v2"), satır değiştirmez.
> - **Zincir (5. parça; migration yok):** (a) **tik worker'da** — canlıda zinciri e-posta worker'ı işletir (5 dakikada bir; aralık worker ortamından
>   ayarlanır); anahtarı açık fuar yokken hiçbir şey yapmaz. Staging'deki süreç içi tik canlıda YOK (echo koşuluna bağlı). (b) **açılış sırası** — bir fuarın
>   zinciri, o fuarın kontratları göçtükten SONRA açılır: açılıştan önce doğmuş kontratların vadesi geçmiş satırları kendiliğinden gitmez (kişi "Send now" +
>   önizleme); açılıştan SONRA doğan kontratın e-postaları hemen gider — göç, zinciri açık bir fuara yapılırsa göçen her kontrata Welcome çıkar. (c) **gönderen
>   kutuları** — Project ve Finance kutularının canlıda gönderen doğrulaması (ILT-07); Payment Reminder Finance kutusundan gider. (d) **metinler** — yerleşik
>   metinler kodla gelir, kesimde tohum adımı YOK; metinler gözden geçirilmedi (EN uyarlama · FR; TR ve Build-up FR yok) → zincir açılmadan önce okunmalı.
>   (e) "Stuck" artık zincir Failed / Blocked'ı sayar: alıcı e-postası olmayan (göç) kontratlar ve ayarı eksik fuarların exhibitor'ları Stuck görünür.
> - **Pavyon (6. parça; migration yok):** göçmüş kontratlarda pavyon modu BOŞ, co-exhibitor kaydı YOK (Zoho'da karşılığı ölçülmedi) → pavyonlar kesimden
>   sonra elle işaretlenir, co-exhibitor'lar elle girilir. DIRECT'te eklenen co-exhibitor, zinciri AÇIK fuarda Welcome'ını kendiliğinden alır → pavyon girişi
>   zincir açılmadan önce ya da bunu bilerek yapılır.
> - Paketin diğer kesim maddeleri (worker · gönderen doğrulaması · sonraki migration'lar) parça kayıtlarıyla bu bloğa eklenir.
>
> **Kesim maddeleri (Sentez 23 Kas — PAKET KABUK-2; CC, eliza-next):**
> - **Sayfa anahtarı sırrı (T3):** Exhibitor Page anahtarları AYRI bir ortam değişkeninden türer (`EXH_PAGE_SECRET`, en az 32 karakter); oturum sırrından
>   TÜRETİLMEZ. Değişken yokken anahtarlı sayfalar ve uçları açılmaz (503) ve sunucu açılışta günlüğe yazar → kesim günü env listesine, web servisine.
>   Değer değişirse o güne kadar verilmiş bütün linkler ölür (linkler yeniden üretilir / gönderilir).
> - **Dizinler (075 — klasik tablolar):** ziyaretçiler · check-in'ler · e-posta kuyruğu üzerine üç dizin + `visitors.created_by` kolonu. Staging'de ölçülen
>   kurma süreleri: 1,3 sn · 0,3 sn · 4,1 sn (kurulurken tablonun yazımı kilitli) → kesimde migration zinciriyle, düşük trafikte. Canlı tablo boyutu
>   kesim provasında yeniden ölçülür.
> - **JIT kapalı:** uygulamanın veritabanı oturumları JIT kapalı açılır (kodla gelir; ayar / plan değişikliği YOK). Staging'in küçük planlı veritabanında fuar
>   listesi ucunun 8,4 sn'sinin 6,4 sn'si bu derlemeydi; kesimde canlı planda süreler yeniden ölçülür.
> - **Font dosyaları:** fontlar repodan gelir (10 aile, 74 dosya, ≈ 1,2 MB; hepsi açık lisans); kesimde tohum / dış bağlantı adımı YOK. Kurum ayarı tablosu
>   (077) boş başlar = varsayılan DM Sans + DM Mono; ui2 ve Exhibitor Page Google Fonts'a gitmez. Klasik sayfalar bu pakette değişmedi (hâlâ gidiyor).
> - **Menü düzeni (076):** kullanıcı satırında yeni kolon boş başlar = herkes A düzeninde; kişi hesap menüsünden değiştirir.
> - **Rol başına giriş (T7-2):** Finance → War Room · Project ve Office Manager → Ops Dashboard · Sales ve dış kullanıcı → My Work · Owner → War Room;
>   kural nav.json'da. Giriş için izin EKLENMEZ: rolün hedef sayfaya izni yoksa oturumun açabildiği ilk alana düşer → kesim günü davet listesinde
>   şablonlar buna göre gözden geçirilir.
> - **`visitors.created_by` + denetim (T7-3):** ui2 kullanıcı oturumundan eklenen ziyaretçi ve yapılan check-in denetim kaydına yazar; klasik akış
>   (organizer token · terminal) değişmez. Kolon 075'te, yalnız klasik tablolar varken eklenir.
> - **S2 dosya saklama yeri:** sınırlar 15 MB / dosya · 150 MB / kontrat; dosyalar veritabanında durur → saklama yeri kararı kesim ÖN KOŞULU (Sentez S2).
> - **Katalog kopyasının kaynağı (E3):** firma KİMLİĞİYLE çalışır; göçmüş kontratlarda firma bağı YOK (staging ölçümü: 3.953 ana kontratın 3.950'si) →
>   kesimden sonra göçmüş bir exhibitor'a "son onaylı kataloğundan kopyala" çıkmaz, Company › Catalogue sekmesi boştur; firma bağı ayrı iş (kuyruk).
> - **Prototip katmanı** (`/design-preview/`) font dosyalarını artık kendi kökenimizden alır; kesimden önce kaldırılması kuralı AYNEN.
>
> **Kesim maddeleri (Sentez 24 Kas — DİLİM ARALIK-1; CC, eliza-next):**
> - **E-posta günlüğü dizini (079 — klasik rapor ucu, karar S1):** `email_logs (visitor_id, status)`. Staging'de kurma süresi **9,2 sn** (733.953 satır · tablo
>   149 MB; kurulurken tablonun yazımı kilitli — runner tek işlem). CANLIDA tablo 3,1 GB (Sentez 24 Kas) → kurma süresi kesim penceresine yazılır; kesimde ÖNCE
>   canlı tablo boyutu ve kurma süresi ÖLÇÜLÜR, sonra uygulanır (düşük trafikte).
> - **Rapor işleminin bellek ayarı:** klasik raporun istatistik ifadesi kendi işleminde daha fazla sıralama belleğiyle koşar (varsayılan 32 MB; ortam değişkeni
>   `REPORT_WORK_MEM`); veritabanının / havuzun genel ayarı DEĞİŞMEZ. Canlı planda fuar boyutlarıyla yeniden ölçülür (staging'de en büyük sıralama 11 MB).
> - **JIT (teyit — Sentez 24 Kas):** uygulama oturumları JIT kapalı açılır (kodla). Kesimde ÖNCE canlı veritabanının JIT ayarı ve etkisi ÖLÇÜLÜR, sonra uygulanır.
> - **War Room / Expo Finance — canlıda yeniden ölçüm:** staging'de 2,1–2,3 sn (0,1 çekirdekli veritabanı) KABUL edildi; canlı planda yeniden ölçülür (hedef ≤ 2 sn).
>   Klasik rapor ucu: hedef ≤ 3 sn — staging'de altı büyük fuarın dördünde tutuyor (en büyük ikisi 4,6 · 5,5 sn); canlıda yeniden ölçülür.
> - **Kontrat ↔ firma bağı (karar S2) — kesim ÖN KOŞULU:** bağ Zoho kimliğinden kurulur (ad benzerliği YOK), GOC-06 "Accounts / Contacts göçü" dilimiyle birlikte;
>   önce ölçüm dilimi (kaç kontrat eşleşir, eşleşmeyen ne olur). O güne kadar ara çözüm: göçmüş kontratta alıcıyı project team elle girer; ekranda
>   "No company link (migration)" işareti; sayaç Admin › Migration'da (staging: 3.953 ana kontratın 3.950'si bağsız).
> - **Proje ekibi kaydının komisyon oranı (EK madde 9):** oranı Owner (ya da temsilci düzenleme yetkisi olan rol) EKRANDAN girer — kodda / migration'da oran yok.
>   Oran değişikliği ileriye dönüktür: girildiği anda o kaydın kendi oranı olmayan mevcut kontratlarına YÜRÜRLÜKTEKİ (eski) oran yazılır (staging'de 93 kontrat);
>   canlıda oran girilmeden ÖNCE o kaydın kendi oranı olmayan kontrat sayısı ve hak ediş toplamı ölçülür, girdikten sonra hak ediş toplamının değişmediği doğrulanır.
> - **Payment Reminder varsayılan metni (080):** migration her kiracıya EN + FR şablon satırı ekler (satır varsa dokunmaz). Metin tutar + vade + link taşır; banka
>   bilgisi yok. Kesimden önce metin (EN / FR; FR'deki üç ek taslak) gözden geçirilir.
> - **Çıkış listesi (078):** boş doğar; kesimde ek adım yok. Dağıtım ile migration arasındaki pencerede oturumlar eskisi gibi çalışır (liste yokken çıkış yalnız
>   tarayıcıyı temizler).
>
> **Kesim maddeleri (Sentez 24 Kas — DİLİM TUR-1a; CC, eliza-next):**
> - **İleri tarihli ödeme (tur listesi Kural 4 — TAH-06):** "kayıtlı ödemenin tarihi gelecekte olamaz". Staging ölçümü (24 Kas): **1** kayıt, Zoho göç partisinde
>   (kaynak veride tarih ileri). Ödeme kaydı değiştirilemez → düzeltme KESİMDE, göç verisinde: kesimden ÖNCE canlı kaynakta ileri tarihli ödemeler SAYILIR, her
>   biri kaynakta düzeltilir ya da gerekçesiyle listelenir; kesimden sonra Admin › Migration "Payments dated in the future" sayacı 0 olmalı. Ödeme girişine
>   doğrulama eklenmesi ayrı karar (bugün yok).
> - **Makbuz bildirimi ↔ ödeme bağı (EXH-21):** bağ yok; "Confirmed" üretilmiyor, bildirim "Received — being checked" okunuyor. Bağ (Matched) kararı kesimden önce
>   verilirse şema adımı kesim zincirine girer; verilmezse kesimde ek adım YOK.
> - **Liste Columns seçimi (081):** `user_list_prefs` boş doğar (satır yazmaz); kesimde ek adım yok. 081'den önce liste otomatik sütun düzeniyle çalışır.
> - **Liste sıralaması:** sıralama anahtarı veritabanının karşılaştırma ayarından bağımsız (harf katlama kodda) → canlı veritabanının ayarı farklı olsa da sıra aynı;
>   canlıda ayar ÖLÇÜLMEDİ, ölçülmesi gerekmiyor. Süre: Agents / Suppliers listeleri ve agent sayfasının "Contracts sold" bölümü canlı planda yeniden ölçülür.
> - **Exhibitor e-postalarında tarih:** bütün tarihler tek biçimlendiriciden ("2 Dec 2026"), gönderilen metnin dilinde. Kiracının kendi şablon satırında elle
>   yazılmış tarih varsa (Payment Reminder satırı dahil) kesimden önce gözden geçirilir.
>
> **DİLİM TUR-1b (24–25 Kas; Sentez 24 Kas 21:40 — S1 · CC 🔶3 · Kuyruk) — kesim maddeleri ve salt okuma ölçümleri:**
> - **Lead scanner (S1) — canlıda kullanım ölçümü (25 Kas, canlı salt okuma):** `exhibitor_leads` tablosunda TOPLAM 1 kayıt — fuar 3 (klasik ekranın koduna gömülü fuar;
>   Şubat 2026 edisyonu), 1 firma, tek gün. Başka fuarda kayıt YOK. Klasik ekran fuarı koddan okur → yeni bir fuarda kullanılacaksa önce ziyaretçi tarafında düzeltme
>   (kuyruk); ui2 o fuar dışında bağı pasif gösterir. Kesim provasında ölçüm yinelenir.
> - **İleri tarihli ödeme (TAH-02 / TAH-06) — ters kayıt:** staging ölçümü (25 Kas): sunucu günü + 1'den ileri tarihli 1 ödeme — göçle geldi, ters kaydı YOK. Kesimde: ödeme
>   ters kayıtla kapatılıp doğru tarihle yeniden girilir (ya da Zoho'da düzeltilip fark partisiyle gelir) — karar kesim tasarımında; yeni giriş kuralı (TAH-02) göç yolunu
>   ETKİLEMEZ, o yüzden sayaç (Admin › Migration "Payments dated in the future") kesim günü 0 olmalı.
> - **Göç kontratlarında m²:** staging ölçümü (25 Kas, 3.947 göç kontratı): m² alanı BOŞ (NULL) **5** kontrat (3 fuar; 2021–2022; beşinin de satır kalemi var) · m² **0** olan
>   **570** kontrat (alan dışı sayılır — m² toplamına 0 girer) · dolu 3.372. "Ekip kaydı 514 kontrat / 61 m²" gözlemi bu 0'lardan gelir. Kesim öncesi: 0 olanların gerçekten
>   alan dışı mı yoksa Zoho'da m² girilmemiş mi olduğu örnekle bakılır (karar Sentez'in); 5 boş kayıt elle tamamlanır.
> - **082 (`users.ui_expo_id` · `users.ui_expo_filter`):** yalnız kolon ekler, satır yazmaz; kesimde zincirle. Seçim kullanıcıya özeldir — kesim günü ek adım yok.
> - **Klasik rapor ucu (CC 🔶1 = b):** tarih süzgeci + oran taşması düzeltmesi eliza-next'te; canlıda hotfix YOK — kesimle gider. O güne kadar canlıda tarihli istek 500 verir.
> - **Sales › Mail:** liste yalnız oturum sahibinin gönderdiklerini gösterir; gelen e-posta / zincir cevabı yazan yol yok (🔶 TUR-1b raporu) — kesimde beklenti buna göre.
>
> **DİLİM ARALIK-2 (26 Kas; Sentez 26 Kas "… DİLİM ARALIK-2 KRİTERLERİ" + 09:20) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: hüküm yokken canlıdan okunmaz):**
> - **083 (oran doldurma — veri):** kesim zincirinde koşar; oranı boş rol-satırlarını temsilci kaydının O GÜNKÜ varsayılanıyla doldurur. Staging'de doldurma öncesi / sonrası
>   toplam hak ediş, temsilci ve kontrat × rol kırılımı EŞİT çıktı (2.793 rol-satırı). Kesimde: doldurmadan ÖNCE ve SONRA toplam hak ediş + TABAN / TABAN-2 ölçülür, eşitlik
>   kesim raporuna yazılır; varsayılanı da boş kayıt varsa doldurulmaz, "rate missing" sayacında görünür (staging: 0). 083'ten SONRA varsayılan değiştirmek eski kontratı
>   etkilemez (MOT-06) — kesimden önce canlıda varsayılanı değiştirilecek kayıt varsa sırası buna göre.
> - **084 (havuz payları — yalnız şema):** satır yazmaz. Kesim günü havuz "Unallocated 100%" doğar; payları kesimden SONRA Owner girer (değerler kişiye özel — GUV-08;
>   geçerlilik bugün ve sonrası: geçmiş ödemeler dağıtılmaz). Üye olacak kişilerin internal agent kaydı yoksa Owner açar. Ekip kaydına yazılmış ESKİ payout canlıda var mı
>   ölçülmedi (staging: 0) — provada sayılır; varsa dokunulmaz, raporlanır; yeni payout ekip kaydına yazılamaz (MOT-08).
> - **085 (tek şablon deposu — şema + veri):** kodun yerleşik metinlerini tohumlar ve canlıda BULDUĞU satırları taşır (organizatörün exhibitor şablon satırları · quote
>   e-postası satırları). Canlıdaki satırlar ölçülmedi: biri elle düzenlenmiş ve bilinmeyen / tek süslü yer tutucu taşıyorsa taşımadan sonra o e-posta GÖNDERİLMEZ (satır
>   "Blocked", ad yazılı) — kesimden hemen sonra Admin › Templates gözden geçirilir. Provada: migration bildirimindeki sayılar (organizatör · şablon · metin · taşınan · tek
>   süslü kalan = 0) ve bir SAMPLE kayıtla önce / sonra önizleme eşitliği yinelenir. Otomatik zincir açık bir fuar varsa geçişte kuyruk sayısı önce / sonra ölçülür
>   (staging: değişmedi, çift gönderim 0). Eski iki tablo kaldırılmaz. `email_worker.js` (canlıda zincir tiki) aynı depodan okur — worker aynı dağıtımla güncellenir.
> - **086 (selam — veri):** Payment Reminder'ın sabit selam satırını kişi adına çevirir (yeni sürüm); yalnız satır aynen duruyorsa. Canlıda metin düzenlenmişse dokunmaz.
> - **087 (bildirim ↔ ödeme — yalnız şema):** satır yazmaz, eşleştirme yapmaz. ⚠️ Davranış değişir: "Mark as checked" ile kapatılmış bildirimler kesimden sonra yeniden AÇIK
>   sayılır (Finance › Collections › "Receipts to check"te görünür; katılımcının Payment durumu "receipt being checked" olur → o katılımcıya Payment hatırlatması gitmez).
>   Kesimden sonra Finance bu bildirimleri ödemesine eşleştirir ya da reddeder. Kaç bildirim olduğu provada sayılır (staging: 1).
> - **Mail "All sent" (Owner) · Expo Finance / Expo budget başlık seçicisi · fuar etiketi:** şema / veri yok; kesimde ek adım yok.
> - **Dağıtım → migration arası:** 083–087'nin her biri için kod eski şemayla çalışır (oran: eski satırlar "rate missing" görünür — 083 hemen koşulur · havuz: paysız motor ·
>   şablon: eski yerlerden okur · bildirim: eski kural). Sıra yine: dağıt → migrate (dry-run → apply → "nothing").
>
> **DİLİM SATIŞ-1 (26–27 Kas; Sentez 26 Kas 16:30 "… DİLİM SATIŞ-1 KRİTERLERİ" + EK-1 23:55) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Migration 088–097 (yalnız koşucu; staging'de uygulandı, canlıda YOK):** 088 şablon arşivi · 089 fuarda "sample" işareti · 090 kişi defteri (kişi firmasız olabilir · sahip ·
>   do-not-contact · kişi × fuar · olaylar · transfer istekleri · segment · içe alma masası) · 091 saklı sıralama / arama anahtarları · 092 iki katman · sektör · kanal (kiracı başına 7
>   satır tohumlanır) · 093 çıkış anahtarları + "Web form thank-you" varsayılan şablonu · 094 yazışma / ileti tabloları, iletişim günlüğünde kişi hedefi, kuyrukta gönderen + başlık
>   alanları · 095 web formları + ülke → ofis tablosu (beş satır tohumlanır; kişiler boş) · 096 kampanya tabloları, kullanıcı hakkı, ofis saat dilimi / hafta sonu · 097 Home fuar
>   seçimi + üç indeks. Sıra: dağıt → migrate (dry-run → apply → "nothing"); her biri için kod eski şemayla çalışır (uçlar "not migrated" der). 091 ve 092 kişi tablosunun
>   BÜTÜNÜNDE anahtar / indeks kurar — göçten SONRA koşulursa süre hacimle büyür (yerel 634.020 kişide ölçüm: rapor).
> - **DNS + sağlayıcı (GİDEN):** satışçının KENDİ adresinden gönderim için satışçı adreslerinin domaini sağlayıcı hesabında doğrulanmalı (bugün: doğrulanmış DEĞİL; domainin
>   herkese açık politikası "reject · sıkı hizalama" → doğrulanmadan o domainden çıkan e-posta alıcıda reddedilir). Gereken kayıtlar: sağlayıcının domain doğrulamasında VERECEĞİ
>   üç CNAME (iki DKIM seçicisi + dönüş yolu alt alanı). O güne kadar uygulama sistem adresinden gönderir, cevap adresi satışçıdır (gönderen tablosunun 3. satırı). Ortam ayarı:
>   `SALES_VERIFIED_DOMAINS`.
> - **DNS + sağlayıcı (GELEN — cevabın ELIZA'ya dönmesi):** bir cevap alt alanı için MX kaydı (sağlayıcının gelen sunucusuna) · sağlayıcıda o alt alan için Inbound Parse kaydı →
>   `/hooks/mailbox/inbound` · gelen uç için İMZA politikası (açık anahtar `SALES_INBOUND_PUBLIC_KEY`) · olay bildirimi (kalıcı geri dönüş) → `/hooks/mailbox/events`, imzalı
>   (`SALES_EVENTS_PUBLIC_KEY`) · ortam ayarı `SALES_INBOUND_DOMAIN`. Bugünkü tek Inbound Parse kaydı klasik EMS ucuna gider — DOKUNULMAZ; yeni kayıt AYRI alt alanda. Anahtar
>   tanımlı değilken iki uç KAPALIDIR (503). Sağlayıcı belgelerinde yazmayanlar (imza eğrisi · zaman toleransı · 4xx'te yeniden deneme · Message-ID'nin korunması) provada ölçülür.
>   "Domain YOK · gelen VAR" durumunda cevabın nereye döneceği Sentez kararı (rapor 🔶).
> - **STAGING'de gelen ucun açılması:** bu dilimde YAPILAMADI (staging servisine ortam ayarı yazma izni verilmedi) → staging'de "cevap doğru kişiye bağlandı" kanıtı yok;
>   testte ölçüldü. Prova öncesi staging servisine dört ayar (SAMPLE değerlerle) yazılır ve sahte gelen ile yinelenir.
> - **Zoho embed → ELIZA formu:** kesimde her fuar sitesindeki form gömme kodu ELIZA'nın form sayfasıyla değişir (Suer / web ajansı); fuar başına site adresleri (köken listesi)
>   Expo settings › Web forms'a yazılır. Sitelerdeki formları bugün Zoho'ya yazan araç BİLİNMİYOR (Keşif) — bulunmadan kesilmez. Kurumsal (fuarsız) form ELIZA'da YOK.
> - **Ülke → ofis tablosu:** beş satır tohumlu, KİŞİLER BOŞ, Türkiye satırı yok ("diğer" satırı ofissiz — "Merkez (International)" ofis kaydının karşılığı belirsiz). Kesimden
>   ÖNCE Suer doldurur; dolana kadar her web talebi yöneticinin Unassigned kuyruğuna düşer.
> - **GOC-ALICI (GOC-09):** aktarım yolunda kontak ADI var, E-POSTASI yok (ölçüm §0.7) → dışa aktarıma alan eklenmeden hüküm uygulanamaz; yaklaşan 5 fuarın 32 aktif kontratının
>   32'sinde alıcı boş (staging). Provada: dışa aktarımın alan listesi + alıcısı dolan kontrat sayısı.
> - **Transfer çiftleri (SEM-06 eki):** Zoho'daki "Transferred Out" ↔ "Transferred In" kontratları kesimde eşlenip bağlanır; 41 çıkış / 18 giriş farkı provada ölçülür. Bu dilimde kod yok.
> - **"Bakılmış" bildirim sayısı (EXH-21 eki — S2):** açık kalır, otomatik kapanmaz; provada sayılır, 50'yi geçerse Sentez'e dönülür (staging: 1).
> - **Havuz payları (MOT-07 eki):** staging'e GİRİLMEZ; kesimden SONRA canlıda Owner girer.
> - **E-posta kopyaları:** kişi = e-posta (tekil). Göçte aynı adresi taşıyan kayıtlar BİRLEŞTİRİLİR (kural: kesim tasarımında). Staging §0 ölçümü: kişi 8 (hepsi SAMPLE), kopya 0 — gerçeği
>   göstermez; Zoho / canlıdaki kopya sayısı provada ölçülür.
> - **Zoho lead'leri (GOC-10):** hepsi taşınır. Sıra: (1) opt-out listesi İLK ("Do not contact · requested removal", kaynak notu "Zoho opt-out") · (2) Lead Status eşlemesi (göç
>   başlangıcı — Suer provada onaylar) · (3) Lead Source → kanal tablosu (SAT-07; boş kaynak kararı Suer'de) · (4) "Interested Exhibitions" → kişi × fuar (yılsız değer fuar
>   ailesinin en yakın gelecek edisyonuna) · (5) "Data" modülü → lead katmanı, kaynak "Data entry (remote)", notlar iletişim günlüğüne. **Sahip atama kuralı HÜKÜMSÜZ** (Zoho
>   sahibi ELIZA kullanıcısına nasıl eşlenir; eşlenmeyen kayıt sahipsiz mi) — provadan önce Sentez.
> - **EK-1 madde 7 (Keşif'in açık maddeleri):** kontrattaki "Comission Paid" tutarları ↔ Expenses komisyon giderleri çift kayıt mı (ölçüm) · göçmüş extra equipment kontratlarının
>   ana kontrat bağı · tipi boş / "Unknown" 3 200 firmanın bağlı kontrat / quote sayımı · Transferred Out / In çiftleri · Companies'in tipe göre dağıtımı.
> - **Günlük hak:** varsayılan 500 / kullanıcı / gün (ayar). Canlıda son 30 günün kullanıcı başına en yüksek günlük gönderimi ÖLÇÜLMEDİ (staging §0.6: 16 — SAMPLE tohumlama, gerçek
>   kullanımı göstermez); provada ölçülür, varsayılan ona göre teyit edilir. Sağlayıcıda günlük tavan yok (aylık plan). Ofislerin saat dilimi ve hafta sonu günleri Suer'den (boşsa ülkenin saat dilimi · Cmt + Paz).
> - **Zamanlayıcı:** kampanya tiki canlıda e-posta işçisinde koşar (`email_worker.js` — aynı dağıtımla güncellenir; bugünkü işleri değişmedi); staging'de süreç içi tik.
> - **Vekil zinciri:** hız sınırlarının güvendiği istemci adresi "bizim bir vekil atlamamız var" varsayımıyla okunur (staging'de ölçüldü). Canlı platformun atlama sayısı provada
>   ölçülür; farklıysa `TRUSTED_PROXY_HOPS` ile ayarlanır (kod değişmez).
> - **Web form imza anahtarı:** `WEBFORM_SECRET` yoksa anahtarlı sayfaların sırrından türetilir; canlıda ayrı değişken verilmesi önerilir (Sentez kararı — rapor).
> - **Canlı Node sürümü:** yeni kod yerelde Node 20'de sınandı; canlı servisin sürümü ÖLÇÜLMEDİ (provada).
> - **Sabit bırakılan iki parametre (YON-22 notu):** oran eşiği 20 gönderim · web talebi SLA'sı 7 takvim günü — hükmün sayıları, kodda tek sabit; ayar ekranı açılmadı.
> - **Kapatılmamış güvenlik bulgusu: 5 adet — ayrıntı raporda.**
>
> **DİLİM KATALOG+QUOTE · 1. AŞAMA (28 Kas →; Sentez 28 Kas 10:05 + EK-1 15:30 + EK-2 22:40 + 23:10) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Güvenlik bulguları (GUV-09 — ayrıntı YALNIZ LEENA özel deposunda `docs/security/`):** #1–#5 staging'de KAPALI (28 Kas), canlıda kesimle kapanır (Suer 28 Kas: ara yama yok).
>   **#1'in canlı ayarı:** kesimden ÖNCE sağlayıcı tarafında ve canlı servisin ortamında yapılacak bir ayar var; ayarlanmadan kesilirse klasik "ziyaretçi cevabını organizatöre ilet"
>   özelliği DURUR. **#2:** kesimde ölçülecek bir ayar değeri var (SATIŞ-1 bloğundaki ölçüm maddesiyle aynı ölçüm). **#3:** kesimden ÖNCE ölçülecek bir etki var
>   (ne olduğu `docs/security/`'de). **#5:** kodla gelir, ayrı iş yok. **#6 — AÇIK** (28 Kas; #4 kapatılırken bulundu; hüküm bekliyor).
> - **P2 — teklif sayfası (28 / 29 Kas):** migration 098 kesimde koşar (yalnız şema: teklife iki alan + kilit tetikleyicisi). **Tüzel kişiler, ofis varsayılanları ve belge
>   hesapları canlıda GİRİLİR; girilmeden Send 422 verir.** Kesimde ölçülecek: canlıdaki tüzel kişisiz AÇIK taslak sayısı (Send'e basınca 422 alırlar; tüzel kişi taslakta seçilir).
>   Kesimden sonra gönderilen teklifin kontratı ödeme PLANIYLA doğar (teklifin koşullarından); önce gönderilmişlerin kontratı bugünkü gibi plansız doğar. Staging'deki
>   "[SAMPLE] …" tüzel kişi / belge hesabı / satıcı kayıtları canlıda OLMAYACAK (uygulama ucundan girildi; migration'da tohum yok).
> - **P3 — Application Form (29 Kas):** migration 099 kesimde koşar (yalnız şema: belge metinlerinin tüzel kişi bağı + kaşe görseli tablosu). **AF metinleri canlıda GİRİLİR:** her
>   tüzel kişi için "AF agreement conditions" (Admin › Templates › Documents; EN zorunlu, FR / TR isteğe bağlı — yoksa EN basılır); girilmeden o tüzel kişinin teklifi GÖNDERİLEMEZ
>   (422). "AF short terms" isteğe bağlı. **Kaşe / imza görselleri canlıda yüklenir** (Admin › Reference data › Legal entities; yoksa Organizer kutusu boş basılır). Staging'deki
>   "[SAMPLE] …" metinler ve SAMPLE görsel canlıda OLMAYACAK. PDF tarayıcıyla üretilmiyor (kendi yazıcımız, font dosyaları repoda) → canlıda ayrıca doğrulanacak bir PDF motoru yok.
>   Kesimden önce gönderilmiş tekliflerin "Quotation-…" belgeleri olduğu gibi kalır; kesimden sonraki her Send "Application-Form-…" üretir.
> - **P4 — Proforma Invoice (29 Kas):** migration 100 kesimde koşar (donmuş belge tablosu proformayı da tutar; `proformas` tablosu; her organizatöre "Proforma e-mail" başlangıç
>   şablonu — Owner metni Admin › Templates'te gözden geçirir). Proforma, tüzel kişi + o tüzel kişinin "belgede göster" hesabını ister (P2 maddesindeki canlı girişle aynı).
>   **Göçmüş kontratlar (staging ölçümü, canlıda yeniden ölçülür):** teklifi olmayan 3.950 kontratın 3.948'inde numara olağan kalıba uymuyor → proforma numarası
>   `PF-<kontrat numarasının tamamı>-<n>`; tüzel kişileri yok → ofis varsayılanından gelir (kontratın ofisi = satıcı kaydının ofisi) — yani **ofis varsayılan tüzel kişileri
>   girilmeden göçmüş kontratlarda proforma üretilemez**; satıcı kaydı / ofisi olmayan kontrat (staging'de 1) 422 alır. Staging'deki SAMPLE proformalar canlıda OLMAYACAK.
> - **P5 — "Quote signed" iç bildirimi (29 Kas):** migration 101 kesimde koşar (alıcı ayarı sütunu + teklif başına tek bildirim kaydı; ayar YAZILMAZ — her organizatör
>   varsayılanla başlar: etkin Owner kullanıcıları). **Kesimden sonraki ilk imzadan itibaren Owner'lara GERÇEK e-posta gider** (canlıda echo yok) → alıcı kümesi kesimden ÖNCE
>   gözden geçirilir (Admin › Organization › Sales settings › "Quote signed → recipients"). E-postadaki bağlantı ürünün izinli köken listesinden gelir; canlı alan adının listede
>   olduğu kesimde doğrulanır (YON-23 — ölçülmedi). Kesimden önce imzalanmış teklifler için bildirim ÜRETİLMEZ (kayıt yalnız yeni imzada yazılır).
>
> **DİLİM KATALOG+QUOTE · 2. AŞAMA (30 Kas →; Sentez 30 Kas 12:40) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Güvenlik (GUV-09 — ayrıntı YALNIZ LEENA özel deposunda `docs/security/`):** **#6 staging'de KAPALI (30 Kas)**, canlıda kesimle kapanır — ayar gerekmez; kesim sonrası
>   doğrulama adımı `docs/security/`'de. (1. aşama bloğundaki "#6 — AÇIK" sözünün güncel hali budur.)
> - **P6a — kullanıcının iş alanları (30 Kas):** migration 102 kesimde koşar (yalnız şema: bağlı yönetici · dil · unvan · telefon · imza; bağlı yönetici kuralları veritabanında).
>   **Canlıda Owner girer:** bağlı yönetici atamaları (Teambox'ın kimi göreceğini bu belirler) · unvan / telefon / dil · kişi başı günlük e-posta hakları · satış takımları (takım,
>   bağlı temsilci kaydının alanıdır — kullanıcıya temsilci kaydı bağlanmadan takım yazılamaz). Atama yapılmadan hiçbir kullanıcının takımı yoktur (herkes yalnız kendini görür).
>   Belgedeki "Your contact" telefonu kullanıcı kaydındaki telefondur — girilmeden o parça basılmaz. Staging'deki SAMPLE atamalar canlıda OLMAYACAK.
> - **P6b — kurum saat dilimi + belge günü (30 Kas):** migration 103 kesimde koşar (yalnız şema: tek ayar alanı; satır yazmaz). **Kesimden sonra gönderilen her Application Form'un ve
>   üretilen her proformanın tarihi, teklifin OFİSİNİN günüdür** (sunucunun günü değil); kesimden önce donmuş belgeler değişmez. Sıra: ofisin saat dilimi → ofis ülkesinin saat
>   dilimi → kurum varsayılanı (ayar; boş = Europe/Istanbul). **Canlıda gözden geçirilir:** kurum varsayılan saat dilimi (Admin › Sales settings) · altı ofisin saat dilimi (Suer'in
>   görevi; boş kalan ofis ülkesinden çözülür). Kampanya günü (hak sıfırlama · hafta sonu) aynı kuralı kullanır: ofissiz kullanıcı artık UTC'de değil kurumun gününde.
> - **P6c — belge verisi (30 Kas):** migration 104 kesimde koşar (yalnız şema: firma kartına adres · şehir · posta kodu · telefon; tüzel kişi logosu tablosu — satır yazmaz; faks alanı
>   YOK). **Canlıda Owner yükler:** her tüzel kişinin LOGOSU (Admin › Reference data › Legal entities › Logo; PNG / JPEG, en çok 1 MB) — yüklenmeden antet yalnız metindir.
>   **Zoho göçü (KOD YOK — kesim maddesi):** Zoho Companies "Billing Street / City / Phone" alanları firma kartının adres / şehir / telefon alanlarına taşınır (posta kodu Zoho'da
>   ayrı alan değilse boş kalır); taşınmayan firmada Application Form'un Address / Telephone kutuları boş basılır, proforma "Bill to" adresi formda elle yazılır. Kesimden önce donmuş
>   belgeler değişmez; kesimden sonra gönderilen her Application Form'da Fax kutusu yoktur.
> - **P6d — Teambox (30 Kas):** migration YOK. **Kesimden sonra:** bir kullanıcının Teambox'ı (takımının yazışmaları · gönderdikleri · kampanyaları · kişileri — salt okuma) ancak
>   Owner o kullanıcıya bağlı kişileri atadıktan sonra dolar (P6a maddesi); atama yapılmadan yalnız Owner'ın Teambox'ı vardır (herkes). Owner'ın Mail'indeki "All sent" girişi
>   Teambox › Sent olur (aynı satırlar; eski adres çalışır). Owner her kampanyayı duraklatıp durdurabilir; zincirdeki yönetici yalnız okur. Owner olmayan "satış yazma: all"
>   kapsamlı kullanıcı Mail ve Campaigns'te başkasının kaydını OKUMAZ (zincirine bakar) — o rolde biri herkesi okuyacaksa Sentez hükmü gerekir.
> - **P6e — küçükler (30 Kas):** migration 105 kesimde koşar (yalnız VERİ: "Quote e-mail" şablonunun konusu hâlâ eski varsayılana eşitse üç dilde YENİ SÜRÜM — "Application Form /
>   Bulletin d’inscription / Başvuru Formu …"; Owner'ın canlıda değiştirdiği konuya dokunmaz; eski sürüm durur). **Kesimde gözden geçirilir:** fuarların "satışa açık" işareti —
>   New campaign ve Imports "For expo" seçicileri yalnız satışa açık VE bitmemiş fuarları gösterir; işaretli fuar yoksa seçici BOŞ kalır. İç kullanıcının Sales menüsünde
>   "Companies" girişi yoktur (firma listesi Data › Companies sekmesi); dış kullanıcıda giriş durur.
> - **P6f — kota (30 Kas):** migration 106 kesimde koşar (yalnız şema: üç ayar alanı + frenli kampanya işareti + bir indeks; satır yazmaz — ayarlar boş kalır ve varsayılan okunur:
>   günlük tavan 10.000 · fren %5 · en az 20 gönderim). **Canlıda Owner gözden geçirir:** üç ayar (Admin › Sales settings). **Kesimde dikkat — yayın geçişi:** yeni kod canlıya
>   çıktıktan sonra kapanmakta olan ESKİ örnek bir zamanlayıcı adımı daha atabilir (staging'de ölçüldü: ~70 sn sonra, eski kodla — tavansız). Kampanya gönderen süreç canlıda ayrı
>   bir süreçse (e-posta işçisi) o da yeni kodla yeniden başlatılmadan tavan / fren İŞLEMEZ → kesim sırası: (1) iki süreç de yeni kodda, (2) migration 106, (3) eski örnekler
>   kapandıktan sonra kampanyalar başlatılır. Frenle duran kampanyayı yalnız Owner açar.
> - **P6g — adreslerim (30 Kas):** migration 107 kesimde koşar (yalnız şema: kullanıcının gönderen adresleri + kod isteği sayacı + kampanyanın gönderen adresi alanı; satır yazmaz).
>   Kesimden sonra her kullanıcı yalnız HESAP adresiyle başlar; ek adresini kendisi ekler ve o adrese giden kodu yazar — **canlıda kod e-postası gerçekten GİDER ve yanıtta kod
>   DÖNMEZ** (yanıttaki kod yalnız staging'in park kipindedir). **Kesim öncesi DNS:** bir adresin e-postası ancak alan adı sağlayıcıda gönderim için kuruluysa O ADRESTEN çıkar;
>   kurulu değilse sistem adresinden çıkar ve adres yalnız yanıt adresi olur. Hangi alan adlarının kurulu olduğu servisin ayarından okunur — canlının listesi kesimde gözden
>   geçirilir (staging'de ofis alan adı kurulu DEĞİL; ayrıntı raporda).
> - **P7 — keşif küçük kuralları (30 Kas):** migration 108 kesimde koşar (yalnız şema: firma kartına tür alanı; hiçbir karta değer yazmaz — var olan firmaların tür
>   varsayılanı kesim listesinin maddesidir, ayrı hükümle → **KAPANDI**: Sentez 1 Ara 13:28 madde 4; bu belgenin sonundaki "KÜÇÜKLER-1" bloğu). **Migration 109 canlıda VERİ yazar:** web formu teşekkür e-postasının konusu hâlâ eski varsayılansa o metne yeni
>   sürüm açar (konu "We have received your request"; elle değiştirilmiş konuya dokunmaz) — kesimden sonra şablon bir kez gözden geçirilir. **Unsubscribe:** canlıdaki Campaign
>   metinleri için veri taşıması GEREKMEZ — yer tutucusuz bir metin gönderimde sistemin satırını alır; sonraki kayıtta satır metne yazılır. **Reactivate artık sebep notu ister**
>   (kullanıcılara duyurulur). **Kesim provasında koşacak göç kodu (bu dilimde yalnız yazıldı, Zoho'ya çağrı yapılmadı):** (1) tam çekimden SONRA alıcı adımı — ÖNCE alan listesi
>   denetimi: kontrattaki kişi bağı ile kişi kaydının e-posta / ikinci e-posta alanlarının adları aday olarak yazıldı, gerçek listede tutmazsa adım kendiliğinden durur ve alanı
>   adıyla söyler (o zaman ad ölçülüp düzeltilir, tahmin edilmez); (2) alıcılar yalnız göçün eklediği kontratlara ve dokunulmamış listeye yazılır — "to"suz kalan kontratları
>   proje ekibi tamamlar; (3) kişi (lead) göçü yazılırken hazır iki kural çağrılır (aynı e-posta = tek kişi, en eski kalır · üç opt-out sınıfı → iki sebep); bir Zoho kaydının
>   hangi sınıfa girdiği provada alanlar ölçülerek belirlenir. Zoho'nun "puan düzelince işaret kalkar" davranışı taşınmaz.
>
> **DİLİM KATALOG+QUOTE · 2. AŞAMA KAPANIŞI (30 Kas) — YALNIZ KAYIT olan kesim maddeleri (kod bu dilimde yok; canlıda hiçbir şey ölçülmedi — YON-23):**
> - **Zoho açık teklifleri (Sentez 30 Kas 12:40 — kendi sözüyle, AYNEN):** "ZOHO AÇIK TEKLİFLERİ (0.10 sonrası Sentez kararı — kesim listesine, kod kesim diliminde):
>   Signed · Converted · Invoice → taşınmaz (kontratları zaten var; kontrat kaydına "Zoho quote no" notu) · Lost → taşınmaz · Draft · Quote Delivered · Waiting Signature:
>   son değişikliği 2026 olanlar (321 + 8 + 24 = 353) ELIZA'ya TASLAK olarak (sahibi · fuar · firma · kişi · kalemler · Zoho aşaması not olarak; belge yok — satışçı
>   ELIZA'dan yeniden gönderir); 2025 ve öncesi taşınmaz (Zoho dışa aktarımı arşiv). Suer'in vetosu açık." Kod kesim diliminde.
> - **Kesim listesi — Zoho Keşif §4.3 (Sentez 28 Kas 10:05 C.5, AYNEN; kapanışta ölçüldü: bu belgede yoktu):** "C.5 Kesim listesine (ADR-023) — Keşif §4.3 aynen:
>   opt-out 40.121 (C.1-9) ilk iş · Transferred Out/In çiftleri · "Comission Paid" ↔ Expenses çift kayıt ölçümü · eski ekstra ekipman → ana kontrat bağı · Purchase Orders
>   25 gider kaydı · Products/Expenses/Revenues/Contracts delta (S9) · Companies tipe dağıtım (Unknown 462 kontratlı → customer; kontratsız 2.738 + boş 858 → unknown +
>   temizlik listesi) · Bodies/Expos alınmaz, 1.541 lead'in kaynak notuna düz yazı · Revenues "Advance from Head Office" (8) → iç aktarım · Expos durumu taşınmaz
>   (tarihten türer; Cancelled → cancelled), "Plus Design" ×3 + tarihsiz 22 → fuar-dışı işareti · webhook kapatma İKİ yerde (CRM "Nigeria Visitors V3 API" hedef IP:3000 —
>   hangi sunucu CC ölçer; Zoho Forms webhook'ları) · Data Status DB sayımı · Check-in / Price Books DB sayımı · aktif 30 temsilciden kullanıcı olacakların listesi (Suer;
>   ELIZA'da koltuk ücreti yok — Zoho'daki Sales Agent modülü ücret kaçışıydı, Suer 28 Kas; YET-13 dış kullanıcı modeli hazır)."
> - **Kesim tohumu (Sentez 28 Kas 10:05 C.1-7, AYNEN; kapanışta ölçüldü: bu belgede yoktu):** "7 Kesim tohumu: son 30 günde web formundan gelip cevap almamış talepler
>   "Awaiting reply"ye (kesim listesi maddesi)."
> - **Bu aşamanın doğurdukları nerede:** kurum saat dilimi ayarı ve ofis saat dilimleri → P6b maddesi · tüzel kişi logo görselleri ve Zoho firma adres / telefon göçü →
>   P6c maddesi · kullanıcı alanları ve bağlı yönetici atamaları → P6a · P6d maddeleri · gönderim için doğrulanacak alan adları → P6g maddesi (adlar raporda) · kurum
>   günlük tavanı ve fren eşiği → P6f maddesi · GUV #6'nın canlı kapanışı → bu bloğun ilk maddesi · göçte alıcılar, kişi kuralları, firma türü varsayılanı, teşekkür
>   konusu → P7 maddesi.
> - **Kesim sırası için migration listesi (2. aşama):** 102 (kullanıcı alanları) · 103 (kurum saat dilimi) · 104 (firma adresi / telefonu · logo) · 105 (teklif
>   e-postası konusu — VERİ) · 106 (tavan · fren) · 107 (gönderen adresleri) · 108 (firma türü) · 109 (teşekkür konusu — VERİ). Hepsi yalnız göç koşucusuyla; 105 ve 109
>   dışında hiçbiri satır yazmaz.
>
> **DİLİM KATALOG+QUOTE · 3. AŞAMA (1 Ara →; Sentez 30 Kas 22:25 · 22:42) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **P8a — katalog tohum eki (1 Ara):** migration 110 kesimde koşar (yalnız VERİ: dört ürün + iki varsayılan liste fiyatı; yalnız eksik eklenir, var olan hiçbir ürün / fiyat
>   değişmez; Zoho kimliği, kodu ya da adı zaten olan ürünü atlar ve bildirim satırında sayar). Canlıda katalog kesimde ilk kez kurulacağı için beklenen: 056'dan sonra
>   "products +4 · prices +2 · already there 0". **Kesim listesindeki "Products delta" ölçümü** (Zoho'da 28 Kas'tan sonra eklenen / değişen ürün) ayrı iştir: fark çıkarsa AYNI
>   kalıpta yeni bir ek dosya yazılır (056 ve 110 değiştirilmez).
> - **P8b — ürün grupları (1 Ara):** migration 111 kesimde koşar (şema: `product_groups` tablosu + katalog sürümü ve taslağı için veritabanı kuralı; tohum: 32 ad × her kiracı).
>   **Veri taşıması YOK:** katalog kayıtları yeniden yazılmaz (sürümler değişmez); listeden önce yazılmış kayıt okunurken kuralla okunur. Canlıda katalog kaydı tabloları kesimde
>   BOŞ kurulacağı için taşınacak satır da yoktur. Liste düzenleme ekranı yok — listeye ad eklemek / pasiflemek gerekirse yeni bir migration (ya da Reference data'ya eklemek — karar).
> - **P8c — teklifin ürün listesi (1 Ara):** migration yok, kesim adımı yok.
> - **P9 — katalog içeriği içe aktarma PROVASININ sırası (1 Ara; kod hazır, KOŞULMADI — gerçek dosya bu dilimde okunmadı):**
>   1. **Önkoşul — firmalar ve bağları:** firma göçü ve kontrat ↔ firma bağı (GOC-06 eki S2) bitmiş olmalı; içe aktarma kontratı firma KİMLİĞİYLE bulur — firma bağı olmayan kontrat
>      eşleşmez. Kişi defteri (firmaya bağlı kişilerin e-postaları) e-posta eşlemesinin kaynağıdır.
>   2. **Dosyalar:** fuar başına Zoho Forms katalog formunun dışa aktarımı = bir CSV + o formun görselleri bir klasörde (Suer / operatör indirir; depoya ve Drive'a konmaz).
>   3. **Başlıkları ÖLÇ:** CSV'nin başlık satırı aday listeyle karşılaştırılır; çözülemeyen sütunlar için eşleme dosyası yazılır (ad uydurulmaz). Görsel hücrelerinin biçimi
>      (dosya adı mı, bağlantı mı) ölçülür — bağlantıysa betik İNDİRMEZ; dosyalar klasöre adlarıyla konur.
>   4. **Kuru koşu** (varsayılan; salt-okunur) → rapor: eşleşen / eşleşmeyen + neden · formun kuralından geçmeyen satırlar ALAN ALAN · kullanılmayan görseller · aynı kontrata
>      birden çok satır. **Rapor Sentez'e:** (a) zorunlu küme içe aktarma için gevşetilecek mi (eski formda hiç olmayan alanlar) · (b) ürün grubu hücresinin ayracı görülünce çoklu
>      grup eşlemesi · (c) aynı kontrata birden çok gönderimde hangisi geçerli.
>   5. **Yazma koşusu** önce prova veritabanında, sonra canlıda kesim penceresinde: yazma bayrağı + işlemi yapan aktif Owner + hedef veritabanının adı. Var olan kaydın üstüne
>      yazmaz; fuarı bitmiş kontrata yazar.
>   6. **İkinci koşu** doğrulamadır: yazılan her satır "zaten var" döner, hiçbir şey yazılmaz. Firma sayfasında (Catalogue sekmesi) ve bir sonraki edisyonun Exhibitor Page'inde
>      ("önceki onaylı kataloğunuzdan kopyalayın") örnekle bakılır.
> - **P6f eki — yayın geçişi ve ilk çıkış (Sentez 30 Kas 22:25 H8, AYNEN):** "H8 Yayın geçişi gözlemi (eski örnek ~70 sn daha bir zamanlayıcı adımı atabilir) → ADR-023 kesim
>   maddesi KABUL: kesim sırasında yayın geçişi penceresinde kampanya adımı atılmaz (yöntem CC'nin); canlıya ilk çıkışta tavan/fren ayarları varsayılanda." Yöntem: kesimde
>   çalışan kampanya bırakılmaz — kampanyalar yeni kod iki süreçte de ayağa kalkıp eski örnekler kapandıktan SONRA başlatılır (P6f maddesindeki sıra); **canlıya ilk çıkışta kurum
>   günlük tavanı ve geri dönüş freni ayarları VARSAYILANDA kalır** (kesim hiçbir ayar satırına değer yazmaz: tavan 10.000 · fren %5 · en az 20 gönderim); Owner sonra gözden geçirir.
> - **Kapanışın küçükleri (1 Ara):** belgede ülke adı belgenin dilinde — migration yok, kesim adımı yok; Fransızca / Türkçe adlar çalışma ortamının (Node) yerleşik ülke adı
>   sözlüğünden gelir → canlı ortamın sürümü staging'inkiyle aynı tutulur (yeni belgede yazım farkı olmasın; donmuş belgeler etkilenmez).
> - **Kesim sırası için migration listesi (3. aşama):** 110 (katalog tohum eki — VERİ) · 111 (ürün grupları — şema + liste tohumu). İkisi de yalnız göç koşucusuyla.
> - **SIRAYA ALINANLAR (bu dilimde kod yok; Sentez 30 Kas 22:25 C.5 · H3 · H5 · H9):** gönderilenler listesinin satır başına kapsam sorgusu · firma listesinin 500 satır kesmesi
>   (hacim / sertleştirme) · sunucu tarafı fuar kabulü (sertleştirme; Faz 4 ile) · "yeniden abone ol" bağlantısı (kesim öncesi değil).
>
> **KÜÇÜKLER-1 (1 Ara; Sentez 1 Ara 13:28 · 14:20 · 14:56 · 15:30) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Var olan firmaların tür varsayılanı — KAPANDI (Sentez 1 Ara 13:28 madde 4, AYNEN):** "4. FİRMA TÜRÜ (karar e) — Suer'in kuralı, kendi sözleriyle: "Zoho'da ne
>   yazıyorsa o. … Sözleşmesi varsa zaten ya customer'dır ya agent'ımızdır. Eğer sözleşmesi yoksa ve Zoho'da da bir tarif yoksa zaten unknown olur. Ama bir unknown'da
>   sözleşme yapıldığı zaman artık customer'a döner. Veya agent'a döner." Hükme çevirisi (iki parça):" · "(i) GÖÇ (kesim provası + kesim): firmanın türü Zoho'daki tür
>   alanından AYNEN (etiketle çözülür; CC Zoho'daki alanı ve değer listesini provada ölçer, eşlemeyi raporlar — uydurma yok); Zoho'da boşsa: kontratı olan firma → customer,
>   kontratı olmayan → unknown. Temsilci (agent) firmaları: Zoho'da öyle yazıyorsa agency; göç bunu ezmez." · "(ii) ÜRÜN KURALI (KÜÇÜKLER-1): kontrat doğduğunda (convert)
>   firmanın türü boş ya da unknown ise customer yazılır; dolu türe dokunulmaz (agency agency kalır). Denetim kaydıyla." **Kesim için:** (i) GÖÇ kuralı kesim provasında
>   ölçülür ve göç kodunda uygulanır (bu dilimde kod YOK): Zoho'daki tür alanı etiketle çözülür, değer listesi ve eşleme raporlanır (uydurma yok); alan boşsa kontratı olan
>   firma customer, olmayan unknown; agency ezilmez. (ii) ÜRÜN kuralı kodda (LEENA `7feca2b`): migration YOK, kesim adımı YOK; yalnız migration 108'in koştuğu şemada
>   çalışır. **Göçle gelen kontratlar ürün kuralından GEÇMEZ** (kural yalnız teklif → kontrat yolunda) — o firmaların türünü (i) verir; kesimden sonra doğan kontratlar (ii)
>   ile.
> - **Teambox / Campaigns "herkes" (Sentez 1 Ara 13:28 madde 1):** migration yok, kesim adımı yok (LEENA `696f743`). Kesimden sonra kişi başı "satış yazma: all" verilen
>   kullanıcı Mail'de ve Campaigns'te HERKESİN yazışmasını ve kampanyasını okur (salt okuma) — yetki Users sayfasından verilirken bilinmelidir.
> - **Bekçi · CC otomatik güncellemesi · Drive eşitlemesi:** ürün değil; kesim maddesi yok.
> - **Ürün grubu hücresinin ayracı (Sentez 1 Ara 14:20 K4):** bu dilimde kod YOK — koşul (kesim provası raporunun ayracı gerçek dosyada göstermesi) oluşmadı.
>
> **KATALOG-ÇIKTI-1 (2 Ara; Sentez 1 Ara 22:59 K1 · K2) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Migration 112 (`112_kc1_catalogue_public.sql`, yalnız EKLEME — göç koşucusuyla):** `expo_exh_settings` +`catalogue_public` · `catalogue_indexable` (ikisi de varsayılan false) ·
>   `catalogue_public_at` · `catalogue_public_by`. Hiçbir fuarı yayımlamaz; kesim hiçbir yayın anahtarını açmaz — canlıda her fuarın web kataloğu KAPALI başlar, açan Project / Owner'dır.
>   Kod migration'dan önce yayına çıkabilir (kolon yokken `/c` her adrese 404, anahtar 503 `NOT_MIGRATED`).
> - **Herkese açık `/c` yüzü:** sayfa anahtarı sırrı (`EXH_PAGE_SECRET`) kalıcı bağlantıları türetir — sır değişirse web kataloğun kalıcı bağlantıları da değişir (Exhibitor Page bağlantıları gibi);
>   canlı ortamda sır yoksa web katalog kapalı kalır. Alan adı (`catalogue.elan-expo.com`) Suer DNS işi — bu dilimde yok; o gün `/c` adresi alan adına yönlendirilir (yöntem o dilimde).
> - **Dışa aktarım:** migration yok, kesim adımı yok. Klasik ZIP (< 4 GiB) — çok büyük bir fuarın varlık hacmi canlıda ölçülmedi.
>
> **GELEN-1 (2 Ara; Sentez 1 Ara 23:18 G1–G7) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Migration 113 (`113_g1_reply_keys.sql`) + 114 (`114_g1_inbound_mail.sql`), yalnız EKLEME — göç koşucusuyla:** iki yeni tablo (`exh_reply_keys` yalnız eklenir · `exh_inbound_mail` içeriği
>   değişmez); var olan tabloya dokunmaz, satır yazmaz. Kod migration'dan önce yayına çıkabilir (tablolar yokken yanıt adresi bugünkü gibi, gelen yol bugünkü gibi).
> - **Açılış (Suer — ILT-13):** gelen alt alan adının DNS kaydı → sağlayıcının gelen yönlendirmesi `/hooks/mailbox/inbound`'a → canlı ortamda `SALES_INBOUND_DOMAIN` + `SALES_INBOUND_PUBLIC_KEY`.
>   Bu üçü yokken katılımcı e-postaları bugünkü gibi departman kutusuna cevaplanır (değişiklik yok). Açıldığı andan sonra gönderilen e-postalar anahtarlı adres taşır; ÖNCE gönderilmiş e-postaların
>   cevapları bugünkü gibi departman kutusuna gider (geriye dönük anahtar yok).
> - **Departman kopyası:** kuyruk satırı `mail_headers` kolonunu kullanır (094) — canlı worker aynı kodla (`salesMail.workerExtras`) başlığı uygular; gönderen kutular (`exh_sender_boxes`) canlıda
>   dolu olmalı (yoksa kopya yazılmaz, cevap yine kontrata düşer).
>
> **KÜÇÜKLER-4 (2 Ara; Sentez 2 Ara 00:39 — KÜÇÜKLER-3 KABUL, SORU 1 – 3 + EK + K4-1) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Migration 115 (`115_k4_org_timing.sql`), yalnız EKLEME — göç koşucusuyla:** `org_settings` + `web_request_sla_days` · `chain_first_send_stand` · `chain_first_send_catalogue` (boş olabilen, aralık kısıtlı);
>   hiçbir satıra değer yazmaz → canlıda kesimden sonra her kurum bugünkü 7 gün / 45 / 45 ile sürer; değeri Owner Admin › Sales settings'ten verir. Kod migration'dan önce yayına çıkabilir (115 yokken
>   aynı sabitler; yazma 503 `NOT_MIGRATED`).
> - **Denetim satırları (transfer · atama · plan · payout · temsilci açma · ofis):** migration yok, kesim adımı yok — kesimden sonraki yazımlar denetim satırı bırakır (geriye dönük satır yok).
> - **Listelerde kayıt bağlantıları · "Commission payable" sayacı · test saat kuralı:** migration yok, kesim adımı yok.
>
> **KÜÇÜKLER-5 (2 Ara; Sentez 2 Ara 04:31 — KATALOG-ÇIKTI-1 KABUL, SORU 1 – 3 + adaylar) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Co-exhibitor satırları · sayfalama · site haritası:** migration YOK, kesim adımı YOK. Kesimden sonra pavyon co-exhibitor'larının onaylı kayıtları ZIP'te ve web katalogda kendiliğinden görünür
>   (yayın anahtarı yine fuar başına KAPALI başlar). ZIP sözlüğüne `pavilion` sütunu SONA eklendi — sütun adına göre okuyan tasarımcı şablonu etkilenmez, sütun SIRASINA göre okuyan bir araç
>   28. sütunu görür.
> - **Site haritasının mutlak adresi:** `EXH_PAGE_BASE_URL` (varsa) ya da izin listesindeki köken; kataloğun kendi alan adı (`catalogue.elan-expo.com`, Suer DNS işi) geldiğinde site haritası o adı
>   taşısın diye bu değişken ona göre verilir (yönlendirme yöntemi o dilimde). Dizinleme izni fuar başına varsayılan KAPALI — kesim hiçbir fuarı dizinlemeye açmaz.
>
> **MAIL-MENU-1 (2 Ara; Sentez 2 Ara 13:45 — Mail menüsü A) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Migration `116_mm1_mail_read.sql`** (runner-only; yalnız `ADD COLUMN mail_threads.read_at`, değer yazmaz): kesimde runner ile, 094–115'ten sonra. Staging'de 2 Ara 15:35 uygulandı (dry-run → apply →
>   ikinci apply "nothing"). Kod 116'dan önce de çalışır (okunmamış = "Needs reply"; işaret ucu 503).
> - **Kesimden sonra ilk gün:** göçen / var olan her konuşmanın okuma işareti BOŞ → son iletisi gelen ve cevaplanmamış her konuşma "okunmamış" sayılır (anahtardaki sayı = "Needs reply" sayısı);
>   sahibi açtıkça düşer. Geriye dönük işaret YAZILMAZ (kesimde de) — bilinçli.
> - Ortak kutu (info@) yok — kesim maddesi yok; aday kütükte (SAT-12 altında).
>
> **UX-1 (2 Ara; Sentez 2 Ara 11:41 — UX testi hükmü) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Migration `117_ux1_reply_seen.sql`** (runner-only; yalnız yeni tablo `exh_reply_seen` — kontrat başına bir satır; satır yazmaz): kesimde runner ile, 113 · 114'ten sonra. Staging'de 2 Ara 20:11 uygulandı (dry-run → apply →
>   ikinci apply "nothing"). Kod 117'den önce de çalışır ("yeni cevap" sayısı çizilmez, işaret ucu 503).
> - **Kesimden sonra ilk gün:** kontrata düşmüş her katılımcı cevabı "yeni" sayılır (işaret boş) — proje ekibi kontratı açtıkça düşer. Geriye dönük işaret YAZILMAZ (bilinçli). Canlıda GELEN-1'in ön koşulu
>   (gelen alan adı — ILT-13) yokken kontrata cevap düşmez → sayı 0.
> - **Eşleşmeyen cevaplar · pano sayıları · ayar alanları · ZIP adı / `missing.csv` `table_no` sütunu (sona eklendi) · biçimlendiriciler:** migration yok, kesim adımı yok. `missing.csv`'yi sütun SIRASINA göre okuyan bir araç
>   8. sütunu görür; ada göre okuyan etkilenmez.
>
> **TEST-ORTAMI-1 (2 Ara; Sentez 2 Ara 12:02 T1 — GUV-10) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Gerçek alıcıya gönderim bayrağı:** eliza-next kodu e-posta sağlayıcısını TEK kapıdan çağırır; anahtar olsa bile `EMAIL_LIVE_DELIVERY=1` YOKSA (ve test yönlendirme adresi de yoksa) her gönderim REDDEDİLİR.
>   Gerçek müşteriye gönderecek yeni canlıda bu bayrak web servisine VE e-posta işçisine girilir; `EMAIL_TEST_REDIRECT` canlıda BOŞ kalır (doluysa her e-posta o tek adrese gider). Doğrulama: ilk gönderimden
>   sonra işçi günlüğünde "NOT sent … no delivery mode" satırı 0. Migration yok. Bugünkü canlı (`main`, eski kod) etkilenmez.
>
> **ORTAK-KUTU-1 (3 Ara; Sentez 2 Ara 22:48 — SAT-12 eki · YET-28) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Migration 118 (`118_okt1_shared_boxes`, runner-only):** iki yeni tablo + `mail_threads`'e üç sütun; `owner_user_id` ve `contact_id` için NOT NULL gevşer, yerine iki YENİ kural ("tam bir sahip — kullanıcı ya da kutu" ·
>   "kişisiz konuşma kutunundur ve adresi bilir"). Var olan her satır uyar; değer yazılmaz. Kod 118'den ÖNCE de çalışır (kutu yolları kapalı, kişisel / ekip görünümleri aynen).
> - **Gerçek info@ kurulumu (Suer):** Admin › Organization › Sales settings › "Shared mailboxes" → "Add shared mailbox" (gerçek adres + alıcının gördüğü ad) → kişi listesi (varsayılan etkin Owner + Project) ·
>   info@ kutusundan gelen alan adındaki `info@<gelen alan adı>` adresine yönlendirme kuralı (Workspace "routing") · info@'nun alan adı sağlayıcıda doğrulanmış ve `SALES_VERIFIED_DOMAINS`'te ise cevap info@ adresinden
>   çıkar, değilse sistem adresinden kutunun adıyla. Bugünkü canlı (`main`, eski kod) etkilenmez.
>
> **GELEN-2 (3 Ara; Sentez 2 Ara 07:31 — ILT-16 eki · YON-22 eki) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Migration `119_g2_inbound_files.sql`** (runner-only; yeni tablo `exh_inbound_files` — yalnız eklenir — + `exh_inbound_mail (forward_queue_id)` dizini; değer yazmaz): kesimde runner ile, 113 · 114 · 117'den sonra. Staging'de 3 Ara 04:44 uygulandı
>   (dry-run → apply → ikinci apply "nothing"). Kod 119'dan önce de çalışır (ek içeriği saklanmaz — GELEN-1 davranışı).
> - **Migration `120_g2_reply_address_days.sql`** (runner-only; `org_settings`'e iki boş olabilen kolon; değer yazmaz → boş = 180 / 365): kesimde runner ile, 115'ten sonra. Staging'de 3 Ara 05:10 uygulandı (aynı üç adım).
> - **Bellek:** gelen kanca bir ek parçasını en çok 15 MB bellekte tutar (istek sınırı 30 MB, değişmedi) — web servisinin bellek payı buna göre (canlıda gelen alan adı açılana kadar kanca kapalı → etkisi yok).
> - **Aday (yapılmadı):** katılımcı e-postalarının teslim / bounce durumu — sağlayıcı olay kancasında `delivered` · `dropped` · `bounce` olaylarının seçilmesi (sağlayıcı paneli, Suer / BT) + ekleme migration'ı. Canlıda olay kancası
>   bugün bağlı değil.
>
> **KÜÇÜKLER-6 (3 Ara; Sentez 2 Ara 11:32 — KÜÇÜKLER-4 KABUL B) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Migration `121_k6_web_request_soon.sql`** (runner-only; `org_settings`'e bir boş olabilen kolon; değer yazmaz → boş = 5): kesimde runner ile, 115'ten sonra. Staging'de 3 Ara 04:02Z uygulandı (dry-run → apply → ikinci apply
>   "nothing"). Kod 121'den önce de çalışır (amber 5, ayar alanı çizilmez).
> - **Ofis kaydının yazma izni (YET-22 eki):** kesimden sonra ofis ekleme / düzenleme yalnız `reference.write` sahibine (bugün Owner). Klasik giriş jetonuyla ofis yazan biri kalmaz — gerekirse Owner kişi başı izin verir.
>   GUV bulgu #7 — canlıda açık — 3 Ara 2026: canlı için hotfix kararı Suer'de (ayrıntı yalnız LEENA `docs/security/`).
> - **Çoğullar · davet sayfası cümleleri · Finance kontrat bölüm çubuğu · satır etiketi rengi:** migration yok, kesim adımı yok.
>
> **GELEN-3 (3 Ara; Sentez 3 Ara 06:17 — ILT-16 eki · GUV-10 eki) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Migration `122_g3_exh_mail_events.sql`** (runner-only; yeni tablo `exh_mail_events` — yalnız eklenir; değer yazmaz): kesimde runner ile, 119'dan sonra. Staging'de 3 Ara 13:42 uygulandı (dry-run → apply → ikinci apply "nothing").
>   Kod 122'den önce de çalışır (başvuru yazılmaz, olay işlenmez).
> - **Sağlayıcının olay kancası (Suer):** SendGrid Event Webhook → `/hooks/mailbox/events` · olaylar Delivered · Bounced · Dropped · Deferred · imzalı · doğrulama anahtarı web servisinde `SALES_EVENTS_PUBLIC_KEY` (rapor Rehber C).
>   Anahtar yokken kanca kapalı (503) ve katılımcı gönderimi bayt bayt eski hâliyle çıkar.
> - **Test yönlendirmesi listesi:** canlıda `EMAIL_TEST_REDIRECT` KONMAZ (canlıda gerçek alıcı = `EMAIL_LIVE_DELIVERY=1`, TEST-ORTAMI-1 maddesi aynen).
> - **Küçük işler (missing.csv · "(not kept)" sebebi · Users › History adları · On-site › Scan saati):** migration yok, kesim adımı yok.
>
> **KLASIK-4 (5 Ara; Sentez 4 Ara 19:30 — N9) — kesim maddeleri (canlıda ÖLÇÜLMEDİ — YON-23: canlıya temas yok, okuma dahil):**
> - **Veritabanı kesintisine dayanıklılık (`utils/db.js` `protect` · `utils/bootGuards.checkDatabaseNameWithRetry`):** migration yok, ortam değişkeni yok; kod kesimde gelir. Canlıda `EXPECTED_DB_NAME` yok → açılış yolu aynı (tek okuma); havuz istemcisi dinleyicisi canlıda da etkin olur (yalnız tür günlüğe). Bu dilimde canlıya GİTMEDİ.
> - **Yeni salt-okunur uç `GET /api/operations/checkin-report` · Expo reports sekmeleri · seçili fuar hafızası (082'nin var olan alanı):** migration yok, kesim adımı yok.
> - **Migration `124_pk1_money_request_keys.sql`** (PARA-KORUMA-1, runner-only; yeni tablo `money_request_keys` — yalnız eklenir, değiştirilemez; para tablolarına sütun yok; değer yazmaz): kesimde runner ile, 123'ten sonra. Staging'de 5 Ara 05:17 uygulandı (dry-run → apply → ikinci apply "nothing"). Canlıda ÇALIŞTIRILMADI. Geri alma: `DROP TABLE money_request_keys;` — uçlar tablo yokken anahtarlı isteği anahtarsız gibi işler.
