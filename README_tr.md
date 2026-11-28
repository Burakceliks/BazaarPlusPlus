<div align="center">

<img src="bazaarplusplus-installer/src-tauri/icons/icon.png" alt="BazaarPlusPlus" width="128" height="128" />

# BazaarPlusPlus

**Tutkudan Doğdu** · Windows, macOS ve Android üzerinde [_The Bazaar_](https://www.playthebazaar.com) için oyun içi bir mod

[中文](README.md) · [English](README_en.md) · [Web Sitesi](https://bazaarplusplus.com) · [İndir](https://bazaarplusplus.com/download?lang=en) · [Eğitim](https://bazaarplusplus.com/tutorial?lang=en) · [Sürüm Notları](https://github.com/BazaarPlusPlus/BazaarPlusPlus/releases) · [Ko-fi](https://ko-fi.com/cauyxy)

[![Version](https://img.shields.io/badge/version-6.4.5-6dd9a0?style=flat-square)](https://bazaarplusplus.com)
[![License](https://img.shields.io/badge/license-MIT-e8c87a?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Android-c1875a?style=flat-square)](https://bazaarplusplus.com/download?lang=en)

</div>

---

BazaarPlusPlus oyun dengesine dokunmaz; yalnızca bilgi ve kayıtlar ekler: kart koleksiyonu tarayıcısı, on galibiyetlik dizilim (build) önerileri, savaş tekrarlarıyla koşu geçmişi, büyüleme ve yükseltme önizlemeleri, savaş durum çubuğu ve daha fazlası.

> [!NOTE]
> Kod tabanının büyük bölümü [Codex](https://openai.com/codex) tarafından yönetilmekte ve [Claude Code](https://claude.com/product/claude-code) iş birliğiyle katkıda bulunmaktadır.

## İndirme ve Kurulum

Platformunuza uygun paketi [indirme sayfasından](https://bazaarplusplus.com/download?lang=en) edinin; adım adım talimatlar [eğitimde](https://bazaarplusplus.com/tutorial?lang=en) yer almaktadır.

- **Windows / macOS**: oyunu kapatın, yükleyiciyi çalıştırın ve ardından oyunu bir kez başlatın. Ana menüdeki **Card Collection** düğmesi kurulumun çalıştığını gösterir. Yükleyici ayrıca onarım, kaldırma ve güncelleme işlemlerini de yapar.
- **Android (deneysel)**: önce resmi _The Bazaar_ oyununu, ardından BazaarPlusPlus APK'sını (arm64, Android 11+) yükleyin ve oyunu BazaarPlusPlus üzerinden başlatın. Geri bildirim: QQ grubu 1083470305.

## Özellikler

Masaüstü sürümü Windows ve macOS'u kapsar. ✅ destekleniyor　◐ kısmi　— mevcut değil

| Özellik                                                   | Masaüstü |            Android             |
| --------------------------------------------------------- | :------: | :----------------------------: |
| Kart koleksiyonu ve on galibiyetlik dizilim önerileri     |    ✅    |               ✅               |
| Koşu geçmişi, favoriler ve notlar                         |    ✅    |               ✅               |
| Savaş tekrarları ve Hayalet Savaşları (Ghost Battles)     |    ✅    |               ✅               |
| Savaş durum çubuğu ve hız kontrolleri                     |    ✅    |               ✅               |
| Büyüleme, yükseltme ve ayrıntılı önizlemeler              |    ✅    | ◐ kontroller ve içerik farklı  |
| Tekrar kaydı                                              |    ✅    |               —                |
| Koşu sonu otomatik ekran görüntüleri                      |    ✅    | ◐ yalnızca BazaarDB yüklemesi açıkken |
| OBS yayın katmanı (overlay)                               |    ✅    |               —                |

Tüm platformlar, bir koşu dışındayken arka planda koşu ve tekrar verilerini yükleyerek Hayalet Savaşlarını ve web sitesinin [kahraman istatistiklerini](https://bazaarplusplus.com/heroes?lang=en) destekler. Hesap kimlikleri ve görünen adlar kaldırılmış savaş verileri daha uzun süre saklanabilir ve analiz ile araştırma için kullanılabilir. Bir BPP Hesabı bağlayan oyuncu, son 8 günde yüklenen kendi dereceli koşularını web sitesinde görüntüleyebilir; bunlar ayrı bir kopya değil aynı koşu verileridir ve onunla birlikte süresi dolar. Tam özellik listesi ve platform farklılıkları için [eğitime](https://bazaarplusplus.com/tutorial?lang=en) bakın.

## Geliştirme

| Dizin                       | İçerik                                                                       |
| --------------------------- | ---------------------------------------------------------------------------- |
| `bazaarplusplus-mod/`       | Oyun içi mod: paylaşılan Core, masaüstü BepInEx Host, Android MelonLoader Host |
| `bazaarplusplus-installer/` | Masaüstü yükleyici (Tauri 2 + React)                                         |
| `bazaarplusplus-android/`   | Android uygulaması: resmi oyunu başlatır ve modu yükler                      |
| `bazaarplusplus-server/`    | Cloudflare Worker: Paket yükleme, Hayalet keşfi ve BazaarDB dağıtımı         |
| `bazaarplusplus-bot/`       | QQ komutları, hesap bağlamaları ve oyuncu rapor görselleri                   |
| `bazaarplusplus-analyzer/`  | Paketleri kahraman ve dizilim anlık görüntülerine dönüştürür                 |
| `bazaarplusplus-ui-docs/`   | [UI kiti dokümantasyonu](https://ui.bazaarplusplus.com)                      |
| `bazaarplusplus-site/`      | bazaarplusplus.com                                                           |
| `packages/ui/`              | Bağımsız React 19 + Tailwind 4 UI kiti (`@bazaarplusplus/ui`)                |
| `packages/runs/`            | Paylaşılan dahili koşu mesaj akışı ve karar projeksiyonu (`@bpp/runs`)       |
| `design/`                   | Platformlar arası tasarım belirteçleri, marka işareti ve yönergeler          |
| `VERSION`, `release/`       | Ürün sürümü ve sürüm yayınlama hattı                                         |

```bash
just setup    # Yerel yapılandırma, kilitli bağımlılıklar, Git kancaları
just doctor   # Bu makinede hâlâ nelerin eksik olduğu
just          # Projeye göre gruplanmış tüm komutlar
```

Araç zincirleri, oyun derlemeleri ve Android duman testleri [geliştirme kılavuzunda](docs/development.md); sürümler [ürün sürüm kılavuzunda](docs/release.md) (her ikisi de Çince); projeler arası kurallar ise [`AGENTS.md`](AGENTS.md) içindedir. Her proje dizininin kendi `README.md` dosyası vardır.

> [!IMPORTANT]
> Bu projenin üzerine geliştirme yapıyorsanız, _The Bazaar_ resmi [Mod Politikasına](https://www.playthebazaar.com/mod-policy) uyun.

## Teşekkürler

[BazaarHelper](https://github.com/Duangi/BazaarHelper) ve [BazaarPlannerMod](https://github.com/oceanseth/BazaarPlannerMod) projelerinden esinlenilmiştir; veri referansı [bazaardb.gg](https://bazaardb.gg); [BepInEx](https://github.com/BepInEx/BepInEx), [MelonLoader](https://github.com/LavaGang/MelonLoader), [Harmony](https://github.com/pardeike/Harmony), [Tauri](https://tauri.app), [FFmpeg](https://ffmpeg.org) ve daha fazlası üzerine inşa edilmiştir.

Tüm [destekçilerimize](https://bazaarplusplus.com/support?lang=en) teşekkürler. Sürdürülebilir bakımı desteklemek için [Ko-fi](https://ko-fi.com/cauyxy) sayfasına göz atabilirsiniz.

## Lisans

[MIT Lisansı](LICENSE)
