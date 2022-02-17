After Installing Git, We need to get familiar on how to use it in Local repository and the Workflow of Git. 
The first thing we need to do 
```
* Create a project/repository in Gitlab/Github
* Make a directory ,which we will use for committing code, in local System and enter the directory
* Copy (or clone) the repository to your local machine
```

To have a better understanding of the workflow , we need to understand the terms used in the following diagram
![image](https://user-images.githubusercontent.com/99729853/154398357-69e5bc96-7929-46ef-9993-e002440c1630.png)

## Explanation of Diagram
### Working Directory 
 It consists of files that you are currently working on. The Readme file or code ,we wish to put to our central repo, is created, viewed or modified in the working directory.

### Staging Area
Staging area is like a rough draft space, it's where we can  add the version of a Readme file or code. It is used to build up a set of changes that we want to commit together.

### Local Repository
Git local repository is the one on which we will make local changes. It is  a local repo present on our computer. Local repository has exactly the same features and functionality as any other Git repository. 

## Commands used in the Local Repo
```
git init : turns a directory into an empty Git repository
git clone : to create a local working copy of an existing remote repository
git add : adds files in the to the staging area for Git
git commit: record the changes made to the files to a local repository
git status : returns the current state of the repository
git log : to show the chronological commit history for a repository
git push : sends local commits to the remote repository
