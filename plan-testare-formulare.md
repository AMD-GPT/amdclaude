# Plan complet de testare câmpuri formulare, pe priorități

Numerele între paranteze trimit la punctele din planul original (01–33).

## Principiu: acoperire totală
- Toate nivelurile P1, P2 și P3 sunt obligatorii. Prioritățile stabilesc doar ordinea de execuție, nu ce se omite.
- Fiecare câmp × fiecare verificare are un rezultat.
- Fiecare pagină, formular, pas, stare, modal și câmp condițional din scop intră în inventar și în test.
- Toate limbile, viewporturile (360, 390×844, 820, 1280 și, în scop, 4K), browserele și temele se repetă pentru fiecare formular.
- „Nu se aplică" se acceptă doar cu motiv scris.
- „Netestat" și „Neconcludent" nu pot rămâne la final: se retestează sau se marchează „Blocat", cu motiv și ce e necesar pentru deblocare.

## 0. Pregătire și reguli (înainte de orice test)

**0.1 Orchestrator (01).** Încarcă `~/.codex/skills/qa/SKILL.md`. Citește `AGENTS.md` al proiectului și checklistul comun indicat de skill. Aplică în ordine: istqb-qa, form-qa, mobile-qa, ui-elements-qa, images-qa, site-tech-qa, platform-advanced-qa, integrations-qa, infra-advanced-qa, extra-qa, source-code-qa. Marchează explicit dimensiunile neaplicabile. Pentru auditul de cod folosește catalogul de defecte, calibrarea severității și regulile contra falselor pozitive din source-code-qa.

**0.2 Memorie (02).** Consultă regulile și starea de referință ale proiectului înainte de navigare. Exemple: regulile de curățenie și interdicția comenzilor pentru The BOX, selecțiile aprobate pe limbi pentru MOLDASIG, coșul de referință pentru SoNiceParty. Aplică numai nota relevantă. Dacă starea de pornire diferă de referință, consemnează diferența înainte să modifici ceva. Nu folosi credențiale reale.

**0.3 Agent de testare (03).** După încărcarea skill-ului qa, invocă agentul `amd-testing` la fiecare testare, retestare, verificare sau audit. Transmite URL-ul, scopul, regulile din AGENTS.md, memoria aplicabilă, matricea și restricțiile. Centralizează rezultatele în aceeași matrice. Agentul respectă aceleași reguli de aprobare și curățenie.

**0.4 Mediu (04).** Notează URL-ul exact, obiectivul, mediul, limbile, browserul, OS-ul, viewportul, starea sesiunii, consimțământului și stocării. Identifică acțiunile cu efect extern. Pregătește date fictive variate, un mediu de test și o metodă de restaurare. Nu folosi conturi admin.

**0.5 Formulare de cont (05).** Pregătește FORM-01–10 cu `~/.codex/skills/qa/references/account-form-test-plan.md`. Adaptează: încărcarea și consimțământul, fluxul și câmpurile obligatorii, identificatorul, e-mailul și telefonul, parola și codul, termenii și linkurile, accesibilitatea, dovezile, limba și revenirea, mobilul și integrările. Pornește Console și Network înainte de prima navigare.

## 1. Inventar și mod de execuție

**1.1 Inventar pe pagină și stare (06).** Enumeră fiecare câmp vizibil sau accesibil în scop: filtre, căutare, newsletter, câmpuri repetate, modale, formulare în mai mulți pași. Repetă după acțiunile care dezvăluie câmpuri condiționale. Notează separat valorile ascunse observate în DOM. Câmpurile care devin vizibile primesc propriile cazuri.

**1.2 Fișă pe câmp (07).** Notează pagina, formularul, pasul, starea, eticheta, tipul, id, name, valoarea implicită, obligatoriu/opțional, formatul, limitele, autocomplete, inputmode și dependențele. Pentru două câmpuri similare păstrează două intrări.

**1.3 Execuție punct cu punct (08).** Pentru fiecare câmp parcurge verificările aplicabile și înscrie un rezultat pentru fiecare combinație câmp × verificare, cu identificatori de tip P02/F01/C03/10-LIPIRE-31. JavaScript în browser doar pentru citire. Stări: Trecut, Eșuat, Blocat, Netestat, Neconcludent, Nu se aplică, cu motiv unde e cazul. O bifă la nivel de formular nu acoperă niciun câmp.

## 2. P1: critic (se execută primul)

### Cazuri pe câmp, înainte de trimitere

**P1.1 Valori de bază (09).** Schimbă câte o singură variabilă. Încearcă valoare validă, gol, doar spații, format invalid. Separă tastarea, lipirea și ieșirea cu Tab. Distinge trunchierea, validarea nativă și cea a aplicației. Verifică dacă eroarea dispare după corectare.

