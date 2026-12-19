# Finance Dashboard

Persoonlijk financieel dashboard voor Mitchel. Eén HTML-bestand, mobiel-first, donker thema, Nederlands. Dex zit er als easter egg in.

## Tabs
- **Overzicht** — belangrijkste KPI's: ECB-rente, Fed-rente, inflatie NL/VS, consumentenvertrouwen NL, Bitcoin live, EUR/USD, S&P 500.
- **Nederland** — CBS open data (geen sleutel): consumentenvertrouwen, economisch klimaat, koopbereidheid, huizenprijzen, CPI-inflatie, werkloosheid.
- **Eurozone** — ECB API (geen sleutel): deposit facility rate, HICP-inflatie, EUR/USD.
- **VS** — FRED (gratis API-sleutel nodig, in te vullen in de app): Fed-rente, CPI-inflatie, werkloosheid, Michigan-consumentenvertrouwen, Case-Shiller huizenprijzen, S&P 500, Nasdaq.
- **Vergelijk** — inflatie, beleidsrente, consumentenvertrouwen en huizenprijzen van NL/eurozone/VS in één grafiek (laatste 5 jaar).
- **Posities** — eigen posities met live crypto-koersen (CoinGecko), aandelen/ETF via Twelve Data-sleutel of handmatige koers. Export/import als JSON.
- **Nieuws** — koppen van NOS Economie en NU.nl Economie via rss2json.

## Data & privacy
Posities, API-sleutels en cache staan alleen in localStorage op het toestel. Macrocijfers komen maandelijks uit; koersen zijn live. Laatst opgehaalde cijfers worden gecached en getoond met tijdstempel als ophalen mislukt.

Geen financieel advies.
