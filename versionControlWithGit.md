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