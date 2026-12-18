# Triominos Score Site

Een digitale en gebruiksvriendelijke score-app voor het bordspel Triominos. Geen gedoe meer met pen, papier en rekenfouten! Deze applicatie berekent automatisch de scores, houdt rekening met speciale bonussen (zoals een brug of zeshoek) en bewaart de statistieken in een handige ranking.

## 🚀 Functies

* **Toernooien & Losse spellen:** Speel een snelle pot of start een toernooi met een doelscore (bijv. 400 punten).

* **Automatische telling:** Vul de cijfers van de steen in en de app berekent direct de juiste waarde (optellen of vermenigvuldigen).

* **Bonussen & Straffen:** Ondersteuning voor brug- (+40) en zeshoek-bonussen (+50/60/70), plus automatische aftrek voor stenen bijnemen (-5) of passen (-10).

* **Live meekijken:** Gasten kunnen zonder account live de tussenstand volgen via een unieke 8-cijferige spelcode.

* **Vriendensysteem & Rankings:** Voeg vrienden toe, speel samen en bekijk wie de ultieme Triominos-kampioen is op het scorebord.

* **Smart Cleanup:** Geautomatiseerde achtergrondtaken sluiten inactieve spellen af of ruimen ze netjes op.

## 📸 Screenshots

*(Plaats hieronder je eigen afbeeldingen nadat je ze hebt gemaakt volgens de instructies)*

### 1. Dashboard & Ranking

> **Hoe maak je deze screenshot?**
>
> 1. Log in met je account.
>
> 2. Ga naar het hoofdscherm (Dashboard) waar je actieve spellen en toernooien staan.
>
> 3. Zorg dat de ranking of je vriendenlijst mooi in beeld is.
>
> 4. Maak de screenshot en sla op als `dashboard.png`.

### 2. Een nieuw spel instellen

> **Hoe maak je deze screenshot?**
>
> 1. Klik in het menu op "Toernooi starten" of "Los spel starten".
>
> 2. Vink een paar vrienden aan als medespelers.
>
> 3. Vul de instellingen in (bijv. doelscore 400).
>
> 4. Maak de screenshot vlak voordat je op de start-knop klikt en sla op als `setup.png`.

### 3. Scores invoeren & Bonussen

> **Hoe maak je deze screenshot?**
>
> 1. Open een actief spel.
>
> 2. Selecteer een speler en vul drie cijfers in bij het score-veld (bijv. 5, 5, 5).
>
> 3. Vink "Zeshoek sluiten" of "Brug" aan.
>
> 4. Maak de screenshot terwijl het formulier open staat en de automatische berekening toont. Sla op als `scoring.png`.

### 4. Live meekijken voor gasten

> **Hoe maak je deze screenshot?**
>
> 1. Kopieer de Spel-ID van een lopend potje.
>
> 2. Open een Incognito-venster en ga naar de startpagina.
>
> 3. Vul de code in.
>
> 4. Maak een screenshot van het live-scorebord en sla op als `live-view.png`.

## 💻 Lokaal installeren (met Laravel Herd)

Wil je de code bekijken, aanpassen of lokaal draaien? Volg dan deze stappen. We gebruiken [Laravel Herd](https://herd.laravel.com/), de makkelijkste manier om Laravel applicaties lokaal te draaien op Windows of macOS.

### Vereisten

* **Laravel Herd** geïnstalleerd.

* **Node.js** geïnstalleerd (voor de frontend assets).

* **Git** geïnstalleerd.

### Stappenplan

**1. Clone het project**
Open je terminal en navigeer naar de map waar Herd je projecten bewaart (meestal `~/Herd` op macOS of `C:\Users\<naam>\Herd` op Windows).

```
git clone https://github.com/ReneRuts/triominos.git
cd triominos

```

**2. Afhankelijkheden installeren**
Installeer de benodigde PHP- en JavaScript-pakketten:

```
composer install
npm install

```

**3. Frontend compileren**
Bouw de Tailwind CSS en Vite assets:

```
npm run build

```

*(Tip: gebruik `npm run dev` als je lokaal aanpassingen gaat doen aan de styling of scripts).*

**4. Omgevingsvariabelen (.env) instellen**
Kopieer het `.env.example` bestand naar `.env`:

```
cp .env.example .env

```

Genereer vervolgens de applicatiesleutel:

```
php artisan key:generate

```

**5. Database instellen**
Standaard gebruikt dit project een SQLite database (`database/database.sqlite`), wat ideaal is voor lokale ontwikkeling. Zorg ervoor dat `DB_CONNECTION=sqlite` in je `.env` bestand staat.
Voer daarna de migraties en seeders uit om de tabellen en test-data aan te maken:

```
php artisan migrate --seed

```

**6. De site bekijken!**
Omdat je Laravel Herd gebruikt, hoef je geen server te starten. Jouw applicatie is direct bereikbaar in je browser via:
👉 **http://triominos.test**

*(Optioneel) Achtergrondtaken simuleren:*
Dit project ruimt automatisch oude spellen op. Om deze cronjob lokaal te testen, kun je de scheduler handmatig laten meedraaien in een extra terminal-venster:

```
php artisan schedule:work

```