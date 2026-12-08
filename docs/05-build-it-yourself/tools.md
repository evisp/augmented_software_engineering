# Block 1 · Tools: Your CV, online

<span class="badge badge--time">6 to 8 h</span>
<span class="badge badge--level">Build It Yourself</span>
<span class="badge">Needs: the Tools tutorials</span>

You will build a personal CV website and put it online, using only the
tools of the first stage. You create the project in the terminal, lock
down what should be private, track everything with Git, let an AI agent
turn your information into a web page, work on a branch, and finally
publish the site on GitHub Pages.

## Before you start

This block uses everything from the Tools tutorials. If a task feels
impossible, the answer is in one of these:

- [Shell Basics](../01-tools/shell.md) for Parts A and B
- [Shell Permissions](../01-tools/shell-permissions.md) for Part B
- [Git & GitHub](../01-tools/git-and-github.md) for Parts C and E
- [GitHub Flow](../01-tools/github-flow.md) for Part E
- [AI Assistant](../01-tools/ai-assistant.md) for Part D

!!! warning "Your CV will be public"

    A GitHub Pages site can be seen by anyone. Put in what you would put
    on LinkedIn: your name, skills, studies and a contact email. Leave
    out your phone number, home address, date of birth and ID numbers.

## What you will build

By the end, your repository looks like this:

```text
my-cv/
├── README.md
├── .gitignore
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── content/
│   └── cv.txt
├── docs/
│   ├── prompts.md
│   ├── review.md
│   └── structure.txt
├── scripts/
│   └── stats.sh
└── private/          (never committed)
    └── notes.txt
```

- `content/cv.txt` holds your information as plain text. You write it.
- `index.html`, `style.css` and `script.js` are the website. An AI agent
  writes them from your `cv.txt`; you review and adjust them.
- `docs/` records how you worked: the prompts you used and your review.
- `scripts/` holds a small shell script.
- `private/` holds notes only you can read, and Git ignores it.

## Part A: Files and folders

### Task 1 · Create the workspace

Create a folder `my-cv` inside `~/projects`, and go into it.

**Done when**

- [ ] `pwd` prints a path ending in `/projects/my-cv`
- [ ] You created both folders with a single command

??? tip "Hint"

    One option of `mkdir` creates the parent folder too.

### Task 2 · Build the structure

Create every folder and every empty file from the tree above, except
`private/`, which comes later.

**Done when**

- [ ] `ls -R` shows all the folders and files of the tree
- [ ] You used no more than three commands

??? tip "Hint"

    `mkdir` and `touch` both accept several names at once.

### Task 3 · Write your CV as text

Fill `content/cv.txt` with your information: name, a one-line title,
a short profile, skills, education, experience or projects, languages,
and a contact email. Use simple headings, such as `## Skills`.

**Done when**

- [ ] `cat content/cv.txt` shows at least six sections
- [ ] You wrote at least one line with `echo` and redirection, without
      an editor
- [ ] Nothing private is in it (see the warning above)

??? tip "Hint"

    `>` writes a file from scratch; `>>` adds to the end. Mix them up
    once, and you will remember the difference forever.

### Task 4 · Explore what you wrote

Answer these questions with commands, and keep the commands:

1. How many lines does `cv.txt` have?
2. What are its first five lines?
3. Which lines mention a skill you choose, such as `Git`?
4. What does the whole tree look like?

Save the full listing of the project in `docs/structure.txt`.

**Done when**

- [ ] You can show a command for each of the four questions
- [ ] `docs/structure.txt` contains the recursive listing of the project

??? tip "Hint"

    `wc`, `head`, `grep` and `ls -R`. Any command's output can go into a
    file with `>`.

### Task 5 · Move, copy, remove

Create a file `notes.txt` in the project's root folder. Then:

