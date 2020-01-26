****Inhaltsverzeichnis****
* Abbildungsverzeichnis
* Tabellenverzeichnis 
* Verzeichnis der Listings 
* Abkürzungsverzeichnis
* [Einleitung](https://github.com/killuahh/D_DoorPlate/wiki#einleitung-----------------------------)
  * [Projektumfeld](https://github.com/killuahh/D_DoorPlate/wiki#projektumfeld)
  * [Projektziel](https://github.com/killuahh/D_DoorPlate/wiki#projektziel)
  * [Projektbegründung]( https://github.com/killuahh/D_DoorPlate/wiki#projektbegr%C3%BCndung)
  * [Projektschnittstellen](https://github.com/killuahh/D_DoorPlate/wiki#projektschnittstellen)
  * [Projektabgrenzung](https://github.com/killuahh/D_DoorPlate/wiki#projektabgrenzung)
* [Projektplanung](https://github.com/killuahh/D_DoorPlate/wiki#projektplanung)
  * [Projektphasen](https://github.com/killuahh/D_DoorPlate/wiki#projektphasen)
  * [Abweichungen vom Projektantrag](https://github.com/killuahh/D_DoorPlate/wiki#abweichungen-vom-projektantrag)
  * [Ressourcenplanung](https://github.com/killuahh/D_DoorPlate/wiki#ressourcenplanung)
  * [Entwicklungsprozess](https://github.com/killuahh/D_DoorPlate/wiki#entwicklungsprozess)
* [Analysephase]( https://github.com/killuahh/D_DoorPlate/wiki#analysephase)
  * [Ist-Analyse](https://github.com/killuahh/D_DoorPlate/wiki#ist-analyse)
  * [Wirtschaftlichkeitsanalyse](https://github.com/killuahh/D_DoorPlate/wiki#wirtschaftlichkeitsanalyse)
    * [Make or Buy-Entscheidung](https://github.com/killuahh/D_DoorPlate/wiki#make-or-buy-entscheidung)
    * [Projektkosten](https://github.com/killuahh/D_DoorPlate/wiki#projektkosten)
    * [Amortisationsdauer](https://github.com/killuahh/D_DoorPlate/wiki#amortisationsdauer)
  * [Nutzwertanalyse](https://github.com/killuahh/D_DoorPlate/wiki#nutzwertanalyse)
  * [Anwendungsfälle](https://github.com/killuahh/D_DoorPlate/wiki#anwendungsf%C3%A4lle)
  * [Qualitätsanforderungen](https://github.com/killuahh/D_DoorPlate/wiki#qualit%C3%A4tsanforderungen)
  * [Lastenheft/Fachkonzept](https://github.com/killuahh/D_DoorPlate/wiki#lastenheftfachkonzept)
* [Entwurfsphase](https://github.com/killuahh/D_DoorPlate/wiki#entwurfsphase)
  * [Zielplattform](https://github.com/killuahh/D_DoorPlate/wiki#zielplattform)
  * [Architekturdesign](https://github.com/killuahh/D_DoorPlate/wiki#architekturdesign)
  * [Entwurf der Benutzeroberfläche](https://github.com/killuahh/D_DoorPlate/wiki#entwurf-der-benutzeroberfl%C3%A4che)
  * [Datenmodell](https://github.com/killuahh/D_DoorPlate/wiki#datenmodell)
  * [Geschäftslogik](https://github.com/killuahh/D_DoorPlate/wiki#gesch%C3%A4ftslogik)
  * [Maßnahmen zur Qualitätssicherung](https://github.com/killuahh/D_DoorPlate/wiki#ma%C3%9Fnahmen-zur-qualit%C3%A4tssicherung)
  * [Pflichtenheft/Datenverarbeitungskonzept](https://github.com/killuahh/D_DoorPlate/wiki#pflichtenheftdatenverarbeitungskonzept)
* Implementierungsphase
  * Implementierung der Datenstrukturen
  * Implementierung der Benutzeroberfläche
  * Implementierung der Geschäftslogik
* Abnahmephase
* Einführungsphase
* Dokumentation
* Fazit
  * Soll-/Ist-Vergleich
  * Lessons Learned
  * Ausblick
* Literaturverzeichnis
* Eidesstattliche Erklärung
* Anhang
  * A1 Detaillierte Zeitplanung
  * A2 Lastenheft (Auszug)
  * A3 Use-Case-Diagramm
  * A4 Pflichtenheft (Auszug)
  * A5 Datenbankmodell
  * A6 Ereignisgesteuerte Prozesskette
  * A7 Oberflächenentwürfe 
  * A8 Screenshots der Anwendung
  * A9 Entwicklerdokumentation (Auszug)
  * A10 Testfall und sein Aufruf auf der Konsole
  * A11 Klasse: ComparedNaturalModuleInformation
  * A12 Klassendiagramm
  * A13 Benutzerdokumentation (Auszug)

****Abbildungsverzeichnis****
  * Abbildung 1:  Use-Case-Diagramm
  * Abbildung 2:  Entity-Relationship-Model
  * Abbildung 3:  Tabellenmodell
  * Abbildung 4:  Prozess des Einlesens eines Moduls
  * Abbildung 5:  Liste der Module mit Filtermöglichkeiten
  * Abbildung 6:  Anzeige der Übersichtsseite einzelner Module
  * Abbildung 7:  Anzeige und Filterung der Module nach Tags
  * Abbildung 8:  Liste der Module mit Filtermöglichkeiten
  * Abbildung 9:  Auszug aus der Entwicklerdokumentation mit PHPDoc
  * Abbildung 10: Aufruf des Testfalls auf der Konsole
  * Abbildung 11: Klassendiagramm
  * Abbildung 12: Auszug aus der Benutzerdokumentation

****Tabellenverzeichnis****
  * Tabelle 1: Grobe Zeitplanung 
  * Tabelle 2: Kostenaufstellung
  * Tabelle 3: Entscheidungsmatrix
  * Tabelle 4: Soll-/Ist-Vergleich
  * Tabelle 5: Detaillierte Zeitplanung  

****Verzeichnis der Listings****
  * Listing 1: Testklasse 
  * Listing 2: Klasse ComparedNaturalModuleInformation

****Abkürzungsverzeichnis****
  * API:  Application Programming Interface
  * CSV:  Comma Separated Values
  * EPK:  Ereignisgesteuerte Prozesskette
  * ERM   Entity Relationship Model
  *  GUI:  Graphical User Interface
  * HTML: Hypertext Markup Language
  * MVC:  Model View Controller
  * PHP:  PHP Hypertext Preprocessor
  * SQL:  Structured Query Language
  * SVN:  Subversion
  * XML:  Extensible Markup Language