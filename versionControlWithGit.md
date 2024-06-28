# Part 1: Thinking in Git

## Chapter 1: Introduction to Git

Simply put, **Git is a content tracker**. Given that notion, Git shares common principles of most version control
systems.
However, the distinct feature that makes Git unique among the variety of tools available today is that it is a
distributed version control system.

### Git Components

![Two threads in contention for the same resources, causing a deadlock](images/gitComponents.jpg)

When you are working with Git, a typical setup includes a **Git server** and **Git clients**.
The Git server and clients work as follows:

- Git server: A Git server enables you to collaborate more easily because it ensures the availability of a central and
  reliable source of truth for the repositories you will be working on.
  A Git server is also where your remote Git repositories are stored; as common practice goes, the repository has the
  most up-to-date and stable source of your projects.
- Git clients: Git clients interact with your local repositories, and you are able to interact with Git clients via the
  Git command line or the Git GUI tools.
  When you install and shellure a Git client, you will be able to access the remote repositories, work on a local copy
  of the repository, and push changes back to the Git server.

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

**TIP -** In Git, the concept of branching is considered lightweight and inexpensive because a branch in Git is just a
pointer to the latest commit in a series of linked commits.
For every branch you create, Git keeps track of the series of commits for that branch.
You can switch between branches locally. Git then restores the state of the project to the most recent moment when the
snapshot of the specified branch was created.

### The Git Command Line

The git commands understand both “short” and “long” options. For example, the git commit command treats the following
examples equivalently:

```shell
$ git commit -m "Fix a typo."
$ git commit --message="Fix a typo."
```

You can create a commit summary and detailed message for the summary by using the -m option multiple times:

```shell
$ git commit -m "Summary" -m "Detail of Summary"
```

Finally, you can separate options from a list of arguments via the bare double dash convention.
For instance, use the double dash to contrast the control portion of the command line from a list of operands, such as
filenames:

```shell
$ git diff -w main origin -- tools/Makefile
```

### Preparing to Work with Git

Git requires your name and email address before you make your first commit in your repository.
The identity you supply then shows as the **commit author**, baked in with other snapshot metadata. You can save your
identity in
a shelluration file using the **git shell** command:

```shell
$ git shell user.name "Jon Loeliger"
$ git shell user.email "jdl@example.com"
```

You can also specify your identity by supplying your name and email address to the GIT_AUTHOR_NAME and GIT_AUTHOR_EMAIL
**environment variables**, respectively.
If set, these variables will override all shelluration settings.

### Working with a Local Repository

Creating an Initial Repository

To convert ~/my_website into a Git repository, run git init. Here we provide the
option -b followed by a default branch named main:

```shell
$ mkdir ~/my_website
$ cd ~/my_website
$ echo 'My awesome website!' > index.html
$ git init -b main
        
Initialized empty Git repository in ../my_website/.git/
```

**TIP -** You can initialize a completely empty directory or an existing directory full of files. In either case, the
process of converting the directory into a Git repository is the same.

The git init command creates a **hidden directory called .git** at the root level of your project.
All revision information along with supporting metadata and Git extensions are stored in this top-level, hidden .git
folder.

Git considers ~/my_website to be the working directory. This directory contains the current version of files for your
website.
When you make changes to existing files or add new files to your project, Git records those changes in the hidden .git
folder.

![Two threads in contention for the same resources, causing a deadlock](images/initialRepo.jpg)

#### Adding a file to your repository

Up to this point, you have only created a new Git repository. In other words, this Git
repository is empty. Although the file index.html exists in the directory ~/my_website,
to Git, this is the working directory, a representation of a scratch pad or directory
where you frequently alter your files.

When you have finalized changes to the files and want to deposit those changes into
the Git repository, you need to explicitly do so by using the git add file command:

```shell
$ git add index.html
```

Running the git status command reveals this in-between state of index.html:

```shell
$ git status

        On branch main
        No commits yet
        Changes to be committed:
        (use "git rm --cached
<file>..." to unstage)
    new file: index.html
```

you commit the file, it becomes part of the repository commit history. Every time you make a commit, Git records
several other pieces of metadata along with it, most notably the commit log message
and the author of the change:

```shell
$ git commit -m "Initial contents of my_website"

        [main (root-commit) c149e12] initial contents of my_website
        1 file changed, 1 insertion(+)
        create mode 100644 index.html
```

The difference between git add and git commit is much like you organizing a group of schoolchildren in a preferred order
to get the perfect classroom photograph: git add does the organizing, whereas git commit takes the snapshot:

![Two threads in contention for the same resources, causing a deadlock](images/addStageCommit.jpg)

#### Viewing your commits

The git log command yields a **sequential** history of the individual commits within the repository:

```shell
$ git log

        commit 521edbe1dd2ec9c6f959c504d12615a751b5218f (HEAD -> main)
        Author: Jon Loeliger
<jdl@example.com>
        Date: Mon Jul 4 12:01:54 2022 +0200
        Convert to HTML

        commit c149e12e89a9c035b9240e057b592ebfc9c88ea4
        Author: Jon Loeliger <jdl@example.com>
        Date: Mon Jul 4 11:58:36 2022 +0200
        Initial contents of my_website
```

You can also provide the --oneline switch to list a summarized commit ID number along with the commit message:

```shell
$ git log --oneline

        521edbe (HEAD -> main) Convert to HTML
        c149e12 Initial contents of my_website
```

If you want to see more detail about a particular commit, use the git show command with a commit ID number:

```shell
$ git show c149e12e89a9c035b9240e057b592ebfc9c88ea4

        commit c149e12e89a9c035b9240e057b592ebfc9c88ea4
        Author: Jon Loeliger
<jdl@example.com>
        Date: Mon Jul 4 11:58:36 2022 +0200

        Initial contents of my_website

        diff --git a/index.html b/index.html
        new file mode 100644
        index 0000000..6331c71
        --- /dev/null
        +++ b/index.html
        @@ -0,0 +1 @@
        +My awesome website!
```

**TIP -** If you run git show without an explicit commit number, it simply shows the details of the HEAD commit, in our
case, the most recent one.

#### Viewing commit differences

You will need to recall the commit ID numbers and run the git diff command:

```shell
$ git diff c149e12e89a9c035b9240e057b592ebfc9c88ea4 \
        521edbe1dd2ec9c6f959c504d12615a751b5218f

        diff --git a/index.html b/index.html
        index 6331c71..8cfcb90 100644
        --- a/index.html
        +++ b/index.html
        @@ -1 +1,5 @@
        -My awesome website!
        +
<html>
    +
    <body>
        My website is awesome!
        +
    </body>
    +
</html>
```

#### Removing and renaming files in your repository

```shell
$ cd ~/my_website
$ ls
index.html adverts.html

$ git rm adverts.html
rm 'adverts.html'

$ git commit -m "Remove adverts html"
[main 97ff70a] Remove adverts html
1 file changed, 0 insertions(+), 0 deletions(-)
delete mode 100644 adverts.html
```

**TIP -** Just as with git add, with git rm we are not directly deleting the file; instead, we are changing what is
tracked: the deletion or addition of a file.

You can rename a file indirectly by using a combination of the git rm and git add commands, or you can rename the file
more quickly and directly with the command git mv. Here’s an example of the former:

```shell
$ mv foo.html bar.html
$ git rm foo.html
rm 'foo.html'

$ git add bar.html
```

Here’s the same operation performed with git mv:

```shell
$ git mv foo.html bar.html
```

### Working with a Shared Repository

#### Making a local copy of the repository

![Two threads in contention for the same resources, causing a deadlock](images/clone.jpg)

You can create a complete copy, or a clone, of a repository using the git clone command.
This is how you collaborate with other people, making changes on the same files and keeping in sync with changes from
other versions of the same repository.

```shell
$ cd ~

$ git clone https://git-hosted-server.com/some-dir/my_website.git new_website
Cloning into 'new_website'...
remote: Enumerating objects: 2, done.
remote: Counting objects: 100% (2/2), done.
remote: Compressing objects: 100% (103/103), done.
remote: Total 125 (delta 45), reused 65 (delta 18), pack-reused 0
Receiving objects: 100% (125/125), 1.67 MiB | 4.03 MiB/s, done.
Resolving deltas: 100% (45/45), done.
```

### Configuration Files

Git shelluration files are all simple text files in the style of .ini files.
The shelluration files are used to store preferences and settings used by multiple git commands.

Hierarchy of shelluration files

![Two threads in contention for the same resources, causing a deadlock](images/gitshellhierarchy.jpg)

- .git/shell

Repository-specific shelluration settings manipulated with the --file option or by default. You can also write to this
file with the --local option. These settings have the highest precedence.

- ~/.gitshell

User-specific shelluration settings manipulated with the --global option.

- /etc/gitshell

System-wide shelluration settings manipulated with the --system option if you have proper Unix file write permissions
on the gitshell file.
These settings have the lowest precedence. Depending on your installation, the system settings file might be somewhere
else (perhaps in /usr/local/etc gitshell) or may be absent entirely.

For example, to store an author name and email address that will be used on all the
commits you make for all of your repositories, shellure values for user name and
user.email in your $HOME/.gitshell file using **git shell --global**:

```shell
$ git shell --global user.name "Jon Loeliger"
$ git shell --global user.email "jdl@example.com"
```

If you need to set a **repository-specific** name and email address that would override a
--global setting, simply **omit** the --global flag or use the **--local** flag to be explicit:

```shell
$ git shell user.name "Jon Loeliger"
$ git shell user.email "jdl@special-project.example.org"
```

You can use git shell -l (or the long form --list) to list the settings of all the
variables collectively found in the complete set of shelluration files:

```shell
# Make a brand-new, empty repository
$ mkdir /tmp/new
$ cd /tmp/new
$ git init

# Set some shell values
$ git shell --global user.name "Jon Loeliger"
$ git shell --global user.email "jdl@example.com"
$ git shell user.email "jdl@special-project.example.org"

$ git shell -l
user.name=Jon Loeliger
user.email=jdl@example.com
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
user.email=jdl@special-project.example.org
```

If you need to remove a setting from the shelluration files, use the --unset option
together with the correct shelluration files flag:

```shell
$ git shell --unset --global user.email
```

#### Configuring an alias

Git aliases allow you to substitute common but complex git commands that you
type frequently with simple and easy-to-remember aliases. This also saves you the
hassle of remembering or typing out those long commands, and it saves you from the
frustration of running into typos:

```shell
$ git shell --global alias.show-graph  'log --graph --abbrev-commit --pretty=oneline'
```

## Chapter 2: Foundational Concepts

### Repositories

A Git repository is simply a **key–value pair database** containing all the information needed to retain and manage the
revisions and history of files in a project.
A Git repository retains **a complete copy of the entire project** throughout its lifetime.
However, unlike most other version control systems, the Git repository provides not only a complete working copy of all
the files stored in the project but **also a copy of the repository** (key–value pair database) itself with which to
work.

Within a repository, Git maintains two primary data structures: the object store and the index.
All of this repository data is stored at the root of your working directory in the hidden subdirectory named .git.

![Git repository](images/gitRepo.jpg)

#### Git Object Store

It contains your **original data files** and **all the log messages**, **author information**, **dates**, and other
information required to **rebuild or restore** any version or branch of the project to a **specific state in time**.

Git places only four types of objects in the object store: blobs, trees, commits,
and tags. These four **atomic objects form** the foundation of Git’s higher-level data
structures:

- **Blobs**: Each version of a file is represented as a blob. A blob holds a file’s data but does not
  contain any metadata about the file or even its name.

- **Trees**: A tree object represents one level of directory information. It records blob identifiers, pathnames, and a
  bit of metadata for all the files in one directory. It can also
  recursively reference other (sub)tree objects and thus build a complete hierarchy of files and subdirectories. It
  lists files and subtrees by including their name
  and an identifier for the Git object they represent (either a blob OID or another tree for subdirectories).

- **Commits**: A commit object holds metadata for each change introduced into the repository,
  including the author, committer, commit date, and log message.
  Each commit **points to a tree object** that captures, in one complete snapshot, the state of the repository **at the
  time the commit was performed**.

- **Tags**: A tag object assigns an yet presumably human-readable name to a specific object,
  usually a commit. 9da581d910c9c4ac93557ca4859e767f5caf5169 refers to an
  exact, well-defined commit, but a more familiar tag name like Ver-1.0-Alpha might make more sense!

**TIP -** The four objects in the object store are **immutable**.

#### Index

The index stores binary data and is private to your repository. The content of the
index is temporary and describes the structure of the entire repository at a specific
moment in time. More specifically, it provides a cached representation of all the blob
objects that reflects the current state of the project you are working on.

The information in the index is transitory, meaning it’s a dynamic stage between your
project’s working directory (filesystem) and the repository’s object store (repository
commit history). As such, the index is also called the staging directory.

![Git repository](images/stagingDirectory.jpg)

Here’s how it works. As a software engineer, you usually add, delete, or edit a file or a
set of files. These are changes that affect the current state of the repository.
Next, you will need to execute the git add command to stage these changes in the index.
Then the index keeps records of those changes and keeps them safe until you are ready to commit them. Git also allows
you to remove changes recorded in the index.

#### Content-Addressable Database

Git is also described as a content-addressable storage system. This is because the
object store is organized and implemented to store key–value pairs of each object it
generates under the hood when you are version-controlling your project. Each object
in the object store is associated with a unique name produced by **applying SHA1 to
the content of the object**, yielding a SHA1 hash value.

Git uses **the complete content of an object to generate the SHA1 hash value**. This hash
value is believed to be effectively unique to that particular content at a specific state in
time, thus the SHA1 hash is used as a sufficient index or name for that object in Git’s
object store. **Any tiny change to a file causes the SHA1 hash to change, causing the
new version of the file to be indexed separately**.

Git users use the terms SHA1, hash, and sometimes object ID interchangeably.

#### Git Tracks Content

Based on what we learned earlier, it will help you understand the inner mechanics of Git if you think of Git as a
content tracking system.

Git’s content tracking is manifested in two critical ways that differ fundamentally from almost all other version
control systems:

- First, First, Git’s object store is based on the **hashed computation of the contents of its
  objects**, **not on the file or directory names** from the user’s original file layout.

- Second, Git’s internal database efficiently stores every version of every file, not
  their differences as files go from one revision to the next.

Second, Git’s internal database efficiently stores every version of every file, not
their differences as files go from one revision to the next.

If two separate files have exactly the same content, whether in the same or different
directories, Git stores only a single copy of that content as a blob within the object
store. Git computes the hash code of each file only according to its content, determines
that the files have the same SHA1 values and thus the same content, and places
the blob object in the object store indexed by that SHA1 value. Both files in the
project, regardless of where they are located in the user’s directory structure, use that
same object for content.

Because Git uses the hash of a file’s complete content as the name for that file, it must
operate on each complete copy of the file. It cannot base its work or its object store
entries on only part of the file’s content or on the differences between two revisions
of that file. Using the earlier example of two separate files having exactly the same
content, if one of those files changes, Git computes a new SHA1 for it, determines
that it is now a different blob object, and adds the new blob to the object store. The
original blob remains in the object store for the unchanged file to use.

For this reason, your typical view of a file that has revisions and appears to progress
from one revision to another revision is simply an artifact. Git computes this history
as a set of changes between different blobs with varying hashes, rather than storing a
filename and a set of differences directly.

![Blob object](images/blobObject.jpg)

#### Pathname Versus Content

As with many other version control systems, Git needs to maintain an explicit list
of files that form the content of the repository. However, this need not require that
Git’s manifest be based on filenames. Indeed, Git treats the name of a file as a piece of
data that is distinct from the contents of that file. In this way, it separates index from
data in the traditional database sense. It may help to look at Table 2-1, which roughly
compares Git to other familiar systems.

![Database comparison](images/dbComparision.jpg)

The names of files and directories come from the underlying filesystem, but Git does
not really care about the names. Git merely records each pathname and makes sure it
can accurately reproduce the files and directories from its content, which is indexed
by a hash value. **This set of information is stored in the Git object store as the tree object**.

When Git needs to create a working directory, it says to the filesystem, “Hey! I have
this big blob of data that is supposed to be placed at pathname path/to/directory/file.
Does that make sense to you?” The filesystem is responsible for saying, “Ah, yes, I
recognize that string as a set of subdirectory names, and I know where to place your
blob of data! Thanks!”

![Database comparison](images/treeObject.jpg)

#### Packfiles

Next, let’s look at how Git stores the blob and tree objects in its object store. If you’re
following closely, you might think that Git is implementing an inefficient method to
store the complete content of every version of every file directly in its object store.
Even if Git compresses the files, it is still inefficient to have the **complete content of
different versions of the same file**. For instance, what if we only add, say, one line to a
file? Git will still store the complete content of both versions.

Luckily, that’s not how Git internally stores the objects in its database. Instead, Git
uses a more efficient **storage mechanism called packfiles**. Git uses zlib, a free software
library that implements the DEFLATE algorithm to compress each object prior to
storing it in its object store.

### Visualizing the Git Object Store

let’s discuss how Git objects fit and work together to form a complete system:

- The blob object is at the “bottom” of the data structure; it references no other Git
  objects and is referenced only by tree objects. It can be considered a leaf node in
  relation to the tree object. In the figures that follow, each blob is represented by a
  rectangle.

- Tree objects point to blobs and possibly to other trees as well. Any given tree
  object might be pointed at by many different commit objects. Each tree is represented
  by a triangle. In Chapter 15, we will learn how a tree object can also point
  to a commit object, but for now, we will keep it simple.

- A circle represents a commit. A commit points to one particular tree that is
  introduced into the repository by the commit.

- Each tag is represented by a parallelogram. Each tag can point to, at most, one
  commit.

The branch is not a fundamental Git object, yet it plays a crucial role in naming commits. Each branch is pictured as a
rectangle:

