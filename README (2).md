# Eportfolio

A personal eportfolio website. All the text lives in one file, `content.json`, so the page can be updated without touching any code.

All names, projects, dates and links shipped in `content.json` are sample content. Replace them with the real ones.

## Files

- `index.html`: the page layout and design (you normally never edit this)
- `content.json`: all the words, projects, skills, dates and links
- `.pages.yml`: tells Pages CMS which fields to show in its editor
- `media/`: a folder for uploaded images (created automatically on first upload)

## Publish with GitHub Pages

1. Create a repository on GitHub. For an address like `https://yourname.github.io`, name it `yourname.github.io`.
2. Upload `index.html`, `content.json`, `README.md` and `.pages.yml`.
   If your computer hides or refuses the `.pages.yml` file, choose **Add file → Create new file** on GitHub, type `.pages.yml` as the name, and paste in the contents of `pages-config.yml`.
3. Go to **Settings → Pages**. Under Source, choose the `main` branch and the `/ (root)` folder, then save.
4. Wait a minute or two, then visit your address.

## Edit it right on claude.ai

The copy on claude.ai has an **Edit content** button at the bottom right (only the owner sees it). It opens a form for every part of the page, with a **Save** button. To move your edited content to GitHub, press **Copy content.json** in that form and paste the text over the contents of `content.json` in your repository.

Images uploaded on claude.ai only work on claude.ai. For GitHub, upload images through Pages CMS or put them in the `media` folder.

## Update the site with a Save button (Pages CMS)

Pages CMS is a free editor that shows forms instead of code.

1. Go to pagescms.org and sign in with GitHub.
2. Allow it to access your portfolio repository.
3. Open the project and choose **Portfolio content**.
4. Change any field, add or remove projects, upload images, then press **Save**.
5. The site updates a minute or two after saving.

## Update without Pages CMS

On GitHub, open `content.json`, tap the pencil icon, change the text between the quotation marks, and tap **Commit changes**. Keep the commas and quotation marks exactly as they are, because one missing comma stops the page from loading.

## Notes

- Opening `index.html` by double-clicking it will not show your content, because browsers block loading `content.json` from a local file. Use the GitHub Pages address, or run `python3 -m http.server` in the folder and open `http://localhost:8000`.
- Fonts load from Google Fonts, so you need an internet connection to see them.
- Projects with the same `category` word share a filter button. Use any word you like.
- Delete the `sample_notice` text once the real content is in, and the sample banner disappears.
- The contact form does not send email. It copies the message to the clipboard. To receive real messages, connect a form service or remove the form.
