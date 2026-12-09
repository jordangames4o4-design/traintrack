TRAINTRACK 1.1
==============

Installatie / update:
1. Maak eerst in de huidige app een JSON-back-up via Statistieken > Gegevens & back-up.
2. Open je GitHub-repository jordangames4o4-design/traintrack.
3. Upload/vervang de bestanden index.html, manifest.json en sw.js.
4. Commit de wijzigingen. GitHub Pages publiceert de update automatisch.
5. Open TrainTrack opnieuw. Als de oude versie blijft verschijnen, sluit de app volledig en open ze opnieuw. De service worker gebruikt nu cache traintrack-v1-1.

Nieuw in 1.1:
- Diensten bewerken en verwijderen.
- Exacte begin-, voorziene eind- en werkelijke einduren (minuutprecisie).
- Automatische werkduur en overuren, ook bij nachtdiensten.
- Kilometers met twee decimalen.
- Pauzevelden en pauzestatistieken verwijderd.
- Uitgebreidere maanddoelen, maandgrafiek, werkuren- en overurenstatistieken.
- CSV- en JSON-back-up.

Gegevensbehoud:
De lokale opslag sleutel traintrack_entries_v1 blijft behouden. Oude diensten blijven bestaan en hun handmatig ingegeven uren tellen mee. Overuren voor oude diensten zonder tijdsgegevens zijn niet bekend en worden niet als nul meegerekend.
