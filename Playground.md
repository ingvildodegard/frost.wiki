Har kopiert tutorial4 til Pitchplanner2. Vil strippe bort ting, og lage et skall. Prøvde med Grunt, men fant ikke ut hvordan jeg starter slik at den kjører kontinuerlig.


Gjorde litt research i forhold til hvordan ting henger sammen:
* Startpunkt package.json
* Viser til server.js
* Sier at vi skal lytte på porten definert i config (1337)
* Server: i app/routes/... står det definert hvor de ulike webadressene routes. Det står her at "/" skal føre til at index blir rendret, som gjør at vi leser index.ejs
* Client: i public/pitchplanner/config/... står det definert hvor de ulike webadressene routes. Det står her at "/" skal føre til at vi laster pitchplanner/views/pitchplanner.client.view.html. Alt som står på førstesiden ligger i denne html-filen