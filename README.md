# Fiil Atölyesi · içerik ve web sürümü

Bu repo, [Fiil Atölyesi](https://github.com/euyuksel/fiilatolyesi) uygulamasının güncel içeriğini tutar. Android uygulaması internete bağlandığında buradan yeni içerik indirir.

| Dosya | İçerik |
| --- | --- |
| `manifest.json` | İçerik sürümü ve indirilecek dosyaların listesi |
| `fiiller.json` | 100 kök, 680 fiil (Türkçe anlam ve çeviriyle) |
| `i18n.json` | İngilizce, Arapça, Ukraynaca anlam ve çeviriler |
| `goals.json` | Hedefler: fiil çalışması ve telc A1–C2 (sınav bölümleri, geçme kuralı, dil bilgisi konuları, fiil seviyesi sınırı) |
| `index.html` | Web sürümü; aynı klasördeki veri dosyalarını kullanır |

## Uygulama nasıl güncellenir?

1. Uygulama açılınca `manifest.json` dosyasını indirir.
2. Buradaki `version`, uygulamadaki sürümden yeniyse `files` listesindeki dosyaları indirir.
3. Hepsi sorunsuz inerse eski içeriğin yerine koyar ve Brezi "yeni içerik indirildi" der. İndirme yarıda kalırsa eski içerik kullanılmaya devam eder.

Ayarlar > İçerik güncellemeleri bölümünden elle de kontrol edilebilir.

## İçerik nasıl yayınlanır?

Dosyalar elle düzenlenmez; `fiilatolyesi` reposundaki `web-src/build.py` üretir. Adımlar o reponun README dosyasında.

Kurallar:

- Her yayında `manifest.json` içindeki `version` artmalı. Sürümler metin olarak karşılaştırılır; `YYYY.AA.GG-n` biçimini koru.
- `minAppVersion`, verinin hangi uygulama sürümünü gerektirdiğini söyler. Daha eski uygulamalar bu içeriği indirmez.
- Bu repo **public** kalmalı.

## Web sürümü

İstersen **Settings > Pages** bölümünden `main` dalını yayınla. Web sürümü `https://euyuksel.github.io/fiilatolyesi-web/` adresinden açılır. Bildirimler ve sesli okuma yalnızca Android uygulamasında tam çalışır.

## Gizlilik politikası

`privacy/` klasöründe uygulamanın gizlilik politikası beş dilde bulunur: Türkçe, İngilizce, Almanca, Arapça ve Ukraynaca. `privacy/index.html` tarayıcının diline göre doğru sayfaya yönlendirir.

GitHub Pages açıkken adres: `https://euyuksel.github.io/fiilatolyesi-web/privacy/`


