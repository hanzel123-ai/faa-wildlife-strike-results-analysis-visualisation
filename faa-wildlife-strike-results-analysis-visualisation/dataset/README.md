# Source data

`Public.xlsx` is included in this directory and is configured for Git LFS in the repository's `.gitattributes`. The original workbook is **157,973,493 bytes** (approximately 158 MB).

Expected SHA-256 for the supplied workbook:

```text
42ad85e75c4621de7963750967d70be3873393c56842aa567b38cd7422570d60
```

From the repository root, verify the actual workbook in PowerShell:

```powershell
Get-FileHash -LiteralPath .\dataset\Public.xlsx -Algorithm SHA256
```

## Upload to GitHub

Use Git with Git LFS installed to commit and push this workbook. GitHub's browser **Upload files** flow cannot upload this file. The `.gitignore` allows this specific workbook, and `.gitattributes` sends its contents to Git LFS when Git adds it. A local copy of the workbook does not mean it has already been uploaded to GitHub.

## Download and run

After cloning the repository, run the following commands from its root:

```text
git lfs install
git lfs pull
```

Check that `dataset/Public.xlsx` has the expected size and SHA-256. A small text file beginning with `version https://git-lfs.github.com/spec/v1` is a Git LFS pointer, not a usable Excel workbook; run `git lfs pull` to retrieve the workbook contents.

For the unchanged Colab notebook, upload the actual workbook to `/content/dataset/Public.xlsx` before running the first code cell. Create the `/content/dataset` folder first. Local Jupyter execution also requires adapting the notebook's Colab imports and `/content` paths.

Source named in the notebook: [FAA National Wildlife Strike Database](https://wildlife.faa.gov/home). Use the supplied workbook when reproducing the saved analysis because a later source download may contain different records. The checkpoint notebooks inside the source archive are not part of this upload package.
