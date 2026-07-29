# Datenfreunde — Anwendungs-Verzeichnis

Übersichtsseite und Bestandsführung aller gehosteten Datenfreunde-Anwendungen.
Läuft unter **apps.datenfreunde.com**.

## Eine Liste, nicht zwei

`apps.json` ist gleichzeitig Bestandsführung **und** Datenquelle der Übersichtsseite. Das ist
Absicht: zwei getrennte Listen driften auseinander, und dann weiß niemand mehr, welche stimmt.

Gepflegt wird sie über den Skill `/df-app`. Von Hand ändern geht auch — Eintrag ergänzen,
`aktualisiert` hochsetzen, committen. Ein Push veröffentlicht neu.

## Felder je Eintrag

| Feld | Bedeutung |
|---|---|
| `slug` | Kurzname, wird zur Subdomain `slug.apps.datenfreunde.com` |
| `name`, `description` | was auf der Übersichtsseite steht |
| `url`, `repo` | Adresse und Quellcode |
| `status` | `entwurf` (nicht gelistet) · `aktiv` · `ruhend` · `abgeschaltet` |
| `owner` | wer verantwortlich ist |
| `created` | Datum der Veröffentlichung |
| `data_sources` | Datenquellen mit Lizenz |
| `commercial` | entscheidet, ob der Vercel-Hobby-Tarif zulässig ist |
| `automation` | laufende Aktualisierungen, damit klar ist, was von selbst passiert |
| `review_after` | wann entschieden wird, ob die App weiterlaufen soll |
| `note` | Besonderheiten, Herkunft, offene Punkte |

`review_after` nicht leer lassen. Ohne dieses Datum sammeln sich Karteileichen mit
Zertifikaten, Actions und Datenquellen, die still veralten.

## Ruhestand

`abgeschaltet` heißt **nicht gelöscht**: Repository archivieren, Vercel-Projekt entfernen,
Eintrag stehen lassen. Die Historie ist die Bestandsführung.

## Vorlage für neue Anwendungen

[marcomaas/df-app-template](https://github.com/marcomaas/df-app-template)
