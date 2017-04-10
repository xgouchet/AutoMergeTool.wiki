# Configuration

Please note that every configuration described here can be added either to your global `~/.gitconfig` file or to per-project `.git/config` files.

## AMT 

### Conflict solvers

The basic AMT configuration you need is set the list of solvers which will be applied, in order, on each conflicted file.

When one of the solver solves the last conflict in the file, remaining solvers will be ignored.

Usually it's a good practice to leave your preferred manual solver as the last in the tool chain. eg : 

    [amt]
        tools = gen_simplify;gen_additions;gen_deletions;meld

### Additional options

You can set the tool to verbose to log each which solvers are used on which conflict

    [amt]
        tools = ...
        verbose = true

The log of the process will then look like this : 

     Normal merge conflict for 'src/main/Foo.java':
      {local}: modified file
      {remote}: modified file
     [AMT] → Trying merge with gen_simplify
     [AMT] ✗ gen_simplify didn't solve all conflicts
     [AMT] → Trying merge with gen_additions
     [AMT] ✗ gen_additions didn't solve all conflicts
     [AMT] → Trying merge with gen_deletions
     [AMT] ✗ Ignoring tool gen_deletions (unknown tool)
     [AMT] → Trying merge with gen_woven
     [AMT] ✓ gen_woven merged successfully

### Keeping reports

Most automatic solvers provided within AMT can output reports on solved and unsolved conflicts (see [Reporting](Reporting)). By default, AMT deletes all report files when all conflicts are solved. You can make AMT keep those reports even when the merge is a success. 

    [amt]
        tools = ...
        keepReports = true

## Merge Tools


### Basic configuration

The basic configuration of merge tools is the same as the standard Git config. Here are the options every mergetool can have : 

 - `cmd` : a specific command line invocation. The $BASE, $LOCAL, $REMOTE and $MERGED variables will be replace with the path of the corresponding files.
 - `path` : for [known merge tools](KnownMergeTools), the invocation uses the tool's name. If the tool is not reachable is the Path, you can specify a different path to the executable here. This is usefull when you have different versions of a tool installed on your computer.
 - `trustExitCode` : if this option is set to true, then the exit code of the executable will be used as an indication that the merge is fully successfull (or not). 
 - `extensions` : a semi-colon separated list of file extensions to allow a tool to be used on specific files. Eg: if the `extensions` lists `htm;html`, the tool will only run on HTML files. 
 - `ignoreExtensions` : a semi-colon separated list of file extensions to prevent a tool to be used on specific files. Eg : if `ignoreExtensions` lists `java;kt`, the tool won't run on java and kotlin files.

### Internal solvers

For a detailed list of all internal solvers, and how to configure them, see the [Known Merge Tools](KnownMergeTools) page.

### Custom mergetools

AMT knows a few common manual merge tools (see [Known Merge Tools](KnownMergeTools)), but if you want to use an unknown tool, you can configure it yourself. Configuring custom merge tools uses the exact same syntax as the one you're used to. For each merge tool, you can add the usual `path` to define the path where the tool is reachable, `cmd` to define yourself the parameters when launching the tool, and `trustExitCode` to let amt/git know that the tool will end with a non zero value if conflicts are not solved.

Here's an example on how you can write those :

    [mergetool "foo"]
        path = /usr/bin/foo.sh
    
    [mergetool "bar"]
        cmd = bar -o 2 --files $LOCAL $MERGED $REMOTE
        trustExitCode = true


Please note that if you provide a `mergetool.<tool>.cmd` value, the `$BASE`, `$LOCAL`, `$REMOTE` and `$MERGED` variables will be replace with the path of the corresponding files.

Also, any additional value that you set in a `mergetool.<tool>` section will be added to the tool invocation. For instance, the following config will append `--auto-merge` to the `meld`
invocation command line, and `--config ~/custom_config` when calling `kdiff`

    [mergetool "meld"]
        auto-merge =
    
    [mergetool "kdiff"]
        config = ~/custom_config


For more information on configuring mergetools, see the [Official `git-mergetool` documentation](https://git-scm.com/docs/git-mergetool)


