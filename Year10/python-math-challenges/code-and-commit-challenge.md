# Python Maths Challenge

A short, independent challenge to practise Python fundamentals **and** basic Git/GitHub workflow.

> **Before you start — a note on getting stuck**
> This challenge is designed to make you think, so you *will* hit errors along the way — that's normal and expected.
> - Read the error message carefully — it usually tells you what's wrong and where.
> - Search online (official Python docs, Stack Overflow, etc.) if you're not sure how something works.
> - Ask a peer for help or a quick code review if you're stuck — explaining the problem out loud often helps too.

---

## What You're Building

A Python program that asks the user a series of maths questions, checks their answers, and prints a final score — stored in your own GitHub repository, coded entirely inside a GitHub Codespace.

---

## Step 1: Create Your GitHub Repository

Do this in your web browser.

1. Go to [https://github.com](https://github.com) and sign in.
2. Click the **+** icon (top right) → **New repository**.
3. Fill in the details:
   - **Repository name:** `python-maths-challenge` (or something similarly sensible)
   - **Description:** a short one-liner, e.g. "A simple maths quiz written in Python"
   - **Visibility:** Public (unless your teacher tells you otherwise)
   - Tick **Add a README file**
4. Click **Create repository**.
5. Confirm you can see your new repository page, with a `README.md` file listed.

---

## Step 2: Open a GitHub Codespace

⚠️ **All coding for this challenge must happen inside a Codespace — do not edit files directly in the GitHub web interface.** ⚠️

1. On your repository page, click the green **Code** button.
2. Select the **Codespaces** tab.
3. Click **Create codespace on main**.
4. Wait for the Codespace editor (a browser-based VS Code) to finish loading.

---

## Step 3: Build the Python Program

### 3.1 Create the file

In the Codespace file Explorer, create a new file in the root of the repository called:

```
maths_challenge.py
```

### 3.2 What your program must include

Your program needs to use **all** of the following:

| Feature | Used for |
|---|---|
| `input` | Getting the user's name and their answers |
| `print` | Displaying questions, messages, and results |
| a `list` | Storing your questions (and/or answers, or numbers) |
| a **user-defined function** | Asking a question, checking the answer, returning True/False |
| **f-strings** | Formatted output, e.g. including the user's name and score |

### 3.3 Suggested structure

Don't copy this directly — it's a guide, not a solution. Work out the actual code yourself.

- **Step A — Welcome and name input**
  Greet the user and ask for their name using `input`.

- **Step B — Define your questions**
  Create a `list` of questions — e.g. pairs of `(question_text, correct_answer)`, or just numbers you'll build questions from.

- **Step C — Define a function**
  Write a function such as `ask_question(...)` that:
  - prints/asks a question
  - takes the user's answer with `input`
  - checks if it's correct
  - returns `True` or `False`

- **Step D — Loop through the questions**
  Use a `for` loop to go through your list, call your function each time, and keep a running score.

- **Step E — Print a summary**
  Once the loop finishes, use an **f-string** to print a final message with the user's name and score, e.g. something like:
  `Well done, {name}! You scored {score} out of {total}.`

  

### 3.4 Extension ideas (optional — if you finish early)

- Add difficulty levels (easy/medium/hard questions).
- Use `random.randint()` to generate random maths questions.
- Store the user's answers in a list and print them all at the end.

### 3.5 Running your program

1. Open a terminal in Codespaces (**Terminal → New Terminal**, or `` Ctrl+` ``).
2. Run your program with:

   ```bash
   python maths_challenge.py
   ```

3. Test it a few times and check that **input, print, a list, a function, and f-strings** all appear somewhere in your code.

---

## Step 4: Update Your README

Open `README.md` inside Codespaces and edit it using Markdown. It should include at least:

- A title heading, e.g. `# Python Maths Challenge`
- A short description of what the program does
- A **Features** section with a bullet list
- A **How to Run** section with numbered steps and a fenced code block showing the run command
- A link to a Markdown cheat sheet: [https://www.markdownguide.org/cheat-sheet](https://www.markdownguide.org/cheat-sheet)

Keep it clear, concise, and focused on this program — no need for extra padding.

---

## Step 5: Invite Your Teacher as a Collaborator

Back in your browser, on the repository page:

1. Click **Settings**.
2. In the sidebar, go to **Collaborators** (or **Access → Collaborators**).
3. Confirm your password if prompted.
4. Click **Add people**.
5. Search for the username **`mrKingMRC`**.
6. Click to add/invite them as a collaborator.

Note: this sends an invitation — it isn't confirmed until your teacher accepts it.

---

## Step 6: Commit and Push Your Changes

Back in Codespaces, using the Source Control view:

1. **Stage your changes** — open Source Control (the branch icon in the sidebar), then stage `maths_challenge.py` and `README.md` (click the **+** next to each, or **Stage All Changes**).
2. **Commit** — write a meaningful commit message, e.g. `Add maths challenge program and update README`, then click **Commit**.
3. **Push** — click **Sync Changes** / **Push** (or **Publish Branch** if it's your first push) in the status bar.
4. Go back to your repository page in the browser, refresh, and confirm your new `maths_challenge.py` file and updated `README.md` are both visible there.

---

## Completion Checklist

- [ ] Repository created, with a `README.md`
- [ ] Codespace opened and used for **all** coding
- [ ] `maths_challenge.py` created, using `input`, `print`, a list, a user-defined function, and f-strings
- [ ] `README.md` updated with a title, description, Features section, How to Run section, and cheat sheet link
- [ ] `mrKingMRC` invited as a collaborator
- [ ] All changes committed and pushed to GitHub