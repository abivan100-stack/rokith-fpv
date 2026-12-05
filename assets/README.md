# Photos

Drop files here with these exact names and they appear on the site automatically.
Missing files are simply skipped.

| File | Where it shows |
|---|---|
| `assets/rokith.jpg` | Portrait in the About section (4:5 crop works best) |
| `assets/drones/agrifly.jpg` | Agrifly in the Hangar (replaces the schematic) |
| `assets/drones/manta.jpg` | Manta |
| `assets/drones/switchback.jpg` | Switchback |
| `assets/drones/apex.jpg` | Apex |
| `assets/drones/cinebot30.jpg` | Cinebot 30 |
| `assets/skypro/logo.svg` | Skypro Hi Technologies logo in the Skypro section (replaces the typographic wordmark; shown 40px tall on the dark band, so use a light or orange logo) |
| `assets/nura/nationals.jpg` | NURA Robotics: opening photo, beside the title (cropped 5:4; 4:3 on narrow screens). Technoxian Nationals, 2026 |
| `assets/nura/amrita-2024.jpg` | NURA chapter 01: the Amrita symposium, 2024 (cropped 4:3) |
| `assets/nura/mentoring.jpg` | NURA chapter 02: mentoring teammates (4:3) |
| `assets/nura/team-lead.jpg` | NURA chapter 03: Team Lead, 2025–26 (4:3) |
| `assets/nura/zonals.jpg` | NURA chapter 04: Technoxian South Zone Zonals, 2026 (4:3) |
| `assets/nura/malaysia-selection.jpg` | NURA chapter 05: selection for the international stage in Malaysia (4:3) |
| `assets/nura/team.jpg` | NURA close: the team photo (cropped 16:9) |

NURA photos must be real photos of the events; until a file is added, its frame shows a labelled placeholder.
Each frame has a fixed ratio, so a photo never shifts the layout. Its alt text is the `data-alt` attribute on the
matching `figure[data-nura-photo]` in `index.html`: edit it to describe what the photo actually shows.

The Skypro section's contact address is the `data-skypro-email` attribute on `section#skypro` in `index.html`.
Change it there (and in the `#sky-mail` mailto, which is the no-JavaScript fallback) to use an official Skypro address.
