# How to get custom repos

Alright, let's assume you just installed Ataraxia GNU/Linux, and you want to install a piece of software. But, it doesn't happen to be in the Ataraxia repos. You're probably wondering how to get a repo that has something you need or want. But, you don't know how to add a repo. So, here is a guide on how to add custom repos on Ataraxia GNU/Linux.


## How to actually add custom repos

Best way to get custom repos, is cloning the repo into a specific folder under /usr/ports. Run the following command to clone the repo via git:

    git clone [url of repo] /usr/ports/[repo-name]

Replace the [url of repo] with the url of the repo you wish to clone, and [repo-name] with the name of the repo, and replace spaces with dashes.


## Editing make.conf

To add a custom repo, add it to tsukuri.

    vim /etc/tsukuri/make.conf

Scroll down to "repos="/usr/ports/packages" and add your repo by adding a space, then type the path of the repo you just cloned earlier, like this:

    repos="/usr/ports/packages /usr/ports/[repo-name]"

Of course, replace [repo-name] with the name of the repo. Write and quit.

If there is a "stuff" folder in the repo, add it to the main "stuff" folder on the official repo.

    cd /usr/ports/[repo-name]/stuff && cp -r * /usr/ports/stuff

Congrats! You just added a custom repo! Go ahead and try emerging a package from the custom repo!