1. Copy `content/cv.txt` to `content/cv.backup.txt`
2. Rename the backup to `cv.old.txt`
3. Remove `cv.old.txt`
4. Create the folder `private/` and move `notes.txt` into it

**Done when**

- [ ] `content/` holds only `cv.txt`
- [ ] `private/notes.txt` exists, and `notes.txt` is gone from the root

??? tip "Hint"

    `cp`, `mv` and `rm`. In the shell, renaming and moving are the same
    command.

## Part B: Permissions

### Task 6 · A script you can run

Write `scripts/stats.sh`, a script that prints how many lines and words
`content/cv.txt` has. Run it as `./scripts/stats.sh`.

**Done when**

- [ ] The script starts with a shebang line
- [ ] `./scripts/stats.sh` runs and prints both numbers
- [ ] `ls -l scripts/` shows that only you can execute it

??? tip "Hint"

    A new file cannot be executed until you give it the `x` permission.
    `chmod` can do that for the owner only.

### Task 7 · Notes only you can read

Make `private/notes.txt` readable and writable by you, and by nobody
else. Make the `private/` folder accessible only to you.

**Done when**

- [ ] `ls -l private/notes.txt` shows `-rw-------`
- [ ] `ls -ld private` shows `drwx------`
- [ ] You can explain the numbers you used, digit by digit

??? tip "Hint"

    Each octal digit is a sum: read 4, write 2, execute 1. The three
    digits are owner, group, others.

### Task 8 · A file you cannot change

Make `content/cv.txt` read-only for everyone, try to add a line to it,
then make it writable for you again.

**Done when**

- [ ] Adding a line while it is read-only fails with
      `Permission denied`
- [ ] `ls -l content/cv.txt` ends as `-rw-r--r--`

??? tip "Hint"

    `444`, then `644`. Read the error message: it names the file.

## Part C: Version control

### Task 9 · Start tracking

Turn the project into a Git repository. Tell Git to ignore the
`private/` folder, then make your first commit.

**Done when**

- [ ] `git status` does not list anything inside `private/`
- [ ] `git log --oneline` shows one commit, with a clear message
- [ ] `.gitignore` is part of that commit

??? tip "Hint"

    `.gitignore` is a plain text file: one pattern per line. A folder
    name ending in `/` ignores everything inside it.

### Task 10 · Put it on GitHub

Create an empty repository called `my-cv` on GitHub, connect your local
repository to it, and push.

**Done when**

- [ ] Your files are visible on GitHub, and `private/` is not
- [ ] `git status` says your branch is up to date with `origin/main`

??? tip "Hint"

    Do not let GitHub create a README for you: the repository must be
    empty. GitHub then shows the commands for "push an existing
    repository".

## Part D: Build the site with an AI agent

In this part an AI agent writes the website, and you direct it. Use the
agent you set up in [AI Assistant](../01-tools/ai-assistant.md). Write
every prompt you use, and a one-line note on what came back, in
`docs/prompts.md`.

### Task 11 · The HTML

Ask the agent to build `index.html` from the content of `cv.txt`. Tell
it what you want: one page, one section per heading in `cv.txt`,
semantic HTML, and links to `css/style.css` and `js/script.js`, which
it should not fill yet.

**Done when**

- [ ] Opening `index.html` in the browser shows all your CV sections
- [ ] The page links to `css/style.css` and `js/script.js`
- [ ] Your prompt is in `docs/prompts.md`
- [ ] You committed and pushed

??? tip "Hint"

    Give the agent the file itself, not a summary of it. A good prompt
    says what to build, what to use, and what *not* to do, such as "no
    frameworks, no external libraries".

### Task 12 · The CSS

Ask the agent for `css/style.css`. Decide first how you want it to look,
and say so: colours, fonts, a layout that works on a phone.

**Done when**

- [ ] The page is styled, and readable on a narrow window
- [ ] All the styles are in `style.css`, none inside `index.html`
- [ ] Prompt in `docs/prompts.md`; committed and pushed

