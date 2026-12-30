# Devir

A single-player browser strategy game: push through five ages along one lane, balancing army, defense and the timing of each age-up, and destroy the enemy base. No account needed; saves stay in the browser.

**Play:** https://menesdeniz.itch.io/devir (English and Turkish)

![A match in the industrial age: both armies fighting over the gold mine in the middle of the lane](store/en-ekran-3-industrial-raid.png)

| Ancient age | Medieval age | Future age |
|---|---|---|
| ![Ancient age match](store/en-ekran-2-ancient-mine.png) | ![Medieval age match](store/en-ekran-4-medieval-store.png) | ![Future age match](store/en-ekran-5-future.png) |

## How to play

- Train frontline, ranged and heavy units; they march down the lane and fight on their own. There are three computer difficulty levels.
- Gold comes over time and from kills. XP comes from kills and base damage. With enough XP you can pay gold to age up, which brings new units, towers and a special ability.
- Build towers in the slots in front of your base, and hold the gold mine in the middle of the lane for extra income. Take it from the enemy to raid its stored gold.
- After 13:00 both bases slowly erode so that a match ends; you can turn this off in match setup.
- A skippable tutorial is offered on first launch.

| Action | Keys |
|---|---|
| Train frontline / ranged / heavy | 1 / 2 / 3 |
| Cancel the last waiting order | Backspace |
| Special ability | Q, then click the lane, or aim with ← / → and press Enter or Q |
| Age up | E |
| Game speed (1×, 1.5×, 2×, 3×) | F |
| Pause / resume | P or Esc (Esc or right click cancels aiming) |

Towers are built and sold from the slot menu.

**Limits:** needs a current desktop browser with WebGL2 (Chrome, Edge, Firefox or Safari 17+) and a window of at least 1280×720; there is no touch or mobile layout. There is one save slot, kept in the browser's local storage, with no sync between devices.

## For engineers

TypeScript, PixiJS 8, Vite. The simulation core (`src/data`, `src/sim`, `src/ai`) is deterministic: no DOM, no `Math.random`, no timers. Game state is plain JSON, with seeded randomness and checksummed saves. An architecture test enforces the layer rules. Type checking, unit tests (Vitest), a production build and a 200-game headless soak that checks state invariants run in CI; end-to-end tests (Playwright; Chromium, Firefox and WebKit) are in `e2e/` and are run locally. The game ships no image or audio files: units, towers and bases are drawn in code, and sound effects and music are synthesized with the Web Audio API. Headless match, tournament and soak tools (`npm run sim`) are used for balance.

**Layout:** `src/data` holds every balance and content number (ages, units, towers, abilities, AI profiles). `src/sim` runs a fixed-order tick over plain state, with its own seeded RNG (`src/sim/rng.ts`) and a state hash (`src/sim/hash.ts`). `src/ai` holds the computer opponent, which sees only an observation and issues the same commands as the player. `src/match` runs matches headless. `src/game` owns the fixed-step loop, saves and settings; `src/render`, `src/art`, `src/audio` and `src/ui` sit on top. `tests/architecture.test.ts` fails if `data`, `sim`, `ai` or `match` import a higher layer or use `document`, `window`, `Math.random`, `Date` or timers. Saves are validated on load: parse, version, checksum, structure, data references, state invariants (`src/game/save.ts`).

**Build and test** (Node.js 22 (22.12 or newer), 24, or 26+):

```bash
npm ci
npm run dev                          # dev server; add ?debug for the developer panel
npm run check                        # typecheck + Vitest + production build
npx playwright install               # once, to download the test browsers
npm run e2e                          # Playwright end-to-end tests
npm run sim -- soak --games 200      # headless matches with invariant and stall checks
```

## How it was built

Built by directing AI coding agents. I designed the architecture, the test strategy and the acceptance criteria. Design documents are in `docs/` (Turkish).

The source is public for reading. No license is granted for reuse.

---

## Türkçe

İlkel Çağ'dan Gelecek Çağı'na uzanan tek bir koridorda ordunu, savunmanı ve çağ atlama zamanını dengeleyerek rakip
üssü yıktığın, tek oyunculu bir tarayıcı strateji oyunu. Hesap gerekmez; kayıtlar tarayıcıda tutulur.

