# ViziteLaMuzeu
Aplicatie C# pentru organizarea vizitelor la muzeu
Echipa 19 – Proiectul Vizite la Muzeu

# MEMBRII ECHIPEI:
Rusta Andrei

Murgu Oana

Râpă Mihai

# Împărțirea muncii propusă: 

Rusta Andrei — Gestionarea persoanelor și expozițiilor

Funcționalități atribuite:

    F1: Autentificarea cu utilizator și parolă (realizată împreună cu echipa).
    F2: Gestionarea sesiunilor – crearea sesiunilor, stabilirea duratei și capacității acestora.
    F4: Confirmarea rezervărilor și încasarea simulată.
    F7: Marcarea rezervărilor ca Neprezentare după încheierea sesiunii.

Reguli de business:

    R3: Confirmarea și anularea rezervărilor sunt permise cu minimum 2 ore înainte de sesiune, fără depășirea capacității.
    Participarea la gestionarea regulilor de autentificare și a accesului în funcție de rol.

Responsabilități tehnice:

    Implementarea logicii de gestionare a sesiunilor.
    Calcularea sumelor încasate și gestionarea confirmărilor.
    Implementarea mecanismului de marcare a neprezentării.
    Validarea capacității sesiunilor.

- Clase: "Persoana.cs", "Vizitator.cs", "Ghid.cs", "Expozitie.cs".


Murgu Oana — Gestionarea vizitelor și a muzeului

Funcționalități atribuite:

    F3: Crearea unei rezervări pentru una sau mai multe persoane.
    F6: Anularea unei rezervări proprii.
    F8: Afișarea istoricului rezervărilor proprii.

Reguli de business:

    R1: O rezervare trebuie să conțină între 1 și 20 de persoane.
    R2: Un cont poate avea maximum 3 rezervări în statusurile Solicitată sau Confirmată, cumulat.

Responsabilități tehnice:

    Implementarea mecanismului de creare și anulare a rezervărilor.
    Gestionarea informațiilor despre vizitatori.
    Implementarea istoricului rezervărilor.
    Calcularea tarifelor prin utilizarea polimorfismului.
    Verificarea respectării regulilor R1 și R2.

- Clase: "Vizita.cs", "VizitaIndividuala.cs", "VizitaGrup.cs", "Muzeu.cs".


Râpă Mihai — Persistența datelor și integrarea aplicației

Funcționalități atribuite:

    F1: Implementarea infrastructurii de autentificare și integrarea acesteia cu celelalte module (în colaborare cu echipa).
    F5: Validarea accesului pe baza rezervării confirmate.
    F9: Generarea raportului pentru fiecare sesiune.

Reguli de business:

    R4: Accesul este permis începând cu 15 minute înainte de sesiune și până la 15 minute după începerea acesteia, inclusiv.

Responsabilități tehnice:

    Implementarea mecanismelor de salvare și încărcare a datelor.
    Gestionarea persistenței informațiilor despre sesiuni, rezervări și vizitatori.
    Implementarea validării accesului și verificarea utilizării integrale a rezervării.
    Generarea rapoartelor privind locurile rezervate, persoanele intrate, neprezentările și încasările.
    Integrarea modulelor dezvoltate de ceilalți membri ai echipei.
    Testarea funcționalităților și asigurarea integrității datelor.

- Clase : "IFileStorage.cs", "JsonFileStorage.cs", "IConsoleService.cs", "ConsoleService.cs", "MuseumManager.cs", "Program.cs".
.

Tehnologii folosite

- C#
- .NET
- JSON
- Git și GitHub

Concepte POO utilizate

- Încapsulare
- Moștenire
- Polimorfism
- Compoziție



