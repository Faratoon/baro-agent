# baro-agent

[![License: MIT](https://img.shields.io/badge/license-MIT-f4b860)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-6-f4b860)](#skills-ka)
[![Live](https://img.shields.io/badge/live-baro--agent--so.vercel.app-7fd1ae)](https://baro-agent-so.vercel.app)
[![Stars](https://img.shields.io/github/stars/Faratoon/baro-agent?color=f4b860)](https://github.com/Faratoon/baro-agent/stargazers)
[![Substack](https://img.shields.io/badge/Substack-mfaratoon-ff6719)](https://mfaratoon.substack.com)

**Skills-ka Soomaaliga ee agent-ka AI — iyo 5 skill oo waxbarasho.**

Bogga: **https://baro-agent-so.vercel.app** · Qoraa: **Mfaratoon** ·
Substack: **https://mfaratoon.substack.com**

![Tusaale — casharro 4s kasta](assets/demo.gif)

> Seen kor ku qoran: hero reel-ka bogga — Ingiriis → Carabi → Quraan, 4s slide kasta.

## Skills maxay yihiin?

**Skill** waa fayl (ama faylal) oo tilmaamaya sida agent-ku u shaqeeyo hawlo
gaar ah. Qaabka caadiga ah waa folder leh `SKILL.md`:

```
my-skill/
└── SKILL.md
```

`SKILL.md` wuxuu leeyahay laba qaybood:

1. **Frontmatter** — `name` iyo `description` (goorta la isticmaalo).
2. **Jidhka** — tilmaamaha, qawaaniinta, tusaalayaasha iyo checklist-ka.

Skill ma aha code la ordayo; waa **hagitaan** agent-ku akhriyo marka hawsha la
xiriirta timaado. Sababtaas awgeed waa fudud in la qoro, la beddelo oo la
wadaago.

## Maxay skills u muhiim yihiin AI agents?

1. **Xog hore loo diyaariyay** — agent-ku ma bilaabo eber; wuxuu helaa qaabka
   saxda ah ee hawsha (tusaale: sida cashar Quraan loo qoro).
2. **Joogto** — isla prompt-ku wuxuu soo saaraa isla qaab; ma jiro "mar walba
   si kale".
3. **Aqoon takhasus leh** — macalin, developer, dhaqan: skill kastaa wuxuu
   xambaaraa qawaaniinta goobtaas.
4. **Ammaan** — xaddidaadaha (secrets, amarro khatarta leh) waxay ku qoran
   yihiin meel agent-ku had iyo jeer akhriyo.
5. **La wadaagi karo** — hal repo = koox kasta oo arday ah oo isla qaabka
   isticmaala.

## Repo-gan maxaa ku jira

```
baro-agent/
├── SKILL.md              # skill-ka developer-ka (prompt, hubin, ammaan)
├── skills/               # 5 skill oo waxbarasho
│   ├── macalin-ingiriis/
│   ├── macalin-carabi/
│   ├── quraan-barasho/
│   ├── carabi-carruur/
│   └── taariikh-sugaanta/
├── index.html            # bogga showcase-ga (static)
├── assets/demo.gif       # tusaale
└── README.md
```

## Bilowdeg

```bash
git clone https://github.com/Faratoon/baro-agent.git
mkdir -p ~/.agents/skills
cp -r baro-agent/skills/* ~/.agents/skills/
```

Claude Code waxa uu isticmaalaa `.claude/skills/` — isla qaabka:

```bash
mkdir -p ~/.claude/skills
cp -r baro-agent/skills/* ~/.claude/skills/
```

Hubi in skill-ku soo baxay:

```bash
ls ~/.agents/skills
```

## Sida loo isticmaalo

Weydii agent-ka magaca skill-ka iyo hawsha:

| Amar | Natiijo |
| --- | --- |
| `isticmaal baro-agent oo i bar sida prompt fiican loo qoro` | Hagaha developer-ka |
| `cashar Ingiriis Part 5` | 16 erey + 5 su'aal + vote |
| `cashar Carabi Qaybta 2` | Tashkeel + naxwe + vote |
| `Quraan cashar 1` | Al-Faatiha + tajweed + xifdi |
| `Carabi carruur cashar 1` | Xuruufta + ciyaar + hees |
| `taariikh cashar 3` | Dhacdo + gabay + su'aal |

## Skills-ka

| Skill | Cidda loogu talagalay | Jadwal | Fayl |
| --- | --- | --- | --- |
| `baro-agent` | Developer-ka cusub | — | [SKILL.md](SKILL.md) |
| `macalin-ingiriis` | Grade 7–12 | Isniin + Khamiis | [SKILL.md](skills/macalin-ingiriis/SKILL.md) |
| `macalin-carabi` | Grade 7–12 | Talaado + Jimce | [SKILL.md](skills/macalin-carabi/SKILL.md) |
| `quraan-barasho` | Carruur + dad waaweyn | Sabti + Arbaco | [SKILL.md](skills/quraan-barasho/SKILL.md) |
| `carabi-carruur` | Da'da 5–12 | Sabti + Arbaco | [SKILL.md](skills/carabi-carruur/SKILL.md) |
| `taariikh-sugaanta` | Taariikh + sugaan | Isniin + Khamiis | [SKILL.md](skills/taariikh-sugaanta/SKILL.md) |

Cashar kastaa wuxuu leeyahay: 12–16 erey, jumlado, su'aalo (A–D + answer key)
iyo **hal vote** — si macalinka uu u ogaado halka ardaydu ku adag tahay.

## Link-yada dadweynaha

- Bogga: https://baro-agent-so.vercel.app
- Repo: https://github.com/Faratoon/baro-agent
- Substack: https://mfaratoon.substack.com

## Ka qayb qaado (open source)

1. Fork repo-ga, samee branch (`feat/skill-cusub`).
2. Ku dar folder `skills/<magac-skill>/SKILL.md`.
3. Raac qaabka:
   - frontmatter: `name` (kebab-case) + `description` Soomaali ah;
   - cashar 12–16 erey, 3 jumlado, 5 su'aal + answer key, hal vote;
   - jadwal laba cashar todobaadkii;
   - ha gelin secrets, xog shaqsiyeed, ama gabay aan la hubin.
4. Fur Pull Request — sharrax waxa aad beddeshay iyo sababta.

Sugnaansho: `description` waa in uu sheegaa goorta skill-ka la isticmaalo —
agent-ku inta badan waxa uu ku doortaa description-ka.

## English

Somali-language skills for AI agents: one developer handbook and five
classroom skills (English, Arabic, Quran, Arabic for kids, Somali history and
poetry). Each learning skill runs twice a week with vocabulary, grammar, a quiz
and a poll. Copy a folder into your skills directory; no dependencies.

## License

[MIT](LICENSE) © 2026 Mfaratoon
