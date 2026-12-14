# baro-agent

**Skill Soomaali ah oo baraya developer-ka cusub sida loola shaqeeyo agent-ka AI.**

Hagaha waxa uu ka hadlayaa saddex waxyaabood oo keliya oo natiijada beddela:
prompt cad, hab shaqo tillaabo-tillaabo ah, iyo hubin dhab ah. Waxa kale oo uu
daboolayaa ammaanka iyo sida loo xalliyo marka wax qaldamaan.

Showcase: **https://baro-agent-so.vercel.app**

## Maxaa ku jira

| Fayl | Sharaxaad |
| --- | --- |
| `SKILL.md` | Skill-ka laftiisa — prompt, hab shaqo, ammaan, checklist |
| `index.html` | Bogga showcase-ga (static, dependency ma leh) |
| `README.md` | Faylkan |

## Rakib

```bash
git clone https://github.com/Faratoon/baro-agent.git
mkdir -p ~/.agents/skills
cp -r baro-agent ~/.agents/skills/baro-agent
```

Ka dib, weydii agent-ka:

> isticmaal `baro-agent` skill-ka oo i bar sida prompt fiican loo qoro.

## Qaabka prompt-ka

```
Hadaf:     maxaad rabtaa
Xaddidaad: waxa aan la beddeli karin
Hubin:     sidee loo ogaadayaa in uu shaqeeyo
```

## Nuxurka SKILL.md

- Fikradaha aasaasiga ah: agent, prompt, kontekst, hubin
- Qaabka prompt-ka + tusaale wanaagsan iyo mid xun
- Habka: akhri → qorshee → beddel → hubi → eeg diff
- Ammaan: secrets, amarro khatarta leh, xogta dadka, license
- Marka wax qaldamaan iyo checklist-ka aqbalista

## English

`baro-agent` is a Somali-language skill that teaches new developers how to work
with an AI coding agent: clear prompts, a read-plan-edit-verify workflow, real
verification, and safety rules. No dependencies; copy the folder into your
skills directory.

## License

MIT
