# الدقائق المحكمة في شرح المقدمة – Dr. Ayman Suwaid – Transkripte

Automatische Transkripte der YouTube-Playlist
[شرح المقدمة الجزرية - د. أيمن سويد](https://www.youtube.com/playlist?list=PL5CF688ECD20085C4)
(Kanal tammam37): Unterricht von د. أيمن رشدي سويد (Dr. Ayman Rushdi Suwaid) über *al-Daqaʾiq al-Muḥkama fi Sharh al-Muqaddima* von Shaykh al-Islam Zakariyya al-Ansari, dem bekannten Kommentar zur *al-Muqaddima al-Jazariyya* (Tajwid) von Ibn al-Jazari, in 14 langen Sitzungen (je ca. 1–1,5 h), auf Arabisch. Das ist ein anderer Unterricht als die 81-teilige Erläuterung der Jazariyya selbst im Repo `jazariyya-ayman-suwaid`.

- **14 Vorträge, rund 17.8 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), Dezember 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Sitzungn in Playlist-Reihenfolge (Thema laut Videotitel), mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Sitzung**, `vortraege/<nr>-….md` (Nummer = Playlist-Position). Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 10 Sitzungn zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe pro Sitzung (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `whisper_modal.py` (Transkriptionsskript für Modal) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Playlist-Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.

**Nummerierung:** Die Dateinummer ist die Playlist-Position (= Nummer der Sitzung im Titel).

## Entstehung

- Audio: yt-dlp, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, auf Modal (modal.com) mit NVIDIA L4, bis zu 10 GPUs parallel
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Whisper setzt im Arabischen kaum Satzzeichen; die Absätze werden daher meist nach 120 s umbrochen.
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“.

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Vorgetragene Verse und
  einzeln vorgesprochene Laute gibt Whisper nur ungenau wieder. Namen und Begriffe sind gelegentlich
  fehlerhaft geschrieben.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
