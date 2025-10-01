# Git, GitHub, and WebStorm Tutorial

This tutorial is a step-by-step guide to using **Git** with **GitHub** and integrating it with the **WebStorm** IDE. It is designed to help beginners understand version control workflows, software development practices, and collaboration using GitHub.

---

## Part 1: Using WebStorm

### Step 1: Download and Install WebStorm
1. Go to the JetBrains WebStorm download page: [https://www.jetbrains.com/webstorm/download/](https://www.jetbrains.com/webstorm/download/)  
2. Choose your operating system (Windows, macOS, or Linux) and download the installer.  
3. Follow the installation instructions:  
   - Windows: Run the `.exe` file and follow the prompts.  
   - macOS: Drag the WebStorm app into your Applications folder.  
   - Linux: Follow the tarball instructions on the download page.  
4. Launch WebStorm after installation.

---

### Step 2: Configure Git in WebStorm
1. Download **Git** if not already installed: [https://git-scm.com/downloads](https://git-scm.com/downloads)  
2. Open WebStorm → Go to `File > Settings` (Windows/Linux) or `WebStorm > Preferences` (macOS).  
3. Navigate to `Version Control > Git`.  
4. Set the **Path to Git executable** to the installed Git location (e.g., `C:\Program Files\Git\bin\git.exe` on Windows).  
5. Click **Test** to ensure WebStorm can detect Git.  

---

### Step 3: Create or Clone a Repository
**Option A – Create a New Repository**
1. Open WebStorm → `File > New > Project`.  
2. Choose a project type (e.g., Node.js, JavaScript).  
3. Check **Create Git repository**.  
4. Click **Create**. Your project now has a local **Git repository**.

**Option B – Clone an Existing Repository**
1. Open WebStorm → `File > New > Project from Version Control > Git`.  
2. Enter the **URL** of the GitHub repository 
3. Choose the local directory to clone into.  
4. Click **Clone**. WebStorm will download the project and set up Git automatically.

---

### Step 4: Make Changes and Commit
1. Edit files in WebStorm.  
2. Once changes are complete, open `VCS > Commit` (or use the Commit icon).  
3. Add a clear commit message, e.g., `Feature: Added user login form`.  
4. Click **Commit** (or **Commit and Push** to immediately send changes to GitHub).  

---

### Step 5: Push Changes to GitHub
1. If you didn’t **Commit and Push**, open `VCS > Git > Push`.  
2. Confirm the **remote branch** and click **Push**.  

---

### Step 6: Pull Changes from GitHub
1. Open `VCS > Git > Pull`.  
2. Select the **remote** and branch you want to pull from.  
3. Click **Pull** to update your local repository with remote changes.  

---

### Step 7: Branching and Merging
1. Open `VCS > Git > Branches`.  
2. Click **New Branch**, name your branch (e.g., `feature-login`).  
3. Make changes, commit, and **push** the branch.  
4. To merge back into `main`, open the **Branches** menu → `Merge into Current`.  
5. Resolve **merge conflicts** if prompted.  

---

## Part 2: Glossary of Terms

- **Branch** – A separate line of development in a **Git** **repository**.  
- **Clone** – A copy of a **remote** **repository** to your local machine.  
- **Commit** – A snapshot of your changes in a **Git** **repository**.  
- **Fetch** – Downloading updates from a **remote** without merging them.  
- **GIT** – A version control system for tracking changes in code.  
- **GitHub** – A platform for hosting **Git** **repositories** online.  
- **Merge** – Combining changes from one **branch** into another.  
- **Merge Conflict** – A conflict that occurs when two branches have incompatible changes.  
- **Push** – Sending local **commits** to a **remote** **repository**.  
- **Pull** – Retrieving and merging changes from a **remote** **repository**.  
- **Remote** – A version of your **repository** hosted online (e.g., GitHub).  
- **Repository** – A storage location for your project’s files and **commit** history.  

---

## References

1. JetBrains WebStorm Official Website – [https://www.jetbrains.com/webstorm/](https://www.jetbrains.com/webstorm/)  
2. Git Official Documentation – [https://git-scm.com/doc](https://git-scm.com/doc)  
3. GitHub Docs – [https://docs.github.com/en](https://docs.github.com/en)  
