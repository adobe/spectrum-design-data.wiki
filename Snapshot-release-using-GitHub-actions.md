These are some instructions on how to publish a snapshot release from a branch using Changeset and our [Release Snapshot GitHub action](https://github.com/adobe/spectrum-tokens/blob/main/.github/workflows/release-snapshot.yml).

# 1. Add a Changeset

A Changeset file is needed in the branch to determine which package(s) will be released.

You can use the command line locally on your machine to create the Changeset file:

```bash
$ pnpm changeset
```
This will step you through a wizard to determine the type of change and which package(s) to release.

You can also add the markdown file manually if you prefer. See the [instructions in the Changeset documentation](https://github.com/changesets/changesets/blob/main/docs/adding-a-changeset.md).

# 2. Trigger snapshot release action

You can manually trigger the snapshot release action on the [Snapshot Release GitHub Action page](https://github.com/adobe/spectrum-tokens/actions/workflows/release-snapshot.yml).

Click the "Run workflow" button/dropdown.

<img width="1297" alt="image" src="https://github.com/user-attachments/assets/5bf2d269-1783-47cd-9459-1b082cdc70d5">

In the dropdown form, select the branch you want to use in your snapshot release and add a tag that will be used in the npm release.

<img width="358" alt="image" src="https://github.com/user-attachments/assets/89490a35-6aed-4bf4-93ee-95ddecdf542c">

Click the run workflow button.

# 3. Double-check the release

If the GitHub action ran successfully, your snapshot should be released to npm. Double-check by going to the "Versions" tab on the page for your npm package on npmjs.org (i.e., npmjs.com/package/<your package name with scope>).

You should see your newly released snapshot with a version name that looks like `0.0.0-<npm tag>-<datetime stamp>` e.g., `[0.0.0-schema-20240821152525](https://www.npmjs.com/package/@adobe/spectrum-component-api-schemas/v/0.0.0-schema-20240821152525)`.

<img width="1796" alt="image" src="https://github.com/user-attachments/assets/a60d7f2e-da75-462f-b409-936f2c5ae694">