**Oyna:** https://menesdeniz.itch.io/devir — arayüz Türkçe ve İngilizce (Ayarlar → Dil; ilk açılışta tarayıcı diline göre).

## Nasıl oynanır

- **Amaç:** rakibin üssünü yık, kendi üssünü koru.
- **Birlikler** kendi üssünden çıkıp kendiliğinden ilerler ve savaşır. Üç rol vardır: ön hat, ağır birliği yener;
  ağır birlik, menzilli kümesini ezer; menzilli birlik, ön hattı yıpratır.
- **Rakip** bilgisayardır; üç zorluk vardır: Kolay, Normal, Zor.
- **Altın** zamanla ve düşman öldürerek gelir. **Deneyim** öldürmelerden ve rakip üsse verilen hasardan birikir;
  eşik dolunca altın ödeyerek yeni çağa geçersin.
- **Kuleler** üssünü savunur ama üssü tek başına korumaz. **Özel yetenek** her çağda değişir.
- **Maden:** koridorun ortasındaki madeni tutan taraf her saniye altın kazanır; yarısı madenin deposunda birikir,
  madeni sahibinden alan depoyu yağmalar.
- **Aşınma:** 13:00'ten sonra iki üs de her saniye azami canının binde 5'ini kaybeder; maç uzayıp kilitlenmez.
  Varsayılan olarak açıktır, maç kurulumunda kapatılabilir.
- İlk açılışta öğretici önerilir; ana menüden istediğin zaman tekrar açabilirsin.

| Eylem | Klavye |
|---|---|
| Ön hat / menzilli / ağır üret | 1 / 2 / 3 |
| Son bekleyen siparişi iptal et | Backspace |
| Özel yetenek | Q, sonra koridora tıkla (veya ←/→ ile hedefle, Enter/Q ile uygula) |
| Hedeflemeyi iptal et | Esc veya sağ tık |
| Çağ atla | E |
| Oyun hızı (1× / 1,5× / 2× / 3×) | F |
| Duraklat / devam et | P veya Esc |

Kulelerin ayrı bir kısayolu yoktur; yuvaya tıklanıp açılan menüden kurulur ve satılır. Kısayollar Ayarlar ekranında listelenir.

## Geliştirme

Gereksinim: Node.js 22 (22.12+), 24 veya 26+ (Vitest 5 bunu ister; CI Node 24 kullanır).

```bash
npm ci
npm run dev             # http://localhost:5173 — ?debug ile geliştirici paneli
npm run check           # tip denetimi + birim testleri + üretim derlemesi
npx playwright install  # bir kez: test tarayıcılarını indirir
npm run e2e             # Playwright uçtan uca testleri
```

Denge araçları ve diğer komutlar için [CLAUDE.md](CLAUDE.md); tasarım ve mimari için `docs/` klasörü
([ürün tanımı](docs/urun-tanimi.md), [PRD](docs/prd.md), [oyun tasarımı](docs/oyun-tasarimi.md),
[teknik tasarım](docs/teknik-tasarim.md), [yol haritası](docs/yol-haritasi.md)).

## Yayın (itch.io, HTML5)

1. `npm run build` — tamamen statik çıktı `dist/` klasörüne yazılır (göreli yollar; alt dizinde çalışır).
2. `dist/` klasörünün **içeriğini** zip'le (zip'in kökünde `index.html` olmalı).
3. itch.io'da yeni proje → Kind of project: **HTML** → zip'i yükle → "This file will be played in the browser".
   Önerilen gömme boyutu 1280×720, "Fullscreen button" açık. Alternatif: `butler push dist <kullanıcı>/devir:html5`.
4. Sayfa metni (İngilizce + Türkçe), sayfayı güncelleme adımları, kapak (630×500) ve ekran görüntüleri `store/` klasöründedir:
   [`store/itch-sayfasi.md`](store/itch-sayfasi.md).

Aynı `dist/` klasörü GitHub Pages veya Cloudflare Pages gibi herhangi bir statik barındırmada da çalışır.
Desteklenen tarayıcılar: Chrome, Edge, Firefox (son iki ana sürüm), Safari 17+; WebGL2 gerekir. En küçük pencere 1280×720;
mobil/dokunmatik düzen yoktur.
