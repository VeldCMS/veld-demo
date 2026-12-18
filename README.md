# Tide Notes

A fictional coastal walking journal for testing the Veld CMS GitHub integration. Open [index.html](index.html) locally to see the site. The page uses a local stylesheet and an original illustration. It needs no build, dependencies or credentials.

## Try a content change

1. Give the staging GitHub App access to this repository only.
2. In Veld CMS, import the website from the root of `main` using automatic HTML detection. Select the pull request publishing workflow.
3. Open the home page and change the heading from “A walk to the lighthouse” to “A morning at North Point”. Check the live preview.
4. Publish the draft as a pull request. The diff should contain just the heading in [index.html](index.html). The browser title and description are separate fields.
5. Review the diff before merging. After a merge, check that Veld shows the new heading and commit. To leave the original page intact, close the pull request without merging.

The image, its alternative text and the search description can also be edited. This repository has no deployment workflow or public hosting.
