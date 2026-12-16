<div align="center">

<img src="assets/demo.gif" alt="Tusaale: casharro Ingiriis, Carabi iyo Quraan — 4s slide kasta" width="460">

# baro-agent

**Skills-ka Soomaaliga ee agent-ka AI — developer guide + 5 skills oo waxbarasho.**

<a href="https://baro-agent-so.vercel.app"><img src="https://img.shields.io/badge/Bogga_Furan-baro--agent--so.vercel.app-7fd1ae?style=for-the-badge&logo=vercel&logoColor=white" alt="Bogga"></a>
<a href="https://dhegeysobuug.substack.com"><img src="https://img.shields.io/badge/Substack-dhegeysobuug-FF6719?style=for-the-badge&logo=substack&logoColor=white" alt="Substack"></a>
<a href="https://www.youtube.com/user/MrFaraton"><img src="https://img.shields.io/badge/YouTube-ISBAR_AI-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-f4b860?style=for-the-badge" alt="MIT"></a>

<a href="https://github.com/Faratoon/baro-agent/stargazers"><img src="https://img.shields.io/github/stars/Faratoon/baro-agent?style=flat-square&color=f4b860&label=" alt="Stars"></a>
<img src="https://img.shields.io/badge/skills-6-f4b860?style=flat-square" alt="6 skills">
<img src="https://img.shields.io/badge/luqad-Soomaali-7fd1ae?style=flat-square" alt="Somali">

</div>

---

> **Hal jumlad:** skill = `SKILL.md` yar oo agent-ka siiya qaab, qawaaniin iyo hubin — markaas natiijadu ma aha mid kasta oo keliya, waa mid joogto ah.

## 🧠 Skills maxay yihiin?

Skill waa folder leh `SKILL.md`. Ma aha code la ordayo; waa **hagitaan** uu agent-ku akhriyo marka hawsha la xiriirta timaado.

```text
my-skill/
└── SKILL.md      # frontmatter + tilmaamaha
```

<details>
<summary><b>Qaabka SKILL.md</b></summary>

```markdown
---
name: my-skill
description: Goorta la isticmaalo — agent-ku tan ayuu ku doortaa skill-ka.
---

# Cinwaan

Qawaaniinta, tusaalayaasha, checklist-ka…
```

- `name` — kebab-case, la mid ah folder-ka.
- `description` — hal jumlad: **goorta** iyo **waxa** ay samayso.
- Jidhka — tillaabooyin la raaco, ma aha sheeko.

</details>

## ⚡ Maxay skills u muhiim yihiin AI agents?

| Sabab | Sharaxaad |
| --- | --- |
| 🎯 **Xog hore** | Agent-ku wuxuu helaa qaabka saxda ah, ma bilaabo eber |
| 🔁 **Joogto** | Isla prompt-ku wuxuu soo saaraa isla qaab |
| 🧩 **Takhasus** | Macalin, developer, dhaqan — qawaaniin goobeed |
| 🛡️ **Ammaan** | Secrets iyo amarro khatarta leh waxay ku qoran yihiin meel la akhriyo |
| 🌍 **La wadaago** | Hal repo = koox kasta oo arday ah oo isla qaabka isticmaala |

```mermaid
flowchart LR
  A[Arday / Developer] -->|prompt| B[Agent]
  B -->|doorto| C[SKILL.md]
  C -->|qaab + qawaaniin| B
  B -->|cashar / koodh / hubin| D[Natiijo joogto ah]
```

## 🚀 Bilowdeg

```bash
git clone https://github.com/Faratoon/baro-agent.git
mkdir -p ~/.agents/skills
cp -r baro-agent/skills/* ~/.agents/skills/
```

<details>
<summary><b>Claude Code &amp; hubin</b></summary>

```bash
mkdir -p ~/.claude/skills
cp -r baro-agent/skills/* ~/.claude/skills/
ls ~/.agents/skills          # hubi
```

Weydii agent-ka: `isticmaal baro-agent oo i bar sida prompt fiican loo qoro`.

</details>

## 🧩 Skills-ka

| Skill | Cidda | Jadwal | Fayl |
| --- | --- | --- | --- |
| 📘 `macalin-ingiriis` | Grade 7–12 | Isniin + Khamiis | [SKILL.md](skills/macalin-ingiriis/SKILL.md) |
| 📗 `macalin-carabi` | Grade 7–12 | Talaado + Jimce | [SKILL.md](skills/macalin-carabi/SKILL.md) |
| 📖 `quraan-barasho` | Carruur + waaweyn | Sabti + Arbaco | [SKILL.md](skills/quraan-barasho/SKILL.md) |
| 🧸 `carabi-carruur` | 5–12 sano | Sabti + Arbaco | [SKILL.md](skills/carabi-carruur/SKILL.md) |
| 📜 `taariikh-sugaanta` | Taariikh + sugaan | Isniin + Khamiis | [SKILL.md](skills/taariikh-sugaanta/SKILL.md) |
| 🧭 `baro-agent` | Developer-ka cusub | — | [SKILL.md](SKILL.md) |

Cashar kastaa: **12–16 erey · 3 jumlado · 5 su'aal (A–D) · hal vote · answer key**.

## 🛠️ Sida loo isticmaalo

| Weydiiso | Waxaad heshaa |
| --- | --- |
| `cashar Ingiriis Part 5` | 16 erey + 5 su'aal + vote |
| `cashar Carabi Qaybta 2` | Tashkeel + naxwe + vote |
| `Quraan cashar 1` | Al-Faatiha + tajweed + xifdi |
| `Carabi carruur cashar 1` | Xuruufta + ciyaar + hees |
| `taariikh cashar 3` | Dhacdo + gabay + su'aal |
| `isticmaal baro-agent` | Hagaha developer-ka |

## 🌍 Links

| | |
| --- | --- |
| 🖥️ Bogga | https://baro-agent-so.vercel.app |
| 🎙️ Substack | https://dhegeysobuug.substack.com |
| ▶️ YouTube | https://www.youtube.com/user/MrFaraton |
| 💻 Repo | https://github.com/Faratoon/baro-agent |
| ✍️ Qoraa | **Mfaratoon** |

## 🤝 Ka qayb qaado

<details>
<summary><b>Qawaaniinta PR-ka</b></summary>

1. Fork → branch (`feat/skill-cusub`).
2. Ku dar `skills/<magac-skill>/SKILL.md`.
3. Raac qaabka: frontmatter (`name`, `description`), 12–16 erey, 3 jumlado, 5 su'aal + answer key, hal vote, jadwal laba cashar todobaadkii.
4. Ha gelin secrets, xog shaqsiyeed, ama gabay aan la hubin.
5. Fur PR — sharrax **waxa** iyo **sababta**.

`description` waa sababta agent-ku skill-ka u doorto — ha ka tagin.

</details>

---

<div align="center">

**Haddii aad faa'iiday, star ⭐ ku dar** — iyo [Substack](https://dhegeysobuug.substack.com) ku biir.

<sub>MIT © 2026 Mfaratoon · Soomaali, furan, bilaash</sub>

</div>
