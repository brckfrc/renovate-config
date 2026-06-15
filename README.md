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
- **güvenlik açığı** → İSTİSNA: major olsa bile onay beklemeden HEMEN PR (`vulnerabilityAlerts`), `security` etiketli, öncelikli.
- digest pinleme açık; PR hızı saatte 1, eşzamanlı 5.

> Güvenlik tespitinin çalışması için repo'da **Dependency graph / Dependabot alerts** açık olmalı (Settings → Code security). `osvVulnerabilityAlerts` ek olarak OSV veritabanını kullanır.
