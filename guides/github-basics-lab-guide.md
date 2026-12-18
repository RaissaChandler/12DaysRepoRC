# GitHub Basics Lab Guide (Optional)

*The 12 Days of AI: Build Your Business by Christmas · with Noelle Russell*

**This lab is optional.** You can follow the whole challenge without it. If you have never used GitHub before, this guide walks you through the basics in about 15 to 20 minutes, so you can find and use the guides, prompts and skills for today's session.

You do not need to install anything, and you do not need an account just to read or download files. Everything here works in your web browser.

## What You Will Learn

1. What GitHub is and what a repository is
2. How to create a free GitHub account (optional)
3. How to open this public repo
4. How to read the README
5. How to download one file, or the whole repo as a ZIP
6. How to copy a prompt
7. Optional: making your own copy by forking and cloning
8. Optional: using a downloaded skill file with an AI assistant

## 1. What Is GitHub, and What Is a Repository?

**GitHub** is a website where people store and share files, most often the files behind websites, apps and projects. Anyone can look at a **public** project on GitHub without signing in.

A **repository** (people often shorten it to **repo**) is one project folder on GitHub. It holds files and folders, just like a folder on your computer. Our repo is called **12-days-of-ai**, and it holds:

- **guides/**: the participant guide, the Build Lab guide and this GitHub basics guide
- **prompts/**: every prompt from Days 1 to 6, written out in full
- **skills/**: The 12 AI Skills of Christmas, one SKILL.md file per skill
- **day-06/**: today's Day 6 homework and the Snapshot 06 · Nurture import links

A file ending in **.md** is a Markdown file. GitHub displays it as a nicely formatted page, with headings, lists and links. A file ending in **.pdf** is a PDF you can open or download.

**You're done with this part when** you can say, in your own words, that a repo is a project folder on GitHub.

## 2. Create a Free GitHub Account (Optional)

You only need an account if you want to star or fork the repo, or make your own copy to clone. Reading, copying and downloading all work without one.

1. Go to https://github.com/signup.
2. Follow the prompts to create your personal account. You can also choose to continue with Google.
3. When GitHub asks, verify your email address.
4. Choose a username you are happy to be known by. Your username is public.

**You're done when** you can sign in at https://github.com and see your profile picture in the top-right corner.

## 3. Open This Public Repo

1. Open the repo link shared in the community at https://skool.com/iloveai. The link is https://github.com/unitygirl/12-days-of-ai.
2. If the link does not open, go to https://github.com, type **12-days-of-ai** in the search box at the top, and look for the repo from Noelle Russell or AI Leadership Institute.
3. You will land on the repo's main page. Across the top you will see tabs such as **Code**. Below them is the list of files and folders.

**You're done when** you can see the folders **guides**, **prompts**, **skills** and **day-06** in the file list.

## 4. Read the README

The **README** is the file named README.md. GitHub shows it automatically below the file list on the repo's main page. It explains what the project is and how to use it.

1. On the repo's main page, scroll down below the list of files.
2. Read the README from top to bottom. It has a short folder index with links.
3. Click any link in the README to jump to that folder or file.

**You're done when** you have read the README and know which folder holds today's prompts.

## 5. Download a File

**A Markdown file (.md):**

1. In the file list, click a folder, for example **prompts**.
2. Click the file you want, for example **day-06-email-nurture-engine.md**.
3. To save it, click the **Download raw file** icon at the top right of the file view.
4. Or click **Raw** to see the plain file, then save the page from your browser.

**A PDF file:**

1. Open the **guides** folder and click the PDF you want.
2. Use the download option your browser shows for the PDF, and save it to your computer.

**You're done when** the file is saved on your computer and you can open it.

## 6. Download the Whole Repo as a ZIP

A ZIP file bundles every file in the repo into one download.

1. Go to the repo's main page (click **Code** in the tabs at the top if you are inside a folder).
2. Above the list of files, click the green **Code** button.
3. Click **Download ZIP**.
4. Find the ZIP file in your Downloads folder.
5. Unzip it: on Windows, right-click the file and choose **Extract All**; on a Mac, double-click it.
6. Open the unzipped folder. You will see the same folders as on GitHub.

A ZIP is a copy from the moment you downloaded it. If files are updated later, download it again to get the latest version.

**You're done when** you have an unzipped folder on your computer with guides, prompts, skills and day-06 inside.

## 7. Copy a Prompt

1. Open the **prompts** folder, then open the file for your day, for example **day-06-email-nurture-engine.md**.
2. Find the prompt you want. Each prompt sits inside a shaded box.
3. Hover over the top-right corner of the box and click the **Copy code to clipboard** icon. Or select the text inside the box and copy it.
4. Paste the prompt into your AI assistant.
5. Replace every [bracket] with your own details, and keep every other sentence as written.
6. Read what comes back like an editor. **AI drafts, you decide.**

**You're done when** your prompt is pasted into your AI assistant with your own details filled in.

## 8. Optional: Make Your Own Copy (Fork and Clone)

This part is optional. You do not need it to use the repo, and forking needs you to be signed in to a free GitHub account.

A **fork** is your own copy of this repo, saved in your GitHub account. Once you have a fork, it is your repo. You can edit your copy, save your filled-in prompts and keep your own notes, and nothing you do there changes the original.

A **clone** is a full copy of a repo that you download to your own computer with a free tool called Git. Unlike a ZIP download, a clone stays connected to the repo on GitHub, so you can pull down updates later with one command.

The simplest path is to fork the repo first, and then clone your fork. That way the copy on your computer belongs to your own repo.

**Step 1: Fork the repo into your own account**

1. Sign in to GitHub.
2. Go to the repo's main page.
3. In the top-right corner of the page, click **Fork**.
4. On the **Create a new fork** page, leave the repository name as **12-days-of-ai**, or give it a name you like.
5. Click **Create fork**. GitHub opens your new copy. At the top of the page you will see your username, followed by **12-days-of-ai**, and a note that it was forked from the original.

**Step 2: Check that Git is installed**

1. Open your terminal. On a Mac, open the **Terminal** app. On Windows, open **Git Bash**, which comes with Git.
2. Type git --version and press Enter.
3. If you see a version number, Git is installed. If you see an error, download Git for free from https://git-scm.com/downloads, install it, and then open a new terminal window.

**Step 3: Clone your fork to your computer**

1. Open your fork on GitHub (your username, followed by **12-days-of-ai**).
2. Above the list of files, click the green **Code** button.
3. Make sure **HTTPS** is selected, then click the copy icon next to the repo URL. The URL looks like https://github.com/YOUR-USERNAME/12-days-of-ai.git.
4. In your terminal, type git clone followed by a space, paste the URL, and press Enter. The command looks like this: `git clone https://github.com/YOUR-USERNAME/12-days-of-ai.git`
5. Wait for the download to finish. Git creates a folder named **12-days-of-ai** inside the folder your terminal is in.
6. Open that folder on your computer. You will see the same folders as on GitHub: guides, prompts, skills and day-06.

**Step 4: Get updates later**

1. In your terminal, move into the cloned folder by typing cd 12-days-of-ai and pressing Enter.
2. Type git pull and press Enter. Git downloads any changes that were added to your fork since your last update.
3. Your fork does not update itself from the original repo. If the original has new files, open your fork on GitHub and click **Sync fork**, then run git pull again on your computer.

If you only want the files and do not want to use Git, skip cloning. Downloading the ZIP in section 6 gives you the same files.

**Star (save the repo so you can find it again):**

1. Go to the repo's main page.
2. In the top-right corner of the page, click **Star**.
3. To find it later, open your stars page on GitHub.

**You're done when** you have your own fork, and, if you chose to clone, a **12-days-of-ai** folder on your computer, or you have decided to skip these extras.

## 9. Optional: Use a Downloaded Skill File with an AI Assistant

A SKILL.md file is a set of instructions for an AI assistant: what to do, a paste-ready prompt, an example and a responsible AI check.

1. Open the **skills** folder, then open the folder for the skill you want, for example **07-write-your-follow-up-emails**.
2. Open **SKILL.md**.
3. The simplest way: copy the paste-ready prompt from the file, paste it into your AI assistant, and fill in the [brackets].
4. If your AI assistant lets you upload or attach files, you can attach the SKILL.md file and ask it to follow the skill.
5. Some AI assistants can load SKILL.md files as saved skills. If yours does, follow its instructions for adding a skill.
6. Read the answer and the responsible AI check at the bottom of the skill. **AI drafts, you decide.**

**You're done when** you have run one skill and edited the result in your own voice.

## Quick Troubleshooting

- **The repo link does not open.** Check that the whole link was copied, or search GitHub for **12-days-of-ai**. If it still does not open, ask in the community at https://skool.com/iloveai.
- **I cannot find the README.** Go back to the repo's main page and scroll down below the file list.
- **I cannot find my download.** Check your browser's Downloads folder.
- **The copy icon is hard to find.** Select the text inside the prompt box with your mouse, then copy it.
- **GitHub looks a little different from this guide.** GitHub updates its pages from time to time. Look for the same names: **Code**, **Download ZIP**, **Star** and **Fork**.

## You're Done with This Lab When

- You can open the repo and read the README
- You have downloaded at least one file, or the whole repo as a ZIP
- You have copied one prompt into your AI assistant

Share your win in the community at https://skool.com/iloveai. AI drafts, you decide. 🚀
