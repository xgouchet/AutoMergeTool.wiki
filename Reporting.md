# Reporting

Most automated tools bundled in AMT have a report feature, that writes a report file next to conflicted files.

To enable reporting, you only need to add the following lines in your `amtconfig` file (cf [Configuration](Configuration)).

    [mergetool "xyz"]
        report = none|solved|unsolved|full

The possible values are :
 - **none** : no report will be written
 - **solved** : the report file will only log conflicts solved by the `xyz` tool
 - **unsolved** : the report file will only log conflicts that the `xyz` tool could not solve
 - **full** : the report file will report both solved and unsolved files

The report file for a file named `foo.ext` will be `foo.ext.xyz-report`.

## Configuration

AMT automatically deletes report files when a when a conflict is successfully solved. If you want to keep the reports anyway,
you can add the following configuration :

    [ArachneMergeTool]
        keepReport = true

