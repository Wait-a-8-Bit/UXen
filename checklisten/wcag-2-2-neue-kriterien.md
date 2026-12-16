---
titel: "WCAG 2.2: neue Kriterien der Stufen A und AA prüfen"
bereich: checklisten
erstellt: 2026-12-16
zuletzt_geprueft: 2026-12-16
---

# WCAG 2.2: neue Kriterien der Stufen A und AA prüfen

**Wofür:** Du hast bisher nach WCAG 2.1 geprüft und willst wissen, was mit Version 2.2 dazukommt. Die Liste enthält die sechs neuen Erfolgskriterien der Stufen A und AA, je mit Prüffrage und Codebeispiel.

Neu sind außerdem drei Kriterien der Stufe AAA (2.4.12, 2.4.13, 3.3.9), die hier fehlen. 4.1.1 Parsing ist entfallen. Inhalte, die WCAG 2.2 erfüllen, erfüllen auch 2.0 und 2.1. Die deutschen Bezeichnungen sind eigene Übersetzungen, Kürzel wie C43 verweisen auf Techniken und typische Fehler des W3C.

## 2.4.11 Fokus nicht verdeckt – Focus Not Obscured (Minimum), AA

- [ ] Seite mit Tab und Umschalt+Tab durchgehen: Bleibt jedes fokussierte Element mindestens teilweise sichtbar, auch neben fixierten Leisten, Chat-Fenstern und Bannern?

```css
/* Höhe der fixierten Kopf- und Fußleiste plus etwas Abstand, an das eigene Layout anpassen */
html { scroll-padding-block: 5rem 4rem; }
```

Ein Cookie-Banner fällt durch, wenn es das fokussierte Element ganz verdeckt. Selbst geöffnete Inhalte dürfen das, wenn sich das Element ohne Weiterspringen wieder freilegen lässt, etwa mit Escape oder durch Scrollen. Auf allen Bildschirmbreiten prüfen. Technik C43, typischer Fehler F110.

## 2.5.7 Ziehbewegungen – Dragging Movements, AA

- [ ] Geht alles, was per Ziehen funktioniert (sortieren, verschieben, Regler), auch mit einfachem Klicken oder Tippen?

```html
<ul id="aufgaben">
  <li><span>Testplan</span>
    <button type="button" data-richtung="hoch" aria-label="Testplan nach oben">↑</button>
    <button type="button" data-richtung="runter" aria-label="Testplan nach unten">↓</button></li>
  <li><span>Einladung</span>
    <button type="button" data-richtung="hoch" aria-label="Einladung nach oben">↑</button>
    <button type="button" data-richtung="runter" aria-label="Einladung nach unten">↓</button></li>
</ul>
<p id="meldung" role="status"></p>
<script type="module">
  const liste = document.querySelector('#aufgaben');
  liste.addEventListener('click', (event) => {
    const knopf = event.target.closest('button[data-richtung]');
    if (!knopf) return;
    const eintrag = knopf.closest('li');
    const hoch = knopf.dataset.richtung === 'hoch';
    const nachbar = hoch ? eintrag.previousElementSibling : eintrag.nextElementSibling;
    // Der Nachbar wird verschoben, damit der Fokus auf dem Button bleibt.
    if (nachbar) eintrag[hoch ? 'after' : 'before'](nachbar);
    const position = [...liste.children].indexOf(eintrag) + 1;
    const name = eintrag.querySelector('span').textContent;
    document.querySelector('#meldung').textContent = `${name}: Position ${position} von ${liste.children.length}`;
  });
</script>
```

Eine reine Tastatur-Alternative reicht nicht, es braucht etwas Anklickbares. Bei Reglern genügt ein Klick auf die Schiene oder ein Zahlenfeld daneben. Ausnahmen: Das Ziehen ist unverzichtbar, oder der Browser gibt die Funktion unverändert vor, etwa beim Scrollen. Technik G219, typischer Fehler F108.

## 2.5.8 Zielgröße – Target Size (Minimum), AA

- [ ] Ist jede Klick- und Tippfläche mindestens 24 × 24 CSS-Pixel groß?
- [ ] Falls nicht: Überschneidet ein Kreis mit 24 CSS-Pixeln Durchmesser um die Mitte der Fläche weder ein anderes Ziel noch den Kreis eines anderen zu kleinen Ziels?

```js
// In der Browserkonsole ausführen: listet Kandidaten unter 24 × 24 CSS-Pixeln
const auswahl = 'a[href], button, input:not([type="hidden"]), select, textarea, summary, [role="button"]';
console.table([...document.querySelectorAll(auswahl)]
  .map((el) => ({ el, r: el.getBoundingClientRect() }))
  .filter(({ r }) => r.width > 0 && r.height > 0 && (r.width < 24 || r.height < 24))
  .map(({ el, r }) => ({ element: el.tagName, name: el.ariaLabel || el.textContent.trim() || el.id,
    breite: r.width.toFixed(1), hoehe: r.height.toFixed(1) })));
```

