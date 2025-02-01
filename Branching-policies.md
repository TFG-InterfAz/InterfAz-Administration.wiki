# **Commit Message Policy**

This policy provides a simple set of rules to create an explicit commit history, making it easier to develop automated tools based on the history. This convention aligns with **Semantic Versioning (SemVer)** by specifying features, fixes, and breaking changes in commit messages.

## **Commit Message Structure**
Commit messages must follow this structure:

- <type>[optional scope]: <description> [optional body] [optional footer notes]

Each commit should contain the following structural elements to communicate intent clearly:

- **fix**: Fixes a bug or implements a solution (correlates with PATCH in Semantic Versioning).
- **feat**: Introduces a new feature or functionality (correlates with MINOR in Semantic Versioning).
- **docs**: Updates documentation, including meeting minutes and other relevant records.

### **Specifications**
1. Commit messages **MUST** begin with a type prefix (e.g., `feat`, `fix`), optionally followed by a scope, then a colon and a space (**REQUIRED**).
2. The `feat` type **MUST** be used when adding new functionality to the application or library.
3. The `fix` type **MUST** be used when fixing a bug in the application code.
4. A **description** **MUST** immediately follow the type/scope prefix.
5. The description should be a brief summary of the changes (e.g., `fix: array parsing issue when multiple spaces were contained in string`).
6. An optional commit body **MAY** be added after the description to provide additional context about the changes. The body **MUST** start after a blank line.

---

# **Branching Structure**

For the development of this project, a branching strategy based on a modified version of **Gitflow** will be followed. This strategy employs a fixed set of branches to manage different aspects of the development workflow, ensuring that features, releases, and fixes are handled in an organized and consistent manner. The branch structure includes:

1. **Main Branch** (formerly known as `master`):  
   - This is the primary branch containing the project's release history.  
   - It should always be in a stable state and ready for production.

2. **Develop Branch**:  
   - This branch integrates new features being developed for the next release.  
   - It contains the latest development state. Once ready for release, changes in `develop` are merged into `main` and tagged with a version.

3. **Feature Branches**:  
   - These branches are created for developing individual new features.  
   - They originate from `develop` and are merged back into `develop` once the feature is complete.  
   - Feature branch names should reflect the specific functionality being developed.

4. **Meeting Minutes Branch (`actas`)**:  
   - This branch originates from `main` and is used to store all meeting minutes.

---

# **Conflict Resolution Process**

To manage conflicts efficiently, the following steps will be followed:

1. **Report**: Log the issue with a clear description.
2. **Reproduce**: Replicate the issue in a controlled environment.
3. **Diagnose**: Identify the root cause of the problem.
4. **Fix**: Resolve the issue by addressing the root cause, not just the symptoms. Apply changes in a pre-production environment and document the process.
5. **Analyze**: Record the incident and derive lessons to prevent similar issues in the future.

---

# **Issue Management Policy**

Each task must be associated with a **unique issue** that describes a specific functionality along with its acceptance criteria. A **responsible person** will be assigned to each issue to ensure accountability.

- **Complex tasks** should be broken down into smaller **issues** for easier management.
- An **issue** will be closed once all acceptance criteria are met and the work has been reviewed.

---

# **Conclusions**

This document is essential for the **successful execution** of the project. All policies outlined here **must be strictly followed** to ensure that all objectives of the course are met, ultimately leading to the group's success in the project evaluation.
