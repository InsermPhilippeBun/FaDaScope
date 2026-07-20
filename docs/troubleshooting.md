# Troubleshooting

## The GitHub Actions workflow is red

1. Open the **Actions** tab.
2. Select the failed workflow.
3. Expand the failed step.
4. Read the first meaningful error message.
5. Correct the named file and commit the change again.

Common causes include:

| Symptom | Likely cause | Correction |
| :--- | :--- | :--- |
| YAML error | Incorrect indentation in `mkdocs.yml` | Use spaces, not tabs |
| Page not found | File path or capitalization mismatch | Match the exact filename |
| Image missing | Incorrect relative path | Check the path from the Markdown page |
| Navigation error | A file listed under `nav` does not exist | Add the file or remove the entry |
| Build warning treated as error | Broken internal link | Correct the target path |

## The site still shows an older version

Refresh the browser after the deployment workflow has completed. Also verify
that **Settings > Pages > Source** is set to **GitHub Actions**.
