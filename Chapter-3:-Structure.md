The site is using the [Reveal.js](https://github.com/hakimel/reveal.js) framework, leveraging the markdown plugin and additional css.

Current Structure:

```
- 6-1                Includes issue 6, episode 1.
- 6-2                Includes issue 6, episode 1.
- css
  - ...
  - site.scss        Original scss for additional css.
- js
- lib
- plugin
- test
- text-source        Markdown version of the proses and poems.
- Gruntfile
- package.json
- logo.png
- ...
```

## How css/js are linked to the individual issues now

Currently for each issue the structure looks as the following. In `6-1`, for example:

```
- css
- js
- lib
- plugin
- index.html
```

Other than `index.html`, all other directories/files are a duplication of those on the root level.


