# Installation

## Clone the project

Clone (or [download](https://github.com/xgouchet/ArachneMergeTool/archive/master.zip)) this project to an
*appropriate* repository of your choice (eg : `/opt/ArachneMergeTool`)

    $ git clone https://github.com/xgouchet/ArachneMergeTool.git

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
        tools = abc;xyz
        
Alternatively, you can just type the following in a shell prompt (ommit the `--global` to only set the configuration for the current repository) :

    $ git config --global amt.tools abc;xyz

The above config will launch the `abc`, then `xyz` tool to solve any conflicted file. 

AMT knows a few common manual merge tools (see [Known Merge Tools](KnownMergeTools)), but if you want to use an unknown tool, you can configure
it yourself as you would in a git config file : 

    [mergetool "custom"]
        cmd = /path/to/custom --args $BASE $LOCAL $REMOTE $MERGED

For more information, read the [Configuration page](Configuration), or see the official [Git Mergetool documentation](https://git-scm.com/docs/git-mergetool)
