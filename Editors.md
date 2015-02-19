# Create Post
1. Change directory to the [_posts](https://github.com/MA-District-10/madistrict10.org/tree/gh-pages/_posts) folder
2. Click the "+" at the end of the path, located above the file listing, to create a new post.
3. Name it with the following format: YYYY-MM-DD-Title.markdown
4. Before adding content put the following at the top of the page (applies proper code to page).

    \---

    layout: post

    \---

5. Add text

**TIP**
* Look at how others post were done as reference.
* Markdown syntax can be found here: https://help.github.com/articles/markdown-basics/

## Optional
### Meta
These are other parameters that can go under layout.
* Title - What appears in title bar, in most cases would be the same as what is entered as title in filename.
* Description - Add description to meta info to header of page. Useful for search engines and will be displayed as info in most search results.

    \---

    layout: post

    title: Tile of page

    description: Talk about content of page. Keep it short. 2-3 sentences

    \---
### Read More Link
Create a link to the post page in the summary list of post.
Content above `<!-- more -->` will show up in the summary view. More details can be add below, which can be view when on the page for the post.