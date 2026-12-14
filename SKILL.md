---
name: baro-agent
description: Hagaha Soomaaliga ee developer-ka cusub iyo qof kasta oo markii ugu horreysa isticmaalaya agent-ka AI. Waxa uu barayaa sida loo qoro prompt cad, loo qorsheeyo hawl, loo hubiyo koodhka, iyo sida looga fogaado khaladaadka ammaanka. Isticmaal marka isticmaalaha ku hadlo Soomaali ama uu rabo hagitaan Soomaali ah oo ku saabsan shaqada agent-ka.
metadata:
  version: "1.0.0"
  language: so
---

# Baro Agent — hagaha Soomaaliga

Skill-kan waxa uu u qoran yahay developer-ka cusub iyo qofka markii ugu horreysa
isticmaalaya agent-ka AI. Hadafka waa in aad fahanto sida loo shaqeeyo si natiijo
la hubin karo, ma aha in aad ku kalsoonaato waxa agent-ku sheegto oo keliya.

## Fikradaha aasaasiga ah

- **Agent**: barnaamij koodh qora, wax akhriya, oo amarrada ku fuliya computer-ka.
  Ma aha "chat" oo keliya; waxa uu taabtaa faylasha dhabta ah.
- **Prompt**: waxa aad agent-ka u sheegto. Prompt cad = natiijo cad.
- **Kontekst**: faylasha, logs-ka iyo xogta uu agent-ku akhriyo ka hor inta aanu
  wax beddelin.
- **Hubin (verification)**: tillaabo kasta oo lagu xaqiijinayo in waxqabadka run
  yahay — test, build, ama furitaanka bogga.

## Qaabka prompt-ka wanaagsan

Isticmaal saddex qaybood:

1. **Hadaf** — maxaad rabtaa, si cad. ("Ku dar `--json` flag CLI-ga.")
2. **Xaddidaad** — waxa aan la beddeli karin. ("Ha taaban `db/schema.sql`.")
3. **Hubin** — sidee loo ogaadayaa in uu shaqeeyo. ("`npm test -- search` waa in
   uu maraa.")

Tusaale wanaagsan:

```text
Hadaf: bogga /orders ha u muujiyo tirada dalabyada furan.
Xaddidaad: isticmaal Query-ga jira; ha ku darin dependency cusub.
Hubin: `npm run test -- orders` iyo furitaanka /orders.
```

Tusaale xun:

```text
samee wax yar oo fiican
```

Sababta: ma jiro hadaf, ma jiro xad, mana jiro hubin.

## Habka shaqada ee tillaabo-tillaabo

1. **Akhri** — weydii agent-ka in uu akhriyo faylasha la xiriira ka hor wax
   beddel. Ha u oggolaan in uu qiyaaso.
2. **Qorshee** — codso qorshe gaaban: faylasha la taabanayo iyo sababta.
   Qorshaha aad ansixiso ayaa yareynaya khaladaadka.
3. **Beddel** — hal arrin mar kasta. Isbeddel yar ayaa fudud in la hubiyo oo
   laga noqdo.
4. **Hubi** — codso test-ka ama amarka ugu dhow ee arrinta. "Waxaan u malaynayaa
   in uu shaqeeyo" ma aha hubin.
5. **Eeg diff** — `git diff` ka hor commit-ka. Wax kasta oo aanad sharraxeen
   waa in la tirtiro.

## Ammaan — waxyaabaha aan la gudbin

- **Secrets**: token, password, `.env` — ha u qorin prompt-ka, hana u oggolaan
  in lagu daro log ama commit.
- **Amarrada khatarta leh**: `rm -rf`, `git reset --hard`, `DROP TABLE`, deploy
  toos ah — weydii sharraxaad ka hor fulinta.
- **Xogta dadka**: ha u gudbin xog shaqsiyeed meel aan loo fasixin.
- **License**: koodh la soo copy-gareeyay waa in license-kiisa la eegaa.

## Marka wax qaldamaan

- Akhri fariinta khaladka oo dhan, ma aha sadarka ugu dambeeya oo keliya.
- Weydii agent-ka in uu soo saaro tillaabada lagu soo saaray khaladka.
- Ha aqbalin "fix" aan la sharraxeyn sababta.
- Haddii laba isku day ay guuldareystaan, jooji oo weydii qof ama beddel
  qaabka.

## Checklist ka hor inta aadan aqbalin shaqo

- [ ] Prompt-kaygu wuxuu lahaa hadaf, xaddidaad iyo hubin.
- [ ] Agent-ku wuxuu akhriyay koodhka ka hor inta aanu beddelin.
- [ ] Isbeddelku wuu yar yahay oo wuu sharraxan yahay.
- [ ] Test-ka ama amarka hubinta wuu maraa.
- [ ] `git diff` wuu nadiif yahay; ma jiro secret ama fayl aan loo baahnayn.
- [ ] Waxa aan fahmayaa koodhka la qoray — aan ka fiirin oo keliya.

## Erayada fureed

| Eray | Macne |
| --- | --- |
| Agent | Barnaamij koodh qora oo amarrada fuliya |
| Prompt | Farriinta aad agent-ka siiso |
| Kontekst | Xogta uu agent-ku akhriyo |
| Diff | Isbeddelka koodhka |
| Commit | Kaydinta isbeddelka git |
| Deploy | U gudbinta app-ka server-ka |

## Tixraacyo

- Showcase-ga iyo README-ga: repository-gan.
- Hagaha browser-ka: `ego-browser` skill.
