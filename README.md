# Lab: Git Fundamentals

## Quiz

Be sure to complete the quiz on Canvas before starting this lab.

## Git Practice

This week we will go through a very simple git workflow to get you familiar with the process and to confirm that your toolchain works for future assignments.

### Initial `main` Branch Development

1. Make sure that you have git installed, ssh keys configured, and your Duke GitLab account is setup, as detailed in the [first lab](https://gitlab.oit.duke.edu/MedTechPrototyping/medtech-skill-overview/-/blob/main/lab/Software-Install-Tutorials.md?ref_type=heads#git-version-control).
2. Create a **fork** (:warning: not a clone :warning:) of this project: https://gitlab.oit.duke.edu/kits/BME-590L-001-F24/git-fundamentals-lab-f24
3. Clone your forked (:warning: not the parent :warning:) repository to your laptop, which contains the default `README.md` file to your laptop.
4. Create a new file in your repository called `AboutMe.md` (exact name, including CamelCase) and add the content below, substituting your information for the sections in ALL CAPS:

```markdown
# Git Practice
### My Name (Net ID)
ENTER YOUR NAME HERE (NET ID HERE)

### Favorite Food
ENTER YOUR FAVORITE FOOD HERE

### Diet Allergies / Preferences
ENTER ANY DIET ALLERGIES / PREFERENCES HERE
```

5. Commit your changes to the `AboutMe.md` file with the following commit message:

```text
Tell Dr. Palmeri about me to help plan a fun off-campus dinner.
```

6. Push your commit to the GitLab server (remote).  Confirm that you see your changes on the GitLab website.
7. Create a new file in your repository called `grade.csv` and add the following content:

```csv
numerical_grade,letter_grade
100.0,A+
```

8. Add and commit this new file with the following commit message:

```text
Add my desired grade for this class.
```

9. Create an annotated tag for this commit called `v1.0.0`, with the message `"first annotated tag"`.
10. Push this new commit and its associated tag to the GitLab server.
11. Confirm that you can see your latest commit and tag on the GitLab website.

### Lets Use a Branch!

12. Create a new branch locally called `develop` and check it out.
13. Create a new file in this branch called `color.txt` and edit that file to contain the name of your favorite color.
14. Add and commit this new file, adding a meaningful commit message.
15. Push this new commit on the `develop` branch to the GitLab server.

### Merge Request Time!

14. Create a new Merge Request on the GitLab to merge the `develop` branch into the `main` branch.
15. Approve your Merge Request on the GitLab website and `Merge` your `develop` branch into `main`.  You do **not** want to *squash* or *rebase* your branch commits.
16. Checkout the `main` branch on your laptop and pull the latest changes from the GitLab server. 
17. Confirm that you can see `color.txt` in your `main` branch, along with its associated commit in your git commit history.

### Local Development Branch and Merge

18. Create a new branch called off of main called `bugfix` and check it out.
19. Rename `color.txt` to `food.txt` using the [`git mv`](https://git-scm.com/docs/git-mv) command.
20. Edit the contents of `food.txt` to contain your favorite food instead of your favorite color.
21. Add and commit this change with a meaningful commit message.
22. Checkout the `main` branch and merge your `bugfix` branch into `main`.
23. Create an annotated tag for this commit called `v2.0.0`, with the message `"grade this version!"`.
24. Push your latest `main` branch and the latest annotated tag to the GitLab server.
25. Confirm that you can see your latest commit and tag on the GitLab website.  You should **not** see your `bugfix` branch on the GitLab website, as it was only used locally on your laptop.

### Check out your old annotated tag

26. You can checkout `v1.0.0` of your git history using the following command:

```sh
$ git checkout v1.0.0
```

27. After doing this, confirm that you can no longer see either the `color.txt` or `food.txt` files.
28. Once you confirm this, you can checkout the latest version of `main` using `git checkout main`.

## What to Submit

Submit screenshots that were taken at the steps specified above to the Gradescope assignment.