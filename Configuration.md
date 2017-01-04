# Configuration


## Custom mergetools

Configuring custom mergetool uses the exact same syntax as the one you're used to.For each merge tool, you can add the usual `path` to define the path where the tool is reachable,
`cmd` to define yourself the parameters when launching the tool, and `trustExitCode` to let amt/git know that the tool will end with a non zero value if conflicts are not solved.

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


