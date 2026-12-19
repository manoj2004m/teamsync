# Git setup checklist

Run these commands in a terminal from the parent directory where you want the project:

```bash
# Create the GitHub repository named teamsync on GitHub first, then:
git clone https://github.com/YOUR-USERNAME/teamsync.git
cd teamsync

# Copy the supplied README.md, .gitignore, and docs/ contents into this folder.
git add README.md .gitignore docs/
git commit -m "Add TeamSync project planning and database design"
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If GitHub created the default branch with another name, use that branch name instead of `main`.
