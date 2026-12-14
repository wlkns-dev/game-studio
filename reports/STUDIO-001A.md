# STUDIO-001A – Dokumentationskorrekturen

Ausgangsbasis ist `develop` bei `02e853e`. Die Korrekturen liegen zur Abnahme vor.

## Ergebnisse

- **DOC-001.** Die hochgeladene Originaldatei liegt bytegleich unter `reference/studio-reference-library-v0.17.0.md`. Sie ist als UTF-8 lesbar und stimmt auch bytegenau mit der bestehenden historischen Kopie überein. SHA-256 `17136c9547896505c79cc07e56839b3d8e254c62275e472cad49d2f38d8a08ae`. Zwei bestehende Dateinennungen sind jetzt relative Links.
- **DOC-002.** Alle 239 gemeldeten Fragmente in 37 Dateien wurden auf eindeutige relative Markdown-Dateipfade umgestellt. Die Zieldateien beginnen jeweils mit dem gesuchten Eintrag, daher sind keine zusätzlichen Anker erforderlich. Unter den gemeldeten Verweisen bleiben keine offen.
- Der lokale Test rekonstruiert aus der Ausgangsbasis genau die erlaubten Änderungen und vergleicht sämtliche ursprünglichen Markdown-Dateien byteweise mit dem erwarteten Ergebnis. Er prüft die Existenz aller Ziele. Die Normtexte, Linkbeschriftungen und historische Quelle sind erhalten. HTML-Handbuch und ursprüngliches `MANIFEST.sha256` sind bytegleich mit der Ausgangsbasis.
- `MANIFEST.STUDIO-001A.sha256` enthält den vollständigen neuen Dateistand einschließlich dieses Berichts, ausgenommen den eigenen Eintrag.

## Reproduzierbare lokale Prüfung

Im Repository-Hauptverzeichnis ausführen. Die Ausgabe des Python-Tests ist die Liste der 241 korrigierten Verweise.

```sh
sha256sum --check --quiet MANIFEST.STUDIO-001A.sha256
git diff --exit-code 02e853e -- handbook/game-studio-handbook-v0.17.1.html MANIFEST.sha256
sed -n '/^# BEGIN STUDIO-001A TEST$/,/^# END STUDIO-001A TEST$/p' reports/STUDIO-001A.md | python3
```

```python
# BEGIN STUDIO-001A TEST
from collections import Counter
import os
from pathlib import Path
import re
import subprocess

base = '02e853e11db8571e9773e4824976448dc60f9509'
files = subprocess.check_output(['git', 'ls-tree', '-r', '--name-only', base], text=True).splitlines()
markdown = [Path(name) for name in files if name.endswith('.md')]
changes = []
counts = Counter()
for path in markdown:
    original = subprocess.check_output(['git', 'show', f'{base}:{path}']).decode('utf-8')
    def replace(match):
        fragment = match[1]
        targets = [target for target in markdown if target.stem == fragment]
        assert len(targets) == 1, (path, fragment)
        target, = targets
        assert target.is_file()
        relative = os.path.relpath(target, path.parent)
        line = original.count('\n', 0, match.start()) + 1
        changes.append((path, line, '#' + fragment, relative))
        counts[path] += 1
        return '](' + relative + ')'
    expected = re.sub(r'\]\(#([^)]+)\)', replace, original)
    if str(path) in ('handbook/OPERATING-MODEL.md', 'reference/home.md'):
        name = 'studio-reference-library-v0.17.0.md'
        target = Path('reference') / name
        relative = os.path.relpath(target, path.parent)
        assert expected.count(name) == 1 and target.is_file()
        line = original.count('\n', 0, original.index(name)) + 1
        changes.append((path, line, name, relative))
        expected = expected.replace(name, f'[{name}]({relative})')
    assert path.read_bytes() == expected.encode('utf-8'), path
assert sum(counts.values()) == 239 and len(counts) == 37
assert len(changes) == 241
assert Path('reference/studio-reference-library-v0.17.0.md').read_bytes() == Path('reference/HISTORICAL-REFERENCE.md').read_bytes()
for path, line, old, new in changes:
    print(f'| `{path}` | {line} | `{old}` | `{new}` |')
# END STUDIO-001A TEST
```

## Vollständige Änderungsliste

Zusätzlich zu den verlinkten Stellen wurden drei Dateien hinzugefügt.

- `reference/studio-reference-library-v0.17.0.md`
- `reports/STUDIO-001A.md`
- `MANIFEST.STUDIO-001A.sha256`

