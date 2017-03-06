# Installation

## Clone the project

Clone (or [download](https://github.com/xgouchet/AutoMergeTool/archive/master.zip)) this project to an
*appropriate* repository of your choice (eg : `/opt/AutoMergeTool`)

    $ git clone https://github.com/xgouchet/AutoMergeTool.git

## Configure git

Update your git config, either the global `~/.gitconfig` or the `.git/config` file in a specific repository :

    [merge]
        tool = amt
        conflictstyle = diff3
    [mergetool "amt"]
        cmd = /path/to/amt.py -b "$BASE" -l "$LOCAL" -r "$REMOTE" -m "$MERGED"


Alternatively, you can just type the following in a shell prompt (ommit the `--global` to only set the configuration for the current repository) :


    $ git config --global merge.tool amt
    $ git config --global merge.conflictstyle diff3
    $ git config --global mergetool.amt.cmd 'python /path/to/amt.py -b "$BASE" -l "$LOCAL" -r "$REMOTE" -m "$MERGED"'


## Minimal AMT configuration

AMT requires a minimal configuration. The most basic yet important one is to set the `amt.tools` option in your git config. 

    [amt]
        tools = gen_simplify;gen_additions;meld
        
Alternatively, you can just type the following in a shell prompt (ommit the `--global` to only set the configuration for the current repository) :

    $ git config --global amt.tools gen_simplify;gen_additions;gen_deletions;meld

The above config will launch the `gen_simplify`, then `gen_additions` tool to solve any conflicted file. If neither of those solve all conflicts, then the manual tool (here, `meld`) will be launched. 

You can read the [Configuration](Configuration) page for more details on the configuration, and the [Known Merge Tools](KnownMergeTools) page for a list of available solvers.

## Using AMT

Now that AMT is configured, whenever you get a merge, rebase or cherry-pick conflict, you can use the following line to automatically solves conflicts.

    $ git mergetool

*Note that if you kept another tool as your main `mergetool`, you must add `--tool=amt` to this command.*

---

*For more information, read the [Configuration page](Configuration), or see the official [Git Mergetool documentation](https://git-scm.com/docs/git-mergetool)*
