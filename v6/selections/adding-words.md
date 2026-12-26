# Adding words

When PyMOL's, VMD's or ChimeraX's language has no word for what you mean, or [Struct\*](/docs/v6/viewers/struct/) does
not have one of theirs, add it. An added word works wherever a selection or a command is written: in a target from code,
the command menu and the Console.

`words.ts`:

```ts
import type { AddedWord } from '@molstar/struct-plugin';

/** Kyte and Doolittle's hydropathy of the amino acids: above 0 they avoid water. */
const Hydropathy: Readonly<Record<string, number>> = {
  ...{ ILE: 4.5, VAL: 4.2, LEU: 3.8, PHE: 2.8, CYS: 2.5, MET: 1.9, ALA: 1.8, GLY: -0.4, THR: -0.7, SER: -0.8 },
  ...{ TRP: -0.9, TYR: -1.3, PRO: -1.6, HIS: -3.2, GLU: -3.5, GLN: -3.5, ASP: -3.5, ASN: -3.5, LYS: -3.9, ARG: -4.5 },
};

/** The page's own words, for every selection and command its readers type. */
export const Words: AddedWord[] = [
  // a selection by a name
  {
    name: 'pocket',
    about: 'Residues within 5 Å of the retinoic acid',
    select: 'byres (polymer within 5 of organic)',
  },
  // a value for some residues, a row each
  {
    name: 'role',
    about: 'What a residue does: anchor (holds the acid group) or lid (the helices over the pocket)',
    values: [
      ...[111, 132, 134].map((residue) => ({ chain: 'A', residue, value: 'anchor' })),
      ...Array.from({ length: 22 }, (_, i) => ({ chain: 'A', residue: 15 + i, value: 'lid' })),
    ],
  },
  // a value for every residue, by a function
  {
    name: 'hydropathy',
    about: 'Kyte-Doolittle hydropathy, -4.5 to 4.5',
    value: (residue) => Hydropathy[residue.label_comp_id],
  },
  // a command
  {
    name: 'pocketview',
    about: 'Sticks around a selection, and a closer look',
    args: { around: 'selection', radius: 5 },
    run: 'show sticks, byres (polymer within $radius of $around); zoom $around',
  },
  // a command as a function: `plugin` runs others, in the same undo step
  {
    name: 'paint',
    about: 'Colors a selection and says how much it was',
    args: { what: 'selection', color: 'color' },
    async run({ what, color }, plugin) {
      await plugin.commands.run('representation.color', { target: what, color });
      return `Painted ${plugin.targets.resolve(what).count.residues} residues`;
    },
  },
];
```

A page gives them to its plugin:

`embed.ts`:

```ts
import { CommandLanguage } from '@molstar/command-language-extension/struct-plugin';
import { DefaultStructPluginSpec } from '@molstar/struct-plugin/default';
import { createStructCanvas } from '@molstar/struct-viewer/canvas';
import { Words } from './words.js';

/** A canvas in the element with the id `target`, whose plugin reads the page's own words. */
export async function embed(target: string, file: string) {
  // the command language is only for commands: selections need no extension
  const spec = { ...DefaultStructPluginSpec(), extensions: [CommandLanguage] };
  const canvas = await createStructCanvas(target, { spec, loads: [{ kind: 'url', url: file }] });
  const { plugin } = canvas;
  await plugin.targets.addWords('notebook', Words);

  return {
    ...canvas,
    /** Colors what a reader's text selects; says how much it was, or why the text does not read. */
    async color(selection: string, color: string) {
      const r = await plugin.commands.run('representation.color', { target: selection, color });
      return r.ok ? `${plugin.targets.resolve(selection).count.residues} residues` : r.message;
    },
    /** Runs PyMOL's commands, the page's own among them. */
    command: (source: string) => plugin.commands.run('script.run', { dialect: 'pymol', source }),
  };
}
```

A package gives them in its extension, and they are there from the start:

`extension.ts`:

```ts
import type { StructExtension } from '@molstar/struct-plugin';
import { Words } from './words.js';

/** The same words as an extension, for a viewer or a plugin made with it. */
export const Notebook: StructExtension = { id: 'notebook', title: 'Lab notebook', words: Words };
```

## You need this, write that