**P1.2 Limite (10).** Pentru fiecare minim și maxim documentat testează sub, la și peste prag. Exemplu pentru maxim 30: tastează separat 29, 30 și 31, apoi repetă prin lipire. Măsoară valoarea din DOM înainte și după Tab. Dacă regula cere trunchiere, așteaptă 29, 30, 30. Dacă cere respingere, verifică momentul și mesajul.

**P1.3 E-mail (12).** Încearcă separat `mara@`, `mara+catalog@example.com`, majuscule, subdomeniu, spații marginale. Consemnează dacă valoarea e păstrată, normalizată sau respinsă.

**P1.4 Telefon (13).** Compară litere, număr scurt și număr fictiv complet cu prefix. Verifică masca la tastare și lipire. După un număr cu +373, schimbă țara în România și notează dacă prefixul, masca și valoarea se actualizează conform regulii.

**P1.5 Parolă, confirmare, cod (14).** Încearcă fiecare regulă separat: lungime, indicator, mască, confirmare nepotrivită, format cod. Verifică lipirea și managerul de parole cu date fictive. Verifică dacă schimbarea vizibilității păstrează valoarea.

**P1.6 Selectoare, acorduri, dependențe (15).** Compară „Alege o opțiune" cu o alegere validă. Verifică radio, checkbox, valorile implicite, eticheta clicabilă, acordurile obligatorii și opționale, efectul asupra câmpurilor afișate sau ascunse. Inspectează destinația linkurilor din scop.

### Trimiteri aprobate și urmărirea rezultatului

**P1.7 Aprobare pe lot (22, modificat).**
- Se aprobă un lot o singură dată, doar pentru cazurile invalide cu aceeași țintă (același URL, formular și endpoint).
- Înainte de lot se prezintă lista cazurilor (câmp, valoare, rezultat așteptat), URL-ul și mediul. Execuția pornește doar după confirmare explicită în chat.
- Rămân cu aprobare individuală, de fiecare dată: orice trimitere validă (creează date reale: CRM, e-mail, înregistrări), trimiterile cu fișiere, Enter, retrimiterea din dialogul browserului, reîncercările și orice trimitere în afara listei aprobate.
- Oprire automată a lotului la prima trimitere neașteptată: click accidental, redirect, cerere neprevăzută în Network, eroare de server. Se verifică Network, se consemnează și se cere o nouă aprobare.
- Înainte de fiecare caz din lot se reconfirmă URL-ul, valorile, focusul și ținta după scroll sau schimbare de layout.
- După lot se notează UI, Console și Network separat pentru fiecare caz.

**P1.8 Cazuri invalide (23).** După aprobare testează formularul gol și fiecare regulă verificată la trimitere, în cazuri independente. Exemplu: celelalte date conforme, doar termenii obligatorii nebifați. Verifică mesajul în limba paginii, poziția, focusul și păstrarea celorlalte date. Dacă o eroare anterioară ascunde rezultatul, marchează Neconcludent și retestează.

**P1.9 Cazuri valide și integrări (24).** În staging folosește o valoare distinctă, de exemplu „Solicitare catalog Orion". După aprobare individuală verifică progresul, mesajul, ruta și rezultatul efectiv. Unde intră în scop verifică o singură înregistrare CRM, maparea câmpurilor și UTM, SSO sau e-mailul RO/RU/EN în Inbox și Junk, cu aprobare separată pentru fiecare trimitere. Verifică expeditorul, subiectul, localizarea și linkul. Dacă integrarea cere acces indisponibil, solicită dovada persoanei autorizate și marchează Blocat dacă lipsește.

**P1.10 Recuperare și duplicare (25).** Verifică starea butonului cât timp cererea aprobată e în curs, revenirea după timeout și expirarea sesiunii. După succes, la Back/Forward urmărește dacă apare o nouă cerere în Network. Dacă apare dialogul de retrimitere, consemnează-l și cere aprobare înainte de confirmare. Restabilește setările de rețea după simulare.

**P1.11 Dovezi pe trei niveluri (26).** După fiecare flux notează separat UI, Console și Network. Corelează cererea cu acțiunea după moment și identificator și redactează datele sensibile. Dacă browserul blochează cererea, regula serverului rămâne neconfirmată pentru acel caz. Atributul `method` sau `action` din DOM nu dovedește trafic.

**P1.12 Câmpuri obligatorii și asterisc (nou).** Verifică asteriscul `*` la fiecare câmp obligatorii și lipsa lui la cele opționale, legenda „* obligatoriu", `required` și `aria-required`, coerența cu comportamentul real (câmp cu asterisc acceptat gol sau câmp fără asterisc respins), asteriscul accesibil pentru cititor de ecran, în toate limbile. Verifică și dacă obligativitatea e aplicată la back-end, nu doar în front-end.

