# Embedding Struct*

The code on this page is the source of small projects in the repository's
[`examples/`](https://github.com/molstar/molstar/tree/master/examples), which are built and tested. Each runs in the
[UI Storybook](https://molstar.org/ui-storybook/), under **Struct\* › Embedding**.

```sh
npm install @molstar/struct-viewer@dev
```

| You want                                           | Section                                                         |
| -------------------------------------------------- | --------------------------------------------------------------- |
| a picture said in a few words, in your own page    | [A picture in parts](#a-picture-in-parts)                       |
| a scene you describe, updated with your page       | [A scene in the page](#a-scene-in-the-page)                     |
| a structure in the page, no UI                     | [The canvas alone](#the-canvas-alone)                           |
| the whole viewer                                   | [The viewer in a page](#the-viewer-in-a-page)                   |
| to say what the sidebar shows                      | [The sidebar](#the-sidebar)                                     |
| the viewer, less of it                             | [Fewer tabs, one of your own](#fewer-tabs-one-of-your-own)      |
| a viewer with only what you use                    | [Viewer size](/docs/v6/viewers/viewer-size/)                    |
| a menu row, a panel's block, the empty mark yours  | [Parts of your own](#parts-of-your-own)                         |
| one panel of the viewer in your page               | [A panel of the viewer](#a-panel-of-the-viewer)                 |
| what is in the picture, for your readers to change | [What is in the picture](#what-is-in-the-picture)               |
| your readers to pick residues                      | [Picking residues](#picking-residues)                           |
| just a slider, just a color                        | [One control](#one-control)                                     |
| your own panel beside the canvas                   | [Your own panel](#your-own-panel)                               |
| the viewer in your colors                          | [Your own look](#your-own-look)                                 |
| words of your own in its selections and commands   | [Adding words](/docs/v6/selections/adding-words/)               |
| the viewer without a script                        | [the custom element](/docs/v6/viewers/struct/#embedding-struct) |

**The element needs a height.** The canvas and the viewer fill the element they are given. One with no height draws
nothing, and the console names it.

**Files.** `file` in the examples is an address: a relative one is read from your page's own server (`'./model.cif'`),
another server's in full (`'https://…'`). The format comes from the file's name; `format` says another. An entry of the
PDB is `{ kind: 'entry', source: 'pdb', ids: ['1cbs'] }`; an extended id (`pdb_00001cbs`) works too. One of the
AlphaFold DB is `{ kind: 'entry', source: 'afdb', ids: ['AF-P04637-F1'] }`.

## A picture in parts

```sh
npm install @molstar/parts-extension@dev
```

```js
import { color, focus, mount, show, structure } from '@molstar/parts-extension';

const view = mount('picture', structure('1cbs', show('cartoon', 'polymer'), show('sticks', 'ligand'), focus('ligand')));
```

What, then where. Parts are plain values: a list of parts is a part, so your own "simple" is a constant or a function. A
lesson, a list a step:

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

- **A structure** is a PDB entry (`'1cbs'`, `'pdb_00001cbs'`), one of the AlphaFold DB (`'AF-P04637-F1'`, colored by its
  confidence) or a file (`'./my.cif'`, `'https://…/x.pdb.gz'`). A file whose name does not say what it is needs it said:
  `structure({ url, format: 'pdb' })`. An entry shows its biological assembly. With no `show` inside, a structure has
  Mol\*'s own look.
- **Where** is PyMOL's text (`'chain A and resi 45-60'`), a word (`'ligand'`, `'polymer'`, `'water'`), a place
  (`{ chain: 'A', residue: 45 }`), a list of those, or `{ around: 'ligand', radius: 4 }`. Several residues are
  `{ chain: 'A', residues: [111, 132] }`, a range `{ chain: 'A', residues: { from: 45, to: 60 } }`. What a click gives
  as `at` is one too. Another program's text has its language before it (`'vmd: resname REA'`), and what no text says is
  [MolQL in code](/docs/v6/selections/query-language/#in-parts), as the lesson's `read`.
- **Copies**: where the assembly has several of a chain, `show` and `color` are of each, a label, a focus and a
  measurement of the first; `copy` in a place names another, and `s.copies` in a function has the names (`ASM-1`).
- **Two structures** each lie at their file's coordinates, so two entries mostly lie over each other. Put one on the
  other, inside the one that moves: `structure('1cbr', superpose('1cbs'))`. It pairs the two chains that align best;
  `superpose('1cbs', { by: 'tm-align' })` goes by the fold, `superpose('1cbs', { by: 'ligands' })` by a ligand of each.
  Pairs over 2 Å apart are left out of the fit, `superpose('1cbs', { fit: 'all' })` takes every one. A function gets how
  well they fit: `superpose('1cbs', (r) => label(r.text, 'polymer'))`.
- **Side by side**: `translate([50, 0, 0])` after it, in Å; `rotate('y', 90)` turns a structure about its own middle.
  `transform({ matrix })` takes a matrix of yours. What a reader drags stays theirs.
- **What was loaded** is a function's argument: `structure(entry, (s) => s.ligands.map((l) => label(l.name, l)))`.
  Outside of the picture it is rows, for a table or a plot of yours: `await view.residues('chain A')`,
  `await view.atoms('ligand')`. A row's `at` is a place:
  `(await view.residues('ligand')).map((r) => color('red', r.at))`, as what a click gives.
- **The tooltip** says what is under the pointer. More in it at a place: `tooltip('Holds the acid', 'resi 111+132')`;
  your own words: `tooltip((e) => (e.at?.residue === 111 ? 'Holds the acid' : e.label))`; none: `tooltip(false)`. Its
  look is `[data-molstar-tooltip]` in your page's CSS.
- **An update** says the whole picture again. What is the same keeps what it drew, what is no longer said goes.
- **What a person did stays theirs.** A part they removed or a background they set is left as they have it, until your
  page says something else there. To start afresh: `await view.update(null)`, then your parts again. Their undo and redo
  are of what they did, never of what your page said.
- **A distance, an angle and a torsion** (`dihedral`) are between single atoms. They belong to the picture: they are
  saved with it, go with their part, and are not in the viewer's Measure list.
- **`spin()`** turns the picture until your reader touches it; for who asked for less motion it stands still.
- **What went wrong** is a value, as below: `const { ok, issues } = await view.ready`. A place that is not there says
  what is. Something that is no part throws, with the line to write.
- **Files** are read as in a MolViewSpec scene, below: for an address of your own that is refused,
  `mount('picture', parts, { readAs: 'host' })`.
- **A part of your own** is a function that returns parts. For what only a command of Mol\* does there is `definePart`:
  see the
  [package's README](https://github.com/molstar/molstar/tree/master/packages/extensions/parts#a-part-of-your-own).
- **MolViewSpec**: `const { data, lost } = await toMVS(view)` writes the picture out, and the same `mount` takes such a
  document in place of parts.

## A picture in PyMOL's, VMD's or ChimeraX's commands

```sh
npm install @molstar/command-language-extension@dev
```

```js
import { mount, pymol } from '@molstar/command-language-extension/mount';

const view = mount('picture', pymol('fetch 1cbs; as cartoon; color red, resn REA'));
```

`vmd('mol new 1cbs')` and `chimerax('open 1cbs; color ligand red')` are the same. The text is the whole picture, a
command a line or separated by `;`. A practical whose students write on it:

`practical.ts`:

```ts
/** What the students begin with: the commands of the course's PyMOL years, as they were. */
export const Begin = `load 1cbs.bcif
as cartoon, polymer
color lightblue, polymer
show sticks, resn REA
color orange, resn REA
hide everything, solvent
zoom resn REA, 8`;

/** The exercises' commands, each written under what is there. */
export const Exercises: Readonly<Record<string, string>> = {
  pocket: `select pocket, byres (polymer within 4 of resn REA)
show sticks, pocket
color marine, pocket
deselect`,
  acid: `show sticks, resi 111+132+134
color red, resi 111+132+134`,
};

/** What the page itself asks of the picture. */
export const Count = 'count_atoms (byres (polymer within 4 of resn REA)) and name CA';
```

`start.ts`:

```ts
import { mount, pymol, run, type ViewResult } from '@molstar/command-language-extension/mount';
import { Begin, Count, Exercises } from './practical.js';

/** The picture follows what is written; what does not read is said by its line, and the picture stays. */
export async function start(file = '../../../data/examples/1cbs_full.bcif') {
  const element = <T extends HTMLElement>(id: string) => document.getElementById(id) as T;
  const text = element<HTMLTextAreaElement>('commands');
  const said = element('said');
  // the course's own copy, by the name the commands have for it
  const files = [{ name: '1cbs.bcif', data: new Uint8Array(await (await fetch(file)).arrayBuffer()) }];
  const picture = () => pymol(text.value, { files });

  const tell = ({ issues, overtaken }: ViewResult) => {
    if (!overtaken) said.textContent = issues.map((i) => [i.message, i.hint].filter(Boolean).join('\n')).join('\n');
  };
  text.value = Begin;
  const view = mount('picture', picture(), { name: 'Retinoic acid in its carrier protein' });
  void view.ready.then(tell);
  const show = async () => tell(await view.update(picture()));

  let typing: ReturnType<typeof setTimeout> | undefined;
  text.addEventListener('input', () => {
    clearTimeout(typing);
    typing = setTimeout(show, 400);
  });
  for (const button of document.querySelectorAll<HTMLButtonElement>('button[value]'))
    button.addEventListener('click', () => {
      text.value = `${text.value.trimEnd()}\n${Exercises[button.value]}`;
      text.scrollTop = text.scrollHeight;
      void show();
    });

  const count = async () => {
    const { outputs, issues } = await run(view, pymol(Count));
    const answer = outputs.find((o) => o.kind === 'value')?.text ?? issues[0]?.message;
    element('answer').textContent = answer ?? '';
  };
  element('count').addEventListener('click', count);
  return { view, show, count };
}
```

- **An update** gives the whole text again: `view.update(pymol(text))`. Lines added at its end run alone, on what the
  reader made of the picture. A line changed after the last load runs again what follows that load, with nothing read
  again; one before it, everything. What the reader changed is then gone, and a hint in `issues` says so; to keep it,
  add lines, or use parts. The camera stays where the reader turned it, until what the text's own loads and camera
  commands come to is another view.
- **A line that does not read** is an issue with its number (`message`: `line 3: …`) and what to write (`hint`: "Did you
  mean color?"), and the picture stays as it was: nothing runs before the whole text reads.
- **Files**: `pymol('load model.pdb', { files: [{ name: 'model.pdb', data }] })`, or a `File` from an input. A file not
  given is read from your page's folder; one on the reader's disk only they can give. A public `https:` address is read
  anywhere, your own site's too. On `http:` (`localhost` as you develop) that is your page's folder alone: for the rest,
  `mount('picture', pymol(text), { readAs: 'host' })` says that your page wrote the text.
- **Once, on what is shown**: `const { ok, outputs, files, issues } = await run(view, pymol('count_atoms organic'))`.
  `outputs` has what each line answered, `files` the images its `png` and `save` made. In a mounted text those make
  none, and say so. The picture's next `update` does not know of it. The camera moves only where the text says so.
- **A selection with a name** is only named: `select pocket, resn REA around 5` draws nothing over your colors. PyMOL's
  `select` with no name and ChimeraX's `select` are drawn, until `deselect` or `select clear`.
- **Words of your own** are given with the text: `pymol(text, { words: [{ name: 'pocket', about, select }] })`: see
  [Adding words](/docs/v6/selections/adding-words/).
- **Not every command is there**: what Mol\* cannot do is refused by its line; what would only adorn is a hint in
  `issues`.

## A scene in the page

`mount` shows a scene said whole, in [MolViewSpec](https://molstar.org/mol-view-spec/). Say it again as your page
changes: what is the same is neither read nor drawn again.

`scene.ts`:

```ts
import { createMVSBuilder } from '@molstar/struct-viewer/mount';

/** The residues of the page's table, in the paper's numbers. */
const Contacts = [132, 134, 111];

/** The carrier's pocket with its retinoic acid, the residue `picked` in the table in its color. */
export function carrier(picked?: number) {
  const scene = createMVSBuilder();
  const s = scene.download({ url: 'https://models.rcsb.org/1cbs.bcif' }).parse({ format: 'bcif' }).modelStructure();
  s.component({ selector: 'polymer' }).representation({ type: 'cartoon' }).color({ color: '#b9c4cf' });
  s.component({ selector: 'ligand' }).representation({ type: 'ball_and_stick' }).color({ color: '#d9822b' });
  for (const residue of Contacts) {
    const contact = s.component({ selector: { auth_asym_id: 'A', auth_seq_id: residue } });
    const color = residue === picked ? '#7a2e1d' : '#a89b86';
    contact.representation({ type: 'ball_and_stick' }).color({ color });
  }
  const pocket = [{ label_comp_id: 'REA' }, ...Contacts.map((auth_seq_id) => ({ auth_asym_id: 'A', auth_seq_id }))];
  s.component({ selector: pocket }).focus();
  return scene;
}
```

`start.ts`:

```ts
import { mount } from '@molstar/struct-viewer/mount';
import { carrier } from './scene.js';

/** The picture beside the table of contacts: a row lights its residue, a residue clicked picks its row. */
export function start() {
  const view = mount('picture', carrier(), { name: 'The carrier protein CRABP-II holding retinoic acid' });
  const rows = [...document.querySelectorAll<HTMLButtonElement>('#contacts button')];
  const pick = (residue?: number) => {
    for (const row of rows) row.setAttribute('aria-pressed', String(Number(row.value) === residue));
    return view.update(carrier(residue));
  };
  for (const row of rows) row.addEventListener('click', () => void pick(Number(row.value)));
  view.on('click', ({ at }) => {
    // a click on nothing takes the light away
    if (!at || rows.some((row) => Number(row.value) === at.residue)) void pick(at?.residue);
  });
  return { view, pick };
}
```

- **Files.** An address in a scene is read as a file's: one in your page's own folder (`'./my.cif'`) or a public
  `https:` one. For any other your page can read (`'/data/my.cif'`, `http:`) say that the page wrote the scene:
  `mount('picture', scene, { readAs: 'host' })`. It holds for every scene of the view; one somebody else gave you:
  `view.update(theirs, { readAs: 'file' })`.
- **What went wrong** is a value: `const { ok, issues } = await view.ready`. The console has one line, at the first
  problem; `{ guide: true }` prints each while you build the page. `ready` comes once the first picture is drawn.
  `await view.describe()` says what is shown, `await view.describe({ can: true })` what there is.
- **A click** gives `at`, the numbers a paper has, and `component`, the selector of a MolViewSpec `component` as it is:
  `s.component({ selector: e.component })`. On nothing `at` is undefined: `if (!at)` is the way to clear.
  `view.on('hover', ({ at }) => …)` is the same, its last without `at` as the pointer leaves. While your page listens,
  Mol\* itself does nothing on a click.
- **The tooltip** beside the pointer is Mol\*'s.
  `{ tooltip: (e) => (e.at?.residue === 111 ? 'Holds the acid' : e.label) }` is your page's, `{ tooltip: false }` none.
- **What was loaded** as rows, for a table or a plot of yours: `await view.residues({ chain: 'A' })`,
  `await view.atoms({ name: 'REA' })`.
- **Scrolling** over the picture scrolls your page until the reader clicks in it; a pinch, and the wheel with ⌘ or Ctrl,
  zoom it always. `{ scroll: 'picture' }` gives the picture all of it, for a page that is nothing else.
- **The background** is your page's, and changes with its dark theme; `{ background: '#fff' }` sets another.
- `await view.plugin` is the whole of Mol\*, for what a scene does not say.
- **To frame a place later**: `(await view.plugin).commands.run('camera.frame', { target: 'ligand', padding: 0.5 })`.
  `padding` is a part of the size of what is framed: above 0 more room, below 0 (to -0.9) closer. With no `target` it is
  the whole scene. `config.camera.framePadding` is what a frame without one has, 0 to start with.

## The canvas alone

`embed.ts`:

```ts
import { createStructCanvas } from '@molstar/struct-viewer/canvas';

/** A canvas in the element with the id `target`, in its page's color, or in `background`. */
export const embed = (target: string, file: string, background?: string) =>
  createStructCanvas(target, { loads: [{ kind: 'url', url: file }], background });
```

It takes the color your page has behind the element; `background` gives another, or `'transparent'`. What it returns has
the `plugin` that draws it (see [Your own panel](#your-own-panel)), `loaded`, a promise of the loads' results, and
`dispose()`.

## The viewer in a page

`embed.ts`:

```ts
import { createStructViewerHost } from '@molstar/struct-viewer/host';

/** The whole viewer in the element with the id `target`, its panel closed at start. */
export const embed = (target: string, file: string) =>
  createStructViewerHost(target, {
    options: { embedded: true },
    loads: [{ kind: 'url', url: file }],
  });
```

`embedded` starts it with its panels hidden; the star in the corner opens them. Leave it out for the full layout. The
viewer never takes the focus from your page as it starts, and hears no key until it is clicked.

## The sidebar

What stands beside the picture should be about what your page is doing. When the page loads something, the viewer opens
on **Scene**; with nothing to load, on **Home**. `view` names another tab, one of yours too:

```ts
const viewer = await createStructViewerHost('viewer', {
  options: { view: 'selection', panelWidth: 320 },
  loads: [{ kind: 'url', url: './model.cif' }],
});

await viewer.show('selection', { section: 'color' }); // now show this
await viewer.setPanel({ panel: 'collapsed' }); // or 'full', 'hidden'
viewer.shown.subscribe((tab) => console.log(tab)); // the tab on screen, undefined while closed
```

| You want                                  | Use                                                                                              |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------ |
| the tab open at start                     | `options.view`                                                                                   |
| to open a tab, or a section in it, later  | `show(view, { section })`                                                                        |
| the panel open, only its tabs, or nothing | `options.panel`; later `setPanel({ panel })`: `'full'`, `'collapsed'`, `'hidden'`                |
| its width                                 | `options.panelWidth`; later `setPanel({ width: 320 })`, 180 to 1200; a closed panel stays closed |
| to know which tab is open                 | `shown`                                                                                          |
| which tabs there are                      | `viewerSpec.overrides`: `{ 'core.tab.home': null }`                                              |
| their order                               | `viewerSpec.tabs`, or `before` and `after` on a tab you add                                      |
| a tab only while something holds          | `when` of a tab: `true`, `false`, a state, or a function of `{ plugin }` that gives one          |

A tab is named by its id or the last word of it: `home`, `scene`, `selection`, `snapshots`, `export`, `history`,
`settings`, `help`. `animation` opens what plays, in Scene's lower half.
`<struct-viewer view="selection" panel-width="320">` says the same, and follows both attributes as they change.

Where your page chose the structure, Home has little to say: leave it out.

## Fewer tabs, one of your own

`embed.ts`:

```ts
import { createStructViewerHost } from '@molstar/struct-viewer/host';

/** The viewer without the tabs this page has no use for, open on one of its own: a note for each residue clicked. */
export function embed(target: string, file: string) {
  const kept = new Map<string, string>();
  return createStructViewerHost(target, {
    options: { view: 'club.tab.notes', panelWidth: 300 },
    viewerSpec: {
      overrides: {
        'core.tab.home': null,
        'core.scene-toolbar.state-tree': null,
        'core.tab.snapshots': null,
        'core.scene-toolbar.animation': null,
      },
      add: [
        {
          place: 'rail-tab',
          id: 'club.tab.notes',
          label: 'Notes',
          icon: 'pencil',
          before: 'core.tab.scene',
          view: {
            mount(element, { plugin }) {
              const about = document.createElement('p');
              const note = Object.assign(document.createElement('textarea'), { placeholder: 'What did you see?' });
              element.append(about, note);
              // a click puts a residue in focus: the tab is about that one until the next
              const focus = plugin.models.focus.current.subscribe((f) => {
                about.textContent = f?.label ?? 'Click a residue to write about it.';
                note.hidden = !f;
                note.value = (f && kept.get(f.label)) ?? '';
                note.oninput = () => f && kept.set(f.label, note.value);
              });
              return () => focus.unsubscribe();
            },
          },
        },
      ],
    },
    loads: [{ kind: 'url', url: file }],
  });
}
```

`viewerSpec` holds only what differs from the default viewer. The ids in `overrides` are typed, so an editor completes
them: `null` leaves a part out, an object changes its fields (`{ label: 'Files' }`). A part in `add` has an id of your
own, and `after` or `before` says where it goes. `mount` gets the panel's element and returns what takes its content
away; `plugin` of its second argument is the plugin. This one follows `focus.current`, what was clicked last;
`selection` and `hover` are followed the same way.

## Parts of your own

The same `overrides` reach what is smaller than a tab: `null` leaves it out, an object changes it.

`embed.ts`:

```ts
import { createStructViewerHost } from '@molstar/struct-viewer/host';

/** The viewer with three of its pieces the page's own: a menu's row, the inspector's controls, the empty canvas's mark. */
export async function embed(target: string, file: string, notes: HTMLInputElement) {
  return createStructViewerHost(target, {
    viewerSpec: {
      overrides: {
        // "Copy address" of an atom's menu: another label, another press
        'core.atom.copy': {
          label: 'Add to my notes',
          icon: 'pencil',
          run: ({ plugin, target }) => {
            notes.value += `${plugin.targets.nameOf(target!)} `;
          },
        },
        // what the inspector of a representation holds: one slider, for the whole form
        'core.inspector.form': {
          kinds: ['representation'],
          view: {
            mount(element, { model }) {
              const slider = Object.assign(document.createElement('input'), { type: 'range', max: '100' });
              slider.onchange = () => void model.edit('type.params.alpha', slider.valueAsNumber / 100);
              const values = model.values.subscribe((v) => {
                const type = v?.type as { params: { alpha: number } } | undefined;
                slider.valueAsNumber = (type?.params.alpha ?? 1) * 100;
              });
              const label = document.createElement('label');
              label.append('Opacity ', slider);
              element.append(label);
              return () => values.unsubscribe();
            },
          },
        },
        // the mark of the empty canvas: a button that opens the page's own file
        'core.frame.empty-mark': {
          view: {
            mount(element, { viewer }) {
              const open = Object.assign(document.createElement('button'), { textContent: 'Open the club’s crystal' });
              open.onclick = () => void viewer.load({ kind: 'url', url: file });
              element.append(open);
              return () => open.remove();
            },
          },
        },
        // left out: the structure cannot be removed, and the page opens the file
        'core.node.remove': null,
        'core.tab.home': null,
      },
    },
  });
}
```

| Ids                                                                                                               | What they are                                             | What you can set                                                                         |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `core.node.*`, `core.focus.*`, `core.density.*`, `core.sequence.*`, `core.scene.*`, `core.place.*`                | the actions of Scene's rows and of the inspector          | `label`, `icon`, `when`, `run`, `common` (its order as a button; `false`: only in menus) |
| `core.atom.*`, `core.canvas.*`, `core.selection.*`                                                                | the actions of the canvas's menus and the selection's bar | the same                                                                                 |
| `core.frame.empty-mark`, `hover-label`, `status`, `selection-bar`, `playback`, `legends`, `hosts-prompt`, `scale` | the pieces over the canvas                                | `view`; its second argument has `model`, what the piece shows                            |
| `core.selection-section.*`, `core.export-section.*`                                                               | the sections of Selection and Export                      | `order`                                                                                  |
| `core.inspector.form`                                                                                             | the controls of what is picked in Scene                   | `view`, and the `kinds` of row it is for                                                 |

An action changed once is changed everywhere it is offered. `run` gets what the action is about: `target` (the atoms),
`node` (the row), the `plugin`, and `run`, which runs a command as the person's, so it can be undone. A view left out
takes every button that led to it. `core.frame.hosts-prompt` can only be replaced: a file that asks waits for its
answer. What the page itself does from a piece of its own goes through `viewer` of the second argument: `viewer.load`
above opens a file, `viewer.run` runs a command.

A callback of yours that throws takes nothing down with it: the viewer goes on without that button or view, and says so
in its History and Log; the error is in the browser's console.

A name or a value there is none of is refused, with the nearest one:
`overrides: { 'core.toolbar.camera': { lable: 'Fit' } }` fails with "did you mean 'label'?". So is a field that does
nothing where you wrote it. A field that is `undefined` counts as left out. A command, a view or a behavior that is not
there is a warning in the Log.

To add a row to a menu, give `add` a part of the place `atom-menu`, `canvas-menu`, `sequence-menu`, `summary-menu` or
`node-menu`.

## A panel of the viewer

Your page has its own layout and wants one thing of the viewer in it: here its Export panel, beside the canvas alone.

`embed.ts`:

```ts
import { createStructCanvas } from '@molstar/struct-viewer/canvas';
import { createStructUi } from '@molstar/struct-viewer/ui';

/** The structure in the page's figure, and the viewer's Export panel in the page's sidebar: no viewer around them. */
export async function embed(file: string, caption: () => string) {
  const { plugin, loaded } = await createStructCanvas('figure', {
    loads: [{ kind: 'url', url: file }],
    background: 'var(--paper)',
  });
  const ui = createStructUi(plugin, {
    // what the journal asks for: 180 mm at 300 dpi, 2,126 px wide
    export: {
      image: { size: { width: 180, height: 120, unit: 'mm', dpi: 300 }, autoCrop: false, name: 'figure-2' },
    },
    // a figure is a picture: the panel's other sections are left out
    overrides: {
      'core.export-section.session': null,
      'core.export-section.geometry': null,
      'core.export-section.models': null,
    },
    // and one of the page's own is added, before them
    add: [
      {
        place: 'export-section',
        id: 'figures.caption',
        label: 'Caption',
        order: -1,
        open: true,
        view: {
          mount(element, { viewer }) {
            const copy = document.createElement('button');
            copy.className = 'copy';
            copy.textContent = 'Copy the caption';
            copy.onclick = async () => {
              await navigator.clipboard.writeText(caption());
              viewer.status.post('Copied the caption');
            };
            element.append(copy);
            return () => copy.remove();
          },
        },
      },
    ],
  });
  const panel = ui.mount('core.tab.export', 'export');
  // the figure is of the protein and what it carries
  void loaded.then(() => plugin.commands.run('representation.hide', { target: 'water' }));
  // the plugin's end takes the canvas and the panel with it
  return { plugin, ui, panel, dispose: () => plugin.dispose() };
}
```

The panel has no background, border or title: those are your page's. It is as wide as the element and as tall as what is
in it, or scrolls where the element has a `height`. A `max-height` does the same where the panel is alone in the
element; with something else of yours in it, make the element a column: `display: flex; flex-direction: column`.

It is light or dark by the color your page paints behind it, and turns with it. A gradient or an image is no color:
there, say `theme`. The rest of your look is a few properties on the panel:

`look.css`:

```css
/* The panel has no background, border or title: those are the page's. It is light or dark by the page behind it. */
#export [data-struct-viewer] {
  --msui-fg: var(--ink);
  --msui-accent: var(--accent);
  --msui-font-sans: var(--font);
  /* its text on the page's text line */
  --msui-inset: 20px;
}
#export .copy {
  margin-inline: var(--msui-inner);
}
```

| You want                             | Use                                                                                                              |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| a section open                       | `panel.show({ section: 'camera' })`: `image`, `camera`, `session`, `models`, or your own id; it answers `{ ok }` |
| its answers in a place of your own   | `ui.mount('core.frame.status', 'line')`; without it they are at the foot of the panel                            |
| its answers in your own code         | `ui.status`, a state: `{ text, kind, origin, command, code }`                                                    |
| a run of yours told in the panel     | `plugin.commands.run(id, args, { origin: 'person' })`; without it only you get the answer                        |
| the image at one size                | `export: { image: { size: { width: 180, height: 120, unit: 'mm', dpi: 300 }, autoCrop: false } }`                |
| your page's undo, not the panel's    | `createStructUi(plugin, { keys: false })`: Ctrl+Z inside the panel is your page's                                |
| one theme, whatever is behind        | `theme: 'dark'`, later `ui.setTheme('light')`; `ui.setTheme(undefined)` reads the page again                     |
| a panel's link to another view       | `open: (view, { section }) => …`; without it such links are not drawn                                            |
| a file's question in your own dialog | `ui.question`, a state: `{ summary, hosts, allow(), cancel() }`                                                  |
| the panel gone                       | `panel.dispose()`; the plugin's end takes it too                                                                 |

A plugin has one `ui`, which all its panels share. Where several components of an app know only the plugin (React),
`structUiOf(plugin) ?? createStructUi(plugin)` gives it to each; each disposes the panel it mounted, not the `ui`.

A file you open may ask before it reads from an unknown server. The question is at the foot of the panel; with no panel
on the screen, and nobody following `ui.question`, the answer is no, and the error names the server and the option that
allows it.

## What is in the picture

The viewer's Scene in your page: a row for each thing shown, and the look of the one picked. This page is a notebook's
entry: the rows are in the margin, what is picked opens beneath the figure, and the figure is saved with the text.

`embed.ts`:

```ts
import { MinimalStructPluginSpec } from '@molstar/struct-plugin';
import { Focus, Hover, LookMenu, Selection } from '@molstar/struct-plugin/default';
import { createStructCanvas } from '@molstar/struct-viewer/canvas';
import { createStructUi } from '@molstar/struct-viewer/ui';

/** The figure, what is in it beside the text, and what is picked beneath it; as it was saved, or a file for the first time. */
export async function embed(file: string, saved?: Uint8Array) {
  const { plugin, loaded } = await createStructCanvas('figure', {
    spec: { features: [...MinimalStructPluginSpec().features!, LookMenu, Selection, Focus, Hover] },
    loads: saved ? [] : [{ kind: 'url', url: file }],
    background: 'var(--paper)',
  });
  const ui = createStructUi(plugin);
  ui.mount('core.tab.scene', 'contents');
  ui.mount('core.scene.inspector', 'details'); // Scene's lower half, here instead of under its rows

  const { commands } = plugin;
  await loaded;
  if (saved) await commands.run('session.open', { data: saved });
  else await commands.run('camera.frame', { target: 'REA' });
  return {
    plugin,
    /** The figure as a file: what is shown and how, and where it is seen from. */
    async save() {
      const r = await commands.run('session.save');
      if (!r.ok) throw new Error(r.message);
      return r.value!.bytes;
    },
    // the plugin's end takes the canvas and both panels with it
    dispose: () => plugin.dispose(),
  };
}
```

Mount `core.tab.scene` alone and both are in one element, one over the other. The two may be mounted and taken away in
any order; what is picked stays. With no height of its own the element gives the rows and the inspector 420 px together,
the rows alone as much as they need, up to that.

| You want                                 | Use                                                                                           |
| ---------------------------------------- | --------------------------------------------------------------------------------------------- |
| Preset and Styles                        | `LookMenu` in `spec`                                                                          |
| Animation, the State tree                | `Trajectory`, `StateTree` in `spec`; `panel.show({ section: 'animation' })` or `'state-tree'` |
| a button gone                            | `overrides: { 'core.scene-toolbar.undo': null }`; `.animation` and `.state-tree` the same     |
| a section of your own for what is picked | `add: [{ place: 'inspector-section', id, label, view }]`                                      |
| a row's menu with one of yours           | `add: [{ place: 'node-menu', … }]`                                                            |
| to load a file later                     | `await plugin.commands.run('data.load-url', { url: './b.cif' })`: a row beside what is there  |
| to load an entry later                   | `await plugin.commands.run('data.load-entry', { ids: ['1cbs'] })`; also `source: 'afdb'`      |
| "Open a file" where nothing is loaded    | `open: (view) => …`, told `core.tab.home`                                                     |
| to save what the reader made             | `plugin.commands.run('session.save')`, its `bytes`; `session.open` with `{ data }`            |

A load answers with `{ ok, value, message }`: `value.structures` are the rows it made, `message` says why it failed. The
address may be one of your page's server or a full one; `format: 'mmcif'` says what a file's name does not.

Loads read their files at the same time and land in the order you asked for them. An edit that names no structure waits
for the loads your page asked for before it, one that names a structure (`structure: '1cbs'`, `/1cbs//A`) for that one
alone; it is refused when a load it waits for fails. `plugin.models.loads.state` lists what is on its way; its
`cancel(id)` stops one.

## Picking residues

Your readers choose residues, and your page does something with them: here a table of variants to order. The field, the
mode of a click, the bar and the panel are the viewer's, each in an element of your page; the table is yours and follows
`plugin.models.selection`.

`embed.ts`:

```ts
import { StructureElement, StructureProperties } from '@molstar/model/model/structure';
import { MinimalStructPluginSpec, type StructPlugin } from '@molstar/struct-plugin';
import { Focus, Hover, QueryLanguages, Selection } from '@molstar/struct-plugin/default';
import { createStructCanvas } from '@molstar/struct-viewer/canvas';
import { createStructUi } from '@molstar/struct-viewer/ui';

/** A residue picked, in every chain it was picked in. */
export interface Picked {
  readonly name: string;
  readonly number: number;
  readonly chains: readonly string[];
}

/** The structure, and what the viewer has for picking around it: a field over it, a bar under it, the panel beside it. */
export async function embed(file: string, picked: (residues: readonly Picked[]) => void) {
  const { plugin, loaded } = await createStructCanvas('picture', {
    // the canvas alone draws; what picks is named
    spec: { features: [...MinimalStructPluginSpec().features!, Selection, Focus, Hover, QueryLanguages] },
    loads: [{ kind: 'url', url: file }],
    background: 'var(--paper)',
  });
  const ui = createStructUi(plugin);
  ui.mount('core.selection.mode', 'mode');
  ui.mount('core.selection.field', 'field');
  ui.mount('core.frame.selection-bar', 'bar');
  ui.mount('core.tab.selection', 'selection');

  // the page's own table follows what is selected, however it was
  plugin.models.selection.summary.subscribe(() => picked(residuesOf(plugin)));

  const { commands } = plugin;
  await loaded;
  await commands.run('selection.set-mode', { mode: 'select' });
  // the copy of p53 that reads the groove, and the DNA
  await commands.run('camera.frame', { target: 'B, E, F' });
  return {
    plugin,
    select: (target: string) => commands.run('selection.set', { target }),
    async drop({ number, chains }: Picked) {
      for (const chain of chains) await commands.run('selection.remove', { target: `${chain}:${number}` });
    },
    // the plugin's end takes the canvas and all four with it
    dispose: () => plugin.dispose(),
  };
}

const { chain, residue, atom } = StructureProperties;

/** The residues of what is selected, by number: Mol*'s own reading of a structure. */
function residuesOf({ models: { selection } }: StructPlugin): Picked[] {
  const all = new Map<number, { name: string; number: number; chains: Set<string> }>();
  for (const structure of selection.summary.value.structures)
    StructureElement.Loci.forEachLocation(selection.lociOf(structure)!, (at) => {
      const number = residue.auth_seq_id(at);
      const r = all.get(number) ?? { name: atom.auth_comp_id(at), number, chains: new Set() };
      r.chains.add(chain.auth_asym_id(at));
      all.set(number, r);
    });
  return [...all.values()].map((r) => ({ ...r, chains: [...r.chains] })).sort((a, b) => a.number - b.number);
}
```

A selection is typed as `B:248`, `B:100-110, B:120`, `ZN` (a residue's name), `water` or `chain B and resi 248` (PyMOL's
words, with `QueryLanguages`). Mount the panel alone and the field and the mode are at its top. Undo in the panel takes
back what your reader did, never what your page loaded before. A button of your own that a reader presses runs with
`{ origin: 'person' }`, and is undone too.

| You want                      | Use                                                                               |
| ----------------------------- | --------------------------------------------------------------------------------- |
| to select from your own code  | `plugin.commands.run('selection.set', { target: 'B:248' })`                       |
| to know when it changes       | `plugin.models.selection.summary.subscribe(…)`                                    |
| the field and the panel       | `Selection` in `spec`; the example has the imports                                |
| PyMOL's, VMD's, Jmol's words  | `QueryLanguages` in `spec`; addresses and names need nothing                      |
| to measure, to clip           | `Tools` with `Measurement`, `Tools` with `Clipping`: a section each               |
| to move, to superpose         | `Shape`, `Tools` and `Move`; `Superposition`                                      |
| a section gone                | `createStructUi(plugin, { overrides: { 'core.selection-section.color': null } })` |
| your own section in the panel | `add: [{ place: 'selection-section', id, label, view }]`                          |

## One control

`plugin.value(name, word)` is one value of the scene, and `ui.control` draws the viewer's control for it. This page has
a density with one slider, a color of the viewer's, and a color input of its own.

`embed.ts`:

```ts
import { MinimalStructPluginSpec } from '@molstar/struct-plugin';
import { Hover, Volume } from '@molstar/struct-plugin/default';
import { createStructCanvas } from '@molstar/struct-viewer/canvas';
import { createStructUi } from '@molstar/struct-viewer/ui';

/** The ligand's part of the experiment's map (2Fo-Fc), as PDBe's density server cuts it. */
export const LigandMap = 'https://www.ebi.ac.uk/pdbe/densities/x-ray/1cbs/box/18.5,20,13.8/25.4,31.8,28.1?detail=6';

/** The structure, its density, and one slider for it: no viewer, no panel. */
export async function embed(structure: string, map = LigandMap) {
  const { plugin } = await createStructCanvas('picture', {
    spec: { features: [...MinimalStructPluginSpec().features!, Hover, Volume] },
    background: 'var(--paper)',
  });
  // by the names a person would say: followed from now on, there or not yet
  const level = plugin.value('density', 'isovalue');
  const ligand = plugin.value('ligand', 'color');

  // the viewer's controls, in the page's elements
  const ui = createStructUi(plugin);
  ui.control(level, 'level', { label: 'Contour' });
  ui.control(plugin.value('density', 'color'), 'map-color', { compact: true, label: 'Color of the map' });

  // the page's own element on the same kind of value
  const own = document.getElementById('ligand-color') as HTMLInputElement;
  own.oninput = () => ligand.onChange(own.value);
  own.onchange = () => void ligand.commit();
  ligand.value.subscribe((color) => (own.value = color ?? own.value));

  const { commands, api } = plugin;
  await api.data.loadUrl({ url: structure, preset: 'empty' });
  // the ligand as sticks, the protein a hint of itself
  await commands.run('representation.set', { target: 'polymer', type: 'cartoon', params: { alpha: 0.2 } });
  await commands.run('representation.set', { target: 'ligand', type: 'ball-and-stick' });
  const density = await api.data.loadVolume({
    url: map,
    format: 'dscif',
    entry: 0,
    isoLevel: { value: 1.5, unit: 'sigma' },
  });
  const drawn = density.ok && density.value?.made.find((m) => m.kind === 'volume-representation');
  const mesh = { visuals: ['wireframe'], sizeFactor: 1, colorTheme: { name: 'uniform', params: { value: 0x3b7dd8 } } };
  if (drawn) await commands.run('volume.set-representation', { ref: drawn.ref, params: mesh });
  await ligand.set('orange');
  // what the page did is not the reader's to undo
  plugin.models.history.clear();
  await commands.run('camera.frame', { target: 'ligand', durationMs: 0 });
  return { plugin, level, failed: density.ok ? undefined : density.message, dispose: () => plugin.dispose() };
}
```

The name is what a person would say: `density` or `map` for the only one there is, `ligand`, `1CBS/Ligand`, `#2/ligand`
(the second structure's), or the `ref` your MolViewSpec document gave it. The value may be asked for before anything is
loaded: it is followed, and `value.message` says why it is not there yet, or which names there are.

| You want                         | Use                                                                                            |
| -------------------------------- | ---------------------------------------------------------------------------------------------- |
| an isovalue, in σ                | `plugin.value('density', 'isovalue')`; `{ unit: 'absolute' }` for the map's own unit           |
| a color                          | `plugin.value('ligand', 'color')`; it takes `'orange'` and `'#ff8800'`                         |
| to fade it, to hide it           | the words `opacity` and `visible`                                                              |
| what it is colored by, how drawn | `colorBy` (`'chain-id'`), `style` (`'cartoon'`)                                                |
| to set it from your code         | `await level.set(2)`; its answer has `ok`, and `message` when not. It is your reader's to undo |
| to show it                       | `level.value.subscribe((v) => …)`                                                              |
| the control without its label    | `ui.control(level, element, { compact: true, label: 'Contour' })`                              |
| several controls                 | one `const ui = createStructUi(plugin)`, then `ui.control(…)` for each                         |

`isovalue`, and the names `density` and `map`, come with the feature `Volume`, as loading a map does: a canvas of your
own names it in its `spec`, as this one. The viewer has it.

An input of your own works on the same value. Its ends come with the map, so they are followed too:

```js
const level = plugin.value('density', 'isovalue');
const input = document.querySelector('input[type=range]');

const show = () => {
  Object.assign(input, level.limits.value); // min, max, step
  if (level.value.value !== undefined) input.value = level.value.value;
  input.disabled = level.status.value === 'absent';
};
level.limits.subscribe(show);
level.value.subscribe(show);

input.onpointerdown = () => level.gesture.begin();
input.oninput = () => level.onChange(+input.value);
input.onpointerup = () => level.commit();
input.onchange = () => level.commit(); // from the keyboard
```

`gesture.begin` at the press and `commit` at `pointerup` make a drag one undo step, however long your reader rests in
the middle; without the first, three seconds of rest end it. The panel's own row of the same thing moves with it. What
your reader set stays when your page sends its document again, until the document says that value differently.

## Your own panel

A UI of your own runs the plugin's commands and follows its models. The panel here has a checkbox for each component of
the structure.

`plain.ts`:

```ts
import { createStructCanvas } from '@molstar/struct-viewer/canvas';

/** The canvas in `view`; in `panel` a checkbox for each component of the structure, and a button. */
export async function embed(view: HTMLElement, panel: HTMLElement, file: string) {
  const canvas = await createStructCanvas(view, { loads: [{ kind: 'url', url: file }] });
  const { commands, models } = canvas.plugin;

  const reset = Object.assign(document.createElement('button'), { textContent: 'Reset the camera' });
  reset.onclick = () => commands.run('camera.reset');
  panel.append(reset);

  await canvas.loaded;
  for (const structure of models.scene.roots.value) {
    const boxes = new Map<string, HTMLInputElement>();
    // now, and at every change: a component added, or hidden by something else
    models.scene.children(structure.id).subscribe((components) => {
      for (const { id, label, visible } of components) {
        let box = boxes.get(id);
        if (!box) {
          box = Object.assign(document.createElement('input'), { type: 'checkbox' });
          box.onchange = () => commands.run('scene.set-visibility', { node: id, visible: boxes.get(id)!.checked });
          boxes.set(id, box);
          const row = document.createElement('label');
          row.append(box, label);
          panel.append(row);
        }
        box.checked = visible;
      }
      for (const [id, box] of boxes) {
        if (components.some((c) => c.id === id)) continue;
        box.parentElement!.remove();
        boxes.delete(id);
      }
    });
  }
  return canvas;
}
```

`subscribe` calls back at once with the value now, then at every change. The same in React, with `useReactive` of
`@molstar/ui/react`; `npm install @molstar/struct-plugin@dev @molstar/ui@dev react react-dom` for it:

`panel.tsx`:

```tsx
import { useEffect, useRef, useState } from 'react';
import type { StructPlugin } from '@molstar/struct-plugin';
import { createStructCanvas } from '@molstar/struct-viewer/canvas';
import { useReactive } from '@molstar/ui/react';

/** The canvas, and the panel beside it once there is a plugin to drive. */
export function StructureWithPanel({ file }: { file: string }) {
  const view = useRef<HTMLDivElement>(null);
  const [plugin, setPlugin] = useState<StructPlugin>();
  useEffect(() => {
    let gone = false;
    const canvas = createStructCanvas(view.current!, { loads: [{ kind: 'url', url: file }] });
    void canvas.then((c) => gone || setPlugin(c.plugin));
    return () => {
      gone = true;
      setPlugin(undefined);
      void canvas.then((c) => c.dispose());
    };
  }, [file]);
  return (
    <>
      <div className="view" ref={view} />
      <aside>{plugin && <Panel plugin={plugin} />}</aside>
    </>
  );
}

function Panel({ plugin }: { plugin: StructPlugin }) {
  const structures = useReactive(plugin.models.scene.roots);
  return (
    <>
      <button onClick={() => plugin.commands.run('camera.reset')}>Reset the camera</button>
      {structures.map((s) => (
        <Components key={s.id} plugin={plugin} structure={s.id} />
      ))}
    </>
  );
}

function Components({ plugin, structure }: { plugin: StructPlugin; structure: string }) {
  const components = useReactive(plugin.models.scene.children(structure));
  return components.map(({ id, label, visible }) => (
    <label key={id}>
      <input
        type="checkbox"
        checked={visible}
        onChange={() => plugin.commands.run('scene.set-visibility', { node: id, visible: !visible })}
      />
      {label}
    </label>
  ));
}
```

## Your own look

The viewer's colors are CSS custom properties. Set them on the viewer's root, which carries the theme, not on the
element around it. What is behind the structure is not CSS: `background` takes a color, or one for light and one for
dark; `'var(--page)'` is a color of your page's own. It is followed as your page changes an attribute or a class, moves
the viewer, or the system turns light or dark. After you add or edit a style sheet, call `setTheme`: it reads the color
again.

`look.css`:

```css
/* The viewer's root carries its theme, so its colors are set there; every other shade is mixed from them. */
#viewer [data-struct-viewer] {
  --msui-font-sans: Georgia, serif;
  --msui-radius-lg: 0;
  --msui-radius-md: 0;
  --msui-radius-sm: 0;
}
#viewer [data-msui-theme="light"] {
  --msui-bg: #fbf7ef;
  --msui-fg: #33291c;
  --msui-accent: #7a2e1d;
}
#viewer [data-msui-theme="dark"] {
  --msui-bg: #16202b;
  --msui-fg: #d6dee6;
  --msui-accent: #8fc7ff;
}
```

`embed.ts`:

```ts
import { createStructViewerHost } from '@molstar/struct-viewer/host';

/**
 * The viewer in the page's colors: its own in look.css, here what is behind the structure in the light and the dark.
 * Beside it the page's words on what is clicked, not the viewer's Home: the page chose the structure.
 */
export const embed = (target: string, file: string, theme: 'light' | 'dark') =>
  createStructViewerHost(target, {
    options: { theme, background: { light: '#fbf7ef', dark: '#16202b' }, view: 'club.tab.reading' },
    viewerSpec: {
      overrides: { 'core.tab.home': null },
      add: [
        {
          place: 'rail-tab',
          id: 'club.tab.reading',
          label: 'Reading',
          icon: 'book-open',
          before: 'core.tab.scene',
          view: {
            mount(element, { plugin }) {
              const text = document.createElement('p');
              element.append(text);
              const focus = plugin.models.focus.current.subscribe((f) => {
                text.textContent = f
                  ? `You are looking at ${f.label}. What is around it?`
                  : 'This protein carries retinoic acid through the cell. Click the ligand in its pocket.';
              });
              return () => focus.unsubscribe();
            },
          },
        },
      ],
    },
    loads: [{ kind: 'url', url: file }],
  });
```

You can set:

| Property                                                   | What follows                                                                                                                      |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `--msui-bg`, `--msui-fg`, `--msui-accent`                  | every surface, text, line and mark; the sequence too                                                                              |
| `--msui-font-sans`                                         | all text                                                                                                                          |
| `--msui-font-mono`                                         | code, addresses, and the numbers and letters of the sequence                                                                      |
| `--msui-inset`                                             | how far text starts from a panel's edge (12 px); a section of your own pads its content by `var(--msui-inner)` to start there too |
| `--msui-radius-lg`, `--msui-radius-md`, `--msui-radius-sm` | the corners of panels and bars, of buttons and rows, of small marks; `0` is square                                                |

The numbers under the sequence are in a monospace font so they line up: set `--msui-font-mono` to one that goes with
yours. Switches and round counters keep their shape.

Without `theme` the viewer follows the system's light or dark. `setTheme` turns it with your page. It is not kept: a
theme that the person picks in the viewer afterwards wins.

Your page's own rules win over the viewer's: a bare `button { … }` or `input { … }` in your CSS restyles its buttons and
fields too. Give such a rule a scope of its own, or put it in a cascade layer (`@layer site { button { … } }`).

## More

Options, loads and URL parameters are in the UI Storybook, under **Struct\* › Viewer › Docs › Embedding**.
