# Publish a prototype with GitHub Pages

You've vibe coded something and you have it as an HTML file. This guide puts it online with GitHub Pages, so you can open it from a link, send it to someone else or use it for user testing. The example is a dashboard prototype for a café owner, built with Claude.

## Watch the video

<!-- {% assign close = "--" | append: ">" %}{{ close }}
<iframe src="video/player.html" title="Video walkthrough: publish a prototype with GitHub Pages" style="width:100%; aspect-ratio:16/9; border:0;" allowfullscreen></iframe>
<!-- -->

[Open the video walkthrough](video/github_pages_walkthrough_v2.mp4) (about three and a half minutes).

![The finished prototype running on GitHub Pages](images/github_pages_2026/17-live-site.png)

## Contents

- [Before you start](#before-you-start)
- [Create a repository](#create-a-repository)
- [Upload your prototype](#upload-your-prototype)
- [Rename the file to index.html](#rename-the-file-to-indexhtml)
- [Turn on GitHub Pages](#turn-on-github-pages)
- [Add the link to your repository](#add-the-link-to-your-repository)
- [Write a proper README](#write-a-proper-readme)
- [Check your finished repository](#check-your-finished-repository)

## Before you start

You need a GitHub account and your prototype saved as a single HTML file.

Anything you publish this way can be seen by anyone with the link. Check that your file has no real names, personal data, passwords or API keys in it.

This guide uploads files by dragging them into the browser, which is a quick way to see how GitHub works. For ongoing work, push your files from Visual Studio Code, GitHub Desktop or the terminal instead. You can [download GitHub Desktop](https://desktop.github.com/) and read [how to use it](https://docs.github.com/en/desktop).

## Create a repository

### 1. Start a new repository

Go to the **Repositories** tab on your GitHub profile and select the green **New** button.

![The repository list with the New button](images/github_pages_2026/01-new-repository.png)

### 2. Name it

Type a short name with no spaces. This example uses `cafe_app`, with an underscore. GitHub tells you if the name is available, which means you don't already have a repository called that.

![The repository name field showing that cafe_app is available](images/github_pages_2026/02-repository-name.png)

### 3. Add a README and create the repository

Leave visibility set to **Public**. Turn on **Add README**, because a README is where you explain what the repository is for. You can fill in the description later. Scroll to the bottom and select **Create repository**.

![Add README switched on, above the Create repository button](images/github_pages_2026/03-add-readme-create.png)

Your new repository contains one file, `README.md`, with the repository name as its title.

![The new repository with only a README](images/github_pages_2026/04-empty-repository.png)

## Upload your prototype

### 4. Choose Upload files

Select **Add file**, then **Upload files**.

![The Add file menu with Upload files highlighted](images/github_pages_2026/05-add-file-upload.png)

### 5. Drag your file in

Drag your HTML file from your computer onto the page.

![An HTML file being dragged onto the upload area](images/github_pages_2026/05b-drag-file.png)

### 6. Commit the upload

Wait for the file to finish loading, then select **Commit changes**. A commit is a saved, named change. GitHub keeps each one, so you can look back at earlier versions.

![The uploaded file listed above the Commit changes button](images/github_pages_2026/06-commit-upload.png)

## Rename the file to index.html

A web server looks for a file called `index.html` to show first. The file in this example has a long name, so it needs renaming. If yours is already called `index.html`, skip to step 10.

### 7. Open the file

Select the file name in the list.

![The uploaded file in the repository file list](images/github_pages_2026/07-file-uploaded.png)

### 8. Edit the file

Select the pencil icon above the code.

![The pencil icon above the HTML code](images/github_pages_2026/08-edit-pencil.png)

### 9. Change the name

In the file name box at the top, replace the old name with `index.html`. Use lowercase letters and no spaces.

![The file name box containing index.html](images/github_pages_2026/09-rename-index.png)

Select **Commit changes...**, check the message GitHub has filled in, then select **Commit changes** again.

![The commit message box for the rename](images/github_pages_2026/10-commit-rename.png)

## Turn on GitHub Pages

### 10. Choose the branch

Open **Settings**, then select **Pages** in the left sidebar. Under **Build and deployment**, leave the source as **Deploy from a branch**. Open the **Branch** menu, which says **None**, and choose **main**.

![The Pages settings with the branch menu open](images/github_pages_2026/11-pages-settings.png)

Leave the folder as **/ (root)** and select **Save**. GitHub confirms that the source has been saved.

![Pages settings after saving, with main and root selected](images/github_pages_2026/12-pages-saved.png)

### 11. Watch the build

Select the **Actions** tab, then **pages build and deployment**. Your site isn't available until GitHub has built and deployed it.

![The workflow while the build is in progress](images/github_pages_2026/13-actions-building.png)

This can take a few seconds or a few minutes. Wait for the green ticks and the **Success** status. You may see warnings underneath. In this example they were about dependencies and didn't stop the site being deployed.

![The workflow finished with a Success status](images/github_pages_2026/14-actions-success.png)

If the build fails, copy the error message and ask GitHub Copilot to help you fix it.

## Add the link to your repository

### 12. Use your GitHub Pages website

Go back to the **Code** tab. Select the cog next to **About**, tick **Use your GitHub Pages website** and select **Save changes**.

![Edit repository details with the GitHub Pages website box ticked](images/github_pages_2026/15-use-pages-website.png)

### 13. Open your site

The link now appears under **About**. It has the form `https://your-username.github.io/cafe_app/`. Open it in a new tab.

![The website link in the About panel, with the address hidden](images/github_pages_2026/16-website-link.png)

Your prototype is now live and should work as it did before you uploaded it. Click through it to check, and try it on a narrow window or a phone.

### 14. Share it

Send the link to your testers, or give them a QR code. Some browsers, including Chrome, can make one from the address bar.

![A browser QR code panel over the live prototype, with the code and address hidden](images/github_pages_2026/18-qr-code.png)

## Write a proper README

A repository with only a title tells visitors nothing. Give every repository a README and a description, especially if you want to use it as a showcase or share it as open source.

### 15. Ask for a README

Go back to the chat where you built the prototype. This is the prompt used in the video:

```
Based on the contents create a brief description of the project. This prototype is intended for user experience (UX) testing, so provide a simple overview of the application's purpose, key features, and the files included in the prototype.

Create this as a README.md
```

![The README prompt and reply in Claude](images/github_pages_2026/19-claude-readme-prompt.png)

### 16. Copy the Markdown

Open the README, switch to the code view and select **Copy**. You could also download the file and upload it to replace the one in your repository.

![The README in code view, showing that it has been copied](images/github_pages_2026/20-copy-readme.png)

### 17. Paste it into GitHub

In your repository, select the pencil on the README. Delete the old title and paste in the new text.

![The new text pasted into the README editor](images/github_pages_2026/21-paste-readme.png)

Select **Preview** to see how it will look. Read all of it and check that it's true. It was generated from your project, but you are responsible for what it says. Then commit the change.

![The README preview](images/github_pages_2026/22-preview-readme.png)

### 18. Correct the file name

The generated README may still use your old file name. Here it said `cafe-dashboard.html`. Edit the README and change every mention to `index.html`. In this example it appears twice, in the **Files** table and under **How to run it**.

![The README editor with index.html under How to run it](images/github_pages_2026/23-fix-file-name.png)

Commit the change. GitHub Copilot can suggest the commit message for you.

![A commit message suggested by Copilot](images/github_pages_2026/24-commit-readme.png)

### 19. Add a description

Copy the first paragraph of your README. Select the cog next to **About**, paste it into **Description** and select **Save changes**.

![Edit repository details with the empty Description box](images/github_pages_2026/25-add-description.png)

## Check your finished repository

Your repository should now have:

- a file called `index.html`
- a README that explains the project
- a description
- a working link to your site

![The finished repository with its description, link and README](images/github_pages_2026/26-finished-repository.png)

Open the link one last time, then share it.
