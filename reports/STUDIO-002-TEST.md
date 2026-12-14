# STUDIO-002-T1 – Nachweis der Fachausführung

- **Basiscommit (develop)** `0795116475ef4067f22f946fb053c8a4de493bef`
- **Arbeitsstand bei Übergabe** `d7d0ae9d35fd9b24f2f6cf04c4303d6dba477f0b`
- **Besetzung** Der Producer hat diesen Auftrag an den getrennten Ausführungskontext `fachagent_r041` übergeben. [R-041 Knowledge Manager](../roles/R-041.md) passt, weil der Test einen überprüfbaren Wissensstand für die Sitzungsübergabe liefert. [I-31 Studiostandards und Wissen](../information/I-31.md) ist die zugehörige Fachreferenz.
- **Mandat und Auswahl** [Auftrag](STUDIO-002.md), [AGENTS.md](../AGENTS.md), [README](../README.md), [STATE](../STATE.md), [Operating Model](../handbook/OPERATING-MODEL.md) und [Rollenmodell](../handbook/operations/ROLLENMODELL.md) wurden geladen. Die Studioleitung hat die beaufsichtigte lokale Ausführung freigegeben. Der Producer hat als einzigen Ausgabepfad diese Datei zugewiesen.
- **Anwendung der Arbeitsanweisungen** Nach den [sechs Arbeitsanweisungen](../handbook/operations/ARBEITSANWEISUNGEN.md) wurden Mandat und sauberer Git-Stand geprüft, R-041 und I-31 geladen, der Auftrag übernommen und die Rollenentscheidung hier festgehalten. Der Ausführungscheck unten liefert den Nachweis für die Rückgabe. Der Producer sichert den Ergebniscommit am Checkpoint. Unabhängige QA und Wiederaufnahme folgen nach der Wiederfreigabe in getrenntem Kontext.

## Reproduzierbarer Ausführungscheck

Im Repository-Hauptverzeichnis ausführen. Der Test prüft die Auftrags-ID, den versionierten Basiscommit und sämtliche relativen Quellenziele.

```sh
python3 - <<'PY'
from pathlib import Path
import re
import subprocess

path = Path("reports/STUDIO-002-TEST.md")
text = path.read_text(encoding="utf-8")
assert text.startswith("# STUDIO-002-T1 ")
base = re.search(r"^.*Basiscommit.*`([0-9a-f]{40})`$", text, re.M)[1]
assert base == "0795116475ef4067f22f946fb053c8a4de493bef"
subprocess.run(["git", "merge-base", "--is-ancestor", base, "HEAD"], check=True)
targets = re.findall(r"\]\(([^)]+)\)", text)
assert targets and all((path.parent / target).is_file() for target in targets)
print(f"STUDIO-002-T1: Basiscommit und {len(targets)} relative Quellenziele geprüft")
PY
```
