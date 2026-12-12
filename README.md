# Sortera med Kotten – störst, minst, lika

Sortera med Kotten – störst, minst, lika is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://sorterakotten.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/sorterakotten

> Jämför och sortera med Kotten: tryck på den största och minsta, lägg i ordning, sortera i korgar efter färg, form och storlek, och se var det är flest.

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

## About this app

Jämför och sortera med Kotten: tryck på den största och minsta, lägg i ordning, sortera i korgar efter färg, form och storlek, och se var det är flest.

![Sortera med Kotten – störst, minst, lika](https://www.skolappar.org/images/f9217c9bc31bf5848dc99c39ce9dea8c.png)

**Spela:** https://sorterakotten.skolappar.org · **På Skolappar:** [skolappar.org/app/sorterakotten](https://www.skolappar.org/app/sorterakotten) · öppen källkod (MIT)

## Om appen

Kotten säger vad barnet ska göra med inspelad röst, och bilderna visar det, så barnet behöver inte kunna läsa. Fyra lekar med fem uppgifter var: störst och minst, tre saker i rad från minst till störst, sortera i två korgar efter färg, form och storlek, och var det finns flest eller färst. Barnet kan dra eller trycka. Vid fel ger Kotten en vänlig ledtråd, och efter två försök visar Kotten svaret. Ingen tid och inget att förlora.

## Läroplanen

Sortera med Kotten är gjord för förskolan och utgår från förskolans läroplan, Lpfö 18.

- Förskolan ska ge varje barn förutsättningar att utveckla sin förmåga att urskilja, uttrycka,
  undersöka och använda matematiska begrepp och sambanden mellan begreppen – här storlek, form,
  färg, mängd och jämförelse (störst, minst, lika, flest, minst).
- … förståelse för storheter, mängd och antal (sortering, ordning från minst till störst).
- … förmåga att föra och följa resonemang (varför hör den hemma i den här korgen?).

## Om Skolappar

Sortera med Kotten är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lpfö 18 för förskolan, Lgr22 för grundskolan), är gratis att använda och är öppen källkod. Sortera med Kotten körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## What the child does

Four pictures on the start screen, each a round of five tasks, then Kotten cheers and asks
"en gång till?":

1. **Störst och minst** – tap the biggest or the smallest stone, apple or pine cone (2–4 of them);
   from level 2 also "two of them are the same size – tap both" (lika).
2. **I ordning** – put three in a row, smallest first: drag them into the slots, or tap them in
   order. Level 1 shows faint outlines in the slots; later the sizes are closer.
3. **Sortera** – two baskets, each with a sign: by colour (balls), by shape (blocks), then by size
   ("alla stora i den här korgen"). Drag a thing into a basket, or tap it and then the basket.
4. **Flest och minst** – two groups of 1–6, laid out like the dots on a die so they can be seen at
   a glance; tap where there are most / fewest. The numbers appear afterwards.

Every instruction is a recorded line (Kotten says it; the speech bubble shows the text for the adult;
🗣️ repeats it). A wrong try: a soft sound, the thing wiggles, a spoken hint. After two tries Kotten
shows the answer. No timer, nothing to lose. Levels 1–3 per activity go up after three right on the
first try in a row and down when Kotten had to show.

## Files

- `tasks.js` – the tasks (and `SAY`, the text of each line) · `app.js` – the engine · `style.css`
- `ljud/` – 30 recorded lines (Shipholm `speak`, voice `malin`, ElevenLabs), texts in `ljud/lines.json`
- `bilder/` – the pictures: the apple drawn with Shipholm `draw`; stone, pine cone, balls, blocks and
  basket drawn by hand as SVG in the same style
- `kotten/` – Skolappar's official Kotten pictures (skolappar.org/kotten/<mood>.svg)

## Play data

Through Skolappar's snippet (`window.skolappar?.event`): `round_start`, `round_done` (percent right on
the first try), `hint` (every wrong try), `sound_off`, and `level` as one number per activity and
level: störst/minst 1–3, i ordning 4–6, sortera 7–9, flest/minst 10–12.

Nothing is saved except levels, best stars and the sound setting, in `localStorage` on the device.
The voice is credited as "Röst: Malin (ElevenLabs)" in "För vuxna" and under it.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
