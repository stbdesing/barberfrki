# Biser Cuts - zakazivanje termina
Pokretanje: `node server.js` (Node 18+, bez dodatnih paketa) -> http://localhost:3000
- Klijenti: `/`   - Frizer: `/admin` (Biser; PIN: resnik12)
Frizer u adminu (donji dio, "Promjena PIN-a") moze sam promijeniti PIN (4-20 slova/cifara); promijenjen PIN se ne vraca na pocetni pri restartu.

## Podesavanja u adminu
- Svaki frizer bira trajanje svog termina.
- Vlasnik (prvi frizer) dodaje/mijenja usluge i cijene i dodaje/brise frizere.
- Limit: 2 buduca termina po broju telefona, 6 novih rezervacija na sat po IP adresi (server.js, na vrhu).
- Tekst o privatnosti: public/privacy.html (promijeniti za svaki salon).

## Cuvanje podataka (da se termini ne gube)
Env varijable na Renderu:
- `UPSTASH_REDIS_REST_URL` i `UPSTASH_REDIS_REST_TOKEN` (besplatna baza na upstash.com, kartica "REST API")
- `BARBER_PIN` (opcionalno, 4-20 slova/cifara; postavlja PIN umjesto resnik12)
- opcionalno `SHOP_TZ` (default Europe/Belgrade)
Bez Upstasha se podaci cuvaju u data.json (na besplatnom Renderu se brisu pri restartu).

## Telegram obavjestenja (opcionalno)
`TELEGRAM_BOT_TOKEN` (od @BotFather) i `TELEGRAM_CHAT_ID` (vise id-eva odvojiti zarezom).
