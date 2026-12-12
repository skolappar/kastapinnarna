# Kasta pinnarna

Kasta pinnarna is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kastapinnarna.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kastapinnarna

> Fyra pinnar kastas och de som landar på rygg räknas med fingret, en i taget; antalet blir steg på en stig av tolv stenar. Övar antal 1–5, räkneord och turordning i leken yutnori.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## Lgr22

- Idrott och hälsa årskurs 1–3, Rörelse: ”Lekar och andra enkla rörelseaktiviteter, inomhus och utomhus.” (IDH.1-3.1.2)
- Matematik årskurs 1–3, Taluppfattning och tals användning: ”Naturliga tal och deras egenskaper samt hur talen delas upp och används för att ange antal och ordning.” (MA.1-3.1.1)
- Matematik årskurs 1–3, Sannolikhet och statistik: ”Slumpmässiga händelser i konkreta situationer.” (MA.1-3.4.1)

## About this app

Fyra halva pinnar kastas. De som landar på rygg räknas — med fingret, en i taget — och antalet blir
steg på en stig av tolv stenar. Kotten har en egen pjäs och turas om, men ingen kan förlora.

Spelet är **yutnori** (윷놀이), det koreanska nyårsspelet, gjort för barn 4–7 år.

- `index.html` — enda sidan, allt ritas i canvas.
- `app.js` — motor, layout, röst- och ljudanrop, testkrok `window.__kp`.
- `ljud/` — 24 mp3 från Shipholms `speak` (röst `omni`, fart 0.9) + `roster.txt` med meningarna.
- `kotten.js` — maskoten (samma fil som i de andra apparna), `sma-ljud.js` — tyst pet-lager.

## Regler (så som appen spelar dem)

| Pinnar på rygg | Steg | Extra kast |
|---|---|---|
| 0 (alla på mage, *mo*) | 5 | ja |
| 1 (*do*) | 1 | nej |
| 2 (*gae*) | 2 | nej |
| 3 (*geol*) | 3 | nej |
| 4 (*yut*) | 4 | ja |

Barnet trycker på kastknappen, räknar de pinnar som ligger på rygg genom att röra vid dem, och
trycker sedan på den sten som lyser. Pjäsen hoppar dit ett steg i taget medan rösten räknar. Tolv
stenar, sedan fest. Fångstregeln (att slå ut motståndaren) är borttagen; när Kotten är framme först
säger hon "Jag väntar på dig!" och barnet får gå klart själv.

## Testkrok

```js
__kp.start()          // nytt spel
__kp.kastaMed(n)      // kast med exakt n pinnar på rygg (0–4)
__kp.pinne(i)         // rör vid pinne i
__kp.sten(i)          // tryck på sten i
__kp.state()          // läge, positioner, träffytor, fel
```

## AI

Texten, röstens meningar och spelets uppbyggnad skrevs med AI när spelet byggdes och ligger färdiga
i appen. Inget skickas till någon AI när barnet spelar, inget barns data lämnar enheten och barnet
kan därför aldrig få ett oväntat svar.

## Publicering

`bash verktyg/publicera.sh kastapinnarna` (eget repo `enzotown/kastapinnarna`), och eftersom kontot
har 50 av 50 appar ligger den live som undermapp till hubben:
`hubben/kastapinnarna/` → https://spel.shipholm.dev/kastapinnarna/ (publiceras med
`bash verktyg/publicera.sh spel hubben`).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