| You need                                 | Write                                                                       | Then                                    |
| ---------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------- |
| a name for a selection                   | `select`: PyMOL's text, or another's with `language: 'vmd'` or `'chimerax'` | `pocket and name CA`                    |
| scores or labels you have as a table     | `values`: a row for each residue                                            | `conservation > 0.8`, `role anchor+lid` |
| a value you compute from the residue     | `value`: a function                                                         | `hydropathy > 2`                        |
| yes or no for each residue               | `values` or `value` with `true` and `false`                                 | `exposed`, `not exposed`                |
| a command made of other commands         | `run`: PyMOL's commands, `$name` for each argument                          | `pocketview organic, 6`                 |
| a command that computes something        | `run`: a function                                                           | the same                                |
| other rows for a word, as a slider moves | `addWords` again, with the same owner and name                              | texts read from then on use them        |
| to take them away                        | what `addWords` returned: call it                                           |                                         |

Every word has a `name` (letters, digits and `_`) and `about`, one line that completion and `help` show.

## Values

A row names its residue as `{ chain: 'A', residue: 45 }`, in the author's numbers (`'52A'` with an insertion code,
`atom` for one atom), or with MolViewSpec's names (`label_asym_id`, `label_seq_id`); one way in every row. The value is
in `value`, or in the field you name with `field_name`.

- Numbers compare with `=`, `!=`, `<`, `<=`, `>`, `>=`. Text is equal or not, in any case; several values are written
  `role anchor+lid` in PyMOL's text, `role anchor lid` in VMD's. ChimeraX's text puts `::` before a value:
  `::conservation>0.8`.
- A residue without a value (`null`, an empty text, not a number) is in no comparison, `!=` neither.
- `residue: 52` is 52A and 52B too. Give a code its own row (`'52A'`) and that row counts for it.
- The row that names more counts: an atom's before its residue's, one with a chain before one without. Of two that name
  the same, the last counts.
- A row is for every structure loaded. Name one with `entry_id: '1CBS'` to keep it to that one.
- A function is asked once for each residue of what is loaded, in each structure for itself. It gets MolViewSpec's
  names, and `entry_id`. It only answers and changes nothing: a selection in a link of a story someone sends calls it
  too. It answers at once: when the values come from a server, fetch them first and give `values`.

## Commands

`args` says what a command takes: `'selection'`, `'number'`, `'text'` or `'color'` must be given; a number, `true`,
`false` or `{ text: '…' }` is a default. In the text, `$around` stands for what was given; a text argument goes inside
quotes (`label $around, "$note"`).

A function gets the arguments, a selection as a target, and what it may use, as `paint` above does.

The commands it runs through that `plugin` are one undo step with the line that called it, and may do what that line may
(none if it changed nothing): a command that arrives with a link does not get to read more because your word runs it.

Use that `plugin`, not the page's own. Other commands wait until your function ends, so a command of the page's own
plugin, awaited in it, would wait for itself. One run before the function's first `await` is refused with that reason.
Later it cannot be told from a click on the page: it waits, the progress line says for which word (the log too, after
ten seconds), and it runs once your function ends or is stopped. Stop, or the `signal` you gave the run, ends the call
whatever the function does; pass `plugin.signal` to `fetch` so that its work ends too.

Commands need the [command language](/docs/v6/viewers/struct/); selections and values do not.

## What is refused

Wait for `addWords` before a text uses a word. It adds all the words or none. It throws an error that names the word and
the reason:

- a name that a language has (`'resi' is PyMOL's`), that Mol\* has (`ligand`), or that another part added. A word that
  PyMOL, VMD or ChimeraX has and Struct\* does not read is free. To keep a name out of one language, list the others in
  `languages`;
- a `select` that does not read, or that is made of itself;
- a row without a residue or a value, or with a field nothing reads (the error lists those that are read);
- a function that gives a Promise, or no value for any residue loaded.

A command's text is not read until it runs: a mistake in `run` shows then, with the word's name.

In a text, the language's own word comes first, then an added one, then your named selections and loaded structures.

A word nothing has is an error that names the nearest one and shows the call that adds it.

## What stays when a word goes

What you drew with a word is kept as plain MolQL: a component, a color or a saved session needs no word to be shown
again. It does not change when you give the word other rows (the log says how many components keep the older ones): draw
it again for that. Selecting, focusing or coloring such a component acts on the atoms it shows. A selection you saved by
name is its text: it follows the word, and is an error once the word is gone. To edit its text, the word has to be
there.
