# KKV Jogi Csapat — Claude Plugin

> 10 specializált AI jogi skill + 1 router, ami egy KKV teljes jogi osztályát helyettesíti.
> Magyar jogszabályok valós szövegéből dolgozik, nem hallucinál.

## Telepítés

### Claude Code (CLI / VSCode)

```bash
/plugin marketplace add gergototh1/kkv-jogi-plugin
/plugin install kkv-jogi-csapat@kkv-jogi-plugin
```

### Claude Desktop (Cowork)

1. Customize → Plugins → **Add marketplace**
2. Írd be: `gergototh1/kkv-jogi-plugin`
3. Kattints **Install** a pluginra

Kész — az MCP szerver és mind a 11 skill automatikusan elérhető.

### Claude.ai (web)

1. Customize → Plugins → **Add marketplace** → `gergototh1/kkv-jogi-plugin` → Install
2. Customize → Connectors → **magyar-jogszabaly** → Install
3. URL mezőbe írd be: `https://law.49-13-169-95.nip.io/mcp`
4. Kattints **Add**

## Mit csinál?

Tegyél fel bármilyen jogi kérdést természetes magyarul:

- "Hány nap szabadság jár egy 35 éves munkavállalónak?"
- "GDPR-kompatibilis az adatkezelési tájékoztatóm?"
- "Ellenőrizd le ezt a bérleti szerződést"
- "Kell-e ÁSZF a webshopomhoz?"
- "Hogyan kell fizetési meghagyást benyújtani?"
- "Kell-e védjegyoltalmat bejegyeztetnem?"

A router felismeri a jogterületet, meghívja a megfelelő skill-t,
és 🟢/🟡/🔴/⛔ kockázatszinttel + pontos törvényhivatkozásokkal válaszol.

## Használat

`/kkv-jogi-router` majd írd be a kérdésed.

## 10 skill, 1 router

| Skill | Jogterület | Kulcstörvények |
|---|---|---|
| kkv-munkajog | Munkajog | Mt. (2012. évi I. tv.) |
| kkv-gdpr | Adatvédelem | Infotv., GDPR |
| kkv-szerzodes | Szerződési jog | Ptk. (2013. évi V. tv.) |
| kkv-fogyasztovedelmi | Fogyasztóvédelem | Fgytv., e-ker. tv. |
| kkv-cegjog | Cégjog | Ctv., Ptk. |
| kkv-ado | Adójog | Art., ÁFA tv., TAO tv. |
| kkv-engedelyek | Hatósági engedélyek | Ágazati jogszabályok |
| kkv-ingatlan | Ingatlan és bérlet | Ptk., Lakás tv. |
| kkv-koveteleskezeles | Követeléskezelés | Pp., Vht. |
| kkv-szellemi-tulajdon | Szellemi tulajdon | Szt., Vt., szerzői jogi tv. |
| **kkv-jogi-router** | **Orchestrátor** | Automatikus routing |

## Hogyan működik?

1. **Kérdés** — természetes magyar szöveg
2. **Router** — felismeri a jogterületet
3. **Skill** — az MCP-n keresztül lekérdezi a valós törvényszöveget
4. **Válasz** — kockázatszint + teendők + pontos § hivatkozás

## MCP szerver

A plugin a [magyar-jogszabaly-mcp](https://github.com/gergototh1/magyar-jogszabaly-mcp) szerverre támaszkodik (4 300+ magyar törvény, naponta frissül az njt.hu-ról).

A plugin telepítésekor az MCP szerver automatikusan bekötődik. Ha külön is hozzá szeretnéd adni:

- **URL:** `https://law.49-13-169-95.nip.io/mcp`

## Frissítés

A plugin automatikusan frissíthető, ha bekapcsolod az auto-update-et:
Plugins → Marketplaces → kkv-jogi-plugin → **Enable auto-update**

Manuális frissítés:
```bash
# Claude Code
/plugin marketplace update kkv-jogi-plugin
/plugin update kkv-jogi-csapat@kkv-jogi-plugin

# Claude Desktop
# Plugins → Marketplaces → Update
```

## Esettanulmány

→ [gergototh.co/esettanulmanyok/kkv-jogi-csapat](https://gergototh.co/esettanulmanyok/kkv-jogi-csapat)
→ [gergototh.co/articles/kkv-jogi-csapat-plugin](https://gergototh.co/articles/kkv-jogi-csapat-plugin)

## Adatforrás

A [Hungarian Law MCP](https://github.com/Ansvar-Systems/Hungarian-law-mcp) nyílt forráskódú szerverre épül (Ansvar Systems, Apache-2.0). Az adatbázis a [Nemzeti Jogszabálytár](https://njt.hu) hivatalos forrásából frissül naponta.

## Licensz

MIT

---

*Készítette: [Tóth Gergő](https://gergototh.co) · [GitHub](https://github.com/gergototh1)*
