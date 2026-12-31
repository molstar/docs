# A story in a web page

A [MolViewSpec](/docs/v6/molviewspec/) story is a scene in steps with a text to each. To read one:
`https://molstar.org/stories-viewer/v2/?story-url=` and its address, encoded.

**First [which version to write](/docs/v6/start/installation/#which-version-to-write)**: the addresses of the second
snippet answer once Mol\* 6 is on npm.

## A page you do not program

WordPress, Moodle and Canvas take scripts and unknown tags out of a page. An `iframe` stays:

```html
<iframe src="https://molstar.org/stories-viewer/v2/?embed=1&story-url=https%3A%2F%2Fexample.org%2Fstory.mvsj"
  style="width: 100%; height: 480px; border: 0" allow="fullscreen" title="How retinoic acid is held"></iframe>
```

## A page of your own

One tag, with its closing tag. It takes the page's font and is dark on a dark page:

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/@molstar/mvs-stories@6.0.0-dev.1/build/mvs-story.js"></script>

<mvs-story src="story.mvsj" style="display: block; height: 480px">
  <a href="story.mvsj">Open the story</a>
</mvs-story>
```

A page may lead it, and hear where the reader is:

```html
<mvs-story id="story" src="story.mvsj" style="display: block; height: 480px"><a href="story.mvsj">Open the story</a></mvs-story>
<button id="pocket">Show me the pocket</button>
<script type="module">
  const story = document.getElementById('story');
  document.getElementById('pocket').onclick = () => { story.step = 'pocket'; };
  story.addEventListener('story-step', (e) => console.log(e.detail.index + 1, 'of', e.detail.count));
</script>
```

Every attribute, event and error, React and Vue, what a strict page has to allow:
[its readme](https://github.com/molstar/molstar/tree/master/packages/struct/mvs/stories#readme).

`src` takes a session saved in Struct\* too (`.molsx`, `.molsj`), told by its snapshots.

## A page that opens from a disk

`npx @molstar/app-cli pack my.mvsj -o my-story.zip` makes a page around the story, with Mol\* and every file that the
story names in it: [how, and where to put it](/docs/v6/start/on-the-web/). In a page of your own opened by a double
click, `build/mvs-story.global.js` is the tag as one plain script.

## Something else

- One scene with no text: [A structure in a web page](/docs/v6/start/in-a-page/).
- The whole viewer: [Embedding Struct\*](/docs/v6/viewers/embedding-struct/).
