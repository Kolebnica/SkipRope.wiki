SWAGGER: [http://159.122.175.19:30003/api-specs/ui/?url=http://159.122.175.19:30003/api-specs/api/openapi.json#/artists/createArtist](http://159.122.175.19:30003/api-specs/ui/?url=http://localhost:8083/api-specs/api/openapi.json#/artists/createArtist)

- [x] **Zasnova arhitekture**
- shemo mikrostoritev in njihovih interakcij,
- primere sporočil in zahtevkov, ki jih bo obdelovala aplikacija, 
- nekaj kompleksnejših zahtevkov, pri obdelavi katerih bodo sodelovale vsaj tri mikrostoritve.   

**Shema:**  
![shema_latest](https://github.com/Kolebnica/SkipRope/blob/master/images/shema_latest.png)

**Primer zahtevkov in sporočil:**  
- userservice: `POST user (login)`, `PUT user (registration)`
- profileservice: `GET profile`
- songservice: `POST song (metadata)`, `POST/PUT stream (mp3)`, `GET stream/song`, `GET song by album/artist/user...`
- libraryservice: `GET/PUT artist(s)`, `GET/PUT  album(s)` 

**Kompleksnejši zahtevki:**
- _Upload song:_ ob nalaganju pesmi se preverijo veljavnosti artist/album id-jev (library service) in veljavnost user id-ja (profile service) + (api service in Frontend)
- _Get song:_ ob pridobivanju podatkov o pesmih se pesmi dodajo ime albuma in ime izvajalca, ki se pridobijo iz profile servica + (ApiService in Frontend)
- _Register user:_  ob registraciji se uporabniku naredi nov profil (user service, profile service, api service, frontend)
- _Get profile:_ ob pridobivanju profila ProfileService naloži tudi podatke o uporabniku in podatke o pesmih v playlistih profila (profile service, user service, song service).
---

- [x] **Vzpostavitev zvezne integracije**
- vse spremembe iz GitHub veje master prevede in zapakira (build),
- izvede teste enot (unit testing) – teste bomo dodali v nadaljevanju semestra,
- ustvari novo sliko Docker, 
- objavi sliko na portalu Docker Hub. 

**Seznam storitev, povezav na Travis in Dockerhub:**
- **userservice**: [Travis](https://travis-ci.org/Kolebnica/UserService), [Dockerhub](https://cloud.docker.com/u/skiprope/repository/docker/skiprope/userservice)
- **profileservice**: [Travis](https://travis-ci.org/Kolebnica/ProfileService), [Dockerhub](https://cloud.docker.com/u/skiprope/repository/docker/skiprope/profileservice)
- **libraryservice**: [Travis](https://travis-ci.org/Kolebnica/LibraryService), [Dockerhub](https://cloud.docker.com/u/skiprope/repository/docker/skiprope/libraryservice)
- **songservice**: [Travis](https://travis-ci.org/Kolebnica/SongService), [Dockerhub](https://cloud.docker.com/u/skiprope/repository/docker/skiprope/songservice)
- **apiservice**: [Travis](https://travis-ci.org/Kolebnica/ApiService), [Dockerhub](https://cloud.docker.com/u/skiprope/repository/docker/skiprope/apiservice)
- **frontend**: [Travis](https://travis-ci.org/Kolebnica/Frontend), [Dockerhub](https://cloud.docker.com/u/skiprope/repository/docker/skiprope/frontend)
---

- [x] **Upravljanje s konfiguracijo**
- Konfiguracija mikrostoritev z uporabo okoljskih spremenljivk. [Config file](https://github.com/Kolebnica/UserService/blob/master/config.yaml)
- Definiranje okoljskih spremenljivk ob zagonu vsebnikov Docker. [Docker deployment](https://github.com/Kolebnica/UserService/blob/master/userservice-deployment.yaml)
- Namestitev ponovite, tokrat z uporabo orodja Docker compose. [Docker compose](https://github.com/Kolebnica/SkipRope/blob/master/docker-compose.yaml): `docker-compose pull` in `docker-compose up`
- na smiselnem primeru podprite dinamično rekonfiguracijo storitve, npr. z uporabo konfiguracijskega strežnika. 

Primer: nastavi ključ `environments/dev/services/profileservice/1.0.0/config/skiprope-configs/show-email` na `True` ali `False`. Poizvedba na specifičen profil (npr. `/api/profiles/2`) v gnezdeni entiteti User glede na nastavitev vrne email polje ali ne.

Primer: nastavi ključ `environments/dev/services/profileservice/1.0.0/config/skiprope-configs/health/unhealthy` na `True` ali `False`. Poizvedba na `/health` vrne FakeHealth `UP` oz. `DOWN`.

Primer: nastavi ključ `environments/dev/services/libraryservice/1.0.0/config/skiprope-configs/tolerance-test` na vrednost med 0 in 100 (verjetnost uspešnega zahtevka za fault tolerance test).

---

- [x] **Odkrivanje storitev**
- Preučite in preizkusite 
   - odkrivanje vsebnikov z uporabo koncepta Docker network (npr. docker network ls) in imenom vsebnika ter
   - odkrivanje vsebnikov znotraj namestitve Docker compose. [Docker compose](https://github.com/Kolebnica/SkipRope/blob/master/docker-compose.yaml)
- Zasnujte odkrivanje storitev v vaši aplikaciji. [Etcd](http://henszey.github.io/etcd-browser/?fbclid=IwAR2QTFHutRrbvEsEIpHchlFKboUazgkpxXrsKt_HtN-iEHze6_Yah2hrSYc)

---

- [x] **Kubernetes**
- Deploy with kubernetes

**Povezave:**
- userservice: [http://159.122.175.19:30000/health](http://159.122.175.19:31767/health)
- profileservice: [http://159.122.175.19:30001/health](http://159.122.175.19:30001/health)
- songservice: [http://159.122.175.19:30002/health](http://159.122.175.19:30002/health)
- libraryservice: [http://159.122.175.19:30003/health](http://159.122.175.19:30003/health)
- apiservice: [http://159.122.175.19:30004/health](http://159.122.175.19:30004/health)
- frontend: [http://159.122.175.19:31168](http://159.122.175.19:31168)

- etcd: [http://159.122.175.19:31994](http://159.122.175.19:31994)
---

- [x] **API za preverjanje vitalnosti in Kubernetes Liveness Probes**
- V vaše storitve dodajte API za preverjanje vitalnosti.
- Implementirajte vsaj dve kontroli zdravja.
- V namestitvene datoteke Kubernetes za namestitve (deployments) dodajte Liveness Probes.
- Simulirajte bolno storitev (npr. z dinamično konfiguracijo ali POST zahtevkom) in opazujte, ali jo Kubernetes na novo zažene.

---

- [x] **Zbiranje metrik**
- Storitvam dodajte končno točko, na kateri izpostavite nekaj metrik.

Vse mikrostoritve imajo izpostavljen endpoint `/metrics`, metode v Beanih v mikrostoritvah pa so anotirane z `@Counted(name = "NameBeanCall", monotonic = true)`.

- Userservice: `http://159.122.175.19:30000/metrics`
- Profileservice: `http://159.122.175.19:30001/metrics`
- Songservice: `http://159.122.175.19:30002/metrics`
- Libraryservice: `http://159.122.175.19:30003/metrics`
- Apiservice: `http://159.122.175.19:30004/metrics`
---

- [x] **Kubernetes in dnevniške datoteke**
- Kubernetes ponuja osnovne mehanizme za delo z dnevniki.
- Preglejte dokumentacijo ukaza kubectl logs.
- Izpišite dnevniške datoteke vseh podov neke namestitve (deployment). `kubectl logs deployment/ime-deploymenta`

---

- [ ] **Implementacija centralnega beleženja dnevnikov**
- Storitev naj vsakemu dnevniškemu zapisu doda tudi kontekstne podatke (ime storitve, verzija, okolje...). V Log4j2 lahko za ta namen implementirate interceptor. [LogContextInterceptor.java](https://github.com/Kolebnica/UserService/blob/master/api/src/main/java/api/interceptors/LogContextInterceptor.java)
- Vaše mikrostoritve naj beležijo vse vstope in izstope v metode posameznih končnih točk REST.
- V orodju za pregled dnevnikov pripravite tri zanimive poizvedbe po dnevnikih (npr. izpis dnevnikov določene mikrostoritve, izpis vseh vstopov v določeno metodo, ...) [Kibana](https://logit.io/a/33d72cd8-fb2f-42e3-8b24-1bde2c8e5ae3/s/7c25d11f-59cd-4fad-a03e-11fea2162e66/kibana/access), [Vizualizacije](https://kibana.logit.io/app/kibana#/visualize?_g=(refreshInterval:(display:Off,pause:!f,value:0),time:(from:now-12h,mode:quick,to:now)))
---

- [x] **Izolacija in toleranca napak**
- Simulirajte napako pri enem izmed klicev med dvema mikrostoritvama (npr. mikrostoritev se registrira na napačnem naslovu ali na napačnih vratih).
- Cilj te naloge je omejiti širjenje vpliva napak posamezne mikrostoritve na celotno aplikacijo.
- Pripravite ustrezen nadomestni mehanizem (fallback), ki se bo prožil v primeru napake na klicani mikrostoritvi.
- Pri implementaciji odpornosti na napake lahko uporabite časovnik (timeout).
- Uporabite prekinjevalec toka (circuit breaker). Pripravite demo, v katerem prikažete različna stanja prekinjevalca toka (odprto, pol-odprto, zaprto).
- Ponovno simulirajte napako na eni izmed mikrostoritev in opazujte delovanje aplikacije.

V storitvi LibraryService ima metoda `getAlbum()` v AlbumBeanu pripravljen CircuitBreaker. Metoda se izvede uspešno glede na nastavitev ključa `environments/dev/services/libraryservice/1.0.0/config/skiprope-configs/tolerance-test`, ki naj ima vrednost med 0 in 100, t.j. verjetnost uspešnega zahtevka.

Fault tolerance se lahko testira takole:
1. Ključ `tolerance-test` se nastavi na neko nizko vrednost (npr. <10).
2. CircuitBreaker je skonfiguriran tako, da po 5 neuspešnih klicih metode getAlbum() prekine tok za 20 sekund. Naredi vsaj 5 neuspešnih klicev na `api/albums/{id}`, npr. `/api/albums/1`.
3. Ko se tok prekine, nastavi `tolerance-test` nazaj na 100.
4. Ponovno poskusi klicati `/api/albums/1`. Kljub temu, da je `tolerance-test` nastavljen na 100, bodo zahtevki videti "neuspešni" (tok je prekinjen, deluje metoda `getAlbumFallback()` do preteka delay-a).
5. Po preteku delay-a (nastavljen na 20 sekund) so zahtevki spet uspešni (deluje metoda `getAlbum()`).

---

- [x] **Uporaba zunanjih (3rd party) API-jev**
- V vašo aplikacijo vključite kak zunanji API.(https://rapidapi.com/macgyverapi/api/music-graph)
- Prikaze thumbnail in youtube link za izbrano pesem, ce obstaja (primer: klikni na `We are number one` songnail in pocakaj)