Working with sul-embed's universal viewer implementation requires installation of three codebases:

 - [sul-dlss/sul-embed](https://github.com/sul-dlss/sul-embed) embed service, which will deliver UV
 - [sul-dlss/universalviewer](https://github.com/sul-dlss/universalviewer) DLSS fork of UV. Allows us to add our custom style npm package and create a custom build of UV
 - [sul-dlss/uv-en-GB-theme](https://github.com/sul-dlss/uv-en-GB-theme) DLSS fork of UV theme. Allows us to manage style changes to our custom UV

## First things first

Make sure to have all of the repo's cloned. You may want to add the upstream as an additional remote locally for when we want to update to the latest.

The `universalviewer` repo takes advantage of gitsubmodules. Clone it recursively:

```sh
$ git clone https://github.com/sul-dlss/universalviewer.git --recursive
```

Sul-embed also uses a configuration to set the viewer. For local development change your `config/settings.local.yml` file to specify UV for images:

```yml
image_viewer: Embed::Viewer::UVImage
```

### Make sure you are on the correct branches

`universalviewer` is currently being worked off of the `master` branch. Inside `universalviewer/examples` (a git submodule) make sure to be on `gh-pages` branch.

 `uv-en-GB-theme` is working off of `master` branch.

### Install dependencies

From the root of `universalviewer` install JavaScript dependencies:

```sh
universalviewer $ npm install
```

### Build a release

```sh
universalviewer $ grunt build
```
**Note:** Ignore changes to the `examples` directory

### Update embed

```sh
sul-embed $ bundle exec rake uv:update
```
Commit all changes under `public/uv-3`
Validate changes by running `spec/features/uv_spec`.

### Handy one-liners

In the universal viewer repo, to force a theme update:
```sh
rm -rf node_modules/uv-en-gb-theme/ && npm install
```
To refresh in sul-embed using the steps above (you may need to npm install` between removing the themes directory and building if css isn't updating as expected): 
```sh
cd ../universalviewer/ && rm -rf src/themes && grunt build; cd - && bundle exec rake uv:update
```
Note: this expects a relative directory structure but can be overridden by env vars