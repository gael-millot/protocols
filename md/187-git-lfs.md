---
title: "Git LFS (Large File Storage)"
protocol: 187
revision: 0
date: 2026-12-09
category: "Git, documentation and publishing"
public: true
source: "https://data-version-control-db8a86.pages.pasteur.fr/#/git-lfs"
---

# Documentation

Git LFS: <https://git-lfs.com>

Source of this protocol: Git LFS part of the [Data Version Control Training](https://data-version-control-db8a86.pages.pasteur.fr/#/git-lfs) (pasteur access only).

See also <https://gitlab.pasteur.fr/data-management-platform/formation-users/data_version_control> (pasteur access only).

# Overview

- Easy to use.
- Available as a storage in the Pasteur **GitLab** instance.
- Data resides in the same repository as the code.
- Warning: access to the code implies access to the data. You can work around this with a bit of manual work, e.g., using submodules.
- To install Git LFS you need to go to <https://git-lfs.com>. For apt/deb: `sudo apt-get install git-lfs`.
- After you install Git LFS you need to run the command `git lfs install` once for each user account.

# Basic usage

- Decide the extension/names of the files you would like git lfs to track.
- Run the appropriate `git lfs track`:
  - `git lfs track "*.ext"` where `ext` is the extension of the files you want to track.
  - `git lfs track "*.docx"` would track Word docs for example.
  - `git lfs track` accepts several patterns at once, e.g. `git lfs track "*.png" "*.cast" "*.docx"`.
- The track command updates the `.gitattributes` file.
- Add files as you would do normally with `git add` (including the `.gitattributes` file).
- Push as usual the changes to origin: `git push`.

# Three ways to clone but skip the LFS files

1.  ```bash
    GIT_LFS_SKIP_SMUDGE=1 git clone SERVER-REPOSITORY
    ```

    or in Windows use the next two lines:

    ```
    set GIT_LFS_SKIP_SMUDGE=1
    git clone SERVER-REPOSITORY
    ```

2.  Set up the smudge filter in the global git file.

    ```bash
    git config --global filter.lfs.smudge "git-lfs smudge --skip -- %f"
    git config --global filter.lfs.process "git-lfs filter-process --skip"
    ```

3.  ```bash
    git lfs install --skip-smudge
    ```

# Cloning a repository with LFS files

- Before pulling, the files are text files containing a pointer (`cat data/panic.png`).
- Get all the files: `git lfs pull`
- Get specific file: `git lfs pull --include=filename`
- You can get back file versions with `git restore` or `git checkout`.

# Remarks

- Works only with Git LFS servers.
  - Already included by hosting providers like GitHub, GitLab, and Bitbucket.
  - For local use you need to set up your own server (currently no official way). Git LFS Folderstore used to be an option but it is not maintained.
- Ease of removing files from Git LFS depends on the provider.
- Removing a file permanently requires [rewriting history]{.mark}: the small pointer blobs are stripped from Git, then housekeeping unlinks the now-orphaned LFS objects.

# Removing a file from Git LFS in GitLab

1.  Find the blob id for the file you want to remove using `git ls-tree -r -l branch`
2.  Go to `Settings -> Repository -> Repository maintenance -> Remove blobs`
3.  Input the blob id in the text box.
4.  Verify that you indeed want to remove the object.
5.  Then go to `Settings -> General -> Advanced -> Run housekeeping`
6.  Checking the Quota you should see that the file was removed.

# Tutorial

## Requirements

We assume that you have already:

- installed git using the instructions: <http://git-scm.com>
- installed Git LFS using the instructions: <https://git-lfs.com>
- ran the command `git lfs install`.

## Setup

1.  Create a directory for the tutorial on your computer.

    ```bash
    mkdir data-version-control
    ```

2.  Clone the resources repository into it. The exercises copy the files they need from the resources directory.

    ```bash
    cd data-version-control
    git clone git@gitlab.pasteur.fr:data-management-platform/data-version-control/resources.git
    ```

3.  Create the working directory for this part of the tutorial and change to it.

    ```bash
    mkdir git-lfs
    cd git-lfs
    ```

4.  Go to <https://gitlab.pasteur.fr> and create a new repository named `lfs-example-1` (keep the README).

5.  Clone the repository you created to your local machine and change to the created directory.

    ```bash
    git clone git@gitlab.pasteur.fr:USERNAME/lfs-example-1.git
    cd lfs-example-1
    ```

## Example 1: new Git LFS repository

### Initialize the Git LFS repository

1.  Define what files we want lfs to track (the course plots are PNG images).

    ```bash
    git lfs track "*.png"
    ```

2.  Add the generated `.gitattributes` to git.

    ```bash
    git add .gitattributes
    ```

3.  Commit your changes.

    ```bash
    git commit -m "Add git lfs tracking for png files"
    ```

4.  Create a text file, e.g.:

    ```bash
    echo "example file content" > normal_file.txt
    ```

5.  Add the file you created to the index.

    ```bash
    git add normal_file.txt
    ```

### Add data to the LFS repository

1.  Create a subdirectory for our data called `data` and copy the plots and their metadata into it from the resources directory.

    ```bash
    mkdir data
    cp ../../resources/basic/*.png data/
    cp ../../resources/metadata/*.csv data/
    ```

2.  Add the files to our index.

    ```bash
    git add data
    ```

3.  List the current LFS files. Note that only the PNG images are listed: the CSV file is not tracked by Git LFS and is a normal git object.

    ```bash
    git lfs ls-files
    ```

### Inspect the pointer files

1.  Compare the file `data/panic.png` with the files in the index.

    ```bash
    git diff --cached data/panic.png
    ```

    The staged file is just a pointer:

    ```
    version https://git-lfs.github.com/spec/v1
    oid sha256:<hash of the file>
    size <file size in bytes>
    ```

2.  Check that what you see is indeed the info of the file.

    Get the sha256 hash of the file:

    ```bash
    shasum -a 256 data/panic.png
    ```

    The hash should start with `bd6ec887`, the value in the `oid` field of the pointer.

    Get the size of the file:

    ```bash
    stat data/panic.png
    ```

    The size should be 39376 bytes, the value in the `size` field of the pointer.

### Check that the data are in GitLab

1.  Check the Git LFS status.

    ```bash
    git lfs status
    ```

2.  Commit your changes.

    ```bash
    git commit -m "Add data files to repository"
    ```

3.  Push to the remote.

    ```bash
    git push
    ```

4.  Go to GitLab and check that your data are in the repository.

5.  Note that the PNG files in the data directory have an **LFS** tag, signifying that these files are managed by Git LFS. The CSV file does not.

### Replace a figure

The panic plot in `data` is wrong. The corrected version ships in the `update` directory of the resources directory.

1.  Replace the old panic plot by the corrected one and add it to the index.

    ```bash
    cp ../../resources/update/really_panic.png data/panic.png
    git add data/panic.png
    ```

2.  Compare the two pointers: the `oid` and the `size` changed.

    ```bash
    git diff --cached data/panic.png
    ```

3.  Commit and push the replacement.

    ```bash
    git commit -m "Replace the panic plot with the honest version"
    git push
    ```

### Clone the project

1.  Ensure that your current directory is `data-version-control/git-lfs`.

2.  Clone the project in a different directory, forcing Git LFS to skip downloading LFS files.

    ```bash
    GIT_LFS_SKIP_SMUDGE=1 git clone git@gitlab.pasteur.fr:USERNAME/lfs-example-1.git lfs-example-1a
    ```

### Data in the cloned project

1.  Enter the cloned project directory.

    ```bash
    cd lfs-example-1a
    ```

2.  Check that the PNG files in the repository are just the pointer versions of the files.

3.  List the files under lfs.

    ```bash
    git lfs ls-files
    ```

4.  Download the data for the `data/panic.png` file only.

    ```bash
    git lfs pull --include data/panic.png
    ```

5.  Now the contents of `panic.png` should be replaced by the actual image.

6.  Re-list the files under lfs and notice what changed.

## Example 2: migrating to LFS

1.  Start with a repository in which we already have commits with binary files.
2.  The goal is to migrate the old repository to Git LFS.
3.  Continue by forking the repository <https://gitlab.pasteur.fr/data-management-platform/data-version-control/lfs-import-demo> on GitLab.
4.  Remove fork relationship: `Settings -> General -> Advanced -> Remove fork relationship`

### Fork GitLab repository

![](img/187-git-lfs/image1.png){width="80%"}

### Use default options, just select namespace

![](img/187-git-lfs/image2.png){width="80%"}

### Remove fork relationship

![](img/187-git-lfs/image3.png){width="100%"}

### Check disk usage

Check the size of the forked repository in GitLab through `Settings -> Usage quotas`.

![](img/187-git-lfs/image4.png){width="100%"}

### Clone and get migration info

1.  Ensure that your current directory is `data-version-control/git-lfs`.

    ```bash
    cd ..
    ```

2.  Clone your fork of this repository.

    ```bash
    git clone git@gitlab.pasteur.fr:USERNAME/lfs-import-demo.git
    ```

3.  Enter the created directory.

4.  Look at the size of our repository.

    ```bash
    git count-objects -vH
    ```

5.  Ask git lfs to give us some info for migration.

    ```bash
    git lfs migrate info --everything --top=100
    ```

6.  Observe that the files proposed for migration are not all binary files.

7.  Keep only the binary file types.

    ```bash
    git lfs migrate info --everything --include='*.png,*.bin,*.cast,*.pdf,*.docx'
    ```

### Migrate and push changes

1.  Run the `git lfs migrate import` command with the same arguments.

    ```bash
    git lfs migrate import --everything --include='*.png,*.bin,*.cast,*.pdf,*.docx'
    ```

2.  Note that the current size of our repository has remained the same.

3.  Push the changes to GitLab (note that this changes the history of the repository).

    ```bash
    git push --force-with-lease --all
    ```

4.  Remove stale references.

    ```bash
    git reflog expire --expire=now --expire-unreachable=now --all
    ```

5.  Prune unreferenced objects.

    ```bash
    git gc --prune=now
    ```

6.  Check the size of the repository again.

7.  Remove unused files.

    ```bash
    git lfs prune
    ```

### Looking at the result on GitLab

1.  Looking at our project on GitLab, we see that binary files are now under LFS.
2.  The total storage (repository and LFS) is similar to the original size.
3.  Run housekeeping in GitLab: `Settings -> General -> Advanced -> Run Housekeeping`
4.  Check the quota. You can see that the repository itself is much smaller.
5.  Now we also have the option to get only the data we need from the repository.

## Example 3: Git LFS locks

### Clone the lock exercise repository

1.  Go back to the directory `data-version-control/git-lfs`.

2.  Clone the lock exercise repository.

    ```bash
    git clone git@gitlab.pasteur.fr:data-management-platform/data-version-control/lfs-locks-example.git
    ```

3.  Change to the created directory.

4.  In this repository, the `.png` files are tracked with Git LFS and marked lockable, while the `.bin` files are only tracked by Git LFS. Have a look at how it is declared.

    ```bash
    cat .gitattributes
    ```

5.  Do a long listing of the files in `data` (note that `star.png` is read only, while `original.bin` is not).

    ```bash
    ls -l data
    ```

### Add and lock your file

1.  Add your ornament: pick a number nobody else has taken and copy it from the resources directory.

    ```bash
    cp ../../resources/ornaments/ornament_07.png data/
    ```

2.  Add the file to the index, commit, and push your changes (you might need to run `git pull` first and then push).

    ```bash
    git add data/ornament_07.png
    git commit -m "Add my ornament"
    git push
    ```

3.  Lock your ornament before editing it (use your own ornament number throughout).

    ```bash
    git lfs lock data/ornament_07.png
    ```

4.  Look at the locks being held. Besides your own, `data/star.png` is locked by your instructor.

    ```bash
    git lfs locks
    ```

5.  Notice that `LOCKED_NORMAL.md` is marked lockable although it is not an LFS tracked file: it checks out read only just like the `.png` file.

### Try to push a file locked by someone else

1.  Get the ornaments your colleagues have added.

    ```bash
    git pull
    ```

2.  Force changes to one of the files you don't own (say, your neighbour's ornament). Lockable files check out read only, hence the `-f`.

    ```bash
    cp -f ../../resources/happy_ornament/ornament_08.png data/ornament_08.png
    ```

3.  Add to index, commit changes, and try to push.

    ```bash
    git add -A
    git commit -m "Colour my neighbour's ornament"
    git push
    ```

    The push is rejected: the file is locked in Git LFS by its owner.

### Push your own locked file and release the lock

1.  Undo the rejected change: the local commit disappears and your neighbour's file is restored.

    ```bash
    git reset --hard HEAD^
    ```

2.  Now colour your own ornament, the file you do hold the lock for.

    ```bash
    cp ../../resources/happy_ornament/ornament_07.png data/ornament_07.png
    ```

3.  Add to index, commit changes, and push your changes (you might need to run `git pull` first and then push).

    ```bash
    git add -A
    git commit -m "Colour my ornament"
    git push
    ```

4.  When you are done, release your lock.

    ```bash
    git lfs unlock data/ornament_07.png
    ```