![Git objects](images/gitObjects.jpg)

Now let’s make things a bit more complicated. Let’s leave the original two files as is,
adding a new subdirectory with one file in it. The resulting object store looks like
Figure 2-6:

![Git objects](images/gitObjectsAfterCommit.jpg)

### Git Internals: Concepts at Work

#### Inside the .git Directory

run the tree .git command to reveal what’s created:

```shell
$ mkdir /tmp/hello
$ cd /tmp/hello
$ git init -b main
Initialized empty Git repository in /tmp/hello/.git/

# List all the files in the current directory
$ tree .git

git
├── HEAD
├── shell
├── description
├── hooks
│ ├── applypatch-msg.sample
│ ├── commit-msg.sample
│ ├── fsmonitor-watchman.sample
│ ├── post-update.sample
│ ├── pre-applypatch.sample
│ ├── pre-commit.sample
│ ├── pre-merge-commit.sample
│ ├── pre-push.sample
│ ├── pre-rebase.sample
│ ├── pre-receive.sample
│ ├── prepare-commit-msg.sample
│ ├── push-to-checkout.sample
│ └── update.sample
├── info
│ └── exclude
├── objects
│ ├── info
│ └── pack
└── refs
├── heads
└── tags
8 directories, 17 files
```

#### Blob Objects and Hashes

Let’s now carefully create a simple object:

```shell
$ echo "hello world" > hello.txt
$ git add hello.txt
```

If you typed “hello world” exactly as it appears here (with no changes to spacing or
capitalization), then your objects directory should now look like this:

```shell
$ find .git/objects
.git/objects
.git/objects/3b
.git/objects/3b/18e512dba79e4c8300dd08aeb37f8e728b8dad
.git/objects/pack
.git/objects/info
```

The hash in this case is 3b18e512dba79e4c8300dd08aeb37f8e728b8dad. The 160 bits of a
SHA1 hash correspond to 20 bytes, which takes 40 bytes of hexadecimal to display, so
the content is stored as .git/objects/3b/18e512dba79e4c8300dd08aeb37f8e728b8dad.

Git inserts a / after the first two digits to improve filesystem efficiency. (Some filesystems
slow down if you put too many files in the same directory; making the first byte
of the SHA1 into a directory is an easy way to create a fixed, 256-way partitioning of
the namespace for all possible objects with an even distribution.)

#### Tree Object and Files

As mentioned before, Git tracks the pathnames of files through another kind of
object, called a tree. When you use git add, Git creates an object for the contents of
each file you add, but it doesn’t create an object for your tree right away. Instead, it
updates the index. The index is found in .git/index and keeps track of file pathnames and corresponding blobs. Each time
you run commands such as git add, git rm, or
git mv, Git updates the index with the new pathname and blob information.

```shell
$ git ls-files -s
100644 3b18e512dba79e4c8300dd08aeb37f8e728b8dad 0 hello.txt
```

#### Tree Hierarchies

```shell
$ pwd
/tmp/hello
$ mkdir subdir
$ cp hello.txt subdir/
$ git add subdir/hello.txt
$ git write-tree
492413269336d21fac079d4a4672e55d5d2147ac

$ git cat-file -p 4924132693
100644 blob 3b18e512dba79e4c8300dd08aeb37f8e728b8dad hello.txt
040000 tree 68aba62e560c0ebc3396e8ae9335232cd93a3f60 subdir
```

The new top-level tree contains two items: the original hello.txt file as well as the new
subdir directory, which is of type tree instead of blob.

![Tree Hierarchy](images/treeHierarchy.jpg)

#### Commit Objects

The next object to discuss is the commit. Now that hello.txt has been added with the
git add command and the tree object has been produced with git write-tree, we
can create a commit object using low-level plumbing commands like this:

```shell
$ echo -n "Commit a file that says hello\n"
| git commit-tree 492413269336d21fac079d4a4672e55d5d2147ac
3ede4622cc241bcb09683af36360e7413b9ddf6c
```

The result will look something like this:

```shell
$ git cat-file -p 3ede462
tree 492413269336d21fac079d4a4672e55d5d2147ac
author Jon Loeliger <jdl@example.com> 1656932750 +0200
committer Jon Loeliger <jdl@example.com> 1656932750 +0200
Commit a file that says hello
```

![Tree Hierarchy](images/commitObject.jpg)

In real life, you can (and should!) pass over the low-level plumbing commands
git write-tree and git commit-tree used in the examples. You can just use the
porcelain git commit command. You don’t need to remember all those plumbing
commands to be a perfectly happy Git user.

#### Tag Objects

Git supports two basic tag types, usually called a **lightweight tag** and an **annotated tag**.

**Lightweight tags** are simply references to a commit object and are usually considered
**private to a repository**. Lightweight tags are not stored as permanent objects in the
object store.

**An annotated tag** creates an object. It contains a message, supplied by you, and can be
digitally signed using a GnuPG key according to RFC 4880.

Git treats both lightweight and annotated tag names equivalently for the purposes of
associating a commit with ****a meaningful, human-readable name**.

# Part 2: Fundamentals of Git

Let’s look at how the objects are created and when they establish links with each other.
First we will create an empty directory and inspect the content using the tree command:

```shell
$ mkdir myrepo && cd myrepo

$ git status
fatal: not a git repository (or any of the parent directories): .git

$ tree .git
.git [error opening dir]

0 directories, 0 files
```

Since this is not a Git repository, there is no .git directory. Next, we will initialize an
empty Git repository and reinspect the directory content:

```shell
$ git init -b main
Initialized empty Git repository in /myrepo/.git/


$ tree .git
.git
├── HEAD
├── shell
├── description
├── hooks
│ ├── applypatch-msg.sample
│ ├── commit-msg.sample
│ ├── fsmonitor-watchman.sample
│ ├── post-update.sample
│ ├── pre-applypatch.sample
│ ├── pre-commit.sample
│ ├── pre-merge-commit.sample
│ ├── pre-push.sample
│ ├── pre-rebase.sample
│ ├── pre-receive.sample
│ ├── prepare-commit-msg.sample
│ ├── push-to-checkout.sample
│ └── update.sample
├── info
│ └── exclude
├── objects
│ ├── info
│ └── pack
└── refs
├── heads
└── tags

8 directories, 17 files
```

When initializing, we created a branch named main. In Chapter 3, we will learn that
branches are just pointers to commit objects, specifically, to the HEAD or tip commit
of the current branch. Let’s examine the content of the HEAD directory from the tree output:

```shell
$ cat .git/HEAD
ref: refs/heads/main
```

It points to the name of the branch we created earlier. Let’s further examine what it contains:

```shell
$ cat .git/refs/heads/main
cat: .git/refs/heads/main: No such file or directory
```

We will now create a file and run the tree .git command again:

```shell
$ echo "Hello Git" > file
$ tree .git

.git
├── HEAD
├── shell
├── description
├── hooks
│ ├── applypatch-msg.sample
│ ├── commit-msg.sample
│ ├── fsmonitor-watchman.sample
│ ├── post-update.sample
│ ├── pre-applypatch.sample
│ ├── pre-commit.sample
│ ├── pre-merge-commit.sample
│ ├── pre-push.sample
│ ├── pre-rebase.sample
│ ├── pre-receive.sample
│ ├── prepare-commit-msg.sample
│ ├── push-to-checkout.sample
│ └── update.sample
├── info
│ └── exclude
├── objects
│ ├── info
│ └── pack
└── refs
├── heads
└── tags

8 directories, 17 files
```

Notice that there is no index directory created yet. Next, we mark the file to be tracked by Git:

```shell
$ git add file
$ tree .git

.git
├── HEAD
├── shell
├── description
├── hooks
│ ├── applypatch-msg.sample
│ ├── commit-msg.sample
│ ├── fsmonitor-watchman.sample
│ ├── post-update.sample
│ ├── pre-applypatch.sample
│ ├── pre-commit.sample
│ ├── pre-merge-commit.sample
│ ├── pre-push.sample
│ ├── pre-rebase.sample
│ ├── pre-receive.sample
│ ├── prepare-commit-msg.sample
│ ├── push-to-checkout.sample
│ └── update.sample
├── index
├── info
│ └── exclude
├── objects
│ ├── 9f
│ │ └── 4d96d5b00d98959ea9960f069585ce42b1349a
│ ├── info
│ └── pack
└── refs
├── heads
└── tags

9 directories, 19 files
```

Once the file is tracked, running the tree .git command will reveal two changes.
One, we now have an index directory that is of the type binary, and two, we have
some new content in the object directory;

```shell
$ cat .git/index
DIRCbFx
bFx

I
B4file([o+fu\%
```

Let’s examine the content of the object directory using some low-level git commands:

```shell
# check the type of object
$ git cat-file -t 9f4d96
blob

# check the content of object
$ git cat-file -p 9f4d96
Hello Git
```

We will now make our first commit:

```shell
$ git commit -m "Initial commit"
[main (root-commit) 75f501d] Initial commit
 1 file changed, 1 insertion(+)
 create mode 100644 file
```

```shell
# run tree .git to investigate changes in the git object store
$ tree .git
.git
├── COMMIT_EDITMSG
├── HEAD
├── shell
├── description
├── hooks
│ ├── applypatch-msg.sample
│ ├── commit-msg.sample
│ ├── fsmonitor-watchman.sample
│ ├── post-update.sample
│ ├── pre-applypatch.sample
│ ├── pre-commit.sample
│ ├── pre-merge-commit.sample
│ ├── pre-push.sample
│ ├── pre-rebase.sample
│ ├── pre-receive.sample
│ ├── prepare-commit-msg.sample
│ ├── push-to-checkout.sample
│ └── update.sample
├── index
├── info
│ └── exclude
├── logs
│ ├── HEAD
│ └── refs
│ └── heads
│ └── main
├── objects
│ ├── 16
│ │ └── b2356b798a3bfa903c9a54dc608282f4394e2b
│ ├── 9f
│ │ └── 4d96d5b00d98959ea9960f069585ce42b1349a
│ ├── 75
│ │ └── f501da811525b594f2240e015eeebeed388042
│ ├── info
│ └── pack
└── refs
├── heads
│ └── main
└── tags

14 directories, 25 files
```

Observe the changes. When the first commit is created, you get the SHA summary
with the label (root commit). This same abbreviated SHA shows up in full length in
the object directory. We can validate this using the following:

```shell
# check the content of the commit object
$ git cat-file -p 75f501
tree 16b2356b798a3bfa903c9a54dc608282f4394e2b
author Prem Kumar Ponuthorai <ppremk@gmail.com> 1658662758 +0200
committer Prem Kumar Ponuthorai <ppremk@gmail.com> 1658662758 +0200

Initial commit
```

We also see that the commit object contains the tree object. Looking into the tree
object further reveals that it is linked to the blob object we created earlier:

```shell
# check the content of the tree object
$ git cat-file -p 16b23
100644 blob 9f4d96d5b00d98959ea9960f069585ce42b1349a readme.md
```

Since we have a commit object, let’s go back and look in the .git/refs/heads/main directory:

```shell
$ cat .git/refs/heads/main
75f501da811525b594f2240e015eeebeed388042
```

This time we have some content, and that content is the commit object SHA. We’ve come full circle now.

![Tree Hierarchy](images/gitObjectsRelationship.jpg)

## Chapter 3: Branches

A branch allows the user to launch a separate line of development within a software project. A branch also gives you the
ability to
create different versions of a project. Often, a branch can be reconciled and merged with other branches to combine
divergent efforts.

Creating branches in Git is considered a lightweight and inexpensive operation.
This is because a branch is just a pointer to a specific commit object in a Git repository.

### Motivation for Using Branches in Git

In a Git repository, a branch can be created for a countless number of technical, philosophical, managerial, and even
social reasons.
The distributed nature of Git, combined with a well-thought-out branching strategy, enables the existence of various
**development workflows that provide a structured way of working** on projects among diverse teams. Here are some common
rationales:

- A branch can reflect the stages of your project development lifecycle—for example, the stable, development, release
  candidate, and production release stages.

- More often than not, a branch is also used to represent a specific product release.
  If you want to start a new-release version of your project but you know that some of your customers may want to stick
  with an older-release version, you have the option to maintain the older-release version as a separate branch for
  backward compatibility.

- A branch provides you an option to iterate and work on a specific feature or
  to research a fix for a bug in your project in an isolated development environment.
  This enables you to create multiple feature branches that encapsulate well defined
  concepts or ideas that you can consolidate via a merge prior to cutting a release. The word **feature** simply
  indicates
  that each branch in the repository has a particular purpose.

- An individual branch in a large and complex project can represent the work
  of an individual developer.

### Branching Guidelines

#### Branch Names

The name you assign to a branch is essentially arbitrary, though there are some
imposed limitations. When you initialize a new repository, Git assigns a default
branch name. As of Git version 2.37.1, the default branch name is master.
you can change the default branch name as follows:

```shell
$ git init --initial-branch=branch-name

or

$ git init -b branch-name
```

If you plan to rename a Git repository’s branch name while preserving the repository’s
commit history, you can easily do so like this:

```shell
$ git branch -m old-branch-name new-branch-name
```

To support scalability and categorical organization, you can create a hierarchical
branch name that resembles a Unix pathname. you can create a hierarchical
structure on separate branches named something like features/feature-A, bug/
ticket-no-x, and ppremk/feature-B.

#### Dos and Don’ts in Branch Names