Treffer von Hand bewerten. Innenabstand (`padding`) zählt zur Fläche, Zoomen gleicht zu kleine Ziele nicht aus. Weitere Ausnahmen: gleichwertiges, ausreichend großes Bedienelement auf derselben Seite, Ziel im Fließtext, unveränderte Browser-Darstellung, unverzichtbare oder rechtlich vorgeschriebene Darstellung. Technik C42.

## 3.2.6 Einheitlich platzierte Hilfe – Consistent Help, A

- [ ] Stehen Kontaktdaten, Kontaktformular, Hilfeseite oder Chatbot auf allen Seiten, auf denen sie vorkommen, in derselben Reihenfolge zu den übrigen Inhalten?

```html
<!-- Gemeinsamer Baustein, auf allen Seiten an derselben Stelle im Fußbereich einbinden -->
<nav aria-label="Hilfe und Kontakt">
  <ul><li><a href="/hilfe">Hilfe</a></li><li><a href="/kontakt">Kontakt</a></li></ul>
</nav>
```

Das Kriterium verlangt keine Hilfe. Es greift nur, wenn es sie gibt und sie sich auf mehreren Seiten wiederholt. Ein Link zur Hilfeseite genügt. Verglichen wird bei gleicher Zoomstufe und Ausrichtung. Technik G220.

## 3.3.7 Doppelte Eingaben – Redundant Entry, A

- [ ] Werden Angaben, die im selben Vorgang schon gemacht wurden, vorausgefüllt oder zur Auswahl angeboten?

```html
<fieldset>
  <legend>Rechnungsadresse</legend>
  <p><input type="radio" id="adresse-gleich" name="rechnung" value="gleich" checked>
    <label for="adresse-gleich">Wie Lieferadresse: Musterweg 1, 12345 Musterstadt</label></p>
  <p><input type="radio" id="adresse-andere" name="rechnung" value="andere">
    <label for="adresse-andere">Andere Adresse eingeben</label></p>
</fieldset>
```

Das automatische Ausfüllen des Browsers reicht nicht, die Website muss die Angaben selbst bereitstellen. Über eine beendete Sitzung hinaus muss nichts gespeichert werden. Ausnahmen: Die erneute Eingabe ist unverzichtbar, dient der Sicherheit, oder die frühere Angabe gilt nicht mehr. Technik G221.

## 3.3.8 Barrierefreie Anmeldung – Accessible Authentication (Minimum), AA

- [ ] Klappt jeder Schritt der Anmeldung, ohne sich etwas zu merken, abzutippen oder ein Rätsel zu lösen?
- [ ] Falls es Passwörter oder Codes gibt: Lassen sie sich einfügen, und kann ein Passwortmanager die Felder ausfüllen?

```html
<form action="/anmelden" method="post">
  <p><label for="email">E-Mail-Adresse</label>
    <input id="email" name="email" type="email" autocomplete="username" required></p>
  <p><label for="passwort">Passwort</label>
    <input id="passwort" name="passwort" type="password" autocomplete="current-password" required></p>
  <button type="submit">Anmelden</button>
</form>
```

Das gilt auch für das Zurücksetzen des Passworts, nicht aber für das Anlegen eines Kontos. Name, E-Mail-Adresse und Telefonnummer zählen nicht als Gedächtnisaufgabe. Ebenfalls zulässig: ein Anmeldeweg ohne Denkaufgabe, etwa ein Link per E-Mail (G218), und auf Stufe AA das Erkennen von Objekten oder selbst hinterlegten Bildern. Ein CAPTCHA mit Text zum Abtippen ist davon nicht gedeckt. Technik H100, typischer Fehler F109.

## Quellen

- [W3C WAI: What's New in WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/), abgerufen am 16.12.2026
- W3C WAI, Erläuterungen zu den Kriterien: [2.4.11](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html), [2.5.7](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html), [2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html), [3.2.6](https://www.w3.org/WAI/WCAG22/Understanding/consistent-help.html), [3.3.7](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html), [3.3.8](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html), abgerufen am 16.12.2026
- [W3C: Web Content Accessibility Guidelines (WCAG) 2.2, Empfehlung vom 12.12.2024](https://www.w3.org/TR/WCAG22/), abgerufen am 16.12.2026
- [W3C WAI: WCAG 2.2 Techniques Change Log](https://www.w3.org/WAI/WCAG22/Techniques/changelog.html), abgerufen am 16.12.2026

---

Automatisiert mit KI erstellt. Angaben ohne Gewähr, bitte vor dem Einsatz prüfen.
