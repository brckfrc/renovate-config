# AGENTS.md — renovate-config

> ⚠️ **Bu repo PUBLIC.** Buraya altyapı ayrıntısı (sunucu adı, IP, iç yol, servis listesi),
> kişisel bilgi ya da sır yazılmaz — açıklama metinleri ve README dahil.

Bu repo tüm `brckfrc` repolarının paylaştığı **Renovate preset'idir** (`default.json`).
Buradaki bir değişiklik **bütün repoları** etkiler.

## Kurallar

1. **Git kullanıcınındır** — commit/push yapma, hazır komut ver (İngilizce, conventional:
   `feat:`, `fix:`, `docs:`).
2. Değişiklikten önce geçerliliği doğrula:
   `npx --yes --package renovate@latest -- renovate-config-validator default.json`
   (`@latest` şart: sürümsüz `renovate` önbellekteki eski bir sürüme çözülebilir; eski sürüm yeni
   seçenekleri "Invalid configuration option" diye reddeder.)
3. Her `packageRule`'a **neden** var olduğunu anlatan bir `description` yaz.
4. Davranış değişikliğini (gruplama, takvim, major onayı, güvenlik PR'ları) `README.md`'ye de işle.
5. Değişikliğin yan etkisini kullanıcıya söyle: hangi repolarda yeni PR açılabilir, hangileri
   kapanabilir.
6. Kullanıcının özel (private) ortak çalışma kuralları ayrı bir repoda tutulur; bu repoda
   onlara yol/ad vererek atıf yapma.
