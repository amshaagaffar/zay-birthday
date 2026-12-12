# zay-birthday ♥

**live at [zaynub-birthday.vercel.app](https://zaynub-birthday.vercel.app)**

a little birthday crossword for zaynub, made to look like filet crochet: red thread on white linen, lace around the edges, and a light oak frame around the whole thing.

every answer is something she loves (her cat, old fashioneds, bollywood, new york, deep talks, ganni and more). solve a set of clues and its picture stitches itself in. finish the whole grid and you get a surprise.

## playing it

- open the page, hit **start the puzzle**
- tap a square or a clue, then type (on a phone there's an on-screen keyboard)
- arrow keys move around, enter jumps to the next clue, space flips across/down
- **check** and **reveal** are there if you're stuck, and **new puzzle** makes a fresh one
- progress saves in your browser, so you can come back later

every new puzzle also swaps the centre picture: the cat in a basket, a dancer, an old fashioned, the cat with yarn, a vintage mic, the cat in a teacup.

## running it

it's one file, no build step. just open `index.html` in a browser. that's it.

## changing stuff

everything you'd want to tweak is near the top of the script in `index.html`:

- `TITLE`: the heading on the puzzle page
- `MESSAGE` / `SIGNOFF`: the stitched message you get when you finish (right now "happy birthday" and "amsha loves you")
- `BANK`: all the answers and clues, grouped by theme. answers can be up to 10 letters (spaces are fine), and the first one in each group goes into the very first puzzle
- `FIRST`: answers the very first puzzle always includes (right now kutta and uchi)
- `THEME`: the colour. options are `cherry` (the default), `scarlet`, `rose`, `brick`, `garnet` and `taupe`

to try a colour without editing anything, add it to the address, like `index.html?theme=rose`.

## putting it online

it's a static page, so anything that serves files works. on vercel:

```sh
npx vercel
```

or push the repo to github and import it at vercel.com. it'll redeploy every time you push.

if the address ever changes, update the `og:url` and `og:image` tags near the top of `index.html` too. texts and socials need the full link to show the preview card.

---

made with love by amsha ♥
