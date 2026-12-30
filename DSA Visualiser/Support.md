![Deploy Traceboard · Publish the C++ visualiser on GitHub Pages](assets/support/cover.png)

<p align="center">
  <a href="https://satyamraj1905.github.io/DSA_Visualiser/"><strong>Open Traceboard</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/SatyamRaj1905/DSA_Visualiser">Repository</a> &nbsp; · &nbsp;
  <a href="https://github.com/SatyamRaj1905/DSA_Visualiser/actions">Deployment runs</a> &nbsp; · &nbsp;
  <a href="#troubleshooting">Troubleshooting</a>
</p>

Traceboard runs entirely in the browser. GitHub Pages serves one file, `index.html`, which includes the C++ simulator, styles and example programs. You can publish it from GitHub’s website without a terminal, build command or package installation.

| What do you want to do? | Start here |
| --- | --- |
| Update the existing `SatyamRaj1905/DSA_Visualiser` site | [Upload the new version](#upload-the-new-version) |
| Publish a copy under your own username | [Create a repository](#create-a-repository) |
| Check whether the new version is live | [Verify the deployment](#verify-the-deployment) |
| Learn what to paste into the visualiser | [Run your own test case](#run-your-own-test-case) |

## Upload the new version

### 1. Prepare the files

Extract `Traceboard-GitHub-Pages.zip`. Open the extracted folder. Upload the three items inside it together so this guide’s images stay visible.

```text
DSA_Visualiser/
├── index.html         ← The application
├── Support.md         ← This guide
└── assets/
    └── support/       ← Screenshots and diagrams
```

If you only want to update the application, `index.html` is sufficient.

> [!IMPORTANT]
> Use the exact lowercase filename `index.html`. If your download is named `index(3).html`, rename it before uploading. An extra file with a numbered name leaves the previous homepage in place.

On a Mac, select the file in Finder and press **Return** to rename it. If the extension is hidden, check **Get Info → Name & Extension** to avoid `index.html.html`.

### 2. Choose the upload option

1. Sign in to GitHub and open [DSA_Visualiser](https://github.com/SatyamRaj1905/DSA_Visualiser). For a personal copy, open your own repository.
2. In **Code**, select `main` above the file list. Stay at the top level, alongside `README.md`.
3. Click **Add file → Upload files**.

![GitHub Code tab with Add file expanded and Upload files outlined in orange](assets/support/upload-files-button.png)

4. Drag `index.html`, `Support.md` and the `assets` folder together onto the upload area. For a single file, you can also click **choose your files**.
5. Check that the upload lists `index.html` at the top level. Keep the existing `README.md`. You can replace the old homepage in the same commit without deleting it first.

> [!TIP]
> If you see a directory name before `index.html`, remove that upload and drag in the directory’s **contents**. Uploading the ZIP itself will not install the app.

### 3. Commit the update

![Example commit fields. Enter Update Traceboard with 220 DSA test cases, leave the description blank, select main and click Commit changes.](assets/support/commit-guide.png)

| GitHub field | Enter or select |
| --- | --- |
| **Commit message** | `Update Traceboard with 220 DSA test cases` |
| **Extended description** | Leave blank |
| **Destination** | **Commit directly to the main branch** if permitted |
| **Final button** | **Commit changes** |

If the repository requires a pull request, choose **Create a new branch**, enter `update-traceboard`, then click **Propose changes**. Open the pull request against `main` and merge it after the required checks and approvals.

**Already publishing from `main` and `/ (root)`?** The commit triggers a new deployment. Go straight to [Verify the deployment](#verify-the-deployment). For a new repository, continue below.

## Configure GitHub Pages

1. Open the repository’s **Settings** tab. On a narrow screen, look for it in the additional tabs menu.

![Repository navigation bar with Settings outlined at the far right](assets/support/repo-actions-settings.png)

2. In the sidebar under **Code, planning, and automation**, click **Pages**. Project maintainers can also [open this repository’s Pages settings](https://github.com/SatyamRaj1905/DSA_Visualiser/settings/pages).
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Under **Branch**, choose `main` in the first dropdown and **/ (root)** in the second. Click **Save** if the settings changed.

![Select Deploy from a branch, main, / (root) and Save under Settings → Pages.](assets/support/pages-guide.png)

Leave **Custom domain** blank to use the default `github.io` address. If the site already uses a working custom domain or a custom Actions workflow, keep that configuration unless you intend to change it.

## Verify the deployment

1. Open [Actions](https://github.com/SatyamRaj1905/DSA_Visualiser/actions) in the repository you updated. Find the latest Pages run for your commit. A green check means the run succeeded.
2. Go to **Settings → Pages → Visit site**. Publishing can take up to 10 minutes.
3. For the original repository, open **[https://satyamraj1905.github.io/DSA_Visualiser/](https://satyamraj1905.github.io/DSA_Visualiser/)**. For a personal copy, use the link shown on your own Pages screen.

### Check the isolated node fix

Choose **Graph BFS · Unreachable pairs** from the program menu, then **Isolated node 3** from the test menu. Click **Next node** seven times from the example’s starting position.

![Traceboard at step 138. Node 3 is highlighted in blue and isolated from the other two groups.](assets/support/isolated-node.png)

- [ ] All seven vertices are visible. A dashed ring surrounds isolated node `3`.
- [ ] The current node turns blue when `curr = 3`.
- [ ] Clicking **End** displays `14` and **Matches expected**.

<details>
<summary><strong>See the exact graph input and why the answer is 14</strong></summary>

The first line supplies seven vertices and five undirected edges. For the standalone BFS program, paste all six lines into the input box.

```text
7 5
0 2
0 5
2 4
1 6
5 4
```

The components are `{0, 2, 4, 5}`, `{1, 6}` and `{3}`. The first group contributes `4 × 3 = 12` unreachable pairs. The second contributes `2 × 1 = 2` more.

</details>

## Run your own test case

Click **Paste code & input**. To try a fresh example, select **Clear all** after saving any custom work you want to keep. Paste this method into **C++ source**.

```cpp
class Solution {
public:
    int sum(vector<int>& nums) {
        int total = 0;
        for (int x : nums) {
            total += x;
        }
        return total;
    }
};
```

![Trace your C++ dialog with the sum method on the left, [2, 4, 6] and expected output 12 on the right, and Visualize at the bottom right.](assets/support/custom-case.png)

| Field | Case 1 | Case 2 |
| --- | --- | --- |
| **Input · stdin or JSON arguments** | `[2, 4, 6]` | `[]` |
| **Expected output (optional)** | `12` | `0` |

Enter Case 1, click **+ Add case**, then enter Case 2. Click **Visualize →** and then **End**. Use the case menu in the top bar to switch inputs and check both answers.

> [!NOTE]
> For `class Solution`, put one JSON argument on each line. For a program with `main()`, use the same standard input you would give `cin`. The simulator supports a C++ subset. Use small test cases and check unsupported code with a compiler.

**Save a copy** creates an offline HTML file containing your code and custom inputs. Keep personal test data out of the public repository.

## Create a repository

Use this section only when publishing your own copy for the first time. Sign in and open [New repository](https://github.com/new).

![Example setup for a new public DSA_Visualiser repository with Add README turned on.](assets/support/new-repository.png)

| Field | Value for this example |
| --- | --- |
| **Owner** | Your own GitHub account |
| **Repository name** | `DSA_Visualiser` |
| **Description** (optional) | `C++ visualiser for data structures and algorithms` |
| **Visibility** | **Public** for GitHub Free |
| **Add README** | **On** to create the initial branch |

Click **Create repository**. If your initial branch has a different name, use that name wherever this guide says `main`. [Upload the files](#upload-the-new-version), then [configure Pages](#configure-github-pages).

Your project URL follows the pattern `https://YOUR-USERNAME.github.io/DSA_Visualiser/`. If you chose a different repository name, use its exact spelling in the URL.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| **404** or the README appears | Confirm the publishing branch and folder. Open that folder and verify the exact filename `index.html`. Use the full project URL, including `/DSA_Visualiser/`. |
| **The previous version still opens** | Confirm that the latest Pages run used your new commit. After it succeeds, try a private window or a hard refresh with **⌘ Shift R** in Chrome on Mac or **Ctrl Shift R** on Windows. |
| **No Settings or Pages option** | Check that you have admin or maintainer access. For a copy, open your own repository. |
| **Branch shows None** | Make sure the branch contains a commit, then select the branch and **/ (root)** and save. |
| **Deployment failed** | Open **Actions**, select the failed run and expand the failed step. Correct the reported issue, then commit the fix. |
| **Images are missing from this guide** | Keep `Support.md` alongside the `assets` folder. Check that the PNG files are in `assets/support/` with the original names. |

To make this guide easy to find, add the following link to your repository’s `README.md` and commit it.

```md
[Deployment guide and troubleshooting](./Support.md)
```

---

**GitHub references** &nbsp; [Create a Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) · [Upload files](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) · [Configure a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

GitHub interface screenshots with orange highlights come from the linked GitHub Docs articles, © GitHub, Inc., under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The sample repository names in those images are illustrative. The numbered field guides are illustrations. The Traceboard screenshots were captured from the included HTML file.
