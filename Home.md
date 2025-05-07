Welcome to the Vanderbilt University Enterprise GitHub. 
Please find information below to get started. 

# Onboarding
https://github.com/The-Vanderbilt-University/vuit-github-public-src/wiki/Onboarding

# Create a Repository
Once you've completed the onboarding process, you may want to [create a repository](https://github.com/The-Vanderbilt-University/vuit-repo-creation-iac?tab=readme-ov-file#vuit-repo-creation-iac).

# Repository Authentication
GitHub no longer supports simple [username / password authentication](https://github.blog/changelog/2021-08-12-git-password-authentication-is-shutting-down/) for Git operations. 

Multiple authentication options are available but the VUIT GitHub team recommends [Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) or [SSH Keys](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github#ssh). 
Personal Access Tokens are good for beginners. If you are experienced with SSH keys feel free to use them.  

You can find the full documentation here: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github

# Tools / Applications
There are [many tools](https://www.hostinger.com/tutorials/best-git-gui-clients/) that provide access to git repositories.

Lots of users opt for the [git command line tool](https://git-scm.com/downloads) as it provides a consistent interface across many systems.

If you're getting started or just prefer a GUI client, you might try [GitHub Desktop](https://desktop.github.com/).


# New to Git?
## Git in general
There's lots of video tutorials for git and GitHub. Here's a few to get you started:  
[Super Short](https://youtu.be/hwP7WQkmECE)  
[Short](https://youtu.be/v_1iqtOnUMg)    
[Medium](https://youtu.be/SWYqp7iY_Tc)   
[Long](https://youtu.be/tRZGeaHPoaw)   

The [GitHub documentation](https://github.com/git-guides) is quite good. 

## Pull Requests
Pull requests provide a workflow for merging proposed changes into protected [branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches). 
They provide a _request_ mechanism for contributors and a _review/approval_ mechanism for repository owners. 

The basic flow works like this:
* Team members [clone](https://github.com/git-guides/git-clone) the [repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories) and create a branch.
* Team members make changes _on their branch_. 
* Team members [commit](https://github.com/git-guides/git-commit) and [push](https://github.com/git-guides/git-push) their branch and create a pull request.  
  * The pull request is a request to [pull](https://github.com/git-guides/git-pull) changes into the protected [branch](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches). 
* Repository owners review/comment and approve or reject the pull request.
* Once approved, the proposed changes (branch) are [merged](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request) into the protected branch (typically main). 
 
Checkout the [GitHub Documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) for a detailed explanation.