# Mūsų namai – peržiūrėta kopija

Bazė: blakeblackshear/frigate-hass-addons 0802d52 (Frigate 0.18.4, atvaizdas ghcr.io/blakeblackshear/frigate:0.18.4). Peržiūra 2026-11-08; 0.18.3 peržiūrėta 2026-11-22 (saugumo pataisos: nginx CVE, go2rtc exec / ${VAR} apribojimai); 0.18.4 peržiūrėta 2026-12-13 (saugumo pataisa: nginx Upgrade antraštė perduodama tik WebSocket – užklausų „kontrabandos“ apsauga; nginx-vod-module v1.11.3; breaking nėra, naujų teisių / ryšių nėra).

Paliktas tik `frigate` (ne Full Access); kiti priedai pašalinti, kad netyčia nebūtų įdiegti.
Mūsų pakeitimai `frigate/config.yaml` (turi likti po kiekvieno atnaujinimo):
- `panel_admin: true` – Frigate skydelis tik administratoriui (originale – visiems, su pilnu valdymu);
- išimta `homeassistant_api`, `hassio_api` (priedui HA valdyti nereikia);
- išimta `homeassistant_config:rw`, `ssl` (konfigūracija – /addon_configs/…_frigate/config.yml);
- `addon_config:rw` → `app_config:rw` (2026-12-14, ZYG-214: Supervisor naujas pavadinimas, tas pats katalogas)
- išimta `privileged: PERFMON` (tik GPU % statistika);
- įrenginiai – tik Intel GPU (`/dev/dri/renderD128`, `card0`), `usb: false`;
- išimta `go2rtc_allow_arbitrary_exec` (komandų vykdymas per kameros nustatymus).
Versija užfiksuota (`version`), nauja – tik po peržiūros.

Diegimas: Priedų parduotuvė → ⋮ → Saugyklos → `https://github.com/zygimantaspetrausk-ai/frigate-hass-addons` (tiksliai taip, be `.git` ir `/` gale).
Priedo adresas – `508911d5-frigate` (ne `ccab4aaf`): konfigūracija `/addon_configs/508911d5_frigate/config.yml`, integracijos URL `http://508911d5-frigate:5000`.
Be `hassio_api` WebRTC gali negauti vidinio adreso – jei gyvas vaizdas neveikia: `go2rtc: webrtc: candidates: [<serverio IP>:8555, stun:8555]`.
