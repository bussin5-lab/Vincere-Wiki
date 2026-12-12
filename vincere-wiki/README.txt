VINCERE WIKI
============

What's in here
  index.html     the site itself (layout, sidebar, search). You don't need to touch it.
  pages.json     the sidebar: which pages exist, their order and which group they're in.
  pages/*.md     one file per page. This is where all the text is.

Editing a page
  Open pages/<page>.md in any text editor (Notepad, VS Code, or the GitHub website) and change it.
  It's Markdown, the same format GitBook uses:
    # Title                  the page title (first line)
    ## Section               a section (shows in "On this page")
    #### Small heading
    **bold**  *italic*  `code`  [link text](https://...)   [link to a page](#fishing)
    - bullet point
    1. numbered point
    > A note box. If it contains the word "draft" it's yellow.
    ---                      a dividing line
    ![caption](images/coal.png)   an image
    | Col | Col |            a table: header row, then | --- | --- |, then one row per line
  Save, upload the file again, refresh the site.

Adding a page
  1. Make pages/my-page.md (start it with "# My Page").
  2. Add a line to pages.json where you want it in the sidebar:
       {"group": "Server Features", "id": "my-page", "title": "My Page"},
     The id must match the file name (without .md). A new group name makes a new sidebar section.

Images
  The ore maps currently load from GitBook. To keep them if you close the GitBook, download the four
  images into an "images" folder next to index.html and change the links to images/coal.png etc.

Hosting
  The site must be opened from a web server, not by double-clicking index.html (the browser won't
  load the pages folder from your disk). Any static host works; all free:
    - GitHub Pages: make a repository, upload everything in this folder, Settings > Pages > Deploy
      from branch (main, root). You can then edit any page right on github.com and it updates itself.
    - Cloudflare Pages or Netlify: drag this folder onto their "deploy" page.
  Point your own domain (e.g. wiki.yourserver.com) at it in the host's settings.
  To try it on your own computer: open a terminal in this folder and run  python -m http.server
  then visit http://localhost:8000