- You can use the forward slash (/) to create a hierarchical name scheme. However, the name cannot end with a slash.
- No slash-separated component can begin with a dot (.). A branch name such as feature/.new is invalid.
- The name cannot start with a minus sign (–).
- The name cannot contain two consecutive dots (..) anywhere.
- The name cannot include any spaces or other whitespace characters.
- The name cannot include a character that has special meaning to Git, including
  the tilde (~), caret (^), colon (:), question mark (?), asterisk (*), and open square bracket ([).
- The name cannot include an ASCII control character, which is any byte with a value lower than \040 octal, or the DEL
  character (\177 octal).

### Managing Branches

Current branch or active branch: Other than the default branch, a repository may have many different branches during
a project’s lifespan; however, you will naturally work in only a single branch at a time,
which is the current or active branch. The active branch helps determine which files
are checked out in your working directory: in other words, it reflects the state of a file
currently in development.

#### Working in Branches

Every commit you create will be applied to only one of the branches that is, whichever branch is marked as active.

The branch name will always refer to the most recent commit on the branch, also called the tip or HEAD of the branch.
By technical definition, a branch name is a simple pointer to a specific commit; thus
the branch name moves forward incrementally as you add new commits to the active branch you are developing on.

![Branch name as a dynamic pointer](images/BranchNameAsDDynamicOointer.jpg)

Since a branch name is dynamic and points to the **tip or HEAD commit** in the series
of commits on the branch, Git does’t keep track of where or from which specific
commit a branch originated. If you need to refer to an older commit in the branch,
you will need to provide an explicit commit object ID or a relative name such as
dev~5 (which means move the branch name pointer back by five commits, starting from the current commit).

#### Branches Versus Tags

A branch and a tag may seem similar, but they serve **different purposes**.

A tag can be used as a temporary bookmark (lightweight tag) or as a fixed reference
point (annotated tag) to delineate when a specific version of a product was released.
Thus **tags are static** and always point to a specific commit object in a Git repository.

A branch points to and moves with each commit made during development. Each
reference to the branch (branch name) will follow every diverging line of development
within your repository. Thus **branches are dynamic**.

![Branch name versus tag name](images/BranchNameVersusTagName.jpg)

**TIP -** You can name a branch and a tag with the same name. If you do, you will have to use their full ref names to
distinguish them. For
example, you could use refs/tags/v1.0 and refs/heads/v1.0. We recommend that you simply avoid using the same name for
both a branch and a tag,

Each of your branch names, as well as the committed content on each branch, is
local to your repository. However, when making your repository available to others,
you can publish or elect to make one or any number of branches and the associated
commits available too. **Publishing a branch must be done explicitly**.

#### Creating Branches

When you create a new branch, it is always based upon an existing commit within
the repository. This can be the current tip or HEAD commit, or it can be a different
commit that you reference explicitly using its commit SHA (commit object ID).

The basic form of the command to create a new branch is as follows:

```shell
$ git branch branchname start-point
```

If you do not specify a start-point, the default start point will be the tip or HEAD
commit on the currently active branch. In other words, the default is to start a new
branch at the point where you’re working right now.

Note that the git branch command merely introduces the name of a branch into the repository. It does not change your
working directory to use the new branch.
You can’t actually start working on the branch **until you switch to it**.

![The HEAD, active branch, and new branch](images/HEAD,ActiveBranchAndBewBranch.jpg)

Suppose that your project’s branching strategy reflects its production release versions,
and you are tasked with fixing a bug in a certain release. It may be convenient to
use the start-point parameter to create a new bug-fix branch from the most recent
commit of the specified release branch.

```shell
$ git branch bugs/fix-1311 rel-2.3
```

#### Listing Branch Names

The git branch command lists branch names found in the repository:

```shell
$ git branch
bugs/pr-1311
development
* main
```

The active branch currently checked into your working directory is identified by the **asterisk**. This example also
shows two
other branches, bugs/pr-1311 and development.

Without additional parameters, only branches in the local repository are listed. There may be additional remote tracking
branches in your
repository. You can list those branches by providing the git branch command with the -r parameter option. You can list
both local and remote branches with the -a parameter.

#### Viewing Branches and Their Commits

The git show-branch command provides more detailed output than the git branch command.

Let’s look at an output from the git show-branch command:

```shell
$ git show-branch
! [bugs/pr-1] Fix Problem Report 1
* [dev] Improve the new development
  ! [main] Added Bob's fixes.
---
* [dev] Improve the new development.
* [dev‸] Start some new development.
+ [bugs/pr-1] Fix Problem Report 1.
  +*+ [main] Add Bob's fixes.
```

The git show-branch command output is divided into two parts, separated by a line of dashes (---).

The section above the separator lists the following:

- The names of branches enclosed in square brackets, one per line
- Each branch name prefixed with special characters: an asterisk (*) to denote the current branch and an exclamation
  point (!) to reference feature branches
- Each branch name with its one-line commit message from the most recent commit in that branch, which can be helpful as
  a quick reference

The section below the separator lists each commit together with its branch name, adhering to the following conventions:

- As an output in a matrix format, stating which commits are present in each listed branch’s respective columns.
- Prefixed with special characters. A plus sign (+) indicates that the commit is present in the listed branch, an
  asterisk (*) indicates that the commit is present in the current branch, and a minus sign (–) denotes that the commit
  is a merge commit on the branch.
- With its one-line commit message. As mentioned earlier, Git assigns the branch name to the most recent commit; thus
  previous commits on the same branch will have the same branch name with a special trailing character: a caret (^).

For example, both of the following commits are identified by asterisks and are present in the dev branch:

```shell
! ...
* [dev] Improve the new development
  ! ...
---
* [dev] Improve the new development
* [dev&#x2038;] Start some new development.
  ...
  ...
```

**TIP -** Although the commits within a branch are ordered, branches themselves are listed in an arbitrary order.

If the same commit is present in multiple branches, it will have a plus sign or an asterisk indicator for each branch.
Thus the last commit shown in the previous output is present in all three branches:

```shell
! [bugs/pr-1] Fix Problem Report 1
* [dev] Improve the new development
  ! [main] Added Bob's fixes.
---
...
...
+*+ [main] Added Bob's fixes.
```

The first plus sign means the commit is in bugs/pr-1, the asterisk means the same
commit is in the current branch dev, and the second plus sign means the commit is
also in the main branch.

If you want to limit the history shown for the git show-branch command, you
can pass in the branch names as parameters. For example, if a new branch named
bugs/pr-2 is added starting at the main commit, it would look like this:

```shell
$ git branch bugs/pr-2 main
$ git show-branch
! [bugs/pr-1] Fix Problem Report 1
! [bugs/pr-2] Added Bob's fixes.
* [dev] Improve the new development
! [main] Added Bob's fixes.
----
* [dev] Improve the new development
* [dev‸] Start some new development.
+ [bugs/pr-1] Fix Problem Report 1
++*+ [bugs/pr-2] Added Bob's fixes.
```

If you want to see the commit history for just the bugs/pr-1 and bugs/pr-2 branches, you could use the following:

```shell
$ git show-branch bugs/pr-1 bugs/pr-2
! [bugs/pr-1] Fix Problem Report 1
! [bugs/pr-2] Added Bob's fixes.
--
+ [bugs/pr-1] Fix Problem Report 1
  ++ [bugs/pr-2] Added Bob's fixes.
```

#### Switching (Checking Out) Branches

As we mentioned earlier, you can only work on one branch at a time. When you need to work on a different
branch, you will need to use the git checkout command:

```shell
$ git checkout branch
```

The git checkout command, changes your working directory file and directory structure to match the state of the given
branch.

##### A basic example of checking out a branch

```shell
$ git branch
  bugs/pr-1
  bugs/pr-2
* dev
  main

$ git checkout bugs/pr-1
Switched to branch "bugs/pr-1"
$ git branch
* bugs/pr-1
  bugs/pr-2
  dev
  main
```

##### Checking out when you have uncommitted changes

if you have local modifications to a file that are different from changes that
are present on the new branch you are switching to, Git issues an error message such
as the following and refuses to check out the target branch:

```shell
$ git branch
  bugs/pr-1
  bugs/pr-2
  dev
* main

$ git checkout dev
error: Your local changes to the following files would be overwritten by checkout: NewStuff
Please, commit your changes or stash them before you can switch branches.
Aborting
```

In this case, a message warns that something has caused Git to stop the checkout
request. But what? You can find out by inspecting the contents of the file NewStuff, as
it is locally modified in the current working directory, and the target dev branch:

```shell
# Show what NewStuff looks like in the working directory
$ cat NewStuff
Something
Something else
  
# Show that the local version of the file has an extra line that
# is not committed in the working directory's current branch (main)
$ git diff NewStuff
diff --git a/NewStuff b/NewStuff
index 0f2416e..5e79566 100644
--- a/NewStuff
+++ b/NewStuff
@@ -1 +1,2 @@
Something
+Something else

# Show what the file looks like in the dev branch
$ git show dev:NewStuff
Something
A text existing in the dev branch version
```

**TIP -** If you really don’t care about losing changes in your working directory and are willing to throw them away,
you can force Git to perform the checkout by using the -f option.

Using git add to update the new contents of the file NewStuff into the index/staging directory only places the contents
of that file in the index/staging directory; it won’t commit it to any branch. Thus Git still can’t check out the new
branch without losing your change, so it will fail again:

```shell
# Move file to index/staging directory
$ git add NewStuff

$ git checkout dev
error: Your local changes to the following files would be overwritten by checkout:
  NewStuff
Please, commit your changes or stash them before you can switch branches.
  Aborting
```

##### Git checkout: Working with files versus branches

Although the git checkout command is used to change working branches, it also provides robust options to restore states
of files. Consider the following:

```shell
# change to a dev branch
$ git checkout dev

# restore state for a specific file
# four commits back from the tip or HEAD commit
$ git checkout dev~4 index.js
```

It can also be used to restore a deleted file in your working directory from the index/
staging directory:

```shell
# recover deleted file from index/staging directory
$ rm -rf server.js
$ git checkout server.js
```

#### Merging Changes into a Different Branch

In order to keep your file changes in your working directory and switch to a new branch at the same time, you
will need to perform a merge while checking out to your target branch.

You are able to do so by providing the -m option with your git checkout command;
Git attempts to carry your local change into the new working directory by performing
a merge operation between your local modifications and the state of the file in the target branch:

```shell
$ git checkout -m dev
M   NewStuff
Switched to branch "dev"
```

In this example, Git has modified the file NewStuff and checked out the dev branch successfully. This merge operation
occurs entirely in your working directory; it does not introduce a merge commit on any branch.
It is not an explicit merge between two branches.

In the event a merge conflict happens while switching branches with the -m option,
you will need to resolve the conflict manually.

Suppose you’re on the main branch in your development repository and you’ve made
some changes to the NewStuff file. Moreover, you realize that the changes you made
really should be made on another branch, perhaps because they fix Problem Report 1
and should be committed on the bugs/pr-1 branch.

```shell
$ git show-branch
! [bugs/pr-1] Fix Problem Report 1
! [bugs/pr-2] Added Bob's fixes.
! [dev] Started developing NewStuff
* [main] Added Bob's fixes.
----
 +    [dev] Started developing NewStuff
 +    [dev‸] Improve the new development
 +    [dev~2] Start some new development.
 +    [bugs/pr-1] Fix Problem Report 1
+++*  [bugs/pr-2] Added Bob's fixes.

$ echo "Some bug fix" >> NewStuff

$ cat NewStuff
Something
Some bug fix

$ git show bug/pr-1:NewStuff
Something
```

To carry your changes into the desired branch, simply attempt to check it out:

```shell
$ git checkout -m bug/pr-1
M   NewStuff
Switched to branch "bug/pr-1"

$ cat NewStuff
Something
Some bug fix


$ git diff
diff --git a/NewStuff b/NewStuff
index 0f2416e..b4d8596 100644
--- a/NewStuff
+++ b/NewStuff
@@ -1 +1,2 @@
Something
+Some bug fix
```

#### Creating and Checking Out a New Branch

Sometimes you may want to create a new branch and switch to it at the same time. Git provides a shortcut for this with
the -b new-branch option:

```shell
$ git checkout -b new-branch
```

As an example use case, Imagine we are in the main branch, editing files, and we want all of the changes to be
committed on an entirely new branch named bugs/pr-3. The sequence is as follows:

```shell
$ git branch
  bugs/pr-1
  bugs/pr-2
  dev
* main

$ git checkout -b bugs/pr-3
M   NewStuff
Switched to a new branch "bugs/pr-3"

$ git show-branch
! [bugs/pr-1] Fix Problem Report 1
 ! [bugs/pr-2] Added Bob's fixes.
  * [bugs/pr-3] Added Bob's fixes.
   ! [dev] Started developing NewStuff
    ! [main] Added Bob's fixes.
-----
  +   [dev] Started developing NewStuff
  +   [dev‸] Improve the new development
  +   [dev~2] Start some new development.
+     [bugs/pr-1] Fix Problem Report 1
++*++ [bugs/pr-2] Added Bob's fixes.
```

To reiterate, the command:

```shell
$ git checkout -b new-branch start-point
```

#### Detached HEAD

By default, every time you check out to a branch, you are typically checked out at the
tip or HEAD commit of the named branch. However, Git also allows you to specifically
check out to any commit, either by referencing the commit via a tag name or by
directly addressing it using the commit SHA (object ID) in the start-point option
with the git checkout command.

In such cases, when you check out to a specific commit, you will be in a state known
as detached HEAD mode.

![Detached HEAD mode](images/detachedHeadMode.jpg)

Git puts you in detached HEAD mode when you do the following:

- Check out a commit that is not the tip of a branch, by direct reference or via a named tag.
- Check out a tracking branch. You might do this to explore changes recently brought into your repository from a remote
  repository.
- Start a git bisect operation.
- Use the git submodule update command.

Let’s explore detached HEAD mode with an example:

```shell
# Using a cloned repository of Git source code!
$ cd git

$ git checkout v2.9.0-rc2
Note: switching to 'v2.9.0-rc2'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may

do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>

Or undo this operation with:

  git switch -

Turn off this advice by setting shell variable advice.detachedHead to false

HEAD is now at 49fa3dc761 Git 2.9-rc2
```

While in detached HEAD mode, you are free to add new commits as experimental changes in your development project. Figure
3-7
illustrates this concept. When you switch to another named branch, commits C4 and C5 will eventually be purged by the
routine Git garbage collection operation.

![New commits while in detached HEAD mode](images/commitsInDetachedHEADmode.jpg)

If you decide to keep those commits, you must first create a new branch:

```shell
$ git checkout -b new_branch
```

On the other hand, if you are finished with the detached HEAD and want to simply abandon that state, you can convert to
a named branch by simply entering git checkout branch:

```shell
$ git checkout main
Updating files: 100% (3013/3013), done.
Previous HEAD position was 49fa3dc761 Git 2.9-rc2
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

$ git branch
* main
```

#### Deleting Branches

To delete a branch, you may use the command git branch -d branch name. This
action will remove the named branch from your local repository:

```shell
$ git branch -d branch
```

If you plan to also **delete remote tracking branches**, you will need to provide the -r option together with the
command.

By default, Git prevents you from deleting the branch you are currently working on.
Removing your current branch would leave Git unable to determine the state of your
working directory. Instead, you must always name a noncurrent branch.

Git won’t allow you to delete a branch that contains commits that are not also present on the current branch.

```shell
$ git checkout main
Switched to branch "main"

$ git branch -d bugs/pr-3
error: The branch 'bugs/pr-3' is not fully merged.
If you are sure you want to delete it, run 'git branch -D bugs/pr-3'.
```

Let us examine this with the git show-branch command:

```shell
$ git show-branch
! [bugs/pr-1] Fix Problem Report 1
 ! [bugs/pr-2] Added Bob's fixes.
  ! [bugs/pr-3] Added a bug fix for pr-3.
   ! [dev] Started developing NewStuff
    * [main] Added Bob's fixes..
-----
+     [bugs/pr-3] Added a bug fix for pr-3.
+     [dev] Started developing NewStuff
+     [dev‸] Improve the new development
+     [dev~2] Start some new development.
+     [bugs/pr-1] Fix Problem Report 1
++++* [bugs/pr-2] Added Bob's fixes.
```

In this git show-branch output, the commit “Added a bug fix for pr-3” is found only on the bugs/pr-3 branch.

Again, this is merely a friendly reminder. Git is not mandating that all branches be merged into the main branch before
they can be deleted. Remember, a branch is simply a name or pointer to a commit that has actual content.

If the content from the deleted branch is already present on another branch, checking
that branch out and then requesting the branch deletion from that context would
work. Another approach is to merge the content from the branch you want to delete
into your current branch. Then the other intended branch can be safely deleted:

```shell
$ git merge bugs/pr-3
Updating 7933438..401b78d
Fast forward
  NewStuff | 1 +
  1 files changed, 1 insertions(+), 0 deletions(-)
  
$ git show-branch
! [bugs/pr-1] Fix Problem Report 1
 ! [bugs/pr-2] Added Bob's fixes.
  ! [bugs/pr-3] Added a bug fix for pr-3.
   ! [dev] Started developing NewStuff
    * [main] Added a bug fix for pr-3.
-----
+ *   [bugs/pr-3] Added a bug fix for pr-3.
+     [dev] Started developing NewStuff
+     [dev‸] Improve the new development
+     [dev~2] Start some new development.
+     [bugs/pr-1] Fix Problem Report 1
++++* [bugs/pr-2] Added Bob's fixes.

$ git branch -d bugs/pr-3
Deleted branch bugs/pr-3.

$ git show-branch
! [bugs/pr-1] Fix Problem Report 1
 ! [bugs/pr-2] Added Bob's fixes.
  ! [dev] Started developing NewStuff
   * [main] Added a bug fix for pr-3.
----
*    [main] Added a bug fix for pr-3.
+    [dev] Started developing NewStuff
+    [dev‸] Improve the new development
+    [dev~2] Start some new development.
+    [bugs/pr-1] Fix Problem Report 1
+++* [bugs/pr-2] Added Bob's fixes.
```

Finally, as the error message suggests, you can override Git’s safety check by using
-D instead of -d. Do this if you are certain you don’t want the extra content in that branch.

Git does not maintain any form of historical record of branch names being created,
moved, manipulated, merged, or deleted. Once a branch name has been removed, it is gone.

**TIP -** If you accidentally remove a branch or other ref, you can recover it by using the git reflog command. Other
commands such as git fsck and shelluration options such as gc.reflogExpire and
gc.pruneExpire can also help you recover lost commits, files, and branch heads.

## Chapter 4: Commits

A commit is a snapshot capturing the current state of a repository at a moment in
time. Commit snapshots are chained together, with each new snapshot pointing to its
**predecessor**. Over time, a sequence of changes is represented as a series of commits.

When you make a commit, Git takes a snapshot of **the current state of the index
directory** and stores it in the object store.

The snapshot does **not** contain a copy of every file and directory in the index.
Instead, Git compares the current state of the index to the previous commit snapshot and derives
a list of affected files and directories when you are creating a new commit. Based on
this list, Git creates new blob objects for any file that is changed and new tree objects
for any directory that has changed, and it **reuses** any blob or tree object that has not changed.

### Commits: Recorded Units of Change

A commit is the only method for introducing changes to a repository.Under no circumstances should repository
data change without a record of the change via a commit!
Imagine the chaos if content in the repository changed somehow and there was no record of how it happened, who did it,
or why.

Commits are explicitly introduced by developers; this is the most typical scenario.
However, there are occasions when Git itself can introduce a commit. For instance,
a merge operation creates a new commit in the repository, in addition to any commits
made by the developers before the merge.

### Atomic Changesets

Every Git commit represents a single atomic changeset with respect to the previous state.

A commit snapshot represents the state of the total set of modified files and directories, which also means that it
represents a given tree state.
Thus, a changeset between two snapshots represents a complete transformation from one tree state to another.

### Identifying Commits

Every commit in Git can be referenced explicitly or implicitly.

When you reference a commit explicitly, you are referencing it using its absolute
commit names, and when you reference a commit implicitly, you are doing so using
its **refs, symrefs, or relative** commit names.

The unique, 40-digit hexadecimal SHA1 commit ID is an **explicit** reference, whereas HEAD, which always points to the
most recent commit in a branch, is an **implicit** reference.

At times, when discussing a particular commit with a colleague working on the
same data but in a distributed environment, it’s best to use a commit name that is
guaranteed to be the same in both repositories. On the other hand, if you’re working
within your own repository and need to refer to the state a few commits back on a
branch, a simple relative name works perfectly.

#### Absolute Commit Names

The most rigorous name for a commit is its object ID, the SHA1 hash identifier. The
SHA1 hash ID is an **absolute** name, meaning it can only refer to exactly one commit.
It doesn’t matter where the commit is in the repository’s history; the SHA1 hash ID
always points to and identifies the same commit.

Each commit ID is **globally unique**, not just for one repository but for any and **all
repositories**. If you compare a reference to a specific commit ID in your repository
with another developer’s repository and the same commit ID is found, you can be
assured that **both of you have the same commit and content**.

Because a 40-digit hexadecimal SHA1 number makes for a tedious and error-prone
entry, Git allows you to shorten this number to a unique prefix within a repository’s
object database. Let’s take a look at an example from Git’s own repository:

```shell
$ git log -1 --pretty=oneline HEAD
30cc8d0f147546d4dd77bf497f4dec51e7265bd8 ... A regression fix for 2.37

$ git log -1 --pretty=oneline 30c
fatal: ambiguous argument '30c': unknown revision or path not in the working tree.
Use '--' to separate paths from revisions, like this:
'git <command> [<revision>...] -- [<file>...]'

$ git log -1 --pretty=oneline 30cc8d
a5828ae6b52137b913b978e16cd2334482eb4c1f ... A regression fix for 2.37
```

**TIP -** Although a tag name isn’t a globally unique name, it is absolute in that it points to a unique commit and
doesn’t change over time.

#### Refs and Symrefs

A ref points to an SHA1 hash ID within the Git object store. **Technically, a simple
ref may point to any Git object, but generally it refers to a commit object**. A symbolic
reference, or symref, is a name that indirectly points to a Git object. Think of it as a
shortcut pointing to the actual Git object. **It is still just a ref**.

Each symbolic ref has a definitive, full name that **begins with refs/**, and each
is stored hierarchically within the repository in the **.git/refs/ directory**.
There are basically three different namespaces represented in refs/:

- refs/heads/ref for your local branches
- refs/remotes/ref for your remote tracking branches
- refs/tags/ref for your tags

Local branch names, remote tracking branch names, and tag names are some examples of refs.

As an example, a local feature branch named dev is really a short form
of refs/heads/dev. Whereas remote tracking branches are in the refs/remotes/
namespace, so origin/main is a short form of refs/remotes/origin/main. Finally, a
tag such as v1.8.17 is short for refs/tags/v1.8.17.

**TIP -** Technically, the name of the Git directory, .git, can be changed.
Thus, Git’s internal documentation uses the variable $GIT_DIR instead of the literal .git.

Git internally maintains the following symrefs automatically for particular reasons:

- HEAD: HEAD always refers to the most recent commit on the current branch.
- ORIG_HEAD: Certain operations, such as merge and reset, record the previous version of HEAD
  in ORIG_HEAD just prior to adjusting it to a new value. You can use ORIG_HEAD to
  recover or revert to the previous state or to make a comparison.
- FETCH_HEAD: When remote repositories are used, git fetch records the heads of all branches
  fetched in the file .git/FETCH_HEAD. FETCH_HEAD is a shorthand for the head
  of the last branch fetched and is valid only immediately after a fetch operation.
- MERGE_HEAD: When a merge is in progress, the tip of the other branch is temporarily recorded
  in the symref MERGE_HEAD. In other words, MERGE_HEAD is the commit that is
  being merged into HEAD.
- CHERRY_PICK_HEAD: When cherry-picking is used via the git cherry-pick command, the
  CHERRY_PICK_HEAD symref will record the commits you have selected for the
  intended operation.

#### Relative Commit Names

In addition to Git using absolute commit names, and refs, and symrefs, Git also provides
mechanisms for identifying a commit relative to another reference, commonly
the tip of a branch.

Except for the first or root commit,2 each commit is derived from at least one earlier
commit and possibly many, where direct ancestors are called parent commits.

**The Caret (^)**: Each ~ represents a parent commit.
Within a single generation, the caret is used to select a different parent. Given a
commit C, C^1 is the first parent, C^2 is the second parent, and C^n is the n^th^
parent, as shown in Figure 4-1.

![Multiple Parent Names](images/multipleParentNames.jpg)

**The Tilde(~)**: Each represents a previous commit.
Again, given the commit C, C~1 is the first parent, C~2 is the first grandparent,
and C~3 is the first great-grandparent. When there are multiple parents in
a generation, the first parent of the first parent is followed.

Both C^1 and C~1 refer to the first parent.
![Multiple parent names with ancestors](images/multipleParentNamesWithAncestors.jpg)

The abbreviated forms C^ and C~ are the same as C^1 and C~1, respectively

The abbreviated forms C^^ and C^1^1 are the same.

Figure 4-3 illustrates that C^^ is not the same as C^2.

![C^^ versus C^2](images/caretVStilde.jpg)

### Commit History

The primary command to show the history of commits is **git log**.

#### Viewing Old Commits

When you execute the git log command, the output will include every associated
commit and its log messages in your commit history, reachable from the specified starting point.

As an example, if you execute the git log command without any additional options,
it is the same as executing the command git log HEAD. The result will be an
output of all commits starting with the HEAD commit and all reachable commits way
back through the commit graph.

```shell
viewing the history of a branch.
$ git log main -2

You can also specify a count as a natural place to start, forexample.
$git log -3
```

You are able to limit the history range using the form since..until.

```shell
Here git log shows the commits between main~9 and main~7, or the seventh and eighth prior commits on the main branch.
$ git log --pretty=short --abbrev-commit main~9..main~7
```

You can provide the option -n together with the git log command to limit the output
to at most n commits.

```shell

```

Combining the -p option will print the patch, or changes introduced by the commit, while limiting the result sets.

```shell
$ git log -1 -p 4fe86488
commit 4fe86488e1a550aa058c081c7e67644dd0f7c98e
Author: Jon Loeliger <jdl@freescale.com>
Date:   Wed Apr 23 16:14:30 2008 -0500
    Add otherwise missing --strict option to unpack-objects summary.

    Signed-off-by: Jon Loeliger <jdl@freescale.com>
    Signed-off-by: Junio C Hamano <gitster@pobox.com>
    
diff --git a/Documentation/git-unpack-objects.txt b/Documentation/git-unpack-objects.txt
index 3697896..50947c5 100644
--- a/Documentation/git-unpack-objects.txt
+++ b/Documentation/git-unpack-objects.txt
@@ -8,7 +8,7 @@ git-unpack-objects - Unpack objects from a packed archive

SYNOPSIS
--------
-'git-unpack-objects' [-n] [-q] [-r] <pack-file
+'git-unpack-objects' [-n] [-q] [-r] [--strict] <pack-file
```

If you would like to know which files changed in a commit along with a tally of how
many lines were modified in each file, the --stat option will be your go-to option:

```shell
$ git log --pretty=short --stat main~9..main~7
```

#### Commit Graphs

The --graph option used in combination with the git log command prints out a
textual representation of the repository’s commit history.

```shell
$ git log 89d21f4b649..0a02ce72d9 --oneline --graph
* 0a02ce72d9 Clean up the Makefile a bit.
* 839a7a06f3 Add the simple scripts I used to do a merge with content conflicts.
* b51ad43140 Merge the new object model thing from Daniel Barkalow
|\
| * b5039db6d2 [PATCH] Switch implementations of merge-base, port to parsing
| * ff5ebe39b0 [PATCH] Port fsck-cache to use parsing functions
| * 5873b67eef [PATCH] Port rev-tree to parsing functions
| * 175785e5ff [PATCH] Implementations of parsing functions
| * 6eb8ae00d4 [PATCH] Header files for object parsing
* | a4b7dbef4e [PATCH] fix bug in read-cache.c which loses files when merging...
* | 1bc992acac [PATCH] Fix confusing behaviour of update-cache --refresh on...
* | 6ad6d3d36c Update README to reflect the hierarchical tree objects...
* | 64982f7510 [PATCH] (resend) show-diff.c off-by-one fix
* | 75118b13bc Pass a "merge-cache" helper program to execute a merge on...
* | 74b2428f55 [PATCH] fork optional branch point normazilation
* | d9f98eebcd Ignore any unmerged entries for "checkout-cache -a".
* | 5e5128ed1c Remove extraneous ',' ';' and '.' characters from...
* | 08ca0b04ba Make the revision tracking track the object types too.
* | d0d7cbe730 Make "commit-tree" check the input objects more carefully.
* | 7d60ad7cc9 Make "parse_commit" return the "struct revision" for the commit.
|/
* 6683463ed6 Do a very simple "merge-base" that finds the most recent...
* 15000d7899 Make "rev-tree.c" use the new-and-improved "mark_reachable()"
* 01796b0e91 Make "revision.h" slightly better to use.
```

Git implements the history of commits within a repository as a **DAG (directed acyclic graph)**.
A DAG has the following important properties:

- The edges within the graph are all directed from one node to another.
- Starting at any node in the graph, there is no path along the directed edges that leads back to the starting node.

An important facet of a DAG is that Git doesn’t care about the time or timing
(absolute or relative) of commits.
Building on that notion, Figure 4-7 shows the following:

- Time is roughly left to right.
- A is the root commit because it has no parent, and B occurred after A.
- Both E and C occurred after B, but no claim can be made about the relative timing between C and E; either could have
  occurred before the other.
- The commits E and C share a common parent, B. Thus, B is the origin of a branch.
- The main branch begins with commits A, B, C, and D.
- Meanwhile, the sequence of commits A, B, E, F, and G forms the branch named pr-17. The branch pr-17 points to commit
  G, as discussed in Chapter 3.
- Commit H is a merge commit, where the pr-17 branch has been merged into the main branch. The merge operation is
  discussed in more detail in Chapter 6.
- Because it’s a merge, H has more than one commit parent—in this case, D and G.
- After this commit is made, main will be updated to refer to the new commit H, but pr-17 will continue to refer to G.

![Labeled commit graph](images/labeledCommitGraph.jpg)

In time, as you learn and reference many DAG diagrams of commits, you will soon
notice a recurring pattern:

- Normal commits have exactly one parent, which is the previous commit in the history. When you make a change, your
  change is the difference between your
  new commit and its parent.
- There is usually only one commit with zero parents: the root commit.
- A merge commit has more than one parent commit.
- A commit with more than one child is the place where history began to diverge and formed a new branch.

#### Using gitk to view the commit graph

The gitk command can draw a picture of a repository DAG representing the repository’s commit history.

```shell
$ mkdir commit-graph-repo
# Operations to add new files, create new branch and merge branch
...
...
$ gitk
```

The graph output looks something like Figure 4-9.

![Merge viewed with gitk](images/mergeViewedWithgitk.jpg)

**TIP -** There is no permanent record of branch start points, but Git
can algorithmically determine them via the git merge-base command.

#### Commit Ranges

Commit Ranges as a Set Operation

When we view commit ranges as a mathematical set operation, it provides added
clarity. Commits reachable from any provided commits form a set, and commits
reachable from any provided commits with a ^ in front are removed from the set.
For example:

```shell
$ git log ^X Y
```

can be paraphrased as “give me all commits that are reachable from Y and don’t give
me any commit leading up to and including X.”
The double-period notation X..Y is shorthand for ^X Y. Thus, the following may be
used interchangeably:

```shell
$ git log X..Y
$ git log ^X Y
```

Combining the two forms, the commit range X..Y is mathematically equivalent to
^X Y. Reiterating this as a set subtraction: list everything leading up to Y minus
everything leading up to and including X.

There are two other range permutations as well. If you leave either the start or end
commit out of the range, HEAD is assumed. Thus:

- ..end is equivalent to HEAD..end.
- start.. is equivalent to start..HEAD.

Returning to the commit series from the earlier example, when viewed as a set
operation, here’s how M~9..M~7 specifies just two commits, A and B:

1. Begin with everything leading up to M~7, as shown in the first line of Figure 4-11.
    - a. Find everything leading up to and including M~9, as shown in the second line of the figure.
        - i. Subtract M~9 from M~7 to get the commits shown in the third line of the figure.

          ![Interpreting ranges as set subtraction](images/interpretingRangesAsSetSubtraction.jpg)

## Chapter 5: File Management and Index

When you work in any version control system, you edit in your working directory
and commit your changes to your repository for safekeeping. Git also works in this
way but inserts an **intermediate layer**, the index, between the working directory and
the repository. The index, also known as the **staging directory**, is used to stage, or
collect, alterations to any files as a **final step before the commit**.

### Importance of the Index

Technically, you can think of Git’s index as a set of intended or prospective modifications.
You add, remove, move, or repeatedly edit files right up to the culminating
commit, which actualizes the accumulated changes in the repository. Thus most of
the critical work actually precedes the commit step. Figure 5-1 illustrates this concept.

![Index and file operations concept](images/indexAndFileOperationsConcept.jpg)

The index is one of the most important data structures in Git (see the Git technical documentation).
It is a binary file, and it contains a sorted list of file pathnames in its virtual state along with its permissions
and a reference to the SHA1 ID of the corresponding blob objects. Essentially, the
index contains the virtual tree state, representing a tree object that will be referenced by a future commit.

This command explicitly calls out what files Git considers staged. It
does so by comparing the virtual tree state with your working tree and displays the differences as an output.

In other words, Git’s index doesn’t contain any file content; it simply tracks what you
want to commit. When you run git commit, Git checks the index rather than your
working directory to discover what to commit.

The git diff displays the changes that remain in your working directory and are not staged, and git diff --cached shows
changes that are staged
and will therefore contribute to your next commit.

### File Classifications in Git

Git classifies your files into three groups: tracked, ignored, and untracked:

- **Tracked**: A tracked file is any file already in the repository or any file that is staged in the
  index. To add a new file, **somefile**, to this group, run **git add somefile**.

- **Ignored**: An ignored file must be explicitly declared invisible or ignored in the repository
  even though it may be present within your working directory.

- **Untracked**: An untracked file is any file not found in either of the previous two categories.
  Git considers the entire set of files in your working directory and subtracts both
  the tracked files and the ignored files to yield what is untracked.

```shell
# Initialize new empty git repository
$ cd /tmp/my_stuff
$ git init --initial-branch=main

$ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)

# Add new file with some content
$ echo "New data" > data

$ git status
On branch main

No commits yet

Untracked files:
(use "git add <file>..." to include in what will be committed)
data

nothing added to commit but untracked files present (use "git add" to track)
```

To have Git ignore a file within a directory, simply add that file’s name to the special file .gitignore.

```shell
# Manually create an example junk file
$ touch main.o

$ git status
On branch main

No commits yet

Untracked files:
(use "git add <file>..." to include in what will be committed)
  data
  main.o

nothing added to commit but untracked files present (use "git add" to track)

# Explicitly add main.o as an ignored file via .gitignore file
$ echo main.o > .gitignore

$ git status
On branch main

No commits yet

Untracked files:
(use "git add <file>..." to include in what will be committed)
  .gitignore
  data

nothing added to commit but untracked files present (use "git add" to track)
``` 

### Using git add

In terms of Git’s object model, the entirety of each file at the moment you issued git
add was copied into the object store and indexed by its resulting SHA1 name. Staging
a file is also called caching a file1 or putting a file in the index.

Most of the day-to-day changes within your repository will likely be simple edits.
After any edit and before you commit your changes, run git add to update the index
with the absolute latest and greatest version of your file. If you don’t, you’ll have two
different versions of the file: one captured in the object store and referenced from the
index, and the other in your working directory.

In any event, **the important thing to remember is that the version of a file in your
working directory can be out of sync with the version staged in the index**. When it
comes time to make a commit, Git uses the version in the index.

![Index and updated staged files](images/indexAndUpdatedStagedFiles.jpg)

### Notes on Using git commit

#### Using git commit --all

The -a or --all option to git commit causes Git to automatically stage all unstaged,
tracked file changes, including removals of tracked files from the working copy
before it performs the commit.

```shell
# Add a new file in a subdirectory, but don't add it
$ mkdir subdir
$ echo Nope >> subdir/new
```

Because the directory named subdir/ is new and no filename or path within it is tracked, not even the --all option
causes it to be committed.

For convenience, Git allows you to combine the two steps, git add and git commit, **when you change an existing tracked
file in the repository**:

```shell
$ git commit -m trackedfile
```

But if you move or remove a file, you don’t have that luxury. The two steps must then be separate:

```shell
$ git rm somefile
$ git commit
```

#### Writing Commit Log Messages

If you do not directly supply a log message on the command line, Git launches an
editor and prompts you to write one. If you are in the editor writing a commit log message and for some reason decide to
abort the operation, simply exit the editor without saving; this results in an empty log
message, prompting Git to abort the commit:

```shell
$ git commit ready

# Configured Editor launched
# Exit editor without writing a commit message

Aborting commit due to empty commit message.
```

### Using git rm

The command git rm is, naturally, the inverse of git add. It removes a file from both
the repository and the working directory.

Git is able to remove a file in two situations: when you need to remove a file from
the index only and when you need to remove a file from both the index and the
working directory simultaneously.

Removing a file from your directory and the index does not remove the file’s existing
history from the repository.

```shell
$ echo "Random stuff" > oops

$ git rm oops
fatal: pathspec 'oops' did not match any files

# You can't use "git rm" on files Git is not tracking
# Use "rm oops" to delete the file from the working directory
```

Because git rm is also an operation on the index, the command won’t work on a file
that has’t been previously added to the repository or index; Git must first be aware
of a file in order to track it. So let’s accidentally stage the oops file:

```shell
# Accidentally stage "oops" file
$ git add oops

$ git status
On branch main

No commits yet

Changes to be committed:
(use "git rm --cached <file>..." to unstage)
  new file: .gitignore
  new file: data
  new file: oops
```

To convert a file from staged to unstaged, use git rm --cached. Let’s observe how
this affects the index:

```shell
$ git ls-files --stage
100644 0487f44090ad950f61955271cf0a2d6c6a83ad9a 0   .gitignore
100644 e476983f39f6e4f453f0fe4a859410f63b58b500 0   data
100644 6bece861cc8fd34181e6d43264acfe1503486538 0   oops
                                                    
$ git rm --cached oops                              
rm 'oops'                                           
                                                    
$ git ls-files --stage                              
100644 0487f44090ad950f61955271cf0a2d6c6a83ad9a 0   .gitignore
100644 e476983f39f6e4f453f0fe4a859410f63b58b500 0   data
```

The git rm --cached command removes the file from the index and leaves it in the working directory:

```shell
$ git status
On branch main

No commits yet

Changes to be committed:
(use "git rm --cached <file>..." to unstage)
  new file: .gitignore
  new file: data

Untracked files:
(use "git add <file>..." to include in what will be committed)
  oops
```

If you want to remove a file once it’s been committed, just stage the request through a simple git rm filename:

```shell
$ git commit -m "Add some files"
[main (root-commit) 57cbafa] Add some files
2 files changed, 2 insertions(+)
create mode 100644 .gitignore
create mode 100644 data

$ git rm data
rm 'data'

$ git status
On branch main
Changes to be committed:
(use "git restore --staged <file>..." to unstage)
  deleted: data
```

Before Git removes a file, it checks to make sure the version of the file in the
working directory matches the latest version in the current branch (the version in the
most recent commit, the HEAD). This verification precludes the accidental loss of any
changes (due to your editing) that may have been made to the file.

Use git rm -f to force the removal of your file. Force is an explicit
mandate and removes the file even if you have altered it since your
last commit.

Darn! Git removed the working copy too! But don’t worry. Version control systems
are good at recovering old versions of files:

```shell
$ git checkout HEAD -- data
$ cat data
New data
And some more data now

$ git status
On branch main
nothing to commit, working tree clean
```

### Using git mv

```shell
$ mv stuff newstuff
$ git rm stuff
$ git add newstuff
```

and

```shell
$ git mv stuff newstuff
```

In both cases, Git removes the pathname stuff from the index; adds a new pathname,
newstuff; keeps the original content for stuff in the object store; and reassociates that
content with the pathname newstuff.

```shell
# Check the index before renaming file
$ git ls-files --stage
100644 0487f44090ad950f61955271cf0a2d6c6a83ad9a 0 .gitignore
100644 534469f67ae5ce72a7a274faf30dee3c2ea1746d 0 data

$ git mv data mydata

$ git status
On branch main
Changes to be committed:
(use "git restore --staged <file>..." to unstage)
  renamed: data -> mydata

# Check the index with the renamed file
# Note that the SHA1 ID remains the same with the new pathname
$ git ls-files --stage
100644 0487f44090ad950f61955271cf0a2d6c6a83ad9a 0 .gitignore
100644 534469f67ae5ce72a7a274faf30dee3c2ea1746d 0 mydata

$ git commit -m "Moved data to mydata"
[main 4b7a819] Moved data to mydata
  1 file changed, 0 insertions(+), 0 deletions(-)
  rename data => mydata (100%)
```

If you happen to check the history of the file, you may be a bit disturbed to see that
Git has apparently lost the history of the original data file and remembers only that it
renamed data to the current name:

```shell
$ git log mydata
commit 4b7a81923c636716d2b035574ca569018c723f21 (HEAD -> main)
Author: Prem Kumar Ponuthorai <ppremk@gmail.com>
Date: Mon Apr 5 23:56:05 2021 +0200

Moved data to mydata
```

Git does still remember the whole history, but the display is limited to the particular
filename you specified in the command. The --follow option asks Git to trace back
through the log and find the full history associated with the content:

```shell
$ git log --follow mydata
commit 4b7a81923c636716d2b035574ca569018c723f21 (HEAD -> main)
Author: Prem Kumar Ponuthorai <ppremk@gmail.com>
Date: Mon Apr 5 23:56:05 2021 +0200

  Moved data to mydata

commit 57cbafaf8f20187395f6806aa7bc579fcbf7acde
Author: Prem Kumar Ponuthorai <ppremk@gmail.com>
Date: Mon Apr 5 23:37:48 2021 +0200

  Add some files
```

### A Note on Tracking Renames

Git, on the other hand, doesn’t keep track of a rename. You can move or copy hello.txt
anywhere you want, but doing so affects only tree objects. (Remember that tree
objects store the relationships between content, whereas the content itself is stored in
blobs.) A look at the differences between two trees makes it obvious that the same
unique blob has moved to a new place. And even if you don’t explicitly examine the
differences, every part of the system knows it already has that blob, so every part
knows it doesn’t need another copy of it.

### The .gitignore File

Earlier in this chapter, you saw how to use the .gitignore file to exclude main.o,
an irrelevant file. As in that example, you can skip any file by adding its name
to .gitignore in the same directory. Additionally, you can ignore the file everywhere by
adding it to the .gitignore file in the topmost directory of your repository.

A .gitignore file can contain a list of filename patterns that specify what files to ignore.
The pattern format of .gitignore is as follows:

```shell
$ cat .gitignore
# Example Pattern Format of a .gitignore file

# Below is not a comment. The "#" is part of an expression as its first character
\#*.tmp

# Literal filename
somefile.log

# Directory exclusion
my_package/

# Glob pattern expression
*.[oa]
*.log
debug/*.o

# Inverting a glob pattern expression (do not ignore the important.log file)
!important.log
```

The Following table lists some example output to match the globbing patterns supported by
the .gitignore file:

| Globbing pattern |                                                  Matches                                                  |
|------------------|:---------------------------------------------------------------------------------------------------------:|
| *.log            |                     .log <br/> important.log <br/> file.log <br/> dir/anotherfile.log                     |
| *.[oa]           |                                            file.o <br/> file.a                                            |
| tmp/             | tmp/files.log <br/> tmp/subdir/files.log <br/> parent/tmp/files.log <br/> grandparent/tmp/files.log <br/> |
| file.log         |                                        file.log <br/> dir/file.log                                        |
| dir/**/file      |                      dir/file <br/> dir/subdir/file <br/> dir/subdir/subsubdir/file                       |
| **/file          |                                 dir/file <br/> anotherdir/file <br/> file                                 |
| file?.log        |                                         file1.log <br/> file2.log                                         |
| !important.log   |             important.log <br/> dir/important.log <br/> (the above files will not be ignored)             |

**TIP -** Two asterisks (**) used adjacently in globbing patterns that include a directory name may match differently.

Furthermore, Git allows you to have a .gitignore file in any directory within your
repository. Each file affects its directory and all subdirectories. The .gitignore rules
also cascade: you can override the rules in a higher directory by including an inverted
pattern (using the initial !) in one of the subdirectories.

```shell
.
└── my_package
├── .gitignore
├── vendor_files
    └── .gitignore

$ cd my_package
$ cat .gitignore
*.o

$ cd my_package/vendor_files
$ cat .gitignore
!driver.o
```

The combination of rules means that Git will ignore all .o files within the repository
but will track one exception, the file driver.o within the vendor_files subdirectory.

## Chapter 6: Merges

Because Git is a distributed version control system, it allows developers in dispersed
geographical locations to make and record changes independently, and it permits
two or more developers to combine their changes at any time, all without a central
repository. Technically, this is an operation that combines two or more different lines
of development, and it is formally known as a merge in Git.

### Merge: A Technical View

In Git, a merge unifies two or more commit histories of branches. Most often, a
merge unites just two branches, although Git supports a merge of three or more
branches at the same time.

A merge must occur within a single repository—that is, all the branches to be
merged must be present in the same repository.

When modifications in one branch do not conflict with modifications found in
another branch, Git computes a merge result and creates a new commit that represents
the new, unified state. But when branches have conflicts, Git does not resolve
the dispute. Instead, Git marks such contentious changes as “unmerged” in the index
and leaves reconciliation up to you.

### Merge Examples

The git merge operation is **context sensitive**. Your current branch is always the target
branch, and changes from other branches are merged into the current branch.
In the following example, we will switch to our main-branch to set it as our current
branch and merge a modified-branch into it:

```shell
$ git checkout main-branch
$ git merge modified-branch
```

#### Preparing for a Merge

As a general rule, your Git life will be much easier if you start each merge with a
clean working directory and index. **During a normal merge, Git creates new versions
of files and places them in your working directory when it is finished**. Furthermore,
Git uses the index to store temporary and intermediate versions of files during the
operation.

If you have modified files in your working directory or if you’ve modified the index
via git add or git rm, then your repository has a dirty working directory or index. If
you start a merge in a dirty state, Git may be unable to combine the changes from all
the branches and from those in your working directory or index in one pass.

#### Merging Two Branches

```shell
$ mkdir merge-conflict

# Initialize new repository
$ git init -b main
Initialized empty Git repository in /merge-conflict/.git/

# Create new file
$ cat > file
Line 1 stuff
Line 2 stuff
Line 3 stuff
^D

# Add and commit file
$ git add file
$ git commit -m "Initial 3 line file"
[main (root-commit) 21a352e] Initial 3 line file
  1 file changed, 3 insertions(+)
  create mode 100644 file
```

Let’s create another commit on the main branch:

```shell
$ cat > other_file
Here is stuff on another file!
^D

$ git add other_file
$ git commit -m "Another file"
[main e5d26c6] Another file
  1 file changed, 1 insertion(+)
  create mode 100644 other_file
```

let’s change to a different branch and modify the first file:

```shell
$ git checkout -b alternate main^
Switched to a new branch "alternate"

$ git show-branch
* [alternate] Initial 3 line file
  ! [main] Another file
--
+   [main] Another file
*+  [alternate] Initial 3 line file
```

Here, the alternate branch is initially forked from the main^ commit, one commit behind the current head.

```shell
$ cat >> file
Line 4 alternate stuff
^D

$ git commit -a -m "Add alternate's line 4"
[alternate 97e7ffe] Add alternate's line 4
  1 file changed, 1 insertion(+)
```

Because the git merge operation is context sensitive, we need to ensure that the main
branch is the target branch and the changes in the alternate branch are merged into
it.

```shell
$ git checkout main
Switched to branch "main"

# Check to ensure no dirty working directory or index
$ git status
On branch main
nothing to commit, working tree clean

# Yep, ready for a merge!

# Git prompts the default merge message in your default editor
# when you hit return, save, and continue
$ git merge alternate
Merge made by the 'ort' strategy.
  file | 1 +
  1 file changed, 1 insertion(+)
```

You can use another commit graph viewing tool, a part of git log, to see what’s been done:

```shell
$ git log --graph --decorate --pretty=oneline --abbrev-commit

* 2dce921 (HEAD -> main) Merge branch 'alternate'
|\
| * 97e7ffe (alternate) Add alternate's line 4
* | e5d26c6 Another file
|/
* 21a352e Initial 3 line file
```

Now, you can say, **“I merged the source branch into this target branch.”**

#### A Merge with a Conflict

```shell
$ git checkout main
$ cat >> file
Line 5 stuff
Line 6 stuff
^D

$ git commit -a -m "Add line 5 and 6"
[main 6c5634c] Add line 5 and 6
  1 file changed, 2 insertions(+)

$ git checkout alternate
Switched to branch "alternate"

$ git show-branch
* [alternate] Add alternate's line 4
  ! [main] Add line 5 and 6
--
+   [main] Add line 5 and 6
*+  [alternate] Add alternate's line 4

# In this branch, "file" left off with "Line 4 alternate stuff"

$ cat >> file
Line 5 alternate stuff
Line 6 alternate stuff
^D

$ cat file
Line 1 stuff
Line 2 stuff
Line 3 stuff
Line 4 alternate stuff
Line 5 alternate stuff
Line 6 alternate stuff

$ git diff
diff --git a/file b/file
index a29c52b..802acf8 100644
--- a/file
+++ b/file
@@ -2,3 +2,5 @@ Line 1 stuff
Line 2 stuff
Line 3 stuff
Line 4 alternate stuff
+Line 5 alternate stuff
+Line 6 alternate stuff

$ git commit -a -m "Add alternate line 5 and 6"
[alternate 0ca87a4] Add alternate line 5 and 6
  1 file changed, 2 insertions(+)
```

Let’s review the scenario. The current branch history looks like this:

```shell
$ git show-branch
* [alternate] Add alternate line 5 and 6
!   [main] Add line 5 and 6
--
*   [alternate] Add alternate line 5 and 6
+   [main] Add line 5 and 6
*+  [alternate^] Add alternate's line 4
```

```shell
$ git checkout main
Switched to branch "main"

$ git merge alternate
Auto-merging file
CONFLICT (content): Merge conflict in file
Automatic merge failed; fix conflicts and then commit the result.
```

When a merge conflict like this occurs, you should almost invariably investigate the
extent of the conflict using the git diff command. Here, the single file named file
has a conflict in its content.

The git diff command shows the differences between the file in your working
directory and the index:

```shell
$ git diff
diff --cc file
index 4d77dd1,802acf8..0000000
--- a/file
+++ b/file
@@@ -2,5 -2,5 +2,10 @@@ Line 1 stuf
    Line 2 stuff
    Line 3 stuff
    Line 4 alternate stuff
++<<<<<<< HEAD:file
    +Line 5 stuff
    +Line 6 stuff
++=======
+ Line 5 alternate stuff
+ Line 6 alternate stuff
++>>>>>>> alternate:file
```

The previous output shows that the conflict covers lines 5 and 6, where different
changes were deliberately made in the two branches. It’s then up to you to resolve the
conflict. When resolving a merge conflict, you are free to choose any resolution you
would like for the file. That includes picking lines from only one branch or the other,
or picking a mix from both branches, or even making up something completely new
and different. Although that last option might not be fixing the conflict entirely, it is
still a valid choice.

In this case, we resolve the conflict by choosing a line from each branch as the
makeup of our resolved version. The edited file now has this content:

```shell
$ cat file
Line 1 stuff
Line 2 stuff
Line 3 stuff
Line 4 alternate stuff
Line 5 stuff
Line 6 alternate stuff
```

If you are happy with the conflict resolution, to mark it as resolved, you should git
add the file to the index, staging it for the next commit:

After you have resolved conflicts and staged final versions of each file in the index
using git add, it is finally time to commit the merge using git commit.

```shell
$ git add file


$ git commit
# Edit merge commit message
[main f1fa82f] Merge branch 'alternate'

$ git show-branch
! [alternate] Add alternate line 5 and 6
*   [main] Merge branch 'alternate'
--
-   [main] Merge branch 'alternate'
+*  [alternate] Add alternate line 5 and 6
```

### Working with Merge Conflicts

Let’s create two different branches with two different variants of a file:

```shell
$ git init -b main
Initialized empty Git repository in /tmp/conflict/.git/

$ echo hello > hello
$ git add hello
$ git commit -m "Initial hello file"
[main (root-commit) e8a1845] Initial hello file
  1 file changed, 1 insertion(+)
  create mode 100644 hello

$ git checkout -b alt
Switched to a new branch "alt"
$ echo world >> hello
$ echo 'Yay!' >> hello
$ git commit -a -m "One world"
[alt 84e436c] One world
  1 file changed, 2 insertions(+)

$ git checkout main
$ echo worlds >> hello
$ echo 'Yay!' >> hello
$ git commit -a -m "All worlds"
[main 0d7dfb7] All worlds
  1 file changed, 2 insertions(+)
```

```shell
$ git merge alt
Auto-merging hello
CONFLICT (content): Merge conflict in hello
Automatic merge failed; fix conflicts and then commit the result.
```

#### Locating Conflicted Files

Luckily, Git keeps track of problematic files by marking each one in the index as conflicted or unmerged.

You can also use either the git status command or the git ls-files -u command
to show the set of files that remain unmerged in your working tree.

```shell
$ git status
On branch main
You have unmerged paths.
(fix conflicts and run "git commit")
(use "git merge --abort" to abort the merge)

Unmerged paths:
(use "git add <file>..." to mark resolution)
  both modified: hello

no changes added to commit (use "git add" and/or "git commit -a")

$ git ls-files -u
100644 ce013625030ba8dba906f756967f9e9ca394464a 1   hello
100644 e63164d9518b1e6caf28f455ac86c8246f78ab70 2   hello
100644 562080a4c6518e1bf67a9f58a32a67bff72d4f00 3   hello
```

#### Inspecting Conflicts

When a conflict appears, the working directory copy of each conflicted file is
enhanced with three-way diff or merge markers (also commonly referred to as conflict
resolution markers, when addressing a merge conflict).

```shell
$ cat hello
hello
<<<<<<< HEAD
worlds
=======
world
>>>>>>> alt
Yay!
```

The three-way merge marker lines (<<<<<<<<, ========, and >>>>>>>>) are automatically generated, but they’re just meant
to
be read by you, not (necessarily) a program. You should delete
them with your text editor once you resolve the conflict. A quick
method to ensure that all markers are deleted is to run the git
diff -–check command, which highlights any remaining merge
markers.

##### git diff with conflicts

Git has a special, merge-specific variant of git diff to display the changes made
against both parents simultaneously. In the example, it looks like this:

```shell
$ git diff
diff --cc hello
index e63164d,562080a..0000000
--- a/hello
+++ b/hello
@@@ -1,3 -1,3 +1,7 @@@
  hello
++<<<<<<< HEAD
  +worlds
++=======
+ world
++>>>>>>> alt
  Yay!
```

So what does it all mean? It’s the simple combination of two diffs: one of the first
parent, called HEAD, and one of the second parent, or alt. (Don’t be surprised if the
second parent is an absolute SHA1 name representing some unnamed commit from
some other repository!) To make things easier, Git also gives the second parent the
special name MERGE_HEAD.

```shell
$ git diff HEAD
diff --git a/hello b/hello
index e63164d..1f2f61c 100644
--- a/hello
+++ b/hello
@@ -1,3 +1,7 @@
hello
+<<<<<<< HEAD
worlds
+=======
+world
+>>>>>>> alt
  Yay!

$ git diff MERGE_HEAD
diff --git a/hello b/hello
index 562080a..1f2f61c 100644
--- a/hello
+++ b/hello
@@ -1,3 +1,7 @@
hello
+<<<<<<< HEAD
+worlds
+=======
world
+>>>>>>> alt
  Yay!
```

If you line up the two diffs side by side, all the text except the + columns are the same,
so Git prints the main text only once and prints the + columns next to each other.
Figure 6-2 illustrates this.

![Merged diffs side by side](images/mergedDiffsSideBySide.jpg)

The conflict found by git diff has two columns of information prepended to each
line of output. A plus sign (+) in a column indicates a line addition, a minus sign
(–) indicates a line removal, and a blank indicates a line with no change. The first
column shows what’s changing versus your version, and the second column shows
what’s changing versus the other version. The conflict marker lines are new in both
versions, so they get a ++. The world and worlds lines are new in only one version or
the other, so they have just a single + in the corresponding column.

#### How Git Keeps Track of Conflicts

Git keeps track of all the information about a conflicted merge by keeping a record of
the information in the following areas:

- .git/MERGE_HEAD contains the SHA1 of the commit you’re merging in. You
  don’t really have to use the SHA1 yourself; Git knows to look in that file whenever
  you talk about MERGE_HEAD. It stores the SHA-1 hash of the commit that is being merged into the current branch. This
  allows Git to keep track of the commit that is being merged, so that it can complete the merge operation correctly.
  Once the merge is complete, this file is automatically removed.
- .git/MERGE_MSG contains the default merge message used when you git commit after resolving the conflicts.
- The Git index contains **three copies of each conflicted file: the merge base, “our”
  version, and “their” version**. These three copies are assigned the stage numbers 1, 2, and 3, respectively.
- The conflicted version (merge markers and all) is not stored in the index. Instead,
  it is stored in a file in your working directory. **When you run git diff without
  any parameters, the comparison is always between what’s in the index and what’s
  in your working directory**.

To see how the index entries are stored, you can use the git ls-files plumbing
command as follows:

```shell
$ git ls-files -s
100644 ce013625030ba8dba906f756967f9e9ca394464a 1 hello
100644 e63164d9518b1e6caf28f455ac86c8246f78ab70 2 hello
100644 562080a4c6518e1bf67a9f58a32a67bff72d4f00 3 hello
```

The -s option to git ls-files shows all the files with all stages. If you want to see only the conflicted files, use the
-u option instead.

#### Finishing Up a Conflict Resolution

Now that the file is fully merged and resolved, git add reduces the index to just a
single copy of the hello file again:

```shell
$ git add hello
$ git ls-files -s
100644 ebc56522386c504db37db907882c9dbd0d05a0f0 0 hello
```

That lone 0 between the SHA1 and the pathname tells you that the stage number for a
nonconflicted file is zero.

You must work through all the conflicted files as recorded in the index. You cannot
commit as long as there is an unresolved conflict. Therefore, as you fix the conflicts
in a file, run git add (or git rm, git update-index, etc.) on the file to clear its
conflict status.

Finally, you can git commit the end result and use git show to see the merge commit:

```shell
$ cat .git/MERGE_MSG
Merge branch 'alt'

# Conflicts:
#   hello

$ git commit
[main d67ecec] Merge branch 'alt'

$ git show
commit d67ecec075281cebb32a9eedd76242b6e9ac76a8 (HEAD -> main)
Merge: 0d7dfb7 84e436c
Author: Prem Kumar Ponuthorai <ppremk@demo.com>
Date: Sun Sep 5 21:49:53 2021 +0200

  Merge branch 'alt'

diff --cc hello
index e63164d,562080a..ebc5652
--- a/hello
+++ b/hello
@@@ -1,3 -1,3 +1,3 @@@
hello
- worlds
-world
++everyone
Yay!
```

#### Aborting or Restarting a Merge

This will restore the index with the versions of the file that are marked as conflicted
(the versions of the file you see when you run git ls-files -u).

```shell
$ git checkout -m
```

This command restores both your working directory and the index to the state
immediately prior to the git merge command.

```shell
$ git reset --hard ORIG_HEAD
```

Prior to beginning the merge operation, Git saves your original branch HEAD in the
ORIG_HEAD ref for just this purpose.

You can initiate a git merge request with a dirty working directory, but if you
execute git reset --hard, your dirty state prior to the merge is not fully restored.
Instead, the reset loses your dirty state in the working directory area. In other words,
you requested a --hard reset to the HEAD state!

### Merge Strategies

#### Degenerate Merges

There are two common degenerate scenarios that lead to merges, and they are called
already up-to-date and fast-forward. Because neither of these scenarios actually introduces
a new merge commit after performing the git merge.

##### Already up-to-date

When all the commits from the other branch (its HEAD) are already present in
your target branch, even if it has advanced on its own, **the target branch is said to
be already up-to-date**. As a result, no new commits are added to your branch.

```shell
# Show that alt is already merged into main
$ git show-branch
! [alt] One world
*   [main] Merge branch 'alt'
--
-   [main] Merge branch 'alt'
+*  [alt] One world

# Try to merge alt into main again
$ git merge alt
Already up to date.
```

##### Fast-forward

A fast-forward merge happens when your HEAD branch is already fully present
and represented in the other branch. This is the inverse of the already up-to-date case.

![Fast-forward merge](images/fastForwardMerge.jpg)

Each new merge is a new commit, so the sequence will never converge on a steady
state and reveal that the two branches are identical.

#### Normal Merges

The following merge strategies produce a final commit, known as the merge commit,
which is added to your current branch and represents the combined state of the merge:

##### Resolve

The resolve strategy operates on only two branches, locating the common ancestor
as the merge basis and performing a direct three-way merge by applying the
changes from the merge base to the tip of the other branch HEAD onto the current branch.

##### Recursive

The recursive strategy is similar to the resolve strategy in that it can join only two
branches at once. However, it is designed to handle the scenario where there is
**more than one merge base between the two branches**. In this case, Git forms a
temporary merge of all the common merge bases and then uses that as the base
from which to derive the resulting merge of the two given branches via a normal
three-way merge algorithm.

The temporary merge basis is thrown away, and the final merge state is committed on your target branch.

![Simple criss-cross merge](images/recursiveMerges.jpg)

The nodes a and b are both merge bases for a merge between A and B. Either
one could be used as the merge base and yield reasonable results. In this case, the
recursive strategy would merge a and b into a temporary merge base, using that as the
merge base for A and B.
Because a and b could have the same problem, merging them could require another
merge of still older commits. That is why this algorithm is called recursive.

##### Octopus

The octopus strategy is specifically designed to merge more than two branches
simultaneously. Conceptually, it is fairly simple; internally, it calls the recursive
merge strategy multiple times, once for each branch you are merging.
However, this strategy cannot handle a merge that requires any form of conflict
resolution that would necessitate user interaction. In such a case, you are forced
to do a series of normal merges, resolving the conflicts one step at a time.

##### Merge-ort

The merge-ort strategy implements the recursive strategy, but internally it is
a complete rewrite from the ground up. It boasts a significant performance
improvement and resolves some long-standing issues regarding imprecise merge
outcomes.

It does so by caching and reusing internal computational commons when implementing
a merge. The merge-ort strategy also allows developers who are working
in repositories with partial clones to conclude more merge operations without

#### Specialty Merges

There are two special merge strategies that you should be aware of because they can
sometimes help you solve strange problems. The two special strategies are ours and subtree.

These merge strategies each produce a final commit, added to your current branch,
that represents the combined state of the merge:

##### Ours

The ours strategy merges in any number of other branches, but it actually
discards changes from those branches and uses only the files from the current
branch. The result of an ours merge is identical to the current HEAD, but any other
named branches are also recorded as commit parents. This is useful if you know
you already have all the changes from the other branches but want to combine
the two histories anyway. That is, it lets you record that you have somehow
performed the merge, perhaps directly by hand, and that future Git operations
shouldn’t try to merge the histories again. Git can treat this as a real merge no
matter how it came to be.

##### Subtree

The subtree strategy merges in another branch, but everything in that branch
is merged into a particular subtree of the current tree. You don’t specify which
subtree; Git determines that automatically.

**Ours and subtree merges**

You can use these two merge strategies together. For example, once upon a time, the
gitweb program (which is now part of Git) was developed outside the main git.git
repository. But at revision 0a8f4f, its entire history was merged into git.git under
the gitweb subtree. If you wanted to do something similar, you could proceed as
follows:

1. Copy the current files from the gitweb.git project into the gitweb subdirectory
   of your project.
2. Commit them as usual.
3. Pull from the gitweb.git project using the ours strategy:
   ```shell
    $ git pull -s ours gitweb.git main
   ```
   You use ours here because you know that you already have the latest version of
   the files and you have already put them exactly where you want them (which is
   not where the normal recursive strategy would have put them).
4. In the future, you can continue to pull the latest changes from the gitweb.git
   project using the subtree strategy:
   ```shell
    $ git pull -s subtree gitweb.git main
   ```

Because the files already exist in your repository, Git knows automatically which
subtree you put them in and performs the updates without any conflicts.

#### Applying Merge Strategies

==> Comming soon

#### Merge Drivers

Each of the merge strategies described in this chapter uses an underlying merge
driver to resolve and merge each individual file. **A merge driver accepts the names of
three temporary files that represent the common ancestor, the target branch version,
and the other branch version of a file**. The driver modifies the target branch version
to have the merged result.

**The text merge driver** leaves the usual three-way merge markers (<<<<<<<<, ========, and >>>>>>>).

**The binary merge driver** keeps the target branch version of the file and leaves the file
marked as a conflict in the index. Effectively, that forces you to handle binary files by hand.

The final built-in **merge driver, union**, simply leaves all the lines from both versions
in the merged file.

### How Git Thinks About Merges

**Merges and Git’s Object Model**

In most version control systems, each commit has only one parent. On such a
system, when you merge some_branch into my_branch, you create a new commit on
my_branch with the changes from some_branch. Conversely, if you merge my_branch
into some_branch, this creates a new commit on some_branch containing the changes
from my_branch. Merging branch A into branch B and merging branch B into branch
A are two different operations.

However, the Git designers noticed that each of these two operations results in the
same set of files when you’re done. The natural way to express either operation is
simply to say, “Merge all the changes from some_branch and another_branch into a single branch.”

In Git, the merge yields a new tree object with the merged files, but it also introduces
a new commit object on only the target branch. After these commands:

```shell
$ git checkout my_branch
$ git merge some_branch
```

![Object model after a merge](images/ObjectModelAfterAMerge.jpg)

In Figure 6-17, each Cx is a commit object, and each Tx represents the corresponding
tree object. Notice how there is one common merged commit (CZC) that has
both CC and CZ as commit parents, but it has only one resulting set of files represented
in the TZC tree. The merged tree object symmetrically represents both source
branches equally. But because my_branch was the checked-out branch into which the
merge happened, only my_branch has been updated to show the new commit on it;
some_branch remains where it was.

This is not just a matter of semantics. It reflects Git’s underlying philosophy that all
branches are created equal.3

### Squash Merges

Suppose some_branch had contained not just one new commit but 5 or 10 or even
hundreds of commits. In most systems, merging some_branch into my_branch would
involve producing a single diff, applying it as a **single patch** onto my_branch, and
creating one new element in the history. This is called a squash commit because it
**“squashes” all the individual commits into one big change**. As far as the history of
my_branch is concerned, the history of some_branch would be lost.

In Git, the two branches are treated as equal, so it’s improper to squash one side or
the other. Instead, the entire history of commits on both sides is retained.

### Why Not Just Merge Each Change One by One?

==> Comming soon

# Part 3: Intermediate Skills

## Chapter 8: Finding Commits

In this chapter we’ll teach you techniques you can use to find specific commits and
their metadata. We’ll focus on **three methods you can leverage to search through
your repository’s commit history**. The first method is very robust and is helpful in
locating a single commit satisfying your search criteria. The second method provides
information about commits that introduced changes to a file, and the third method
uses a specific search variation with the regular git log command.

### Using git bisect

==> Comming soon

### Using git blame

Another tool you can use to help identify a particular commit is git blame. This
command tells you who last modified each line of a file and which commit made the
change:

```shell
$ git blame -L 35, init/version.c

4865ecf1 (Serge E. Hallyn 2006-10-02 02:18:14 -0700 35) },
^1da177e (Linus Torvalds 2005-04-16 15:20:36 -0700 36) };
4865ecf1 (Serge E. Hallyn 2006-10-02 02:18:14 -0700 37) EXPORT_SYMBOL_GPL(init_uts_ns);
3eb3c740 (Roman Zippel 2007-01-10 14:45:28 +0100 38)
c71551ad (Linus Torvalds 2007-01-11 18:18:04 -0800 39) /* FIXED STRINGS!
Don't touch! */
c71551ad (Linus Torvalds 2007-01-11 18:18:04 -0800 40) const char linux_banner[] =

3eb3c740 (Roman Zippel 2007-01-10 14:45:28 +0100 41) "Linux version "
UTS_RELEASE "
```

**TIP -** The -L option allows you to specify ranges when used with the git
blame command. Here’s an example of how to execute the option: git blame -L start-line-no,end-line-no.

### Using Pickaxe

The -S option to git log is called pickaxe. That’s brute-force archeology for you.
Whereas git blame tells you about the current state of a file, git log -Sstring
searches back through the history of a file’s diffs for the given string. By searching
the actual diffs between revisions, this command can find commits that perform a
change in both additions and deletions:

```shell
$ git log -Sinclude --pretty=oneline --abbrev-commit init/version.c
cd354f1... [PATCH] remove many unneeded #includes of sched.h
4865ecf... [PATCH] namespaces: utsname: implement utsname namespaces
63104ee... kbuild: introduce utsrelease.h
1da177e... Linux-2.6.12-rc2
```

In the preceding code, each commit listed on the left (cd354f1, etc.) will either add
or delete lines that contain the word include. Be careful, though. If a commit both
adds and subtracts exactly the same number of instances of lines with your key word,
that won’t be shown. The commit must have a change in the number of additions and
deletions in order to count.

**TIP -** Using the option -G with the git log command will also show
commits that match a specified regular expression, regardless of
whether the number of additions or removals is balanced or not.

## Chapter 9: Altering Commits

Git provides several tools and commands specifically designed to help you modify and
improve the commit history catalogued within your repository.

There are many valid reasons why you might modify or rework a commit or your
overall commit sequence. Here are a few examples:

- You can fix a problem before it becomes a legacy issue.
- You can decompose a large, sweeping change into a number of small, thematic commits. Conversely, you can combine
  individual changes into a larger commit.
- You can incorporate review feedback and suggestions throughout the development lifecycle of your project.
- You can reorder commits into a sequence that does’t break a build requirement.
- You can order commits into a more logical sequence.
- You can remove debug code that was committed accidentally.
- You can remove sensitive data in code that was committed “accidentally.”

### Philosophy of Altering Commit History

When it comes to manipulating the development history, there are several schools of
thought. One philosophy might be termed **realistic history**: every commit is retained
and nothing is altered.

One variant of this is known as a **fine-grained realistic history**, where you commit
every change as soon as possible, ensuring that each and every step is saved for
posterity. Another option is **didactic realistic history**, where you take your time and
commit only your best work at convenient and suitable moments.

Given the opportunity to adjust the history—possibly cleaning up a bad intermediate
design decision or rearranging commits into a more logical flow—you can create a
more **“idealistic” history**.

So is **a detailed realistic history without information loss the best approach? Or is a
clean history better?** Perhaps an intermediate representation of the development is
warranted. Or, with a clever use of Git branches, perhaps you could represent both a
fine-grained realistic history and an idealized history in the same repository.

Git gives you the ability to clean up the actual history and turn it into a more idealized
or cleaner one before it is published or committed to public record. Whether you
choose to do so, to keep a detailed record without alteration, or to pick some middle
ground is entirely up to you and your project policies.

### Caution About Altering History

As a general guideline, you should feel free to alter and improve your repository
commit history as long as no one has obtained a copy of your repository. Or, to be
more pedantic, you can alter a specific branch of your repository as long as no one
has a copy of that branch. The notion to keep in mind is **you shouldn’t rewrite, alter,
or change any part of a branch that’s been made available and might be present in a shared repository**.

![Your unpublished history](images/unpublishedHistory.jpg)

In this situation, you should be very careful to leave commits earlier than W alone.
However, until you republish your main branch, there is no reason you can’t modify
commits W through Z. This could include reordering, combining, and removing one
or more commits or, obviously, adding even more commits as new development.

You might end up with a new and improved commit history, as depicted in Figure
9-3. In this example, commits X and Y have been combined into one new commit;
commit W has been slightly altered to yield a new, similar commit, W'; commit Z has
been moved earlier in the history; and a new commit, P, has been introduced.

![Your new history](images/alteredNewHistory.jpg)

### Using git revert

When executed, the git revert commit command applies the inverse of the given
commit (where the commit represents a snapshot of your repository at a moment in
time). Generally, this command is used to introduce a new commit that reverses the
effects of a given commit.

**The revert does’t alter the existing history within a repository. Instead, it adds
a new commit to the history. Thus this command is typically regarded as a safe
command to use when altering the commits of a shared repository**.

A common application for git revert is to undo the effects of a commit that is
buried, perhaps deeply, in the history of a branch. In Figure 9-4, a history of changes
has been built up on the main branch. For some reason, perhaps through testing,
commit D has been deemed faulty.

![Before simple git revert](images/beforeSimpleGitRevert.jpg)

One way to fix the situation is to make edits to undo the effects of D and then commit
the reversal directly. You might note in your commit message that the purpose of this
commit is to revert the changes that were caused by the **earlier commit**.

An easier approach is to simply run git revert:

```shell
$ git revert main~3 # commit D
```

![After simple git revert](images/afterSimpleGitRevert.jpg)

### Changing the HEAD Commit

One of the easiest ways to alter the most recent commit on your current branch
is by using **git commit --amend**. Typically, amend implies that the commit has
fundamentally the same content but some aspect requires adjustment or tidying.
The actual commit object that’s reintroduced into the object store will, of course, be different.

A frequent use of git commit --amend is to fix typos **right after a commit**. However,
this is not the only use. As with any commit, this command can amend any file or
files in the repository and can add or delete a file as part of the new commit.

Pictorially, altering the HEAD or top commit using git commit --amend changes the
commit graph from that shown in Figure 9-6 to that shown in Figure 9-7.

![Git Commit Amend](images/commitAmend.jpg)

Here, the substance of the C commit is still the same, but it has been altered to obtain
C'. The HEAD ref has been changed from the old commit, C, so that it points to the
replacement ref, C'.

**TIP -** If you’ve followed closely, you will have noticed that with each git
commit --amend, a new commit SHA1 ID was generated (based on the changed content) and reintroduced to the Git object
store.

This command can also edit the meta-information on a commit. For example, by
specifying the --author option, you can alter the author of the commit:

```shell
$ git commit --amend --author "Bob Miller <kbob@example.com>"
# ...just close the editor...

$ git log
commit 0e2a14f933a3aaff9edd848a862e783d986f149f
Author: Bob Miller <kbob@example.com>
Date: Thu Jun 26 15:14:03 2008 -0500

Initial speech that sounds familiar.
```

### Using git reset

The git reset command changes your repository and working directory to a **known
state**. Specifically, git reset **adjusts the HEAD ref to a given commit** and, by default,
updates the index to match that commit.

You might construe git reset as “destructive” because it can overwrite and destroy
changes in your working directory. Indeed, data can be lost.

The git reset command has three main options: --soft, --mixed, and --hard.
These options influence how either the index or the working directory of your
repository will be updated to respect the git reset operation.

#### git reset --soft commit

The --soft option changes the HEAD ref to point to the given commit. The
contents of your index and working directory are left unchanged. This version
of the command has the “least” effect, changing only the state of a symbolic
reference so it points to a new commit.

![git reset --soft](images/gitResetSoft.jpg)

#### git reset --mixed commit

The --mixed option changes HEAD to point to the given commit. Your index
contents are also modified to align with the tree structure named by commit,
but your working directory contents are left unchanged. This version of the
command leaves your index as if you had just staged all the changes represented
by commit, and it tells you what remains modified in your working directory.
Note that --mixed is the default mode for git reset.

![git reset --mixed](images/gitResetMixed.jpg)

#### git reset --hard commit

The --hard option changes the HEAD ref to point to the given commit. The contents
of your index are also modified to agree with the tree structure named by
the named commit. Furthermore, your working directory contents are changed to
reflect the state of the tree represented by the given commit.

![git reset --hard](images/gitResetHard.jpg)

In terms of the object model, git reset moves the current branch HEAD within
the commit graph to a specific commit. Just remember, if you specify --hard, your
working directory is transformed as well.

Next, let’s look at some examples of how git reset operates.

```shell
$ git init -b main
Initialized empty Git repository in /tmp/reset/.git/

$ echo Do >> main_file

$ git add main_file

$ git commit -m "Do"
[main (root-commit) d8789aa] Do
  1 file changed, 1 insertion(+)
  create mode 100644 main_file

$ echo Fa >> file_1
$ git add file_1
$ git commit -m "Fa"
[main cf6315c] Fa
  1 file changed, 1 insertion(+)
  create mode 100644 file_1

$ ls
  file_1    main_file

$ git log --oneline
cf6315c (HEAD -> main) Fa
d8789aa Do

$ echo Mi >> file_2
$ git add file_2

$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
    new file:   file_2

$ git reset --soft HEAD^

$ git log --oneline
d8789aa (HEAD -> main) Do

# Files in the directory
$ ls
file_1  file_2  main_file

# Git status after reset soft shows that both
# file_2 and file_1 are in the index directory
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
    new file: file_1
    new file: file_2

# Create new commit with both file_1 and file_2
$ git commit -m "Fa and Mi"
[main 0c8a4ba] Fa and Mi
  2 files changed, 2 insertions(+)
    create mode 100644 file_1
    create mode 100644 file_2

$ git log --oneline
0c8a4ba (HEAD -> main) Fa and Mi
d8789aa Do
```

With the addition of the content from the new files, you may need to alter the
sequence of commits to show a logical progression of work.
Let’s continue:

```shell
$ echo Re >> file_3
$ echo So >> file_4

# --mixed is the default reset option,
# thus you don’t need to explicitly supply the option
$ git reset HEAD^

$ git log --oneline
d8789aa (HEAD -> main) Do

# Files in the directory
$ ls
file_1  file_2  file_3  file_4  main_file

# Git status after reset mixed shows all files are in the working directory
$ git status
On branch main
Untracked files:
(use "git add <file>..." to include in what will be committed)
    file_1
    file_2
    file_3
    file_4

# Create new commit with all files to reflect
# a logical sequence of commit history
$ git add file_3
$ git commit -m "Re - content from file_3"
[main 61e676f] Re - content from file_3
  1 file changed, 1 insertion(+)
  create mode 100644 file_3
  
# Continue to add and commit files in the
# correct logical order based on their content
$ git add file_2
$ git commit -m "Mi - content from file_2"
[main 4ecc185] Mi - content from file_2
1 file changed, 1 insertion(+)
  create mode 100644 file_2

$ git add file_1
$ git commit -m "Fa - content from file_1"
[main 4d72acb] Fa - content from file_1
1 file changed, 1 insertion(+)
  create mode 100644 file_1

$ git add file_4
$ git commit -m "So - content from file_4"
[main 3ab8f23] So - content from file_4
1 file changed, 1 insertion(+)
  create mode 100644 file_4

$ git log --oneline
3ab8f23 (HEAD -> main) So - content from file_4
4d72acb Fa - content from file_1
4ecc185 Mi - content from file_2
61e676f Re - content from file_3
d8789aa Do  
```

Because the --mixed option resets the index, you must restage any changes you want
in the new commit. This gives you the opportunity to re-edit existing files, add other
files, or perform other changes before making a new commit.

In some cases, you may want to eliminate the series of new commits entirely because
you don’t care about its content. To do this, you can use git reset --hard commit:

```shell
$ git log --oneline
3ab8f23 (HEAD -> main) So - content from file_4
4d72acb Fa - content from file_1
4ecc185 Mi - content from file_2
61e676f Re - content from file_3
d8789aa Do

$ git reset --hard HEAD~4
HEAD is now at d8789aa Do

$ git log --oneline
d8789aa (HEAD -> main) Do

# Files in the directory
$ ls
main_file

# Git status after reset hard resets the index and working directory
# to reflect the state when main_file was committed
$ git status
On branch main
nothing to commit, working tree clean

# Create new commit with new content and file name
$ echo "Do Re Mi Fa So" >> new_file
$ git add new_file
$ git commit -m "Add new_file"
[main 46623d8] Add new_file
1 file changed, 1 insertion(+)
  create mode 100644 new_file

$ git log --oneline
46623d8 (HEAD -> main) Add new_file
d8789aa Do
```

The --hard option has the effect of pulling the main branch back to a specified state.
In our example, it modifies the working directory to mirror the specified (HEAD~4)
state, specifically, the state when the main_file in your working directory was created.

**TIP -** But be careful. Just because you can name other commits using a branch name, this
is not the same as checking the branch out. Throughout the git reset operation,
you remain on the same branch. You can alter your working directory to look like the
head of a different branch, but you are still on your original branch.

### Using git cherry-pick

The command git cherry-pick commit **applies the changes introduced by the
named commit on the current branch**. It will introduce a new, distinct commit.
Strictly speaking, using git cherry-pick does’t alter the existing history within a
repository; instead, it **adds to the history**.

As with other Git operations that introduce changes via the process of applying a diff,
**you may need to resolve conflicts** to fully apply the changes from the given commit.

The command git cherry-pick is typically used to introduce particular commits
from one branch within a repository onto a different branch.

![Before git cherry-pick of one commit](images/beforeCheryPick.jpg)

```shell
$ git checkout rel_2.3
$ git cherry-pick dev~2 # commit F, above
```

None of the commits following F are applied after F'; only the named commit is picked and applied.

![After git cherry-pick of one commit](images/afterCheryPick.jpg)

Another common use for cherry-pick is to rebuild a series of commits by selectively
picking a batch from one branch and introducing them onto a new branch.

![Before git cherry-pick shuffle](images/beforeCheryPickShuffle.jpg)

```shell
$ git checkout main
$ git cherry-pick my_dev~1 # Y
$ git cherry-pick my_dev~3 # W
$ git cherry-pick my_dev~2 # X
$ git cherry-pick my_dev # Z
```

![After git cherry-pick shuffle](images/afterCheryPickShuffle.jpg)

### reset, revert, and checkout

The three Git commands reset, revert, and checkout can be somewhat confusing
because all appear to perform similar operations. However, there are some good guidelines and rules for when each
command should
and should not be used.

- If you want to change to a different branch, use git checkout or git switch. Your
  current branch and HEAD ref change to match the tip of the given branch.

- The git reset command does not change your branch. However, if you supply the
  name of a branch, it will change the state of your current working directory to look
  like the tip of the named branch. In other words, git reset is intended to reset the
  current branch’s HEAD reference.

- If you want to change to a different branch, use git checkout or git switch. Your
  current branch and HEAD ref change to match the tip of the given branch.

### Rebasing Commits

The git rebase command is used to **alter where a sequence of commits is based**.
This command requires at least the name of the other branch onto which your
commits will be relocated. By default, the commits from the current branch that are
not already on the other branch are rebased.

A common use for git rebase is to keep a series of commits that you are developing
up to date with respect to another branch, usually a main branch or a tracking branch
from another repository.

![Before git rebase](images/beforeRebase.jpg)

```shell
$ git checkout topic
$ git rebase main

or

$ git rebase main topic
```

![After git rebase](images/afterRebase.jpg)

Using the git rebase command in situations like the one shown in Figure 9-16
is often called **forward porting**. In this example, the topic branch has been forward ported
to the main branch.

The git rebase command may also be used to completely transplant a line of development
from one branch to an entirely different branch using the **--onto option**.

![Before git rebase transplant](images/beforeRebaseTransplant.jpg)

```shell
$ git rebase --onto main maint^ feature
```

![After git rebase transplant](images/afterRebaseTransplant.jpg)

**TIP -** The rebase operation relocates commits one at a time from each respective original
commit location to a new commit base. As a result, each commit that is moved might have conflicts to resolve.

Once all conflicts are resolved and the index has been updated with the results, the
rebase operation can be resumed using the **git rebase --continue** command. The
command resumes its operation by committing the resolved conflict and proceeding
to the next commit in the series being rebased.

If, while inspecting a rebase conflict, you decide that this particular commit really
isn’t necessary, then you can also instruct the git rebase command to simply skip
this commit and move to the next one by using **git rebase --skip**.

Finally, if the rebase operation turns out to be the totally wrong thing to do,
**git rebase --abort** abandons the operation and restores the repository to the state prior
to issuing the original git rebase.

#### Using git rebase -i

Suppose you start writing a haiku (a traditional Japanese poem) and manage to
compose two full lines before checking it in:

```shell
$ git init -b main
Initialized empty Git repository in .git/

$ cat haiku
Talk about colour
No jealous behaviour here

$ git add haiku
$ git commit -m "Start my haiku"
[main (root-commit) 1cc856c] Start my haiku
  1 file changed, 2 insertions(+)
  create mode 100644 haiku
```

Your writing continues, but you decide you really should use the American spelling of
color instead of the British spelling. So you make a commit to change it:

```shell
$ git diff
diff --git a/haiku b/haiku
index 088bea0..958aff0 100644
--- a/haiku
+++ b/haiku
@@ -1,2 +1,2 @@
-Talk about colour
+Talk about color
  No jealous behaviour here

$ git commit -a -m "Use color instead of colour"
[main b2c5047] Use color instead of colour
  1 file changed, 1 insertion(+), 1 deletion(-)
```

Finally, you develop the final line and commit it:

```shell
$ git diff
diff --git a/haiku b/haiku
index 958aff0..cdeddf9 100644
--- a/haiku
+++ b/haiku
@@ -1,2 +1,3 @@
  Talk about color
  No jealous behaviour here
+I favour red wine

$ git commit -a -m "Finish my colour haiku"
[main e0d8d39] Finish my colour haiku
  1 file changed, 1 insertion(+)
```

However, again you (really, it’s us) have a spelling quandary and decide to change all
British “ou” spellings to the American “o” spelling:

```shell
$ git diff
diff --git a/haiku b/haiku
index cdeddf9..064c1b5 100644
--- a/haiku
+++ b/haiku
@@ -1,3 +1,3 @@
  Talk about color
-No jealous behaviour here
-I favour red wine
+No jealous behavior here
+I favor red wine

$ git commit -a -m "Use American spellings"
[main 0aff702] Use American spellings
  1 file changed, 2 insertions(+), 2 deletions(-)
```

At this point, you’ve accumulated a history of commits that looks like this:

```shell
$ git show-branch --more=4
[main] Use American spellings
[main^] Finish my colour haiku
[main~2] Use color instead of colour
[main~3] Start my haiku
```

After looking at the commit sequence or receiving review feedback, you decide that
you prefer to complete the haiku before correcting it and want the following commit
history:

```shell
[main] Use American spellings
[main^] Use color instead of colour
[main~2] Finish my colour haiku
[main~3] Start my haiku
```

Reordering, editing, removing, squashing multiple commits into one, and splitting
one commit into several commits are all easily performed by the git rebase command
using the -i or --interactive option. This command allows you to modify
the commits that make up a branch and place them back onto the same branch or
onto a different branch.

```shell
$ git rebase -i main~3
```

You will be placed in an editor on a file that looks like this:

```shell
pick b2c5047 Use color instead of colour
pick e0d8d39 Finish my colour haiku
pick 0aff702 Use American spellings
# Rebase 1cc856c..0aff702 onto 1cc856c (3 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup [-C | -c] <commit> = like "squash" but keep only the previous
#                    commit's log message, unless -C is used, in which case
#                    keep only this commit's message; -c is same as -C but
#                    opens the editor
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')
# d, drop <commit> = remove commit
# l, label <label> = label current HEAD with a name
# t, reset <label> = reset HEAD to a label
# m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
# .       create a merge commit using the original merge commit's
# .       message (or the oneline, if no original merge commit was
# .       specified); use -c <commit> to reword the commit message
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
```

The first three lines list the commits within the editable commit range you specified
on the command line. The commits are initially listed in order from oldest to most
recent and have the pick verb on each one. **If you were to leave the editor now, each
commit would be picked (in order), applied to the target branch, and committed**. The
lines preceded by a # are helpful reminders that are ignored by the program.

To follow the listed steps, simply reorder the commits in your editor as follows and exit it:

```shell
pick e0d8d39 Finish my colour haiku
pick b2c5047 Use color instead of colour
pick 0aff702 Use American spellings
```

Recall that the very first commit for the rebase is the “Start my haiku” commit. The
next commit will become “Finish my colour haiku,” followed by the “Use color…”
and “Use American…” commits:

```shell
$ git rebase -i main~3

# reorder the first two commits and exit your editor

Successfully rebased and updated refs/heads/main.

$ git show-branch --more=4
[main] Use American spellings
[main^] Use color instead of colour
[main~2] Finish my colour haiku
[main~3] Start my haiku
```

Still following the outlined order, your next step is to squash the two spelling commits
into just one commit. Again, issue the git rebase -i main~3 command. This
time, convert the commit list from:

```shell
  pick e0d8d39 Finish my colour haiku
  pick b2c5047 Use color instead of colour
  pick 0aff702 Use American spellings

to:

  pick da10180 Finish my colour haiku
  pick 3dd2279 Use color instead of colour
  squash d83e71c Use American spellings
```

Finally, the results of the rebase sequence can be seen:

```shell
$ git rebase -i main~3

# squash and rewrite the commit log message

[detached HEAD 0692bda] Use American spellings
Date: Sun Oct 3 14:36:00 2021 +0200
  1 file changed, 3 insertions(+), 3 deletions(-)
Successfully rebased and updated refs/heads/main.

$ git show-branch --more=4
[main] Use American spellings
[main^] Finish my colour haiku
[main~2] Start my haiku
```

#### rebase Versus merge

Rebasing a sequence of commits to the tip of a branch is similar to merging the two
branches; in either case, the new head of that branch will have the combined effect of
both branches represented.

The process of rebasing a sequence of commits causes Git to generate entirely new
sequences of commits. They have new SHA1 commit IDs, are based on a new initial
state, and represent different diffs even though they involve changes that achieve the
same ultimate state.

When faced with a situation like that shown in Figure 9-16, rebasing it into Figure
9-17 does’t present a problem because no other commit relies on the branch
being rebased. However, even within your own repository you might have additional
branches based on the one you wish to rebase. Consider the graph shown in
Figure 9-20.

![Before git rebase multibranch](images/beforeRebaseMultibranch.jpg)

You might think that executing the command:

```shell
# Move onto tip of main the dev branch
$ git rebase main dev
```

You expect the graph in Figure 9-21. **But it does not**.

![Desired git rebase multibranch](images/desiredRebaseMultibranch.jpg)

Instead, you get the following output, and you obtain the graph in Figure 9-22. This
is because, during a rebase, Git stores all changes made by commits in the current
branch to a temporary location internally and then reapplies them to the target
branch, one by one, in order:

```shell
$ git rebase main dev
Successfully rebased and updated refs/heads/dev.
```

![Actual git rebase multibranch](images/actualRebaseMultibranch.jpg)

The commits X', Y', and Z' are the new versions of the old commits that stem from
B. The old X and Y commits both still exist in the graph because they are still reachable
from the dev2 branch. However, **the original Z commit has been removed because it is
no longer reachable**. The branch name that was pointing to it has been moved to the
new version of that commit.

If this resulting graph is actually what you want, then you’re done. More likely,
moving the entire branch (including subbranches) is what you really want. To achieve
that graph, you will, in turn, need to rebase the dev2 branch on the new Y' commit
on the dev branch:

```shell
$ git rebase dev^ dev2
Successfully rebased and updated refs/heads/dev2.
```

And this is the graph shown in Figure 9-21.

Depending on your development style and your ultimate intent, having the original
branch development history linearized when it is rebased may or may not be acceptable.
If you have already published or provided the commits on the branch that you
wish to rebase, consider the negative ramifications on others.
If the rebase operation isn’t the right choice and you still need the branch changes,
then merging may be the correct choice.

The following concepts are important to remember:

- Rebase rewrites commits as new commits.
- Old commits that are no longer reachable are gone.
- Any user of one of the old, pre-rebase commits might be stranded.
- If you have a branch that uses a pre-rebase commit, you might need to rebase it in turn.
- If there is a user of a pre-rebase commit in a different repository, they still have a copy of that commit even though
  it has moved in your repository; the user will now have to fix up their commit history too.

## Chapter 10: The Stash and the Reflog

Do you ever feel overwhelmed in your daily development cycle when the constant
interruptions, demands for bug fixes, and requests from coworkers or managers all
pile up and clutter the real work you are trying to do? If so, the stash was designed to
help you!

### The Stash

The stash is a mechanism for capturing your work in progress, allowing you to
save it and return to it at a more convenient time. Sure, you can already do that
using Git’s existing branch and commit mechanisms, but the stash lets you quickly
capture your entire index and working directory with one simple command, leaving
your repository clean, uncluttered, and ready for an alternate development direction.
Another single command restores the index and the working directory, allowing you
to your resume where you left off.

#### Use Case: Interrupted Workflow

Whatever the circumstance, you realize that you must store your work in progress,
clean your slate and work tree, and start afresh. This is a perfect opportunity for git
stash:

```shell
$ cd the-git-project
# edit a lot, in the middle of something

# High-Priority Workflow Interrupt!
# Must drop everything and do something else now!

$ git stash push
Saved working directory and index state WIP on main: 1En0v80 ...

# edit high-priority change
# add and commit the changes

# continue with stashed work in progress
$ git stash pop
```

And resume where you were!

Since push is the default option for the git stash command, you can leave out the
option when specifying a stash. Git also supplies a default log message when saving a
stash, but you can supply your own message to better remind you of what you were
working on, for example:

```shell
$ git stash -m "WIP: Doing real work on my stuff"
```

As you might surmise by the use of pop to restore your state, the two basic stash
commands, git stash push and git stash pop, implement a stack of stash states.
That allows your interrupted workflow to be interrupted yet again! Each stashed
context on the stack can be managed independently of your regular commit process.

The git stash pop command restores the context saved by a previous push operation
on top of your current working directory and index (for the stash to pop the
previously stored context of an index, you will need to push the staged changes
with the option git stash push --staged). And by restore, we mean that the pop
operation takes the stash content and **merges those changes into the current state**,
rather than just overwriting or replacing files. Nice, huh? Keep in mind that your
working directory must match the index for this operation to complete, as stated in
the git stash manual pages.

When you use git stash pop, the command may or may not fully succeed
in re-creating the full state you originally had at the time it was saved. Because
the application of the saved context can be performed on top of a different commit,
**merging may be required, complete with possible user resolution of any conflicts**.

After a successful pop operation, Git will automatically remove your saved state
from the stack of saved states. This means that, once applied, the stash state will
be “dropped.” However, when conflict resolution is needed, Git will not automatically
drop the state, just in case you want to try a different approach or want to restore
it onto a different commit. Once you clear the merge conflicts and want to proceed,
you should use the git stash drop command to manually remove the stash from
the stash stack. Otherwise, Git will maintain an ever-growing1 stack of contexts:

```shell
$ git stash drop
Dropped refs/stash@{0} (7ec158448f301a4fb4f7cb567225ddb1af135bde)
```

In the preceding example, if we had executed git stash drop without explicitly
referencing the stash entry stash@{0}, **the most recent stash entry in the stash stack
would have been dropped**.

If you just want to re-create the context you have saved in a stash state without
dropping it from the stack, use **git stash apply**. Thus, a git stash pop command
is a successful git stash apply followed by a git stash drop.

##### Viewing the stashed context

The git stash list command lists the stack of saved contexts from most to least recent:

```shell
$ mkdir my-repo
$ cd my-repo
$ git init -b main
$ cd my-repo
Initialized empty Git repository in /tmp/my-repo/.git/

$ echo "hello" >> file1
$ git add file1
$ git commit -m "Add file 1"
[main (root-commit) 9841192] add file 1
  1 file changed, 1 insertion(+)
  create mode 100644 file1
  
$ echo "Git" >> file2
$ git add file2
$ git commit -m "Add file 2"
[main 24d4b0a] add file 2
  1 file changed, 1 insertion(+)
  create mode 100644 file2

$ ls
  file1   file2
  
$ echo "some foo" >> file1

$ git status
On branch main
Changes not staged for commit:
    (use "git add <file>..." to update what will be committed)
    (use "git restore -- <file>..." to discard changes in working directory)
      modified: file1 
      
no changes added to commit (use "git add" and/or "git commit -a")

$ git stash -m "Tinkered file1"
Saved working directory and index state On main: Tinkered file1

$ git commit --dry-run
On branch main
nothing to commit, working directory clean

$ echo "some bar" >> file2

$ git stash -m "Messed with file2"
Saved working directory and index state On main: Messed with file2

$ git stash list
stash@{0}: On main: Messed with file2
stash@{1}: On main: Tinkered file1

$ echo "new" >> file3

# Stashing will fail for any new untracked file
$ git stash -m "Add new untracked file3"
No local changes to save

# Add the option -u to stash new untracked file to the stash stack
$ git stash -u -m "Add new untracked file3"
Saved working directory and index state On main: Add new untracked file3 

$ git stash list
stash@{0}: On main: Add new untracked file3
stash@{1}: On main: Messed with file2
stash@{2}: On main: Tinkered file1     
```

**TIP -** Git always numbers the stash entries, with the most recent entry being zero. As
entries get older, they increase in numerical order. As such, the different stash entry
names are stash@{0} and stash@{1}.

#### Use Case: Updating Local Work in Progress with Upstream Changes

Another classic use case for git stash is when you have local changes that are
not entirely complete but you want to pull in the latest changes from the upstream
repository to evaluate whether your current changes break the repository with work
from the new changes. In the Git manuals, this is referenced as the “pull into a dirty
tree” scenario. It goes something like this: you’re developing in your local repository
and have made several commits. You still have some modified files that haven’t been
committed yet, but you realize there are upstream changes that you want to make. If
you have conflicting modifications, a simple git pull will fail, refusing to overwrite
your local changes. One quick way to work around this problem is to use git stash:

```shell
$ git pull
# ... pull fails due to merge conflicts ...

$ git stash
Saved working directory and index state WIP on main: e4896bd ...

$ git pull
$ git stash pop
Already up to date.
On branch main
...
...
Dropped refs/stash@{0} (39351f8d3bd89116df89a67119831638d6268180)
```

At this point, **you may or may not need to resolve conflicts created by the pop**.

If you have new, uncommitted (and hence “untracked”) files as part of your local
development, it is possible that a git pull that would also introduce a file of the
same name might fail, thus not wanting to overwrite your version of the new file.
In this case, add the **--include-untracked option to your git stash** so that it also
stashes your new, untracked files along with the rest of your modifications. That will
ensure a completely clean working directory for the pull.

In a similar scenario, git stash can be used when you want to move modified work
out of the way, enabling a clean pull --rebase. This would typically happen just
prior to pushing your local commits upstream:

```shell
# ... edit and commit ...
# ... more editing and working...

$ git commit --dry-run
# On branch main
# Your branch is ahead of 'origin/main' by 2 commits.
#
# Changed but not updated:
#   (use "git add <file>..." to update what will be committed)
#   (use "git restore -- <file>..." to discard changes in working directory)
#   
#     modified: file1.h
#     modified: file1.c
#
no changes added to commit (use "git add" and/or "git commit -a")
```

At this point, you may decide that the commits you have already made should
go upstream, but you also want to leave the modified files here in your working
directory. However, Git refuses to pull:

```shell
$ git pull --rebase
error: cannot pull with rebase: You have unstaged changes.
error: please commit or stash them.
```

Again, this is where git stash helps:

```shell
$ git stash
Saved working directory and index state WIP on main: 5955d14 Some commit log.

$ git pull --rebase
remote: Counting objects: 63, done.
remote: Compressing objects: 100% (43/43), done.
remote: Total 43 (delta 36), reused 0 (delta 0)
Unpacking objects: 100% (43/43), done.
From ssh://git/var/git/my_repo
  871746b..6687d58 main -> origin/main
Successfully rebased and updated refs/heads/main.
```

After you pull in upstream commits and rebase your local commits on top of them,
your repository is in good shape to send your work upstream. If desired, you can
readily push them now:

```shell
# Push upstream now if desired!
$ git push
```

or after restoring your previous working directory state:

```shell
$ git stash pop
Auto-merging file1.h
On branch main
Your branch is ahead of 'origin/main' by 2 commits.

Changed but not updated:
  (use "git add <file>..." to update what will be committed)
  (use "git restore -- <file>..." to discard changes in working directory)
    modified: file1.h
    modified: file1.c
no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (7e2546f5808a95a2e6934fcffb5548651badf00d)

$ git push
```

If you decide to git push after popping your stash, remember that only completed,
committed work will be pushed. There’s no need to worry about pushing your partial,
uncommitted work. There is also no need to worry about pushing your stashed
content: the stash is purely a local notion.

![Pushing only completed, uncommitted work upstream](images/Pushingonlycompleteduncommittedworkupstream.jpg)

#### Use Case: Converting Stashed Changes Into a Branch

Sometimes, stashing your changes leads to a sequence of development on your
branch, and restoring your stashed state on top of those changes may not make sense.
In addition, merge conflicts might make popping difficult. Nonetheless, you may still
want to recover the work you stashed. In situations like this, Git offers the git stash
branch command to help you. This command converts the contents of a saved stash
into a new branch based on the commit that was current at the time the stash entry
was made. Let’s see how that works on a repository with a bit of history in it:

```shell
$ git log --pretty=one --abbrev-commit
d5ef6c9 Some commit.
efe990c Initial commit.
```

Some files are modified and subsequently stashed:

```shell
$ git stash
Saved working directory and index state WIP on main: d5ef6c9 Some commit.
```

Note that the stash was made against commit d5ef6c9.

Due to other development reasons, more commits are made, and the branch drifts
away from the d5ef6c9 state:

```shell
$ git log --pretty=one --abbrev-commit
2c2af13 Another mod
1d1e905 Drifting file state.
d5ef6c9 Some commit.
efe990c Initial commit.

$ git show-branch -a
[main] Another mod
```

And although the stashed work is available, it does’t apply cleanly to the current main branch:

```shell
$ git stash list
stash@{0}: WIP on main: d5ef6c9 Some commit.

$ git stash pop
Auto-merging foo
CONFLICT (content): Merge conflict in foo
Auto-merging bar
CONFLICT (content): Merge conflict in bar
The stash entry is kept in case you need it again.
```

Therefore, we need to reset some state and take a different approach, creating a new
branch called mod that contains the stashed changes:

```shell
$ git reset --hard main
HEAD is now at 2c2af13 Another mod

$ git stash branch mod
Switched to a new branch 'mod'
On branch mod
Changes not staged for commit:
    (use "git add <file>..." to update what will be committed)
    (use "git restore -- <file>..." to discard changes in working directory)
        modified: bar
        modified: foo
    
no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (96e53da61f7e5031ef04d68bf60a34bd4f13bd9f)
```

There are several important points to notice here. First, **notice that the branch is
based on the original commit d5ef6c9, and not on the current HEAD commit 2c2af13**:

```shell
$ git show-branch -a
! [main] Another mod
* [mod] Some commit.
  --
+ [main] Another mod
+ [main^] Drifting file state.
  +* [mod] Some commit.
```

Finally, reconstituting the stash state doesn’t automatically commit any of your
changes onto the new branch. All the stashed file modifications (and index changes, if
desired) are still left in your working directory on the newly created and checked-out
branch:

```shell
$ git commit --dry-run
# On branch mod
# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
# modified: bar
# modified: foo
#
no changes added to commit (use "git add" and/or "git commit -a")
```

At this point, you can commit the changes onto the new branch, presumably as a
precursor to further development or merging as you deem necessary:

```shell
$ git commit -a -m "Stuff from the stash"
[mod 42c104f] Stuff from the stash
2 files changed, 2 insertions(+), 0 deletions(-)

$ git show-branch
! [main] Another mod
*  [mod] Stuff from the stash
--
*  [mod] Stuff from the stash
+  [main] Another mod
+  [main^] Drifting file state.
+* [mod^] Some commit.
```

**TIP -** The ability to create stashes might be appealing, but be careful not to overuse it and
create too many stashes. And don’t just convert them to named branches to make them linger!

### The Reflog

The **reflog is a record of changes to the tips of branches within nonbare repositories**.
Every time an update is made to any ref, including HEAD, the reflog is updated to
record how that ref has changed. Think of the reflog as a trail of breadcrumbs showing
where you and your refs have been. With that analogy, you can also use the reflog
to follow your trail of crumbs and trace back through your branch manipulations.

Some of the basic operations that record reflog updates include:

- Cloning
- Pushing
- Making new commits
- Changing or creating branches
- Rebase operations
- Reset operations

**TIP -** A bare repository is a repository that is set up on a server and
has no working directory. You can think of it as being similar to a blueprint.

So, what does the reflog look like?

```shell
a44d980 HEAD@{0}: reset: moving to main
79e881c HEAD@{1}: commit: last foo change
a44d980 HEAD@{2}: checkout: moving from main to fred
a44d980 HEAD@{3}: rebase -i (finish): returning to refs/heads/main
a44d980 HEAD@{4}: rebase -i (pick): Tinker bar
a777d4f HEAD@{5}: rebase -i (pick): Modify bar
e3c46b8 HEAD@{6}: rebase -i (squash): More foo and bar with additional stuff.
8a04ca4 HEAD@{7}: rebase -i (squash): updating HEAD
1a4be28 HEAD@{8}: checkout: moving from main to 1a4be28
ed6e906 HEAD@{9}: commit: Tinker bar
6195b3d HEAD@{10}: commit: Squash into 'more foo and bar'
488b893 HEAD@{11}: commit: Modify bar
1a4be28 HEAD@{12}: commit: More foo and bar
8a04ca4 HEAD@{13}: commit (initial): Initial foo and bar.
```

Although the reflog records transactions for all refs, git reflog show displays the
transactions for only one ref at a time. The previous example shows the default ref,
HEAD. If you recall that branch names are also refs, you will realize that you can
also get the reflog for any branch as well. From the previous example, we can see
that there is also a branch named fred, so we can display its changes in another command:

```shell
$ git reflog fred
a44d980 fred@{0}: reset: moving to main
79e881c fred@{1}: commit: last foo change
a44d980 fred@{2}: branch: Created from HEAD
```

So what good is all that? Here’s the interesting aspect of the reflog: the sequentially
numbered HEAD names (e.g., HEAD@{1}) can be used as symbolic names of commits
for any Git command that takes a commit, for example:

```shell
$ git show HEAD@{10}
commit 6195b3dfd30e464ffb9238d89e3d15f2c1dc35b0
Author: Jon Loeliger <jdl@example.com>
Date: Sat Oct 29 09:57:05 2011 -0500
Squash into 'more foo and bar'
diff --git a/foo b/foo
index 740fd05..a941931 100644
--- a/foo
+++ b/foo
@@ -1,2 +1 @@
-Foo!
-more foo
+junk
```

One more concern to address: if Git is maintaining a transaction history of every
operation performed on every ref in the repository, does’t the reflog eventually
become huge?

Luckily, no. Git automatically runs a garbage collection process occasionally. **During
this process, some of the older reflog entries are expired and dropped**. Normally, a
commit that is otherwise not referenced or reachable from some branch or ref will
expire after a default of 30 days, and commits that are reachable expire after a default
of 90 days. Take a look at Figure 10-3.

![Unreachable commits](images/unreachableCommits.jpg)

In Figure 10-3, commits G, H, and I are unreachable commits. Commits A through F
are reachable commits. The key here is where the HEAD is pointing to. You can see that
for commits G, H, and I, HEAD is in a detached HEAD mode, and those commits are not
associated with a branch name. This is a result of directly checking out to commit B,
followed by adding new commits from that point on.

```shell
$ git reflog expire --expire=now --all
$ git gc
```

## Chapter 11:

### Repository Concepts

#### Bare and Development Repositories

A development repository is used for normal, daily development. It maintains the
notion of a current branch and provides a checked-out copy of the current branch in
a working directory. All of the repositories mentioned in the book so far have been
development repositories.

In contrast, a bare repository has no working directory and shouldn’t be used for
normal development. Also, a bare repository has no notion of a checked-out branch.
Think of a bare repository as simply the contents of the .git directory. In other words,
you shouldn’t make commits in a bare repository.

A bare repository might seem to be of little use, but its role is crucial: to serve as
an authoritative focal point for collaborative development. **Other developers clone
and fetch from the bare repository and push updates to it**.

```shell
# Development (nonbare) repo
$ cd /tmp

$ git init -b main fluff
Initialized empty Git repository in /private/tmp/fluff/.git/
```

If you issue a git clone command with the --bare option, Git creates a bare
repository; otherwise, a development repository is created.
Notice that we did not say that git clone --bare creates a
new or empty repository. We said it creates a bare repository.
And that newly cloned repository will contain a copy of the content from the upstream repository.

#### Repository Clones
The **git clone** command creates a new Git repository based on the original repository
that you specify via a filesystem or network address.

In normal git clone use, the local development branches of
the original repository, stored within .git/refs/heads/, become
remote-tracking branches in the new clone under .git/refs/remotes/.
Remote-tracking branches within .git/refs/remotes/ in the original
repository are not cloned.

```shell
$ git clone my_website new_website
```

Here, my_website is considered the original, “remote” repository. The new, resulting
clone is new_website.

By default, each new clone maintains a link back to its parent repository via a remote
called origin. However, the original repository has no knowledge of nor does it
maintain a link to any clone. It is purely a one-way relationship.

The name origin isn’t special in any way. If you don’t want to use it, simply specify an
alternative name with the --origin name option during the clone operation.

```shell
$ git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git  --origin somename
```

#### Remotes






