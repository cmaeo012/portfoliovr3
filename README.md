# Eportfolio

A personal eportfolio website built as a single HTML file. It has sections for About, Projects, Skills, Experience and education, Reflections, and Contact, plus a light and dark theme.

All names, projects, dates and links in it are sample content. Replace them with your own.

## Files

- `index.html`: the whole site (HTML, CSS and JavaScript in one file)

## Edit the content

Open `index.html` in a text editor and search for the text you want to change. Sections appear in this order:

1. Navigation bar (your name in the top-left)
2. Home (headline, intro, numbers)
3. About
4. Projects (each project is one `<article class="card">`)
5. Skills (change the `width:` percentage to change a bar)
6. Experience and education
7. Reflections
8. Contact

To add a project, copy one `<article class="card" ...>` block and edit it. Set `data-c` to `web`, `data` or `research` so the filter buttons work.

To change colors, edit the values at the top of the `<style>` block, under `:root`.

## Preview on your computer

Double-click `index.html` to open it in your browser. Fonts load from Google Fonts, so you need an internet connection to see them.

## Publish with GitHub Pages

1. Create a repository on GitHub. For an address like `https://yourname.github.io`, name it `yourname.github.io`.
2. Upload `index.html` and this `README.md`.
3. Go to **Settings → Pages**. Under Source, choose the `main` branch and the `/ (root)` folder, then save.
4. Wait a minute or two, then visit your address.

## Notes

- The contact form does not send email. It copies the message to the clipboard. To receive real messages, connect a form service or replace the form with your email address.
- The "View case study" links currently point to the Contact section. Point them to your own project pages or links.
