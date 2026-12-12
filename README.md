# Tadpole – elektrinio triračio interaktyvi DEMO svetainė

Vieša DEMO versija, pasiekiama tik turint nuorodą. Puslapyje yra `noindex, nofollow`, todėl paieškos sistemos jo neindeksuoja. Visi duomenys preliminarūs.

Demo nuoroda: https://sauliusramanauskas-commits.github.io/eltriratis-demo/

## Kas yra puslapyje

- 5 modelių gama: nuo modelio be teisių iki „Apex GT“.
- Interaktyvus konfigūratorius: modelis, spalva, baterijos modulis ir priedai.
- Išankstinės rezervacijos krepšelis: kaina su 21 % PVM, 35 % avansas ir 65 % likutis. Forma prašo tik kontaktų, mokėjimo laukų nėra, o demo režimu duomenys niekur nesiunčiami.
- Futuristinis „showroom“ dizainas (stiklo HUD skydeliai, neoninis tinklelis, žvaigždės) ir TIKRAS gongo garsas: foninė gongų muzika ir gongo smūgis paspaudus bet kurį mygtuką, su garso valdymo HUD (leisti / pauzė, nutildyti, garsumas, „Suduoti gongą“) ir vizualizatoriumi.
- Ridos skaičiuoklė, techniniai brėžiniai ir informacija apie draudimą bei vairavimo teises.

## Failai

- `index.html` – svetainė.
- `_headers` – saugumo antraščių šablonas būsimam hostingui.
- `assets/` – puslapio paveikslėliai.

## Garso failai ir licencijos (CC0 / viešasis domenas)

Visi garsai yra tikri įrašai, jokių autorinių teisių saugomų failų (pvz., iš YouTube) nenaudojama. Naudoti tik CC0 1.0 arba viešojo domeno (Public Domain) įrašai; licencija patikrinta prieš atsisiunčiant. Failai yra `assets/` aplanke, išorinių nuorodų į garsą nėra.

| Failas | Trukmė | Šaltinis ir licencija |
|---|---|---|
| `assets/gong-hit.mp3` | ~3,3 s | „Chinese Gong, finish Session 2014-06-10-29,143“, autorius the_very_Real_Horst, Freesound #240382, **CC0 1.0**. https://freesound.org/people/the_very_Real_Horst/sounds/240382/ . Iškirptas smūgis, išblukinimas pabaigoje, ~-14 LUFS. |
| `assets/gong-hit-2.mp3` | ~3,0 s | „Gong or bell vibrant (short).ogg“, PDSounds, Wikimedia Commons, **CC0**. https://commons.wikimedia.org/wiki/File:Gong_or_bell_vibrant_(short).ogg (failas: https://upload.wikimedia.org/wikipedia/commons/4/42/Gong_or_bell_vibrant_%28short%29.ogg ). Iškirptas smūgis, ~-14 LUFS. |
| `assets/gong-bg.mp3` | 40 s, besiūlė kilpa | Sumaišytas iš kelių įrašų (be sintezės): „Meditation Gong.ogg“, Marble Toast, **CC0** (https://commons.wikimedia.org/wiki/File:Meditation_Gong.ogg , failas https://upload.wikimedia.org/wikipedia/commons/a/a8/Meditation_Gong.ogg ); „SingingBowl1.ogg“ ir „SingingBowl2.ogg“, BambooBeast, **viešasis domenas** (https://commons.wikimedia.org/wiki/File:SingingBowl1.ogg , https://commons.wikimedia.org/wiki/File:SingingBowl2.ogg ; failai https://upload.wikimedia.org/wikipedia/commons/2/25/SingingBowl1.ogg , https://upload.wikimedia.org/wikipedia/commons/6/64/SingingBowl2.ogg ); gongo aidas iš to paties Freesound #240382 (CC0). Mišinio pabaiga užklojama ant pradžios, todėl kilpa be spragtelėjimo. ~-20 LUFS, švelnus fonas. |

Apdorojimas (ffmpeg): iškirpimas, išblukinimas, garsumo normalizavimas, limiteris, MP3 96 kbps stereo.

### Kaip groja puslapyje

- `fetch` → `decodeAudioData` → `AudioBufferSourceNode` per bendrą `GainNode` + `DynamicsCompressorNode` + `AnalyserNode`. Analizatorius tiekia tikrą garso energiją vizualizatoriui (dokas ir hero tinklelis).
- Pirmas paspaudimas atrakina `AudioContext` ir sklandžiai įjungia foninę kilpą (nebent nutildyta arba sustabdyta).
- Kiekvienas mygtukas / interaktyvus valdiklis paleidžia polifoninį gongo smūgį, `playbackRate` 0,95–1,07, ir hero bei puslapio žiedų efektą.
- Jei `fetch` užblokuotas (pvz., atidarius `file://`), naudojamas atsarginis HTML5 `<audio>`.
