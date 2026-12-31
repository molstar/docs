# A structure in a web page

For a picture of a structure inside your own page: an article, a lesson, a lab's site, a result next to a table. For the
whole viewer with its panels, see [Embedding Struct\*](/docs/v6/viewers/embedding-struct/).

**First [which version to write](/docs/v6/start/installation/#which-version-to-write)**: the address below answers once
Mol\* 6 is on npm.

## The page

Whole, to copy as it is. No CSS file, no build:

```html
<!DOCTYPE html>
<html lang="en">
  <body>
    <div id="app" style="height: 400px"></div>
    <script type="module">
      import { mount, structure, show, color, label } from 'https://cdn.jsdelivr.net/npm/molstar@6.0.0-dev.1/build/view/molstar-view.js';

      const view = mount('app', structure('1cbs',
        show('cartoon', 'polymer'),
        show('sticks', 'ligand'),
        color('gold', 'ligand'),
        label('Retinoic acid', 'ligand'),
      ));

      // what is shown, or what went wrong and what to write instead
      const { ok, issues } = await view.ready;
      if (!ok) console.warn(issues);
    </script>
  </body>
</html>
```

What, then where: `'polymer'`, `'ligand'`, `'chain A and resi 45-60'` ([PyMOL's words](/docs/v6/selections/pymol/)), or
a place in numbers, `{ chain: 'A', residue: 45 }`.

In a page with no modules (a notebook, a file opened from a disk), one script:

```html
<div id="app" style="height: 400px"></div>
<script src="https://cdn.jsdelivr.net/npm/molstar@6.0.0-dev.1/build/view/molstar-view.global.js"></script>
<script>
  molstar.mount('app', molstar.structure('1cbs'));
</script>
```

With no sequence viewer, particles or WebGPU in the page, `molstar-view.light.global.js` is the same, a third smaller.

With npm it is the same module: `import { mount, structure, show } from 'molstar'`.

## Is it right?

- `const { ok, issues } = await view.ready` says what was not shown, and what to write instead.
- `await view.describe()` says in words what is in the picture, for who cannot see it;
  `await view.describe({ can: true })` what there is besides: commands, words of a place, formats, and
  `{ can: 'representation' }` one of them with its arguments. A page you did not write answers the same by
  `document.querySelector('[data-molstar]').molstar.describe()`.
- A wrong name is found before a browser opens, by the types beside the module:
  [check a page](https://github.com/molstar/molstar/tree/master/distributions/molstar#check-a-page).

## Your own data

- **An entry**: `structure('1cbs')` is of the PDB, `structure('AF-P04637-F1')` of the AlphaFold DB, colored by its
  confidence.
- **A file**: `structure({ url: './model.cif' })`, from your page's own server; `structure({ data, format: 'pdb' })`,
  its text in the page.
- **A scene saved from the viewer** (`.molsx`, `.molsj`): `mount('app', { session: './scene.molsx' })`. Its snapshots
  are steps: `(await view.plugin).commands.run('snapshot.next')`.
- **What leaves the page**: an entry's id goes to the public server that has it. A file you give stays in the page.

## A page that changes

The page says the whole picture again, and only what differs changes: `view.update(…)`. A lesson, a list of parts a
step:

`lesson.ts`:

```ts
import {
  angle,
  background,
  distance,
  focus,
  label,
  MolScriptBuilder as MS,
  type Part,
  show,
  structure,
} from '@molstar/parts-extension';

/** The atoms that hold the zinc in chain B, in the paper's numbers. */
const holds = [
  { chain: 'B', residue: 176, atom: 'SG' },
  { chain: 'B', residue: 179, atom: 'ND1' },
  { chain: 'B', residue: 238, atom: 'SG' },
  { chain: 'B', residue: 242, atom: 'SG' },
];
const zinc = { chain: 'B', name: 'ZN' };
const residues = holds.map(({ chain, residue }) => ({ chain, residue }));
/** The camera alone, for the lesson draws what is there itself; from this side none of the four hides another. */
const look = focus([zinc, ...residues], { radius: 0, from: [0, 0.95, -0.3] });

const protein = (opacity: number, size_factor: number) => [
  show('cartoon', 'nucleic', { color: '#c9b79c', opacity }),
  show('cartoon', 'protein', { color: '#8fa9bd', opacity }),
  show('spacefill', { name: 'ZN' }, { color: '#7b5ea7', size_factor }),
];
const site = [
  protein(0.35, 0.25),
  show('sticks', residues, { carbons: '#8fa9bd' }),
  label({ each: 'residue' }, residues, { size: 0.7 }),
];

// The letters one p53 reads: the nucleotides whose base is within 4 Å of it. A base is a ring, the backbone has none
// that is aromatic; no text has a word for rings, so this place is in MolQL.
const { generator, filter, modifier } = MS.struct;
const dna = generator.atomGroups({
  'entity-test': MS.core.rel.eq([MS.ammp('entitySubtype'), 'polydeoxyribonucleotide']),
});
const p53 = generator.atomGroups({ 'chain-test': MS.core.rel.eq([MS.ammp('auth_asym_id'), 'B']) });
const bases = generator.queryInSelection({ 0: dna, query: generator.rings({ 'only-aromatic': true }) });
const read = modifier.wholeResidues([filter.within({ 0: bases, target: p53, 'max-radius': 4 })]);

/** What of the protein reads them, the other way round: its residues with an atom as near to one of those bases. */
const reads = modifier.wholeResidues([filter.within({ 0: p53, target: bases, 'max-radius': 4 })]);

/** The lesson's pictures, a step each. */
const Steps = {
  dna: [protein(1, 1), focus('all', { from: [0, 0, 1] })],
  letters: [
    protein(0.35, 0.25),
    show('sticks', read, { carbons: '#b3541e' }),
    show('sticks', reads, { carbons: '#8fa9bd' }),
    label({ each: 'residue' }, reads, { size: 1 }),
    // (from here the two residues lie free between the bases)
    focus([read, reads], { radius: 0, from: [-1, 1, 0.4] }),
  ],
  zinc: [site, holds.map((atom) => distance(zinc, atom, { color: '#7b5ea7' })), look],
  shape: [site, angle(holds[0], zinc, holds[3], { color: '#b3541e' }), look],
};
export type Step = keyof typeof Steps;

export const lesson = (step: Step): Part[] => [structure('1tup', Steps[step]), background('#faf8f4')];
```

`start.ts`:

```ts
import { mount } from '@molstar/parts-extension';
import { lesson, type Step } from './lesson.js';

/** The picture beside the lesson's text: each step says the whole picture, and only what differs is drawn. */
export function start() {
  const view = mount('picture', lesson('dna'), { name: 'The protein p53 on DNA' });
  const steps = [...document.querySelectorAll<HTMLButtonElement>('#steps button')];
  const go = (step: Step) => {
    for (const button of steps) button.setAttribute('aria-pressed', String(button.value === step));
    return view.update(lesson(step));
  };
  for (const button of steps) button.addEventListener('click', () => void go(button.value as Step));
  return { view, go };
}
```

## The camera

`focus('ligand')` among the parts says where the picture looks. A command moves it later, from a button of yours:

```js
const plugin = await view.plugin;
// with more room around it
await plugin.commands.run('camera.frame', { target: 'ligand', padding: 0.5 });
// the whole scene, closer
await plugin.commands.run('camera.frame', { padding: -0.2 });
// the way back
await plugin.commands.run('camera.reset');
```

`padding` is a part of the size of what is framed: above 0 adds room, below 0 goes closer. A page where a click zooms in
needs a way back that says so.

## Send it, or put it on the web

`npx @molstar/app-cli pack my-app -o my-app.zip` packs the page with Mol\* and its data, so that it opens by a double
click with no network: [how, and where to put it](/docs/v6/start/on-the-web/).

## What goes wrong

- **Nothing is seen**: the element has no height. Give it one in CSS; the console names the element.
- **A file is not read**: its server allows no other site (CORS). Put the file beside your page.
- **Two pictures after a framework ran an effect twice**: end with `view.dispose()` what the effect began.
- **On a server** there is no picture: call `mount` in the browser alone. A picture made in Node is
  [headless rendering](/docs/v6/library/headless/).
- **Files of two releases**: write one exact version in every address, not `@latest`.

## What else there is

[What to use for what](https://github.com/molstar/molstar/tree/master/distributions/molstar#what-to-use-for-what): from
measuring, superposing and density to sequences and video, and what Mol\* does not do. Every part, word and command is
in `molstar-view.md`, beside the module. In work you publish, [cite Mol\*](https://doi.org/10.1093/nar/gkab314).
