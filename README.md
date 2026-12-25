# renovate-config

Tüm `brckfrc` repolarının paylaştığı **ortak Renovate preset'i**. Politika burada bir kez tanımlanır;
her repo `renovate.json` ile buna bağlanır → değişiklik tek yerden tüm repolara yansır.

## Bağlama (her repo)
Repo köküne `renovate.json`:
```json
{ "extends": ["github>brckfrc/renovate-config"] }
```
(Mend dashboard → onboarding config'i de bu olacak şekilde ayarlarsan yeni repolar otomatik bağlanır.)

## Politika (`default.json`)
- **non-major (minor/patch/digest)** → tek "non-major updates" PR'ı (gruplanmış, az gürültü).
- **major** → Dependency Dashboard onayında bekler (otomatik PR/mail yok).
- **self-hosted Supabase** (`supabase/` klasörü) → imajlar tek tek güncellenmez; yeni sürüm yalnız Dependency Dashboard'da görünür. Kutucuğu işaretlenmez, güncelleme resmi `update.sh` ile yapılır.
- **yeni sürümler 3 gün bekler** (`minimumReleaseAge`) → yayınlandıktan hemen sonra geri çekilen ya da hatalı çıkan sürümler PR'a girmez; bekleyenler Dependency Dashboard'da "Pending Status Checks" altında görünür. Yayın tarihi olmayan güncellemeler (`:latest` imaj digest'leri, GHCR gibi tarih vermeyen registry'ler) yaşa göre ölçülemez → `minimumReleaseAgeBehaviour: timestamp-optional` ile **eskisi gibi hemen** gelir (varsayılan `timestamp-required` onları süresiz bekletirdi).
- **Python Docker imajının minor sürümü** (`python:3.14` → `3.15`) → gruba girmez, Dependency Dashboard onayında bekler: yeni Python sürümü yeni bir ABI'dır, C eklentili paketlerin wheel'leri gecikir ve slim imajda build kırılır. Onaylamadan önce bağımlılıkların yeni sürüm için wheel yayınladığını kontrol et. Digest güncellemeleri gruplu kalır.
- **güvenlik açığı** → İSTİSNA: major olsa bile onay beklemeden HEMEN PR (`vulnerabilityAlerts`), `security` etiketli; 3 günlük bekleme, takvim ve saatlik limit uygulanmaz. PR repo sahibine **atanır** → GitHub izleme ayarından bağımsız bildirim gelir. Otomatik merge yok. Not: imaj içindeki işletim sistemi paketlerinin yamaları Renovate'e güvenlik değil sıradan digest güncellemesi olarak görünür.
- **lockfile bakımı** → haftada bir (pazartesi 06:00'dan önce, İstanbul saati) lockfile baştan üretilir; *transitive* bağımlılıklardaki açıklar böyle kapanır (normal PR'lar yalnız doğrudan bağımlılıklara dokunur). Elle tetiklemek için repo'nun Dependency Dashboard'unda "lock file maintenance" kutusu.
- **Flutter `dev.flutter.flutter-plugin-loader`** → kapalı (SDK'nın içinden gelir, hiçbir registry'de yok; "package lookup failure" üretiyordu).
- digest pinleme açık (`docker:pinDigests`); PR hızı saatte 1, eşzamanlı 5; saat dilimi `Europe/Istanbul`.

> Ayrıntılı kullanım (Dependency Dashboard, birleştirme sırası, Mend paneli tuzakları): `borakdev` reposu `docs/09_RENOVATE_USAGE.md`.

> Güvenlik tespitinin çalışması için repo'da **Dependency graph / Dependabot alerts** açık olmalı (Settings → Code security). `osvVulnerabilityAlerts` ek olarak OSV veritabanını kullanır.
