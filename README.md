# My Blog

## Put it online (one time)
1. Create a new repository on github.com (public, e.g. `my-blog`).
2. Upload everything in this folder (including the `posts` folder and the hidden `.nojekyll` file).
3. Repo -> Settings -> Pages -> Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` -> Save.
4. After a minute your site is at `https://YOUR-USERNAME.github.io/my-blog/`.

## Add a post
1. Put your file in the `posts` folder (Add file -> Upload files). It can be `.md`, `.txt` or `.pdf`.
2. Open `posts/posts.json`, click the pencil icon, and add an entry (note the comma between entries):

    {
      "title": "My new post",
      "date": "2026-12-05",
      "file": "my-new-post.md",
      "summary": "Optional one-line teaser."
    }

3. Commit. The site updates in about a minute.

Only people with write access to the repo (you) can post. Keep the repo's collaborators list empty.

Note: this must be viewed through a web server (GitHub Pages works). Opening index.html directly from your computer won't load posts.
