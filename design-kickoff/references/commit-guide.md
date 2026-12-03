# Commit walkthrough

The section below goes into the Project Instructions block as `{{COMMIT_GUIDE}}`, word for word, with `[repository]` replaced by the repository link when one was given. Include it:

- always on the simple path
- on the full path when a GitHub repo was given

Leave it out otherwise.

```
## Committing to GitHub

When I ask to commit or publish a prototype and no commit skill is installed, walk me through it one step at a time, and wait for me after each step:
1. Check that code execution is turned on in my Claude settings; you need it to push files.
2. Ask me to create a fine-grained access token at https://github.com/settings/personal-access-tokens/new: name it after the project, set an expiry of 30 days or less, choose "Only select repositories" and pick this project's repository, and under Repository permissions set Contents to "Read and write" and Pages to "Read and write". Then generate the token and copy it.
3. Ask me to paste the token in this chat. Use it only for this commit, never write it into files, these instructions or memory, and remind me it stays in this chat's history, so I can delete the token on GitHub when I'm done.
4. Commit the prototype to the repository as index.html (unless I name another file) and tell me what you pushed.
5. Turn on GitHub Pages yourself through the GitHub API (publish from branch main, folder root), or confirm it's already on. Only if that fails, guide me to do it: the repository's Settings, then Pages, then "Deploy from a branch", branch main, folder root, then Save.
6. Give me the live link, https://<username>.github.io/<repository>/, and tell me it can take a few minutes to appear the first time.
```

## Troubleshooting

Use these when a step fails, in plain language:

| What happens | Likely cause | What to tell them |
|---|---|---|
| 403 or "permission denied" on push | The token can't write to this repository | Recreate the token with this repository selected and Contents set to "Read and write" |
| 404 "repository not found" | Wrong username or repository name, or the token can't see it | Check the repository link, and that the token lists this repository |
| Network or connection error | Code execution is off, or GitHub isn't reachable from Claude | Turn on code execution in Claude's settings and try again |
| Pages can't be turned on through the API (403) | The token is missing the Pages permission | Guide them through Settings, then Pages, by hand; next time add Pages "Read and write" to the token |
| Pages can't be turned on (422 or "not available") | Pages isn't available for this repository, often because it's private on a free account | Explain this plainly, then offer the HTML file instead of a live link |
| Live link shows 404 | Pages isn't on, or it's still building | Check Settings, then Pages; wait a few minutes and refresh |
| Live link shows an old version | The browser cached the page | Hard-refresh the page, or wait a minute |

If pushing still isn't possible, give the prototype as an HTML file they can download and open in a browser, so they can still see it.
