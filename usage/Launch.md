# Launch Tools verification

Tools Verification can be executed from menu rule checker -> tools selector on the upper bar of ZamiaCad.

A window then appears with a list of all tools supported by rule checker:

[[/usage/resources/usage/RCToolSelector.png]]

Only one tool needs parameters (REQ_AR3_Logical_Cone) and the source is inevitably the rulechecker. This cannot be changed.

The user selects which tools he wants to check and then click on launch button.

The user can click on the reports in the "Log file" column to open them.

# Launch Rules verification

Rules Verification can be executed from menu rule checker -> rules selector on the upper bar of ZamiaCad.

A window then appears with a list of all rules imported from handbook rulesets defined by rc_config.xml.

[[/usage/resources/usage/RCRuleSelector.png]]

Rules are classified in 2 categories:

* **help**: report will be generated to help reviewers analyzing if rule is passed or not.
* **algo**: report will be generated and will return whether rule is passed or failed on current VLSI project.

The user can change the source of the parameters for the rules that allows it, either the rulechecker parameter file (by default) or the handbook.

The user selects which rules he wants to check and then click on launch button.

A status is given for all executed rules with associated reports in case of failed **algo** rules or reported **help** rules.

The user can click on the reports in the "Log file" column to open them. 

See the detailed description of the [logs reports](Logs).

# command line

The analysis can also be done in [command line mode](Command-line)