??? tip "Hint"

    Narrow your browser window to test the phone layout, or open the
    browser's developer tools and switch to a device view.

### Task 13 · The JavaScript

Ask the agent for one small feature in `js/script.js`. Choose one: a
light and dark mode switch, sections that open and close, a button that
copies your email, or the current year in the footer.

**Done when**

- [ ] The feature works in the browser, with no errors in the console
- [ ] Prompt in `docs/prompts.md`; committed and pushed

??? tip "Hint"

    The browser's developer tools have a Console tab. Errors from your
    script appear there, with the line number.

### Task 14 · Review it like it is yours

Because it is. Read every line of the three files. In `docs/review.md`,
write three things the code does that you now understand, and one thing
you had to look up. Then change something by hand, without the agent:
a colour, a heading, a spacing.

**Done when**

- [ ] `docs/review.md` has your notes
- [ ] `git log -p` shows your own change, in a commit of its own

??? tip "Hint"

    If a line makes no sense, ask the agent to explain *that line*, then
    check the explanation against the docs.

## Part E: Branches

### Task 15 · A feature branch

Add a new section to your CV, such as "Projects" or "Certificates", on a
branch of its own. Push the branch, open a pull request on GitHub, merge
it, and bring the result back to your local `main`.

**Done when**

- [ ] The branch has at least two commits
- [ ] GitHub shows the pull request as merged
- [ ] Your local `main` has the new section, and the branch is deleted
      locally and on GitHub

??? tip "Hint"

    This is the whole [GitHub Flow](../01-tools/github-flow.md): branch,
    commit, push, pull request, merge, pull.

### Task 16 · Resolve a conflict

Create a conflict on purpose, then resolve it. Make a branch that
changes your title line in `index.html`. Back on `main`, change the same
line differently and commit. Now merge the branch into `main`.

**Done when**

- [ ] Git reported a conflict, and you resolved it by editing the file
- [ ] No conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) remain
- [ ] `git log --oneline --graph` shows the two lines of work joining

??? tip "Hint"

    Read what Git prints. `git status` tells you which files are in
    conflict and what to do once they are fixed.

### Task 17 · A README that explains the project

Write `README.md`: what the project is, how it is organised, how to view
it locally, and which tools you used, including the AI agent.

**Done when**

- [ ] GitHub shows the README nicely formatted on the repository page
- [ ] Someone who has never seen the project understands it in a minute

??? tip "Hint"

    Markdown headings, lists and a code block for the folder tree are
    enough.

## Extra: Publish it on GitHub Pages

GitHub can host your site for free, straight from your repository.
This one comes with full instructions.

1. On your repository page on GitHub, open **Settings**, then **Pages**
   in the left menu.
2. Under **Build and deployment**, set **Source** to
   **Deploy from a branch**.
3. Set **Branch** to `main` and the folder to `/ (root)`, then click
   **Save**.
4. Wait a minute or two. The **Actions** tab shows a run called
   *pages build and deployment*; when it is green, the site is live.
5. Back in **Settings → Pages**, GitHub shows the address:
   `https://<your-username>.github.io/my-cv/`.
6. Add that link to your `README.md`, and to the repository's
   **About** box, then commit and push.

From now on, every push to `main` updates the site.

!!! tip "If the page shows a 404"

    Check that `index.html` is in the root of the repository, not in a
    folder, and that its name is all lowercase. Then wait another minute:
    the first deployment can be slow.

## Show your work

When every box is ticked, walk a peer or a mentor through your project
in five minutes:

- [ ] Show the live site, and the repository
- [ ] Explain one command from Part A and one permission from Part B
- [ ] Walk through your Git history: the branch, the pull request and the
      conflict
- [ ] Show one prompt, what the agent gave you, and what you changed
- [ ] Explain any line of your HTML, CSS or JavaScript they point at

[Build It Yourself](index.md){ .h-button }
