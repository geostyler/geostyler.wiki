### General

[Read up](https://docs.npmjs.com/trusted-publishers) on how to configure this in the repo and on npmjs.com. You'll basically need to enable this on npmjs and configure the name of your release workflow.

The following things need to be considered:

* if the repo uses the semantic release action, you'll need to switch back to use `npx semantic-release` directly
* ensure to use semantic-release >= 25
* if the repo uses bun, you'll need to switch back to npm
* make sure to remove the `NPM_TOKEN` if set

Example release job for your workflow:

```
      - id: semantic-release-step
        name: Release with Semantic Release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: npx semantic-release
```

For reference you can check out the mapbox parser, where this has already been set up.