Zeilenangaben beziehen sich auf die Ausgangsbasis.

| Datei | Zeile | Bisher | Neues relatives Ziel |
|---|---:|---|---|
| `handbook/OPERATING-MODEL.md` | 7 | `studio-reference-library-v0.17.0.md` | `../reference/studio-reference-library-v0.17.0.md` |
| `information/I-01.md` | 39 | `#A-001` | `../artifacts/A-001.md` |
| `information/I-01.md` | 45 | `#A-004` | `../artifacts/A-004.md` |
| `information/I-02.md` | 39 | `#A-082` | `../artifacts/A-082.md` |
| `information/I-02.md` | 45 | `#A-083` | `../artifacts/A-083.md` |
| `information/I-02.md` | 51 | `#A-118` | `../artifacts/A-118.md` |
| `information/I-02.md` | 57 | `#A-005` | `../artifacts/A-005.md` |
| `information/I-02.md` | 63 | `#A-026` | `../artifacts/A-026.md` |
| `information/I-03.md` | 39 | `#A-006` | `../artifacts/A-006.md` |
| `information/I-03.md` | 45 | `#A-007` | `../artifacts/A-007.md` |
| `information/I-03.md` | 51 | `#A-008` | `../artifacts/A-008.md` |
| `information/I-03.md` | 57 | `#A-009` | `../artifacts/A-009.md` |
| `information/I-03.md` | 63 | `#A-010` | `../artifacts/A-010.md` |
| `information/I-03.md` | 69 | `#A-012` | `../artifacts/A-012.md` |
| `information/I-04.md` | 39 | `#A-076` | `../artifacts/A-076.md` |
| `information/I-04.md` | 45 | `#A-084` | `../artifacts/A-084.md` |
| `information/I-04.md` | 51 | `#A-014` | `../artifacts/A-014.md` |
| `information/I-04.md` | 57 | `#A-034` | `../artifacts/A-034.md` |
| `information/I-04.md` | 63 | `#A-046` | `../artifacts/A-046.md` |
| `information/I-04.md` | 69 | `#A-048` | `../artifacts/A-048.md` |
| `information/I-04.md` | 75 | `#A-049` | `../artifacts/A-049.md` |
| `information/I-04.md` | 81 | `#A-050` | `../artifacts/A-050.md` |
| `information/I-04.md` | 87 | `#A-051` | `../artifacts/A-051.md` |
| `information/I-04.md` | 93 | `#A-052` | `../artifacts/A-052.md` |
| `information/I-05.md` | 39 | `#A-013` | `../artifacts/A-013.md` |
| `information/I-06.md` | 39 | `#A-015` | `../artifacts/A-015.md` |
| `information/I-06.md` | 45 | `#A-016` | `../artifacts/A-016.md` |
| `information/I-06.md` | 51 | `#A-017` | `../artifacts/A-017.md` |
| `information/I-06.md` | 57 | `#A-018` | `../artifacts/A-018.md` |
| `information/I-06.md` | 63 | `#A-019` | `../artifacts/A-019.md` |
| `information/I-06.md` | 69 | `#A-020` | `../artifacts/A-020.md` |
| `information/I-06.md` | 75 | `#A-021` | `../artifacts/A-021.md` |
| `information/I-06.md` | 81 | `#A-022` | `../artifacts/A-022.md` |
| `information/I-07.md` | 39 | `#A-011` | `../artifacts/A-011.md` |
| `information/I-07.md` | 45 | `#A-024` | `../artifacts/A-024.md` |
| `information/I-07.md` | 51 | `#A-025` | `../artifacts/A-025.md` |
| `information/I-07.md` | 57 | `#A-027` | `../artifacts/A-027.md` |
| `information/I-07.md` | 63 | `#A-029` | `../artifacts/A-029.md` |
| `information/I-07.md` | 69 | `#A-030` | `../artifacts/A-030.md` |
| `information/I-07.md` | 75 | `#A-032` | `../artifacts/A-032.md` |
| `information/I-08.md` | 39 | `#A-035` | `../artifacts/A-035.md` |
| `information/I-08.md` | 45 | `#A-036` | `../artifacts/A-036.md` |
| `information/I-08.md` | 51 | `#A-037` | `../artifacts/A-037.md` |
| `information/I-08.md` | 57 | `#A-039` | `../artifacts/A-039.md` |
| `information/I-08.md` | 63 | `#A-044` | `../artifacts/A-044.md` |
| `information/I-08.md` | 69 | `#A-045` | `../artifacts/A-045.md` |
| `information/I-09.md` | 39 | `#A-042` | `../artifacts/A-042.md` |
| `information/I-09.md` | 45 | `#A-043` | `../artifacts/A-043.md` |
| `information/I-10.md` | 39 | `#A-047` | `../artifacts/A-047.md` |
| `information/I-10.md` | 45 | `#A-053` | `../artifacts/A-053.md` |
| `information/I-10.md` | 51 | `#A-054` | `../artifacts/A-054.md` |
| `information/I-10.md` | 57 | `#A-055` | `../artifacts/A-055.md` |
| `information/I-10.md` | 63 | `#A-056` | `../artifacts/A-056.md` |
| `information/I-10.md` | 69 | `#A-057` | `../artifacts/A-057.md` |
| `information/I-10.md` | 75 | `#A-061` | `../artifacts/A-061.md` |
| `information/I-11.md` | 39 | `#A-075` | `../artifacts/A-075.md` |
| `information/I-11.md` | 45 | `#A-085` | `../artifacts/A-085.md` |
| `information/I-11.md` | 51 | `#A-101` | `../artifacts/A-101.md` |
| `information/I-11.md` | 57 | `#A-123` | `../artifacts/A-123.md` |
| `information/I-12.md` | 39 | `#A-089` | `../artifacts/A-089.md` |
| `information/I-12.md` | 45 | `#A-090` | `../artifacts/A-090.md` |
| `information/I-12.md` | 51 | `#A-031` | `../artifacts/A-031.md` |
| `information/I-12.md` | 57 | `#A-060` | `../artifacts/A-060.md` |
| `information/I-13.md` | 39 | `#A-081` | `../artifacts/A-081.md` |
| `information/I-13.md` | 45 | `#A-093` | `../artifacts/A-093.md` |
| `information/I-14.md` | 39 | `#A-062` | `../artifacts/A-062.md` |
| `information/I-14.md` | 45 | `#A-066` | `../artifacts/A-066.md` |
| `information/I-14.md` | 51 | `#A-072` | `../artifacts/A-072.md` |
| `information/I-14.md` | 57 | `#A-078` | `../artifacts/A-078.md` |
| `information/I-14.md` | 63 | `#A-079` | `../artifacts/A-079.md` |
| `information/I-14.md` | 69 | `#A-080` | `../artifacts/A-080.md` |
| `information/I-14.md` | 75 | `#A-088` | `../artifacts/A-088.md` |
| `information/I-14.md` | 81 | `#A-092` | `../artifacts/A-092.md` |
| `information/I-14.md` | 87 | `#A-102` | `../artifacts/A-102.md` |
| `information/I-14.md` | 93 | `#A-105` | `../artifacts/A-105.md` |
| `information/I-14.md` | 99 | `#A-107` | `../artifacts/A-107.md` |
| `information/I-14.md` | 105 | `#A-108` | `../artifacts/A-108.md` |
| `information/I-14.md` | 111 | `#A-120` | `../artifacts/A-120.md` |
| `information/I-15.md` | 39 | `#A-064` | `../artifacts/A-064.md` |
| `information/I-15.md` | 45 | `#A-065` | `../artifacts/A-065.md` |
| `information/I-15.md` | 51 | `#A-068` | `../artifacts/A-068.md` |
| `information/I-15.md` | 57 | `#A-071` | `../artifacts/A-071.md` |
| `information/I-16.md` | 39 | `#A-067` | `../artifacts/A-067.md` |
| `information/I-16.md` | 45 | `#A-069` | `../artifacts/A-069.md` |
| `information/I-16.md` | 51 | `#A-073` | `../artifacts/A-073.md` |
| `information/I-16.md` | 57 | `#A-074` | `../artifacts/A-074.md` |
| `information/I-16.md` | 63 | `#A-077` | `../artifacts/A-077.md` |
| `information/I-16.md` | 69 | `#A-094` | `../artifacts/A-094.md` |
| `information/I-16.md` | 75 | `#A-103` | `../artifacts/A-103.md` |
| `information/I-16.md` | 81 | `#A-106` | `../artifacts/A-106.md` |
| `information/I-17.md` | 39 | `#A-112` | `../artifacts/A-112.md` |
| `information/I-17.md` | 45 | `#A-023` | `../artifacts/A-023.md` |
| `information/I-18.md` | 39 | `#A-104` | `../artifacts/A-104.md` |
| `information/I-18.md` | 45 | `#A-113` | `../artifacts/A-113.md` |
| `information/I-18.md` | 51 | `#A-115` | `../artifacts/A-115.md` |
| `information/I-18.md` | 57 | `#A-116` | `../artifacts/A-116.md` |
| `information/I-18.md` | 63 | `#A-117` | `../artifacts/A-117.md` |
| `information/I-18.md` | 69 | `#A-119` | `../artifacts/A-119.md` |
| `information/I-18.md` | 75 | `#A-121` | `../artifacts/A-121.md` |
| `information/I-19.md` | 39 | `#A-002` | `../artifacts/A-002.md` |
| `information/I-19.md` | 45 | `#A-003` | `../artifacts/A-003.md` |
| `information/I-20.md` | 39 | `#A-038` | `../artifacts/A-038.md` |
| `information/I-21.md` | 39 | `#A-040` | `../artifacts/A-040.md` |
| `information/I-21.md` | 45 | `#A-041` | `../artifacts/A-041.md` |
| `information/I-22.md` | 39 | `#A-087` | `../artifacts/A-087.md` |
| `information/I-22.md` | 45 | `#A-100` | `../artifacts/A-100.md` |
| `information/I-23.md` | 39 | `#A-097` | `../artifacts/A-097.md` |
| `information/I-23.md` | 45 | `#A-033` | `../artifacts/A-033.md` |
| `information/I-24.md` | 39 | `#A-095` | `../artifacts/A-095.md` |
| `information/I-24.md` | 45 | `#A-096` | `../artifacts/A-096.md` |
| `information/I-25.md` | 39 | `#A-070` | `../artifacts/A-070.md` |
| `information/I-25.md` | 45 | `#A-099` | `../artifacts/A-099.md` |
| `information/I-26.md` | 39 | `#A-098` | `../artifacts/A-098.md` |
| `information/I-27.md` | 39 | `#A-091` | `../artifacts/A-091.md` |
| `information/I-28.md` | 39 | `#A-109` | `../artifacts/A-109.md` |
| `information/I-28.md` | 45 | `#A-110` | `../artifacts/A-110.md` |
| `information/I-28.md` | 51 | `#A-111` | `../artifacts/A-111.md` |
| `information/I-29.md` | 39 | `#A-114` | `../artifacts/A-114.md` |
| `information/I-29.md` | 45 | `#A-122` | `../artifacts/A-122.md` |
| `information/I-29.md` | 51 | `#A-124` | `../artifacts/A-124.md` |
| `information/I-29.md` | 57 | `#A-125` | `../artifacts/A-125.md` |
| `information/I-29.md` | 63 | `#A-126` | `../artifacts/A-126.md` |
| `information/I-29.md` | 69 | `#A-127` | `../artifacts/A-127.md` |
| `information/I-30.md` | 39 | `#A-132` | `../artifacts/A-132.md` |
| `information/I-30.md` | 45 | `#A-133` | `../artifacts/A-133.md` |
| `information/I-31.md` | 39 | `#A-086` | `../artifacts/A-086.md` |
| `information/I-31.md` | 45 | `#A-128` | `../artifacts/A-128.md` |
| `information/I-31.md` | 51 | `#A-129` | `../artifacts/A-129.md` |
| `information/I-31.md` | 57 | `#A-130` | `../artifacts/A-130.md` |
| `information/I-31.md` | 63 | `#A-131` | `../artifacts/A-131.md` |
| `information/I-31.md` | 69 | `#A-028` | `../artifacts/A-028.md` |
| `information/I-31.md` | 75 | `#A-058` | `../artifacts/A-058.md` |
| `information/I-31.md` | 81 | `#A-059` | `../artifacts/A-059.md` |
| `information/I-32.md` | 39 | `#A-063` | `../artifacts/A-063.md` |
| `reference/gates.md` | 9 | `#G1` | `../quality-gates/G1.md` |
| `reference/gates.md` | 17 | `#G2` | `../quality-gates/G2.md` |
| `reference/gates.md` | 25 | `#G3` | `../quality-gates/G3.md` |
| `reference/gates.md` | 33 | `#G4` | `../quality-gates/G4.md` |
| `reference/gates.md` | 41 | `#G5` | `../quality-gates/G5.md` |
| `reference/gates.md` | 49 | `#G6` | `../quality-gates/G6.md` |
| `reference/groups.md` | 19 | `#I-01` | `../information/I-01.md` |
| `reference/groups.md` | 29 | `#I-02` | `../information/I-02.md` |
| `reference/groups.md` | 39 | `#I-03` | `../information/I-03.md` |
| `reference/groups.md` | 49 | `#I-04` | `../information/I-04.md` |
| `reference/groups.md` | 59 | `#I-05` | `../information/I-05.md` |
| `reference/groups.md` | 69 | `#I-06` | `../information/I-06.md` |
| `reference/groups.md` | 79 | `#I-07` | `../information/I-07.md` |
| `reference/groups.md` | 89 | `#I-08` | `../information/I-08.md` |
| `reference/groups.md` | 99 | `#I-09` | `../information/I-09.md` |
| `reference/groups.md` | 109 | `#I-10` | `../information/I-10.md` |
| `reference/groups.md` | 119 | `#I-11` | `../information/I-11.md` |
| `reference/groups.md` | 129 | `#I-12` | `../information/I-12.md` |
| `reference/groups.md` | 139 | `#I-13` | `../information/I-13.md` |
| `reference/groups.md` | 149 | `#I-14` | `../information/I-14.md` |
| `reference/groups.md` | 159 | `#I-15` | `../information/I-15.md` |
| `reference/groups.md` | 169 | `#I-16` | `../information/I-16.md` |
| `reference/groups.md` | 179 | `#I-17` | `../information/I-17.md` |
| `reference/groups.md` | 189 | `#I-18` | `../information/I-18.md` |
| `reference/groups.md` | 199 | `#I-19` | `../information/I-19.md` |
| `reference/groups.md` | 209 | `#I-20` | `../information/I-20.md` |
| `reference/groups.md` | 219 | `#I-21` | `../information/I-21.md` |
| `reference/groups.md` | 229 | `#I-22` | `../information/I-22.md` |
| `reference/groups.md` | 239 | `#I-23` | `../information/I-23.md` |
| `reference/groups.md` | 249 | `#I-24` | `../information/I-24.md` |
| `reference/groups.md` | 259 | `#I-25` | `../information/I-25.md` |
| `reference/groups.md` | 269 | `#I-26` | `../information/I-26.md` |
| `reference/groups.md` | 279 | `#I-27` | `../information/I-27.md` |
| `reference/groups.md` | 289 | `#I-28` | `../information/I-28.md` |
| `reference/groups.md` | 299 | `#I-29` | `../information/I-29.md` |
| `reference/groups.md` | 309 | `#I-30` | `../information/I-30.md` |
| `reference/groups.md` | 319 | `#I-31` | `../information/I-31.md` |
| `reference/groups.md` | 329 | `#I-32` | `../information/I-32.md` |
| `reference/home.md` | 21 | `#governance` | `governance.md` |
| `reference/home.md` | 31 | `#roles` | `roles.md` |
| `reference/home.md` | 41 | `#gates` | `gates.md` |
| `reference/home.md` | 51 | `#groups` | `groups.md` |
| `reference/home.md` | 65 | `#G1` | `../quality-gates/G1.md` |
| `reference/home.md` | 65 | `#G2` | `../quality-gates/G2.md` |
| `reference/home.md` | 65 | `#G3` | `../quality-gates/G3.md` |
| `reference/home.md` | 65 | `#G4` | `../quality-gates/G4.md` |
| `reference/home.md` | 65 | `#G6` | `../quality-gates/G6.md` |
| `reference/home.md` | 65 | `#lifecycle` | `lifecycle.md` |
| `reference/home.md` | 101 | `studio-reference-library-v0.17.0.md` | `studio-reference-library-v0.17.0.md` |
| `reference/lifecycle.md` | 7 | `#G1` | `../quality-gates/G1.md` |
| `reference/lifecycle.md` | 7 | `#G2` | `../quality-gates/G2.md` |
| `reference/lifecycle.md` | 7 | `#G3` | `../quality-gates/G3.md` |
| `reference/lifecycle.md` | 7 | `#G4` | `../quality-gates/G4.md` |
| `reference/lifecycle.md` | 7 | `#G6` | `../quality-gates/G6.md` |
| `reference/lifecycle.md` | 7 | `#lifecycle` | `lifecycle.md` |
| `reference/lifecycle.md` | 42 | `#P-001` | `../processes/P-001.md` |
| `reference/lifecycle.md` | 48 | `#P-002` | `../processes/P-002.md` |
| `reference/lifecycle.md` | 54 | `#P-003` | `../processes/P-003.md` |
| `reference/lifecycle.md` | 60 | `#P-004` | `../processes/P-004.md` |
| `reference/lifecycle.md` | 66 | `#P-005` | `../processes/P-005.md` |
| `reference/lifecycle.md` | 72 | `#P-006` | `../processes/P-006.md` |
| `reference/lifecycle.md` | 78 | `#P-007` | `../processes/P-007.md` |
| `reference/lifecycle.md` | 84 | `#P-008` | `../processes/P-008.md` |
| `reference/lifecycle.md` | 90 | `#P-009` | `../processes/P-009.md` |
| `reference/lifecycle.md` | 96 | `#P-010` | `../processes/P-010.md` |
| `reference/lifecycle.md` | 102 | `#P-011` | `../processes/P-011.md` |
| `reference/roles.md` | 11 | `#R-001` | `../roles/R-001.md` |
| `reference/roles.md` | 17 | `#R-002` | `../roles/R-002.md` |
| `reference/roles.md` | 23 | `#R-003` | `../roles/R-003.md` |
| `reference/roles.md` | 29 | `#R-005` | `../roles/R-005.md` |
| `reference/roles.md` | 35 | `#R-006` | `../roles/R-006.md` |
| `reference/roles.md` | 41 | `#R-007` | `../roles/R-007.md` |
| `reference/roles.md` | 47 | `#R-009` | `../roles/R-009.md` |
| `reference/roles.md` | 53 | `#R-010` | `../roles/R-010.md` |
| `reference/roles.md` | 59 | `#R-011` | `../roles/R-011.md` |
| `reference/roles.md` | 65 | `#R-013` | `../roles/R-013.md` |
| `reference/roles.md` | 71 | `#R-018` | `../roles/R-018.md` |
| `reference/roles.md` | 77 | `#R-024` | `../roles/R-024.md` |
| `reference/roles.md` | 83 | `#R-025` | `../roles/R-025.md` |
| `reference/roles.md` | 89 | `#R-029` | `../roles/R-029.md` |
| `reference/roles.md` | 95 | `#R-030` | `../roles/R-030.md` |
| `reference/roles.md` | 101 | `#R-031` | `../roles/R-031.md` |
| `reference/roles.md` | 107 | `#R-032` | `../roles/R-032.md` |
| `reference/roles.md` | 113 | `#R-033` | `../roles/R-033.md` |
| `reference/roles.md` | 119 | `#R-034` | `../roles/R-034.md` |
| `reference/roles.md` | 125 | `#R-035` | `../roles/R-035.md` |
| `reference/roles.md` | 131 | `#R-036` | `../roles/R-036.md` |
| `reference/roles.md` | 137 | `#R-037` | `../roles/R-037.md` |
| `reference/roles.md` | 143 | `#R-038` | `../roles/R-038.md` |
| `reference/roles.md` | 149 | `#R-039` | `../roles/R-039.md` |
| `reference/roles.md` | 155 | `#R-012` | `../roles/R-012.md` |
| `reference/roles.md` | 161 | `#R-014` | `../roles/R-014.md` |
| `reference/roles.md` | 167 | `#R-027` | `../roles/R-027.md` |
| `reference/roles.md` | 173 | `#R-040` | `../roles/R-040.md` |
| `reference/roles.md` | 179 | `#R-041` | `../roles/R-041.md` |
| `reference/roles.md` | 185 | `#R-004` | `../roles/R-004.md` |
| `reference/roles.md` | 191 | `#R-008` | `../roles/R-008.md` |
| `reference/roles.md` | 197 | `#R-015` | `../roles/R-015.md` |
| `reference/roles.md` | 203 | `#R-016` | `../roles/R-016.md` |
| `reference/roles.md` | 209 | `#R-017` | `../roles/R-017.md` |
| `reference/roles.md` | 215 | `#R-019` | `../roles/R-019.md` |
| `reference/roles.md` | 221 | `#R-020` | `../roles/R-020.md` |
| `reference/roles.md` | 227 | `#R-021` | `../roles/R-021.md` |
| `reference/roles.md` | 233 | `#R-022` | `../roles/R-022.md` |
| `reference/roles.md` | 239 | `#R-023` | `../roles/R-023.md` |
| `reference/roles.md` | 245 | `#R-026` | `../roles/R-026.md` |
| `reference/roles.md` | 251 | `#R-028` | `../roles/R-028.md` |
