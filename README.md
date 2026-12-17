# FT Dulwich Player Chronicles

A player-facing RPG campaign wiki built with TiddlyWiki 5.

The wiki uses a folder-based TiddlyWiki installation running under Node.js for development. Individual tiddlers are stored as files, allowing editing in VS Code and version control with Git.

The published wiki is a standalone HTML application hosted on GitHub Pages. Players need only a web browser.

## Repository Structure

```text
sd_ftd_wiki/
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
│
├── wiki/
│   ├── tiddlywiki.info
│   └── tiddlers/
│
└── docs/
    └── index.html
```

- `wiki/`: TiddlyWiki source files.
- `wiki/tiddlers/`: Individual wiki pages and configuration tiddlers.
- `docs/`: Generated HTML for GitHub Pages.
- `package.json`: Node.js dependencies and development commands.
- `package-lock.json`: Locked dependency versions.

The `node_modules/` directory is excluded from Git.

## Requirements

- Node.js
- npm
- Git
- VS Code (recommended)

TiddlyWiki is installed as a project-local npm dependency.

The initial project uses TiddlyWiki 5.4.1.

## Initial Setup

After cloning the repository:

```bash
git clone https://github.com/jtolle/ft-dulwich-player-chronicles.git

cd ft-dulwich-player-chronicles

npm ci
```

This installs the dependencies specified in `package-lock.json`.

No global TiddlyWiki installation is required.

## Running Locally

From the repository root:

```bash
npm run serve
```

Open the local wiki at:

http://127.0.0.1:8080

The local TiddlyWiki server allows editing through the browser and saves changes to files in `wiki/tiddlers/`.

Alternatively, tiddler files can be edited directly in VS Code.

Stop the server using `Ctrl+C` in the terminal.

## Building the Published Wiki

From the repository root:

```bash
npm run build
```

This generates:

```text
docs/index.html
```

The generated file contains the TiddlyWiki application, its content, and installed plugins.

The resulting wiki runs entirely in the user's browser and does not require Node.js or a backend server.

**Important:** `docs/index.html` is generated output. Do not edit it directly. Make changes to the source wiki and rebuild.

## Publishing to GitHub Pages

The initial publishing workflow uses GitHub Pages directly from the `docs/` directory on the `main` branch.

### Initial GitHub Configuration

1. Open the GitHub repository.
2. Select **Settings**.
3. Select **Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose branch `main`.
6. Choose folder `/docs`.
7. Click **Save**.

GitHub Pages publishes the contents of the selected directory whenever changes are pushed to that branch.

### Publishing Updates

After editing the wiki:

```bash
npm run build
```

Review the changes:

```bash
git status
git diff
```

Commit and push:

```bash
git add .
git commit -m "Update campaign wiki"
git push
```

GitHub Pages will publish the updated HTML.

### Published Site

https://jtolle.github.io/ft-dulwich-player-chronicles/

## Development Workflow

The normal workflow is:

1. Pull the latest repository changes.
2. Start the local TiddlyWiki server.
3. Edit tiddlers through the browser or VS Code.
4. Test changes locally.
5. Stop the server if desired.
6. Build the standalone HTML.
7. Commit source changes and generated output.
8. Push to GitHub.

Keep the generated HTML synchronized with the source files.

## Planned Enhancements

- Install David Gifford's Stroll adaptation for backlink navigation.
- Add reusable NPC, location, faction, and session templates.
- Standardize a `summary` field for concise descriptions.
- Create automatically generated indexes and session summaries.
- Add support for mysteries, rumors, and player theories.
- Develop reusable campaign-specific extensions.

Third-party plugins should be kept separate from custom campaign code.

### Automate Publishing with GitHub Actions

Replace the manual build-and-publish workflow with GitHub Actions.

Currently, publishing requires running `npm run build`, committing
the generated `docs/index.html`, and pushing to GitHub.

The planned workflow will:

1. Trigger automatically when changes are pushed to `main`.
2. Check out the repository.
3. Install Node.js and project dependencies using `npm ci`.
4. Run `npm run build` to generate the standalone TiddlyWiki HTML.
5. Upload the generated site as a GitHub Pages artifact.
6. Deploy the artifact to GitHub Pages.

This will eliminate the need to commit generated HTML.

The repository will contain only source files, configuration,
plugins, and assets. GitHub Actions will generate and publish
the website automatically.

Implementation will involve:

- Creating `.github/workflows/deploy.yml`.
- Configuring GitHub Pages to deploy using GitHub Actions.
- Updating `.gitignore` to exclude generated output (`docs/`).
- Removing the previously committed `docs/index.html` from Git tracking.
- Updating this README to reflect the automated publishing process.

Until this migration is complete, continue using the manual
build-and-publish workflow.

Reference:
[GitHub Pages custom workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)

## npm Scripts

The repository's root `package.json` should contain these scripts:

```json
"scripts": {
  "serve": "tiddlywiki wiki --listen",
  "build": "tiddlywiki wiki --output ../docs --render \"$:/core/save/all\" index.html text/plain"
}
```

Run the local development server:

```bash
npm run serve
```

Generate the published HTML:

```bash
npm run build
```

## GitHub Pages Requirements

For GitHub Free, the repository must be public to use GitHub Pages.

If the source repository is private, either make it public or use a different publishing arrangement.

## References

- [TiddlyWiki documentation](https://tiddlywiki.com/)
- [TiddlyWiki on Node.js](https://tiddlywiki.com/static/TiddlyWiki%2520on%2520Node.js.html)
- [GitHub Pages documentation](https://docs.github.com/en/pages)


## TiddlyWiki Build Dependencies

The project uses TiddlyWiki 5.4.1, installed through npm.

The publishing build uses the TiddlyWeb offline template:

`$:/plugins/tiddlywiki/tiddlyweb/save/offline`

This template is included in the installed TiddlyWiki package
and does not need to be downloaded separately.

Local source:
`node_modules/tiddlywiki/plugins/tiddlywiki/tiddlyweb/save-offline.tid`

The package-lock.json file preserves the dependency version.

Avoid modifying the template directly in node_modules,
since npm may overwrite those changes.

Upstream reference:
https://github.com/TiddlyWiki/TiddlyWiki5/blob/master/plugins/tiddlywiki/tiddlyweb/save-offline.tid