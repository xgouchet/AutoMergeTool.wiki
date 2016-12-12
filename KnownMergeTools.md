# Known Merge Tools


Internal tools refer to automatic conflict solvers bundled with AMT.

External tools refer to 3rd party, usually manual, merge tools. They are known in the sense that you don't have to configure their command line invocation.

## Internal (Language agnostic)

### MergeWovenConflicts (`mwc`)

This tool will handle any conflict for which the local and remote modify different lines (eg: local modifies lines 1,2 and 5, remote modifies lines 3 and 4).

You can add the following options :

 - **mergetool.mac.report** : sets the type of report (cf [Reporting](Reporting))

### MergeAdditionConflicts (`mac`)

This tool will handle any conflict for which the local and remote versions add content in the same place.

You can add the following options :

 - **mergetool.mac.order** : sets the preference when adding both sides; can be `remotefirst` (default), `localfirst`, or `ask`
 - **mergetool.mac.report** : sets the type of report (cf [Reporting](Reporting))

## Internal (Language specific)

### MergeJavaImports (`mji`)

This tool will handle any conflict within the imports section of your java files.

You can add the following options :

 - **mergetool.mji.order** : specify the way to order imports. Presets include Android Studio : `android`; IntelliJ Idea : `idea`; and Eclipse : `eclipse`

## External

### Meld (`meld`)


