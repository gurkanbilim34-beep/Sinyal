# JAMPIR PUMP/DUMP PRO WEB — statik başlangıç paketi

Bu sürüm Python/Render/Telegram kullanmaz. GitHub Pages üzerinde statik site olarak yayınlanabilir.

## Yayınlama
1. GitHub deposunda Settings > Pages.
2. Build and deployment: Deploy from a branch.
3. Branch: main, folder: /(root), Save.
4. Birkaç dakika sonra https://gurkanbilim34-beep.github.io/Sinyal/ adresi oluşur.

Depoda `index.html` kök dizinde olmalıdır. Bu paketteki `index.html` dosyasını deponun köküne yükleyin.

## Veri ve sınırlamalar
- Binance Futures `!ticker@arr` WebSocket kullanır.
- Bu akış 24 saatlik ticker alanlarını verir; gerçek 1 dakikalık hacim oranı değildir. Dolayısıyla 1.2x hacim filtresi bu prototipte gerçek 1 dakikalık hacim ölçümü olarak doğrulanmış değildir.
- Tarayıcı açıkken çalışır; sekme kapatılırsa tarama durur.
- Bildirim ve ses için kullanıcı izni/etkileşimi gerekir.
- Otomatik emir, Telegram, CoinGlass, ADL ve SMC teyit motoru bu statik ilk sürümde uygulanmamıştır.
