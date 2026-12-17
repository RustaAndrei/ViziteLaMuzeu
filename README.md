# ViziteLaMuzeu
Aplicatie C# pentru organizarea vizitelor la muzeu
Echipa 19 – Proiectul Vizite la Muzeu

# Împărțirea muncii propusă: 

Rusta Andrei — Gestionarea persoanelor și expozițiilor

- Funcționalități: Adăugarea și gestionarea vizitatorilor, gestionarea ghizilor și administrarea expozițiilor.
- Clase / fișiere: "Persoana.cs", "Vizitator.cs", "Ghid.cs", "Expozitie.cs".
- Responsabilități tehnice: Implementarea încapsulării și moștenirii, definirea proprietăților și metodelor claselor, validarea informațiilor introduse despre vizitatori și expoziții.

Murgu Oana — Gestionarea vizitelor și a muzeului

- Funcționalități: Programarea vizitelor individuale și de grup, afișarea vizitelor existente, anularea vizitelor și calcularea prețului acestora.
- Clase / fișiere: "Vizita.cs", "VizitaIndividuala.cs", "VizitaGrup.cs", "Muzeu.cs".
- Responsabilități tehnice: Implementarea polimorfismului prin calcularea diferită a prețului vizitelor, utilizarea compoziției și gestionarea colecțiilor de vizitatori, expoziții și vizite.

Râpă Mihai — Persistența datelor și integrarea aplicației

- Funcționalități: Salvarea și încărcarea datelor despre muzeu, vizitatori, expoziții și vizite, gestionarea interacțiunii cu utilizatorul și integrarea componentelor aplicației.
- Clase / fișiere: "IFileStorage.cs", "JsonFileStorage.cs", "IConsoleService.cs", "ConsoleService.cs", "MuseumManager.cs", "Program.cs".
- Responsabilități tehnice: Implementarea claselor wrapper pentru izolarea dependențelor externe, utilizarea fișierelor JSON pentru persistența datelor, tratarea excepțiilor apărute la citirea și scrierea fișierelor și integrarea modulelor dezvoltate de ceilalți membri ai echipei.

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


Fiecare membru al echipei este responsabil de dezvoltarea și testarea componentei repartizate. Colaborarea și integrarea componentelor se realizează prin intermediul GitHub, fiecare membru contribuind prin commit-uri proprii.
