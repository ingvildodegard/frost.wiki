Husk å sette proxy-settings hvis jeg er på jobb. Evnt. bruk telefonen.

2016-04-01: Så på jquery-ui https://git.statoil.no/dws/experience/tree/master/public og http://teiid-dev.statoil.no:3000/dbr

2016-03-11: Fikset å sette contactperson på create team.

2016-03-04: Jobbet med pitchplanner. Fikk ikke til mlab, så jeg kjørte mongodb lokalt. Ser at users blir lagret ned riktig ved å sjekke http://localhost:1337/api/teams. 

Jobb-pc:
Status frost: Tror det virker mot Mongolab
Status pitchplanner: Får det ikke til å virke mot Mongolab, men fikk autentiseringsfeil. Så at det var en eldre versjon av mongoose i package.json. Oppdaterte dette, men greide ikke kjøre npm install.

Har kopiert tutorial4 til Pitchplanner. Vil strippe bort ting, og lage et skall. Prøvde med Grunt, men fant ikke ut hvordan jeg starter slik at den kjører kontinuerlig.


Gjorde litt research i forhold til hvordan ting henger sammen:
* Startpunkt package.json
* Viser til server.js
* Sier at vi skal lytte på porten definert i config (1337)
* Server: i app/routes/... står det definert hvor de ulike webadressene routes. Det står her at "/" skal føre til at index blir rendret, som gjør at vi leser index.ejs
* Client: i public/pitchplanner/config/... står det definert hvor de ulike webadressene routes. Det står her at "/" skal føre til at vi laster pitchplanner/views/pitchplanner.client.view.html. Alt som står på førstesiden ligger i denne html-filen
* sjekket dette inn på pitchplanner. Kan bruke commit-id 196da38d9705f16a9dfc8779852030bf9352fd4a som skall. Men her ligger også all logikken relatert til todo.

Team management:
* Begynte å legge inn team, men kom ikke så langt. Legg først inn team på samme måte som todo og user, og deretter kan jeg bytte ut mongoose med mongolab. 
* La applikasjonen ut i Azure, men det virket ikke nå. Det er jo sikkert pga manglende mongodatabase. Jeg satte mongo_pw som miljøvariabel i Azure. Bruk dette til å sette opp mongolab etter hvert. Se på det som ble gjort på hackathon på testinod.
* La inn team. Fikk ikke koblet inn contactperson skikkelig. Det som er sjekket inn virker nå en del, men ikke det som går på contactperson. Prøvde å fikse dette, men det gikk dårlig. Det ligger på stashen...

FROST: 
* Frost ligger nå i BitBucket!!
* Jeg får ikke startet applikasjonen på Azure. Skjønner ikke helt hvorfor. Klarer ikke se noe i loggene.
* Se litt på [denne Hackhands demoen - Instagram](https://hackhands.com/building-instagram-clone-angularjs-satellizer-nodejs-mongodb/)

Koblet til Azure: 
* [Azure i LKSK presentasjon](http://stdocker.cloudapp.net:8080/#/5/1)
* [Mongolab i LKSK presentasjon](http://stdocker.cloudapp.net:8080/#/7/2)