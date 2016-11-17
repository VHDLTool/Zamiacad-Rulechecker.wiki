As a preamble the reading of the user guide would be useful to fully understand the next chapters.

All report files are created by default in directories:

* “$PROJECT_ROOT\rule_checker\reporting\rule\Algo\rc_report_rule_RuleID_RuleName\” for rules algo
* “$PROJECT_ROOT\rule_checker\reporting\rule\Help\rc_report_rule_RuleID_RuleName\” for rules help
* “$PROJECT_ROOT\rule_checker\reporting\tool\rc_report_tool_RuleID_RuleName\” for tools

Reports are named rc_report_tool\_`RuleID`\_`RuleName`.xml for tools selector execution and rc_report_rule\_`RuleID`\_`RuleName`.xml for rules (algo and help) selector execution.

All xml report files are based on xsd schemas that are available in the delivery: [rc_report_tool.xsd](https://raw.githubusercontent.com/wiki/VHDLTool/Zamiacad-Rulechecker/resources/xsd/rc_report_tool.xsd) validates the tool reports while [rc_report_rule.xsd](https://raw.githubusercontent.com/wiki/VHDLTool/Zamiacad-Rulechecker/resources/xsd/rc_report_tool.xsd) validates the rule ones.

Here is a detailed description of:

* The [Tool](RC-ToolFeatures) features
* The [Rule](RC-RuleFeatures) features

A [glossary](RC-glossary) is also available.