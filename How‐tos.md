This is the page for a series of how-tos, including the encouraged workflow for making changes, writing commits, etc. Feel free to add more to this page!

# How to make changes

The current approach we're using revolves around issues - pull requests.

1. Create an issue 
    - When creating an issue, make sure the title or the body has (relatively) clear description of the issue.
    - It would be better to have some metadata for issues, such as assignees (who can help or tackle the issue), labels/types, and projects, etc.
    - If it's related to other issues, it might be worthwhile to mention other issues so that these issues can be cross-referenced in a way. This can be helpful to address multiple issues with a single branch.
2. Create a new branch for the issue(s)
    - Since the main branch now is protected, so we need to create a new branch for the issues that we want to solve.
    - When starting to work on the feature branch, a good practice is to rebase on the main branch to keep the feature updated to minimize conflicts
3. Commit changes
    - Since now we're using semantic release for automatic version bumping, it would be better to have [**conventional commits**](https://www.conventionalcommits.org/en/v1.0.0/#summary).
    - However, it'd be fine to write casually as long as the PR Merge Commit follows the conventional commit style.
    - See below for more
4. Open a pull request
    - Once a branch is ready to merge into the main branch, we can open a pull request on GitHub now.
    - The major protection rule for main is to have at least one person to review and then approve the pull request.
    - So it's crucial to designate a reviewer (or more). To help with the review process, the codeowner can also review the codes themselves and leave comments, and we can ask copilo for help to review the codes
    - When the pull request is approved, one can choose to merge, squash, or rebase. I prefer merge since it keeps all the commit history, but squash also can be very helpful to create a cohesive and integrated commit.
    - See below for more
5. Wait for the automatic release and chill!

