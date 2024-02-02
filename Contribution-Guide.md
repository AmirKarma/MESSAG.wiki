# Contribution Guide for MESSAG

## 1. How to start the app after cloning the repository?

- Clone the Git repository using `git clone https://github.com/AmirKarma/MESSAG.git`.
- Import the project into Godot by clicking on "Import Project," navigating to the cloned directory, and selecting the "project.godot" file.
- Start the project by clicking on the "Play" button in the top right corner.

## 2. What information should a Pull Request contain?

- Create a new branch before submitting a Pull Request, focusing on the specific feature or bugfix.
- Choose "feature" as the base for the Pull Request.
- Provide a clear and concise description along with a meaningful title for the changes made.
- The Pull Request must be reviewed and approved by at least one other person before merging.

## 3. What branches are available?

- `main`: The main branch, stable and suitable for production.
- `feature`: Contains all ongoing and new features added via Pull Requests.
- `bugfix`: Branch for fixing bugs.
- `releases`: Prepares stable versions for the release process.
- `devops`: Branch for integrating and maintaining CI/CD processes.

## 4. Is there version and release management?

- The base version is 1.0.
- Increment version numbers by 0.1 or 0.0.1 for relevant updates, e.g., from 1.0 to 1.1 or 1.0.1.
- Releases are created at appropriate times.

## 5. Are there code analysis tools or a CI Pipeline?

- A pipeline automatically checks the code.
- After each Pull Request, an executable application (APK for Android or the equivalent for iOS and Windows) is automatically built and made available.

Please note: Include license information, adhere to coding standards, and encourage respectful communication in issues and Pull Requests. Thank you for your contribution!