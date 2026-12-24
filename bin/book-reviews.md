# Adding a book review

Each review is a short Markdown file with a cover photo. The **Book reviews** tab
shows all published reviews at `/books/`, newest first.

## From your phone

The repository's `.pages.yml` sets up a form in [Pages CMS](https://app.pagescms.org).

After the website changes have been committed to `master`, connect it once:

1. Open Pages CMS and sign in with GitHub.
2. Connect the Pages CMS GitHub App to `mathowl/tgdejong` and allow the repository
   access requested for editing its content.
3. Open `tgdejong` and select the `master` branch. Bookmark this editor on your phone.

To write a review:

1. Open **Book reviews** and tap **New review**.
2. Enter the book title and author, choose the cover photo from your phone,
   and write your review.
3. The review date starts at today's date. Leave **Publish on website** on and
   tap **Save**. Turn it off before saving if you want to keep a draft off the page.

Saving commits your review and cover to GitHub. The website updates after the
normal GitHub build finishes. To change an existing review, open it in the same
editor, make your changes, and save again. The example template is hidden in the editor.

## Directly in GitHub

1. Upload your cover photo to `assets/img/books/`. Use a simple filename such as
   `book-title.jpg`.
2. Copy `_book_reviews/template.md` into a new file in `_book_reviews/`, for
   example `2026-12-21-book-title.md`. Leave the original template unpublished.
3. Fill in the title, author, review date, and cover path. Write your review below
   the second `---`. Plain text is fine; Markdown links and emphasis also work.
4. Change `published: false` to `published: true` when the review is ready, then
   commit the photo and review to the site's `master` branch.

For example:

```markdown
---
title: "Book title"
author: "Author name"
date: 2026-12-21
cover: "/assets/img/books/book-title.jpg"
published: true
---

Your short review goes here.
```

The cover path starts with `/assets/`; the site adds `/tgdejong` automatically.
Keep the date in `YYYY-MM-DD` form. The author and cover can be omitted while
drafting; a review without a cover displays as text only. Reviews with
`published: false` stay off the public page, including preview builds.

The site publishes after GitHub's build finishes. The `bin/` folder is excluded
from the website, so these instructions are only visible in the repository.
