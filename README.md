<h1 align="center">Server Status Checker</h1>

<p align="center">
  Kleine Python-CLI die een lijst servers en websites controleert: servers met een ping, websites met een HTTP-request.
  <br />
  Resultaten komen in de terminal, in een JSON-log en in een HTML-rapport.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.12-blue.svg" alt="Python 3.12" />
</p>

---

## Waarom Server Status Checker

Wie een handvol machines en websites beheert, wil snel weten welke bereikbaar zijn. Dat kan met
losse `ping`- en `curl`-commando's, maar dan moet je de lijst zelf bijhouden en de uitkomsten
nergens bewaard.

Server Status Checker houdt de lijst bij in `servers.json`, controleert alle items met één
commando, voegt elke meting toe aan `logs.json` en zet de volledige geschiedenis in een
HTML-tabel (`report.html`). Het project is gestart als oefening (zie de eerste commit).

## Functionaliteit

| Onderdeel | Commando / bestand | Wat het doet |
|---|---|---|
| Serverbeheer | `python main.py manage` | Interactief menu: server toevoegen, verwijderen, tonen |
| Controle | `python main.py check` | Pingt elk item van type `server`, doet een HTTP GET op elk item van type `website` |
| Statuslog | `logs.json` | Elke controle wordt toegevoegd aan de bestaande log (niet overschreven) |
| HTML-rapport | `report.html` | Tabel met naam, adres, status en tijdstip van alle gelogde metingen, opgemaakt met Bootstrap |

### Statusbepaling

| Type | Methode | Mogelijke status |
|---|---|---|
| `server` | `ping3.ping(adres, timeout=2)` | `OK` of `NOT OK` |
| `website` | `requests.get(f"http://{adres}", timeout=5)` | `2xx OK`, `3xx Redirect`, `404 Niet gevonden`, `5xx Serverfout`, `<code> Onbekende status`, of `Website fout: <melding>` bij een verbindingsfout |
| ander type | geen | `Onbekend type: <type>` |

## Hoe het werkt

```mermaid
graph TB
    person(["Gebruiker<br/>Terminal"])
    targets[("Servers en websites<br/>Uit servers.json")]

    subgraph systeem ["Server Status Checker"]
        direction TB
        main["main.py<br/>Click-CLI: manage / check"]
        manager["modules/manager.py<br/>Interactief menu, laden/opslaan"]
        checker["modules/checker.py<br/>Ping en HTTP-controle"]
        report["modules/html_report.py<br/>Vult de HTML-template"]
        servers[("servers.json<br/>Lijst met naam, adres, type")]
        logs[("logs.json<br/>Alle metingen")]
        template["templates/report_template.html<br/>Bootstrap-tabel met {{ROWS}}"]
        html["report.html<br/>Gegenereerd rapport"]
    end

    person -->|manage| main
    person -->|check| main
    main --> manager
    main --> checker
    manager -->|leest/schrijft| servers
    checker -->|laad_server| servers
    checker -->|ping / HTTP GET| targets
    checker -->|voegt toe| logs
    checker -->|alle resultaten| report
    report -->|leest| template
    report -->|schrijft| html

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef container fill:#438dd5,color:#fff,stroke:#2d6ca8
    classDef external fill:#7f8c8d,color:#fff,stroke:#606b6d

    class person person
    class main,manager,checker,report,servers,logs,template,html container
    class targets external
```

`main.py` is een `click`-groep met twee commando's. `manage` start het menu uit
`modules/manager.py`, dat de lijst in `servers.json` bewaart. `check` roept
`checker.run_checks()` aan: die laadt de lijst, controleert elk item, print het resultaat,
voegt de nieuwe metingen toe aan `logs.json` en geeft de volledige log door aan
`html_report.generate_html()`. Die vervangt `{{ROWS}}` in `templates/report_template.html` door
tabelrijen (alle waarden via `html.escape`) en schrijft `report.html`.

Alle bestandspaden zijn relatief, dus de commando's moeten vanuit de hoofdmap van de repo
gedraaid worden.

### Bestanden

| Bestand | Inhoud | Gebruikt door |
|---|---|---|
| `main.py` | CLI-ingang (`manage`, `check`) | gebruiker |
| `modules/manager.py` | `toevoegen_servers`, `laad_server`, `interactive_menu` | `main.py`, `modules/checker.py` |
| `modules/checker.py` | `run_checks`: ping/HTTP, logging naar `logs.json` | `main.py` |
| `modules/html_report.py` | `generate_html`: rapport uit template | `modules/checker.py` |
| `templates/report_template.html` | HTML-sjabloon met Bootstrap 5.3.2 via CDN | `modules/html_report.py` |
| `requirements.txt` | Vastgepinde dependencies | `pip` |

`servers.json`, `logs.json` en `report.html` worden lokaal aangemaakt en staan, net als
`__pycache__/`, in `.gitignore`.

## Tech stack

| Laag | Technologie |
|---|---|
| Taal | Python 3.12 |
| CLI | `click` |
| Servercontrole | `ping3` (ICMP-ping) |
| Websitecontrole | `requests` |
| Opslag | JSON-bestanden (`servers.json`, `logs.json`) |
| Rapport | HTML-template gevuld met `str.replace` en `html.escape`, Bootstrap via CDN |

## Gebruiken

```bash
git clone https://github.com/Xandropalomo03/server-status-checker
cd server-status-checker
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # macOS/Linux
pip install -r requirements.txt
```

Servers toevoegen, verwijderen of tonen:

```bash
python main.py manage
```

Het menu vraagt per item een naam, een IP-adres of hostname, en een type (`website` of
`server`). Het resultaat in `servers.json` ziet er zo uit:

```json
[
  {
    "naam": "webserver",
    "adres": "example.com",
    "type": "website"
  }
]
```

Bij een `website` geef je alleen de hostname op, zonder `http://`: de checker zet daar zelf
`http://` voor.

Alle items controleren en het rapport bijwerken:

```bash
python main.py check
```

Open daarna `report.html` in een browser.

## Bekende beperkingen

- Er zijn geen tests.
- Websites worden altijd via `http://` gecontroleerd, niet via `https://`.
- In het rapport is alleen de status `OK` of `200 OK` groen; elke andere status, ook bv. `204 OK`
  of een redirect, wordt rood getoond.
- `logs.json` groeit bij elke controle en wordt nooit opgeschoond; het rapport toont altijd de
  volledige geschiedenis.