**P1.13 Lungime min/max, front-end și back-end (nou).** Pentru fiecare câmp notează separat regula din front-end (`minlength`, `maxlength`, validare JS) și regula din back-end. Compară valorile sub/la/peste prag introduse prin UI cu cele trimise direct la endpoint (cerere fără UI, în staging, cu aprobare conform P1.7). Verifică dacă `maxlength` din HTML poate fi ocolit (DOM modificat, cerere directă), dacă backend-ul respinge, trunchiază sau acceptă valori peste limită, mesajul și codul HTTP, și dacă limitele din front-end și back-end coincid.

**P1.14 Validare SQL și coloane din baza de date (nou).** Verifică lungimea maximă a valorii față de coloana din baza de date (depășirea dă eroare tehnică, trunchiere silențioasă sau respingere), encodingul (diacritice, emoji, chirilic, 4 octeți UTF-8), caracterele care ating delimitatori (`'`, `"`, `\`, `;`, `--`, `%`), valorile `NULL`, string gol față de lipsă, unicitatea și constrângerile (UNIQUE, NOT NULL). Verifică că erorile SQL nu apar în UI sau în răspuns. Injecția SQL rămâne la P2.6.

**P1.15 Tipul de date acceptat (nou).** Pentru fiecare câmp notează tipul așteptat (text, număr întreg, zecimal, dată, boolean, listă, fișier) și verifică în UI și în back-end: text în câmp numeric, număr în câmp text, zecimale în întreg, valori negative, zero, notație științifică (`1e5`), `NaN`, `Infinity`, dată invalidă (31 februarie), boolean ca text, valoare în afara listei de opțiuni, tip trimis de aplicație față de cel așteptat (string/număr/array/obiect în JSON), parametri dubli sau lipsă. Verifică mesajul, codul HTTP și absența erorilor tehnice.

## 3. P2: important

**P2.1 Text și metode de introducere (11).** Diacritice, emoji, spații Unicode, text pe mai multe rânduri, direcție dreapta–stânga unde se aplică. Exemplu textarea: „Cerere pentru Chișinău" pe primul rând și „Catalog nou 🙂" pe al doilea. Verifică autofill, selectare totală, Undo, drag-and-drop după caz.

**P2.2 Numere, date, fișiere (16).** Limitele relevante, inclusiv zero sau zecimale, ordinea între date, tipul și dimensiunea fișierului. Verifică adăugarea și eliminarea unui fișier fictiv. Acțiunile care trimit fișierul pe server respectă regula de trimitere individuală.

**P2.3 Navigare și stare (17).** Înainte de trimitere verifică Back/Forward, reîncărcarea, două taburi, schimbarea limbii. Notează valorile păstrate, parolele reapărute, ruta și parametrii de revenire. Separă restaurarea aplicației de autofill-ul browserului.

**P2.4 Tastatură și erori (18).** Tab, Shift+Tab, ordinea și vizibilitatea focusului, lipsa capcanelor, numele accesibil, asocierea etichetei și descrierii erorii. Verifică anunțul erorii cu cititor de ecran unde e disponibil. Enter care poate trimite intră la P1.7.

**P2.5 Viewport și mobil (19).** Verifică 360, 390×844, 820 și 1280 px ca repere. Adaugă orientări, browsere și 4K când sunt în scop. Măsoară depășirea orizontală, zona clicabilă și dimensiunea fontului (repere: 44×44 px și 16 px). Verifică dacă bannerul, butonul flotant sau tastatura virtuală acoperă câmpul, eroarea, linkurile ori butonul. Distinge dispozitivul real de emulare.

**P2.6 Securitate la input (nou).** Doar în staging și cu autorizare, cu payload-uri inofensive de verificare, fără exploatare. Pentru fiecare câmp text:
- XSS: `<script>`, `"><img src=x onerror=...>`, `javascript:` în câmpuri cu URL. Verifică dacă valoarea apare codificată în UI, e-mail și răspunsuri.
- Injecție SQL și similare: `'`, `' OR '1'='1`, `;--`. Urmărește erori tehnice, răspunsuri anormale sau diferențe de comportament.
- Caractere speciale: `\`, `%00`, `{{7*7}}`, `${7*7}`, CRLF în câmpuri care ajung în antete de e-mail.
- Valori foarte lungi (peste maxim de mai multe ori) și Unicode neobișnuit.
- Consemnează dacă input-ul e respins, curățat sau păstrat, la client și la server. Datele fictive nu conțin informații reale.
- Trimiterile cu payload-uri urmează regula de aprobare pe lot (P1.7).

**P2.7 Rate limiting și anti-spam (nou).** Doar în staging, cu aprobare explicită și număr maxim de trimiteri stabilit în avans. Fără DoS.
- Trimiteri repetate rapide (de exemplu 5–10, în limita aprobată): verifică dacă apare limitarea, mesajul, codul HTTP și perioada de blocare.
- Honeypot: verifică dacă un câmp ascuns completat este respins fără a trăda regula utilizatorului legitim. Se completează prin DOM doar la aprobare.
- Verifică dacă CAPTCHA/Turnstile e cerut după un prag și dacă limitarea persistă după reîncărcare sau schimbare de tab.
- Verifică deblocarea după expirarea perioadei și restabilirea stării normale.

**P2.8 Concurență (nou).**
- Același formular în două sesiuni sau taburi, cu valori diferite, trimise în succesiune rapidă (după aprobare).
- Același formular trimis simultan din două taburi: verifică duplicarea înregistrărilor, suprascrierea sau eroarea corectă.
- Sesiune expirată într-un tab în timp ce celălalt rămâne activ.
- Modificarea limbii sau a consimțământului într-un tab și efectul în celălalt.
- Verifică un singur rezultat consistent în CRM sau backend, unde intră în scop.

**P2.9 Localizare (nou).** Pentru RO, RU și EN:
- Formate de dată (zz.ll.aaaa, ll/zz/aaaa, ISO), separatori de număr (virgulă/punct, spațiu pentru mii) și monedă (MDL, RON, EUR, USD) în câmpuri, mesaje și rezumate.
- Ordinea și etichetele câmpurilor de nume și adresă, formatul prefixului telefonic, alfabetul chirilic și diacriticele în valori și mesaje.
- Mesajele de eroare, textele legale și linkurile din limba curentă, fără texte netraduse sau amestecate.
- Păstrarea valorilor și a formatului la schimbarea limbii.
- E-mailurile și mesajele de confirmare în limba selectată.

**P2.10 Accesibilitate extinsă (nou).** Cititor de ecran real (NVDA, VoiceOver) pe fluxul complet. Verifică `aria-live` pentru erori, `aria-invalid`, `aria-required`, `aria-describedby`, ordinea de citire, anunțul succesului, contrastul în stările de eroare, focus, hover și disabled.

**P2.11 Compatibilitate browsere (nou).** Chrome, Firefox, Safari (macOS și iOS), Edge și browserul Android. Compară validarea nativă, mascarea, autofill-ul, date pickerul, selectoarele, încărcarea fișierelor și mesajele de eroare între browsere.

**P2.12 Date duplicate (nou).** Același e-mail, telefon sau identificator trimis de două ori. Verifică regula de unicitate, mesajul, lipsa scurgerii de informații despre conturi existente, comportamentul cu majuscule/minuscule și spații diferite.

**P2.13 Câmpuri personalizate (nou).** Autocomplete adresă, căutare cu sugestii, selectoare cu căutare, date picker, slidere, editoare de text. Verifică tastatura, selecția cu mouse și touch, lipsa rezultatelor, rezultate multe, valoarea trimisă față de cea afișată.

**P2.14 Erori de server (nou).** Doar în staging. Simulează 400, 401, 403, 404, 429, 500, 503, răspuns lent, răspuns gol sau invalid, timeout. Verifică mesajul prietenos, absența detaliilor tehnice, păstrarea datelor introduse și posibilitatea de reîncercare. Fiecare trimitere simulată respectă regula de aprobare.

**P2.15 Input pe mobil (nou).** Verifică tipul tastaturii (`inputmode`, `type`), corecția automată, majusculele automate, `autocomplete`, `enterkeyhint`, comportamentul la rotire și la redimensionare cu tastatura deschisă.

## 4. P3: secundar (obligatoriu dacă este în scop)

**P3.1 Afișare și consimțământ (20).** Zoom 200–400%, rearanjarea conținutului, contrast, temă întunecată, mișcare redusă. Verifică politica de confidențialitate, starea consimțământului, schimbarea lui și textele în limbile aprobate.

**P3.2 Reziliență (21).** În mediul de test: rețea lentă, offline, dependențe indisponibile, JavaScript dezactivat. Verifică încărcarea CAPTCHA/Turnstile și mesajele lui. Rezolvarea CAPTCHA se face manual.

**P3.3 Inspecție defensivă (27).** În codul și răspunsurile disponibile: validarea pe server, protecția CSRF, atributele cookie-urilor, CSP și HSTS, redirecționările, tratarea textului introdus, erorile tehnice. Corelează cu fluxul normal și dovezile existente.

**P3.4 Analytics, performanță, SEO (28).** Declanșarea evenimentului configurat (de exemplu `form_submit`) în funcție de acțiune și consimțământ. Absența datelor personale din URL, loguri și analytics. TTFB, FCP, INP când sunt măsurabile. Indexare, canonical, hreflang unde sunt relevante.

**P3.5 Confidențialitate și GDPR (nou).** Ce date pleacă la terți (analytics, pixeli, CAPTCHA) înainte și după consimțământ. Retenția datelor, dreptul la ștergere și la export, textul de informare, bifa de consimțământ nepre-bifată, retragerea consimțământului.

**P3.6 Sesiune și autentificare (nou).** Expirarea sesiunii, logout în alt tab, reînnoirea tokenului CSRF, redirect după login, păstrarea datelor completate la expirare, protecția paginilor private.

**P3.7 E-mailuri tranzacționale (nou).** Randare în Gmail, Outlook și mobil. Verifică linkurile, dezabonarea, expeditorul, subiectul, limba, antetele SPF/DKIM/DMARC, mesajele în Junk, unicitatea e-mailului trimis.

**P3.8 Fus orar și ceas (nou).** Câmpuri de dată și oră, fusuri orare diferite, trecerea la ora de vară/iarnă, dată la limită (31 dec, 29 feb), formatul stocat față de cel afișat.

## 5. Raport, curățenie, retestare

**5.1 Controlul acoperirii (29).** Compară inventarul cu matricea finală și invers, matrice → inventar, pentru câmpuri omise. Matricea trebuie să arate 100% din combinațiile câmp × verificare. Pentru fiecare câmp și caz notează tehnica, datele, pașii, așteptatul, observatul, viewportul, starea și dovada. Exemplu: `P01/F01/C03/10-LIPIRE-31 · 390×844 · așteptat 30 după lipire · observat 31 după Tab · Eșuat · captură și lungime din DOM`.

**5.2 Defecte (30).** Ordine: Blocker → Critical → Major → Minor. Pentru fiecare: titlu, mediu (URL, OS, browser, viewport), descriere, precondiții, pași, așteptat, actual, prioritate, captură, loguri relevante. Separă observațiile de defectele demonstrate.

**5.3 Restaurare (31).** Restaurează datele și setările schimbate: consimțământ, stocare, sesiune, rețea, viewport, temă. Închide taburile de test. Respectă excepțiile din memoria proiectului, inclusiv registrele de consimțământ care se păstrează. Enumeră urmele care nu pot fi eliminate.

**5.4 Retestare (32).** Confirmă mai întâi fiecare bug anterior (Rezolvat/Nerezolvat). Rulează apoi regresia pe zonele afectate și consemnează orice Regresie nouă.

**5.5 Concluzie (33).** Raportează explicit acoperirea pe pagini, formulare și câmpuri: numărul total de combinații, câte sunt Trecut, Eșuat, Blocat și Nu se aplică, și lista completă a celor Blocat cu motiv.

**Criteriu de ieșire:** 100% din P1, P2 și P3 executat sau Blocat cu motiv, zero Netestat/Neconcludent, zero defecte Blocker/Critical deschise.

## 6. Checklist de execuție (per punct)

Pentru fiecare câmp, bifează fiecare verificare cu: Trecut / Eșuat / Blocat / Nu se aplică (cu motiv).

### 0. Pregătire
1. Verifică skill-ul qa încărcat și AGENTS.md citit.
2. Verifică memoria proiectului și starea de referință.
3. Verifică invocarea agentului `amd-testing`.
4. Verifică URL-ul, mediul, limbile, browserul, OS-ul, viewportul, sesiunea, consimțământul și stocarea.
5. Verifică datele fictive și metoda de restaurare.
6. Verifică pornirea Console și Network înainte de prima navigare.
7. Verifică planul FORM-01–10 pregătit.

### 1. Inventar
1. Verifică că toate câmpurile vizibile sunt listate.
2. Verifică câmpurile condiționale după acțiunile care le dezvăluie.
3. Verifică valorile ascunse din DOM.
4. Verifică fișa fiecărui câmp: etichetă, tip, id, name, implicit, obligatoriu, format, limite, autocomplete, inputmode, dependențe.
5. Verifică că fiecare combinație câmp × verificare are rezultat.

### P1.1 Valori de bază
1. Verifică valoarea validă.
2. Verifică câmpul gol.
3. Verifică doar spații.
4. Verifică formatul invalid.
5. Verifică separat tastarea, lipirea și ieșirea cu Tab.
6. Verifică diferența dintre validarea nativă și cea a aplicației.
7. Verifică dispariția erorii după corectare.

### P1.2 Limite
1. Verifică sub minim.
2. Verifică la minim.
3. Verifică peste minim.
4. Verifică sub maxim, la maxim și peste maxim.
5. Verifică lipirea la fiecare prag.
6. Verifică valoarea din DOM înainte și după Tab.
7. Verifică trunchierea sau respingerea față de regulă și mesajul.

### P1.3 E-mail
1. Verifică `mara@`.
2. Verifică `mara+catalog@example.com`.
3. Verifică majusculele.
4. Verifică subdomeniul.
5. Verifică spațiile marginale.
6. Verifică dacă valoarea e păstrată, normalizată sau respinsă.

### P1.4 Telefon
1. Verifică litere.
2. Verifică număr scurt.
3. Verifică număr fictiv complet cu prefix.
4. Verifică masca la tastare și la lipire.
5. Verifică schimbarea țării după +373 (România).
6. Verifică actualizarea prefixului, a măștii și a valorii.

### P1.5 Parolă, confirmare, cod
1. Verifică fiecare regulă de parolă separat (lungime, caractere).
2. Verifică indicatorul de putere.
3. Verifică masca și vizibilitatea.
4. Verifică păstrarea valorii la schimbarea vizibilității.
5. Verifică confirmarea nepotrivită.
6. Verifică formatul codului.
7. Verifică lipirea și managerul de parole cu date fictive.

### P1.6 Selectoare, acorduri, dependențe
1. Verifică „Alege o opțiune" față de o alegere validă.
2. Verifică radio și checkbox.
3. Verifică valorile implicite.
4. Verifică eticheta clicabilă.
5. Verifică acordurile obligatorii și opționale.
6. Verifică câmpurile afișate sau ascunse prin dependență.
7. Verifică destinația linkurilor.

### P1.7 Aprobare pe lot
1. Verifică lista lotului prezentată și aprobată.
2. Verifică URL-ul, mediul, valorile și ținta înainte de execuție.
3. Verifică aprobarea individuală pentru trimiteri valide, fișiere, Enter, retrimitere, reîncercări.
4. Verifică oprirea la prima trimitere neașteptată.
5. Verifică Network după un click accidental.

### P1.8 Cazuri invalide
1. Verifică formularul gol.
2. Verifică fiecare regulă de trimitere în caz independent.
3. Verifică mesajul în limba paginii.
4. Verifică poziția mesajului și focusul.
5. Verifică păstrarea celorlalte date.
6. Verifică dacă o eroare anterioară ascunde alt rezultat (Neconcludent).

### P1.9 Cazuri valide și integrări
1. Verifică trimiterea cu valoare distinctă.
2. Verifică progresul, mesajul, ruta și rezultatul.
3. Verifică o singură înregistrare CRM.
4. Verifică maparea câmpurilor și UTM.
5. Verifică SSO unde e în scop.
6. Verifică e-mailul RO/RU/EN în Inbox și Junk.
7. Verifică expeditorul, subiectul, localizarea și linkul.
8. Verifică dovada persoanei autorizate pentru accesuri indisponibile.

### P1.10 Recuperare și duplicare
1. Verifică starea butonului cât cererea e în curs.
2. Verifică timeout și revenirea.
3. Verifică expirarea sesiunii.
4. Verifică Back/Forward după succes și cererea nouă în Network.
5. Verifică dialogul de retrimitere.
6. Verifică restabilirea setărilor de rețea.

### P1.11 Dovezi
1. Verifică UI.
2. Verifică Console.
3. Verifică Network.
4. Verifică corelarea cererii cu acțiunea.
5. Verifică redactarea datelor sensibile.
6. Verifică dacă browserul a blocat cererea.

### P1.12 Câmpuri obligatorii și asterisc
1. Verifică asteriscul `*` la fiecare câmp obligatoriu.
2. Verifică lipsa asteriscului la câmpurile opționale.
3. Verifică legenda „* obligatoriu".
4. Verifică `required` și `aria-required`.
5. Verifică dacă asteriscul e anunțat de cititorul de ecran.
6. Verifică coerența dintre asterisc și comportamentul real (gol acceptat sau respins).
7. Verifică asteriscul în toate limbile.
8. Verifică obligativitatea aplicată și în back-end.

### P1.13 Lungime min/max, front-end și back-end
1. Verifică regula de front-end (`minlength`, `maxlength`, JS) per câmp.
2. Verifică regula de back-end per câmp.
3. Verifică sub, la și peste prag prin UI.
4. Verifică sub, la și peste prag prin cerere directă (staging, cu aprobare).
5. Verifică ocolirea `maxlength` prin modificarea DOM.
6. Verifică dacă back-end-ul respinge, trunchiază sau acceptă peste limită.
7. Verifică mesajul și codul HTTP.
8. Verifică dacă limitele din front-end și back-end coincid.

### P1.14 Validare SQL și coloane din baza de date
1. Verifică lungimea față de coloana din baza de date.
2. Verifică encodingul (diacritice, emoji, chirilic, UTF-8 pe 4 octeți).
3. Verifică caracterele `'`, `"`, `\`, `;`, `--`, `%`.
4. Verifică `NULL`, string gol și valoare lipsă.
5. Verifică constrângerile UNIQUE și NOT NULL.
6. Verifică trunchierea silențioasă.
7. Verifică absența erorilor SQL în UI și în răspuns.

### P1.15 Tipul de date acceptat
1. Verifică tipul așteptat per câmp (text, întreg, zecimal, dată, boolean, listă, fișier).
2. Verifică text în câmp numeric și număr în câmp text.
3. Verifică zecimale în întreg, negative și zero.
4. Verifică `1e5`, `NaN`, `Infinity`.
5. Verifică dată invalidă (31 februarie).
6. Verifică valoare în afara listei de opțiuni.
7. Verifică tipul trimis în JSON (string, număr, array, obiect).
8. Verifică parametri dubli sau lipsă.
9. Verifică mesajul, codul HTTP și absența erorilor tehnice.

### P2.1 Text
1. Verifică diacriticele.
2. Verifică emoji.
3. Verifică spațiile Unicode.
4. Verifică textul pe mai multe rânduri.
5. Verifică direcția dreapta–stânga.
6. Verifică autofill, selectare totală, Undo, drag-and-drop.

### P2.2 Numere, date, fișiere
1. Verifică zero și zecimale.
2. Verifică ordinea între date.
3. Verifică tipul fișierului.
4. Verifică dimensiunea fișierului.
5. Verifică adăugarea și eliminarea fișierului.

### P2.3 Navigare și stare
1. Verifică Back/Forward.
2. Verifică reîncărcarea.
3. Verifică două taburi.
4. Verifică schimbarea limbii.
5. Verifică valorile păstrate și parolele reapărute.
6. Verifică ruta și parametrii de revenire.
7. Verifică diferența între restaurarea aplicației și autofill.

### P2.4 Tastatură și erori
1. Verifică Tab și Shift+Tab.
2. Verifică ordinea și vizibilitatea focusului.
3. Verifică lipsa capcanelor de focus.
4. Verifică numele accesibil.
5. Verifică asocierea etichetei și a erorii.
6. Verifică anunțul erorii cu cititor de ecran.

### P2.5 Viewport și mobil
1. Verifică 360, 390×844, 820 și 1280 px.
2. Verifică orientările, browserele și 4K, în scop.
3. Verifică depășirea orizontală.
4. Verifică zona clicabilă (44×44 px) și fontul (16 px).
5. Verifică dacă bannerul, butonul flotant sau tastatura acoperă câmpuri.
6. Verifică dispozitivul real față de emulare.

### P2.6 Securitate la input
1. Verifică XSS în fiecare câmp text.
2. Verifică injecția SQL.
3. Verifică caracterele speciale și șabloanele (`{{7*7}}`, `${7*7}`, CRLF).
4. Verifică valorile foarte lungi.
5. Verifică codificarea valorii în UI, e-mail și răspunsuri.
6. Verifică tratarea la client și la server.

### P2.7 Rate limiting și anti-spam
1. Verifică limita aprobată de trimiteri repetate.
2. Verifică mesajul și codul HTTP la limitare.
3. Verifică honeypot-ul.
4. Verifică CAPTCHA după prag.
5. Verifică persistența limitării.
6. Verifică deblocarea după expirare.

### P2.8 Concurență
1. Verifică două sesiuni cu valori diferite.
2. Verifică trimiterea simultană din două taburi.
3. Verifică duplicarea sau suprascrierea.
4. Verifică sesiunea expirată într-un tab.
5. Verifică schimbarea limbii sau a consimțământului între taburi.
6. Verifică un singur rezultat consistent.

### P2.9 Localizare
1. Verifică formatul datei în RO, RU, EN.
2. Verifică separatorii de număr și moneda.
3. Verifică prefixul telefonic și alfabetul chirilic.
4. Verifică mesajele de eroare și textele legale.
5. Verifică păstrarea valorii la schimbarea limbii.
6. Verifică limba e-mailurilor.

### P2.10 Accesibilitate extinsă
1. Verifică fluxul complet cu NVDA sau VoiceOver.
2. Verifică `aria-live`, `aria-invalid`, `aria-required`, `aria-describedby`.
3. Verifică ordinea de citire.
4. Verifică anunțul succesului.
5. Verifică contrastul în stările de eroare, focus, hover, disabled.

### P2.11 Compatibilitate browsere
1. Verifică Chrome.
2. Verifică Firefox.
3. Verifică Safari macOS și iOS.
4. Verifică Edge și browserul Android.
5. Verifică validarea nativă, masca, autofill, date pickerul și fișierele în fiecare.

### P2.12 Date duplicate
1. Verifică același e-mail trimis de două ori.
2. Verifică același telefon și identificator.
3. Verifică mesajul de unicitate.
4. Verifică lipsa scurgerii de informații despre conturi.
5. Verifică majusculele și spațiile diferite.

### P2.13 Câmpuri personalizate
1. Verifică autocomplete adresă.
2. Verifică sugestiile de căutare.
3. Verifică selectoarele cu căutare.
4. Verifică date pickerul și sliderele.
5. Verifică lipsa rezultatelor și rezultatele multe.
6. Verifică valoarea trimisă față de cea afișată.

### P2.14 Erori de server
1. Verifică 400, 401, 403, 404.
2. Verifică 429, 500, 503.
3. Verifică răspunsul lent, gol sau invalid și timeout-ul.
4. Verifică mesajul prietenos și absența detaliilor tehnice.
5. Verifică păstrarea datelor și reîncercarea.

### P2.15 Input pe mobil
1. Verifică tipul tastaturii (`inputmode`, `type`).
2. Verifică corecția și majusculele automate.
3. Verifică `autocomplete` și `enterkeyhint`.
4. Verifică rotirea ecranului.
5. Verifică redimensionarea cu tastatura deschisă.

### P3.1 Afișare și consimțământ
1. Verifică zoom 200–400%.
2. Verifică rearanjarea conținutului.
3. Verifică contrastul.
4. Verifică tema întunecată.
5. Verifică mișcarea redusă.
6. Verifică politica de confidențialitate.
7. Verifică starea și schimbarea consimțământului.
8. Verifică textele în limbile aprobate.

### P3.2 Reziliență
1. Verifică rețeaua lentă.
2. Verifică offline.
3. Verifică dependențele indisponibile.
4. Verifică JavaScript dezactivat.
5. Verifică încărcarea CAPTCHA/Turnstile și mesajele.

### P3.3 Inspecție defensivă
1. Verifică validarea pe server.
2. Verifică CSRF.
3. Verifică atributele cookie-urilor.
4. Verifică CSP și HSTS.
5. Verifică redirecționările.
6. Verifică tratarea textului introdus.
7. Verifică erorile tehnice.

### P3.4 Analytics, performanță, SEO
1. Verifică evenimentul `form_submit` după acțiune și consimțământ.
2. Verifică absența datelor personale din URL, loguri și analytics.
3. Verifică TTFB, FCP, INP.
4. Verifică indexarea, canonical și hreflang.

### P3.5 Confidențialitate și GDPR
1. Verifică datele trimise la terți înainte și după consimțământ.
2. Verifică retenția datelor.
3. Verifică dreptul la ștergere și export.
4. Verifică textul de informare.
5. Verifică bifa de consimțământ nepre-bifată.
6. Verifică retragerea consimțământului.

### P3.6 Sesiune și autentificare
1. Verifică expirarea sesiunii.
2. Verifică logout în alt tab.
3. Verifică reînnoirea tokenului CSRF.
4. Verifică redirectul după login.
5. Verifică păstrarea datelor la expirare.
6. Verifică protecția paginilor private.

### P3.7 E-mailuri tranzacționale
1. Verifică randarea în Gmail, Outlook și mobil.
2. Verifică linkurile și dezabonarea.
3. Verifică expeditorul și subiectul.
4. Verifică limba.
5. Verifică SPF, DKIM, DMARC.
6. Verifică dacă mesajul ajunge în Junk.
7. Verifică unicitatea e-mailului trimis.

### P3.8 Fus orar și ceas
1. Verifică fusuri orare diferite.
2. Verifică trecerea la ora de vară/iarnă.
3. Verifică datele la limită (31 dec, 29 feb).
4. Verifică formatul stocat față de cel afișat.

### 5. Raport, curățenie, retestare
1. Verifică acoperirea inventar → matrice și matrice → inventar.
2. Verifică că fiecare caz are tehnică, date, pași, așteptat, observat, viewport, stare, dovadă.
3. Verifică că fiecare defect are titlu, mediu, descriere, precondiții, pași, așteptat, actual, prioritate, captură, loguri.
4. Verifică separarea observațiilor de defectele demonstrate.
5. Verifică restaurarea datelor, a consimțământului, stocării, sesiunii, rețelei, viewportului și temei.
6. Verifică închiderea taburilor de test.
7. Verifică lista urmelor care nu pot fi eliminate.
8. Verifică fiecare bug anterior (Rezolvat/Nerezolvat).
9. Verifică regresia pe zonele afectate.
10. Verifică numărul total de combinații și lista celor Blocat.
11. Verifică criteriul de ieșire.
