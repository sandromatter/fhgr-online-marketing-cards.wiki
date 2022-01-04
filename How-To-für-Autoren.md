# Autoren

## Erfassen einer neuen Karte
Die Dateien der jeweiligen Posts befinden sich im Ordner [_posts](https://github.com/sandromatter/fhgr-online-marketing-cards/tree/main/_posts). Im Folder [_drafts](https://github.com/sandromatter/fhgr-online-marketing-cards/tree/main/_drafts) befindet sich eine Vorlage zur Erstellung einer neuen Karte. Entwürfe können im Ordner _drafts gesichert werden, ohne dass diese auf der Webseite sichtbar sind.

Damit Jekyll einen Post im Ordner als solchen erkennt, muss die Datei nach folgendem Muster benannt werden:  
`YYYY-MM-DD-(dateiname).md`

Die Dateien sind nach Datum und alphabetisch sortiert.
Neue Dateien müssen zwischen dem jeweiligen Datumsbereich der nächstenliegenden Karten platziert werden. 

| Datum | Alphabet |
|-------|----------|
| 2021-12-01 bis 2021-01-01 | A bis L |
| 2020-12-01 bis 2021-03-01 | N bis V |

Zwingend benötigt werden die Variablen im Front-Matter in der Einleitung der Datei:

**Vorlage aus dem Ordner [_drafts](https://github.com/sandromatter/fhgr-online-marketing-cards/tree/main/_drafts) verwenden!**

    ---
    layout: cards_article (Layout der Karte: cards_article, cards_archive, page, default)
    permalink: /permalink (Permalink der Detailseite)
    tags: …, alle (Suchbegriffe für die Suche. Bsp.: LinkedIn und Xing bei Berufsnetzwerke, damit die Detailseite auch bei Suchqueries gefunden wird, welche nicht dem Titel entsprechen.)
    img: "/voice-search.jpg" (Bild der Karte im Header. Bildname analog Permalink und im Ordner [assets/img/posts](https://github.com/sandromatter/fhgr-online-marketing-cards/tree/main/assets/img/posts) ablegen. 

    title: Voice Search (Angezeigter Kartentitel)
    kosten: 1/5 (Icons werden automatisch im JS generiert)
    effektivitaet: 1/5 (Icons werden automatisch im JS generiert)
    description: >
        Beschreibung der Karte. Lorem ipsum dolor sit amet, consetetur sadipscing elitr.
        (Beschreibung/Einleitung der Karte. Auch Meta und Open Graph Description.)
    ---

Alles weitere kann im Post als Markdown geschrieben werden:
[Mastering Markdown auf Github](https://docs.github.com/en/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

## Aktualisieren der Webseite
Die Webseite der Onlineausgabe der FHGR Online Marketing Cards [sandromatter.github.io/fhgr-online-marketing-cards](https://sandromatter.github.io/fhgr-online-marketing-cards) wird automatisch bei einem Push auf den «Main»-Branch im GitHub-Repo aktualisiert und neu gebaut. Textanpassungen können direkt an den .md Markdownfiles vorgenommen werden. 