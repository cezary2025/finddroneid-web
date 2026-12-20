# finddroneid-web — Strona www i Polityka Prywatności

Oficjalna strona internetowa oraz Polityka Prywatności dla aplikacji mobilnej **FindDroneID** (MyDroneID) pod system Android (`app.mydroneid` / `pl.finddroneid.finddroneid`).

Strona jest w 100% statyczna (HTML5, CSS3, JS), zoptymalizowana pod kątem hostingu na **GitHub Pages** oraz wymogów **Google Play Console (Data Safety)** i **RODO/GDPR**.

---

## 📁 Zawartość repozytorium

- **`index.html`** — Strona główna prezentująca aplikację FindDroneID, funkcje (BLE, Wi-Fi, ESP32 USB, mapa, ślady) oraz bezpośrednie odnośniki do polityki prywatności i kontaktu.
- **`privacy.html`** — Dedykowana, pełna strona Polityki Prywatności z dynamicznym przełącznikiem języka (🇬🇧 English / 🇵🇱 Polski).
- **`.nojekyll`** — Znacznik dla GitHub Pages wyłączający przetwarzanie Jekyll (gwarantuje bezpośrednie serwowanie plików).
- **`CNAME`** — (Opcjonalny) konfigurator własnej domeny, np. `finddroneid.pl`.

---

## 🚀 Jak opublikować to repozytorium na GitHubie

### 1. Utwórz nowe repozytorium na GitHubie
1. Wejdź na [GitHub New Repository](https://github.com/new).
2. Nazwij repozytorium np.:
   - **`finddroneid-web`** (jeśli chcesz adres `https://<twoj-login>.github.io/finddroneid-web/`)
   - lub **`cezary2025.github.io`** (jeśli chcesz stronę pod adresem głównym konta `https://cezary2025.github.io/`)
3. Ustaw widoczność jako **Public**.
4. Nie zaznaczaj dodawania pliku README ani licencji (ponieważ mamy je już lokalnie).
5. Kliknij **Create repository**.

### 2. Wyślij kod do nowego repozytorium
W terminalu (w folderze `finddroneid-web`):
```bash
git remote add origin https://github.com/cezary2025/NAZWA_REPOZYTORIUM.git
git branch -M main
git push -u origin main
```

### 3. Włącz GitHub Pages
1. W nowym repozytorium na GitHubie wejdź w **Settings** &rarr; **Pages**.
2. W sekcji **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` oraz folder `/ (root)`
   - Kliknij **Save**.
3. Po 1–2 minutach strona będzie aktywna.

---

## 🔗 Adresy URL do Google Play Console

Po włączeniu GitHub Pages (dla repozytorium `finddroneid-web`):
- **Strona główna:** `https://cezary2025.github.io/finddroneid-web/`
- **Polityka prywatności (dla Google Play):** `https://cezary2025.github.io/finddroneid-web/privacy.html`

(Jeśli podepniesz własną domenę `finddroneid.pl`, adresami będą odpowiednio `https://finddroneid.pl/` oraz `https://finddroneid.pl/privacy.html`).
