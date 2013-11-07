## Setup
* Fork the repo by clicking the **Fork** button on the repo's github page
* Clone the repo and set it up so that it pulls from the upstream (BloomBooks) repo but pushes to your forked repo:

Run the following commands:

      git clone https://github.com/BloomBooks/BloomDesktop.git
      git config remote.origin.pushurl git@github.com:<githubusername>/BloomDesktop.git

* Configure your local repo so that you get notified of whitespace problems:

Run the following command:

      git config core.whitespace space-before-tab,indent-with-non-tab,blank-at-eol,tabwidth=4

## Workflow

It's easiest if you work on a topic branch. When the change is ready you commit, push to your forked repo and create a pull request. Afterwards you pull from the upstream repo.

    # create topic branch
    git checkout -b ImplementFoo
    # hack away
    # commit change
    git add mynewfile
    git commit -m "Implement new feature foo"
    # upload to your forked repo
    git push origin ImplementFoo:ImplementFoo

Once you pushed your change to your forked repo on GitHub you can create a pull request on the github page of your forked repo: in the right column click on **Pull Requests**, then click the button **New pull request**.

The top line now shows on the left the target repo and branch (*base fork* and *base*) where the changes will end up, and to the right the source repo and branch (*head fork* and *compare*). Click the **Edit** button to change those. The *base fork* should be `BloomBooks/BloomDesktop`, *base* branch the branch where your changes should end up, e.g. `linux`. *Head fork* should be your forked repo and *compare* your topic branch.

