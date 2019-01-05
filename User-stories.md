### Uporabniške zgodbe, ki jih bova podprla in njihove zahteve

- [ ] **1. User register**  
Uporabnik se registrira v sistem. Poda vse potrebne podatke, naredi se mu tudi nov prazen profil. Prikaže se mu prazen profil  

Odvisnosti:  
User service registrira, profile service naredi nov prazen profil  

**Koraki:**
- Ime: `Nikola`
- Priimek: `Rikola`
- Username: `rikola`
- Email: `rikola@jamjam.si`
- Password: `123`


---

- [ ] **2. User login**  
Uporabnik se prijavi in prikaže se mu njegov profil  

Odvisnosti:   
User service naredi login in dobi podatke od profile servica.  

**Koraki:**
- Username: `rikola`
- Password: `123`
---

- [ ] **3. Song upload**  
Uporabnik naloži pesem. Pesem lahko doda na play listo.  

Odvisnosti:  
Upload service naloži pesm, njene podatke sporoči song service in profile service, da jo dodana na seznam/play listo.  

---

- [ ] **4. Song to playlist**  
Uporabnik pesem doda v playlisto  

Odvisnosti:  
Songservice in profileservice  

---

- [ ] **5. Stream**  
Uporabnik predvaja pesem.  

Odvisnosti:  
song service, library service