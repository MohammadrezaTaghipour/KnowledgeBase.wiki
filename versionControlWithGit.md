# Part 1: Thinking in Git

## Chapter 1: Introduction to Git
Simply put, **Git is a content tracker**. Given that notion, Git shares common principles of most version control systems. 
However, the distinct feature that makes Git unique among the variety of tools available today is that it is a distributed version control system.

### Git Components

![Two threads in contention for the same resources, causing a deadlock](images/gitComponents.jpg)

When you are working with Git, a typical setup includes a **Git server** and **Git clients**.
The Git server and clients work as follows:
- Git server: A Git server enables you to collaborate more easily because it ensures the availability of a central and reliable source of truth for the repositories you will be working on. 
A Git server is also where your remote Git repositories are stored; as common practice goes, the repository has the most up-to-date and stable source of your projects.
- Git clients: Git clients interact with your local repositories, and you are able to interact with Git clients via the Git command line or the Git GUI tools. 
When you install and configure a Git client, you will be able to access the remote repositories, work on a local copy of the repository, and push changes back to the Git server.

### Git Characteristics

- Git stores revision changes as snapshots

  The very first concept to unlearn is the way Git stores multiple revisions of a file
  that you are working on. Unlike other version control systems, Git does not track
  revision changes as a series of modifications, commonly known as deltas; instead,
  it takes a snapshot of changes made to the state of your repository at a specific
  point in time. In Git terminology this is known as a commit. Think of this as
  capturing a moment in time, as through a photograph.

- Git is enhanced for local development

In Git, you work on a copy of the repository on your local development machine.
This is known as a local repository, or a clone of the remote repository on a Git
server. **Your local repository will have the resources and the snapshots of the
revision changes made on those resources all in one location**. Git terms these
collections of linked snapshots repository commit history, or repo history for short.
This allows you to work in a disconnected environment since Git does not need
a constant connection to the Git server to version-control your changes.    

- Git is definitive

Definitive means the git commands are explicit. Git waits for you to provide
instructions on what to do and when to do it. For example, **Git does not automatically
sync changes from your local repository to the remote repository, nor does
it automatically save a snapshot of a revision to your local repo history**. Every
action requires your explicit command or instruction to tell Git what is required,
including adding new commits, fixing existing commits, pushing changes from
your local repository to the remote repository, and even retrieving new changes
from the remote repository. In short, you need to be intentional with your
actions. This also includes letting Git know which files you intend to track, since
**Git does not automatically add new files to be version-controlled**.

- Git is designed to bolster nonlinear development

Git allows you to **ideate and experiment with various implementations of features**
for viable solutions to your project by enabling you to diverge and work in
parallel along the main, stable codebase of your project. This methodology, called
branching, is a very common practice and ensures the integrity of the main
development line, preventing any accidental changes that may break it.

**TIP -** In Git, the concept of branching is considered lightweight and inexpensive because a branch in Git is just a pointer to the latest commit in a series of linked commits.
For every branch you create, Git keeps track of the series of commits for that branch. 
You can switch between branches locally. Git then restores the state of the project to the most recent moment when the snapshot of the specified branch was created.

### The Git Command Line
The git commands understand both “short” and “long” options. For example, the git commit command treats the following examples equivalently:


```config
$ git commit -m "Fix a typo."
$ git commit --message="Fix a typo."
```

You can create a commit summary and detailed message for the summary by using the -m option multiple times:

```config
$ git commit -m "Summary" -m "Detail of Summary"
```

Finally, you can separate options from a list of arguments via the bare double dash convention. 
For instance, use the double dash to contrast the control portion of the command line from a list of operands, such as filenames:

```config
$ git diff -w main origin -- tools/Makefile
```

### Preparing to Work with Git
Git requires your name and email address before you make your first commit in your repository.
The identity you supply then shows as the **commit author**, baked in with other snapshot metadata. You can save your identity in
a configuration file using the **git config** command:

```config
$ git config user.name "Jon Loeliger"
$ git config user.email "jdl@example.com"
```
You can also specify your identity by supplying your name and email address to the GIT_AUTHOR_NAME and GIT_AUTHOR_EMAIL **environment variables**, respectively. 
If set, these variables will override all configuration settings.

#### Working with a Local Repository

Creating an Initial Repository

To convert ~/my_website into a Git repository, run git init. Here we provide the
option -b followed by a default branch named main:

```config
$ mkdir ~/my_website
$ cd ~/my_website
$ echo 'My awesome website!' > index.html
$ git init -b main
        
// Initialized empty Git repository in ../my_website/.git/
```
**TIP -** You can initialize a completely empty directory or an existing directory full of files. In either case, the process of converting the directory into a Git repository is the same.

The git init command creates a **hidden directory called .git** at the root level of your project.
All revision information along with supporting metadata and Git extensions are stored in this top-level, hidden .git folder.

Git considers ~/my_website to be the working directory. This directory contains the current version of files for your website.
When you make changes to existing files or add new files to your project, Git records those changes in the hidden .git folder.

![Two threads in contention for the same resources, causing a deadlock](images/initialRepo.jpg)

##### Adding a file to your repository
Up to this point, you have only created a new Git repository. In other words, this Git
repository is empty. Although the file index.html exists in the directory ~/my_website,
to Git, this is the working directory, a representation of a scratch pad or directory
where you frequently alter your files.

When you have finalized changes to the files and want to deposit those changes into
the Git repository, you need to explicitly do so by using the git add file command:

```config
$ git add index.html
```

Running the git status command reveals this in-between state of index.html:
```config
$ git status

On branch main
No commits yet
Changes to be committed:
(use "git rm --cached <file>..." to unstage)
  new file: index.html
```
you commit the file, it becomes part of the repository commit history. Every time you make a commit, Git records
several other pieces of metadata along with it, most notably the commit log message
and the author of the change:

```config
$ git commit -m "Initial contents of my_website"

[main (root-commit) c149e12] initial contents of my_website
1 file changed, 1 insertion(+)
create mode 100644 index.html
```

The difference between git add and git commit is much like you organizing a group of schoolchildren in a preferred order to get the perfect classroom photograph: git add does the organizing, whereas git commit takes the snapshot:

![Two threads in contention for the same resources, causing a deadlock](images/addStageCommit.jpg)




## Chapter 2: Foundational Concepts 


# Part 2: Fundamentals of Git

## Chapter 3: Branches 

## Chapter 4: Commits

## Chapter 5: File Management and Index

## Chapter 6: Merges


# Part 3: Intermediate Skills 

## Chapter 8: Finding Commits 

## Chapter 9: Altering Commits

## Chapter 10: The Stash and the Reflog