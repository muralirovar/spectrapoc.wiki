

This FAQ provides standard guidelines for maintaining a clean, collaborative Git and GitHub workflow inside VS Code, fully grounded in DevOps best practices.

---

### Q1: Why is branch isolation important, and how do we enforce it?
**A:** Branch isolation ensures that your production codebase remains stable, secure, and ready for deployment at all times. In a standard DevOps workflow:
* **The Role of the Main Branch:** The `main` branch must strictly contain stable, production-ready code [141]. 
* **Avoiding Direct Commits:** Developers should never commit directly to the `main` branch [147]. Direct commits risk introducing unreviewed, untested, or unstable changes that can break the build or disrupt the continuous integration (CI) pipeline [113, 147].
* **Feature Branches:** All feature development, bug fixes, or experiments must be isolated in dedicated feature branches [118, 141].

### Q2: What is the recommended standard for naming Git branches?
**A:** Branches should use clear, descriptive prefixes and lowercase naming conventions to immediately signal their purpose to the team [146]:
* **New Features:** Use the `feature/` prefix (e.g., `feature/login-page`) [142].
* **Bug Fixes:** Use the `bugfix/` or `fix/` prefix (e.g., `bugfix/fix-password-error`) [142].
* **Best Practice:** Keep branch names short and descriptive of the actual work being performed [146].

### Q3: What are "atomic commits", and why are they critical in a DevOps workflow?
**A:** An **atomic commit** is a practice where each commit represents a single, complete logical change or addition [114, 116]. 
* **Why it matters:** Atomic commits make the history easier to read, simplify code reviews, make it trivial to revert a single change if a bug is introduced, and allow continuous integration (CI) tools to run automated tests cleanly on targeted changes [36, 114].
* **Best Practice:** Avoid combining unrelated changes (e.g., fixing a bug and refactoring unrelated database code) into a single commit. If a commit covers multiple distinct tasks, split them into separate commits [36, 107].

### Q4: How should commit messages be structured using Conventional Commits?
**A:** The Conventional Commits specification adds human- and machine-readable meaning to commit messages [29]. The standard structure is:
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
``` [30]

Key elements include:
1. **Allowed Types:**
   * `feat:` Introduces a new feature (correlates with a MINOR semver bump) [30].
   * `fix:` Patches a bug (correlates with a PATCH semver bump) [30].
   * Others: `docs:` (documentation updates) [30, 34], `chore:`, `ci:`, `style:`, `refactor:`, `perf:`, `test:` [30].
2. **Scopes:** An optional noun in parentheses providing additional context (e.g., `feat(parser): add ability to parse arrays`) [31, 34].
3. **Breaking Changes:** Indicated by adding a `!` immediately after the type/scope or adding `BREAKING CHANGE:` in the footer (correlates with a MAJOR semver bump) [30, 34]. For example: `feat(api)!: send email on ship` [32].
4. **Descriptions:** A clear, concise summary of the change [34] (e.g., `docs: correct spelling of CHANGELOG`) [32].

### Q5: Why and how often should I keep my local branch up to date?
**A:** Habitually pulling remote updates is critical to prevent code drift and simplify future merges:
* **Pull Frequently:** You should download the latest changes from GitHub using `git pull` [140] before starting any new work and frequently throughout the day [140, 146]. This ensures you are always working on top of the latest team contributions [140].
* **Proactive Merging:** Regularly merge the remote `main` branch into your active local feature branch [60]. This allows you to identify and resolve any merge conflicts early on your local machine, keeping your pull request clean and ready to merge on GitHub [60].

### Q6: What are the three golden rules of a high-quality Pull Request (PR)?
**A:** Pull requests (PRs) are the core mechanism for team collaboration, code reviews, and quality assurance [22, 60, 64]. To ensure a smooth PR process, follow these three rules [22]:
1. **Write Small Pull Requests:** Smaller PRs are significantly faster to review and merge, have a lower risk of introducing bugs, and make version history much clearer [22].
2. **Review Your Own Code First:** Self-review, build, and test your changes locally before submitting the PR [22]. This catches simple typos, formatting issues, or errors before your teammates start reviewing it [22].
3. **Provide Rich Context:** Write descriptive titles and detailed summaries in the PR description [22]. Always include:
   * The core **purpose** of the pull request [22].
   * An **overview** of what changed [22].
   * Links to any **tracking issues**, tickets, or design context [22].

### Q7: How do I resolve merge conflicts visually within VS Code?
**A:** A merge conflict occurs when Git cannot automatically combine competing changes—such as when two branches modify the same line of a file [64, 72, 73]. VS Code offers powerful built-in visual SCM tools to resolve these safely [60, 90]:
1. **Identify the Conflicts:** Files with conflicts appear in the Source Control sidebar under the **Merge Changes** section [73].
2. **Review Inline Conflict Markers:** Opening a conflicted file displays clear markers [74]:
   * `<<<<<<< HEAD` (Current Changes: your local branch version) [64, 74].
   * `=======` (The divider between changes) [64, 74].
   * `>>>>>>> [incoming-branch]` (Incoming Changes: the branch being merged in) [64, 74].
3. **Use Inline CodeLens Actions:** Click the visual quick-actions displayed directly above the markers [74]:
   * *Accept Current Change* (keeps your local version) [74, 75].
   * *Accept Incoming Change* (keeps the incoming version) [74, 75].
   * *Accept Both Changes* (keeps both, one after the other) [74, 75].
4. **Use the 3-Way Merge Editor:** For complex conflicts, select **Open in Merge Editor** [77]. This opens a side-by-side view showing **Incoming** on the left, **Current** on the right, and the editable **Result** pane at the bottom [76, 77]. Use the checkboxes to select, combine, or ignore changes, or manually edit the Result pane directly [78, 79].
5. **Complete the Merge:** Once resolved, save the file, click the **plus (+)** icon in the Source Control panel to stage the file, and enter a commit message to commit the merge resolution [64, 81].
