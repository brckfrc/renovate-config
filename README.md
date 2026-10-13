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
- **Python Docker imajının minor sürümü** (`python:3.14` → `3.15`) → gruba girmez, Dependency Dashboard onayında bekler: yeni Python sürümü yeni bir ABI'dır, C eklentili paketlerin wheel'leri gecikir ve slim imajda build kırılır. Onaylamadan önce bağımlılıkların yeni sürüm için wheel yayınladığını kontrol et. Digest güncellemeleri gruplu kalır.
- **güvenlik açığı** → İSTİSNA: major olsa bile onay beklemeden HEMEN PR (`vulnerabilityAlerts`), `security` etiketli, öncelikli.
- **lockfile bakımı** → haftada bir (pazartesi 06:00'dan önce, İstanbul saati) lockfile baştan üretilir; *transitive* bağımlılıklardaki açıklar böyle kapanır (normal PR'lar yalnız doğrudan bağımlılıklara dokunur). Elle tetiklemek için repo'nun Dependency Dashboard'unda "lock file maintenance" kutusu.
- **Flutter `dev.flutter.flutter-plugin-loader`** → kapalı (SDK'nın içinden gelir, hiçbir registry'de yok; "package lookup failure" üretiyordu).
- digest pinleme açık (`docker:pinDigests`); PR hızı saatte 1, eşzamanlı 5; saat dilimi `Europe/Istanbul`.

> Ayrıntılı kullanım (Dependency Dashboard, birleştirme sırası, Mend paneli tuzakları): `borakdev` reposu `docs/09_RENOVATE_USAGE.md`.

> Güvenlik tespitinin çalışması için repo'da **Dependency graph / Dependabot alerts** açık olmalı (Settings → Code security). `osvVulnerabilityAlerts` ek olarak OSV veritabanını kullanır.
