# Lab: Git Fundamentals

## Git Practice

This week we will go through a very simple git workflow to get you familiar with the process and to confirm that your toolchain works for future assignments.

### Initial `main` Branch Development

1. Make sure that you have git installed, ssh keys configured, and your Duke GitLab account is setup, as detailed in the [first lab](https://gitlab.oit.duke.edu/MedTechPrototyping/medtech-skill-overview/-/blob/main/lab/Software-Install-Tutorials.md?ref_type=heads#git-version-control).
1. Create a **fork** (:warning: not a clone :warning:) of this project.
1. Clone your forked (:warning: not the parent you forked from:warning:) repository to your laptop, which contains the default `README.md` file to your laptop.

### Working on a Branch (Local)

1. Switch to the `about_me` branch.
1. Edit `AboutMe.md` to replace all of the `FILL_ME_IN` placeholders with your own information.
1. Add and commit these text changes with a meaningful commit message.
1. Add and commit a new image file named `fun_picture.png` in a directory called `images/` to complete that section of the `AboutMe.md` file.
1. Push this updated branch to the remote of your GitLab repository.  
1. Confirm that you see your changes on the GitLab website.


### Merge Request Time!

1. Create a new Merge Request on the GitLab to merge the `about_me` branch into the `main` branch.  
    * Assign the Merge Request to yourself.
    * You do not need a Reviewer.
    * You do **not** want to *squash* or *rebase* your branch commits
    * You do not want to delete the source branch.
1. Make sure that the GitLab CI script passes.
1. Approve your Merge Request on the GitLab website and `Merge` your `about_me` branch into `main`.
1. Checkout the `main` branch on your laptop and pull the latest changes from the GitLab server.
1. Confirm that you can see the updated `AboutMe.md` file in your `main` branch, along with its associated commit in your git commit history.

### Create an Annotated Tag

1. On `main`, create an annotated tag for this commit associated with your merged `about_me` branch called `v1.0.0`, with the message `"include the about me info"`.
1. Push this annotated tag to the GitLab server.
1. Confirm that you can see your latest commit and tag on the GitLab website.

### Fix a Merge Conflict (Locally)

1. Inspect the contents of `AboutDrPalmeri.md' in `main`.
1. Switch to the `about_dr_p` branch, and look at the content (slightly different) of `AboutDrPalmeri.md`.
1. Switch back to the `main` branch, and merge the `about_dr_p` branch into `main`.
    * You will be told that there is a `Merge Conflict`:

    ```text
    $ git merge about_dr_p
    CONFLICT (content): Merge conflict in AboutDrPalmeri.md
    Automatic merge failed; fix conflicts and then commit the result.
    ```

    * `git status` will show you the files that are in conflict, and what your next likely steps will be to resolve this conflict:

    ```text
    $ git status
    Your branch is up to date with 'origin/main'.

    You have unmerged paths.
    (fix conflicts and run "git commit")
    (use "git merge --abort" to abort the merge)

    Unmerged paths:
    (use "git add <file>..." to mark resolution)
            both modified:   AboutDrPalmeri.md

    no changes added to commit (use "git add" and/or "git commit -a") 
    ```

1. Open `AboutDrPalmeri.md` in your text editor, and inspect the `<<<<<<<`, `=======`, and `>>>>>>>` markers that indicate the conflicting lines.
1. Keep the version of the conflicting line that is in `main`, and delete the line that was incoming from `about_dr_p`.
1. Be sure to delete the `<<<<<<<`, `=======`, and `>>>>>>>` markers (lines).
1. Add and commit this merge conflict resolution.
1. Create an annotated tag called `v1.0.1` with the message `"fix Dr. P's age"`.
1. Push your latest version of `main` and the new tag to the GitLab server.

## What to Submit

Your fork of this GitLab repository will be running a CI script that will be checking for the following:

* The existence of the added `images/fun_picture.png` file.
* The existence of the `v1.0.0` annotated tag with your `AboutMe.md` file.
* The correct content of `AboutDrPalmeri.md` in the `v1.0.1` annotated tag.

1. Go to the `Build -> Pipelines` page of your GitLab repository.
1. Take a screenshot of the latest pipeline that shows all of the tests passing.  
1. Submit this screenshot to Gradescope assignment.