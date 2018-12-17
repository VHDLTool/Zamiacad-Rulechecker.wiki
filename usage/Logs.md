# Log Reports 

All XML report files are created by default in directories:

* "$PROJECT_ROOT/rule_checker/reporting/rule/Algo/rc_report_rule_RuleID_RuleName/" for rules algo reports
* "$PROJECT_ROOT/rule_checker/reporting/rule/Help/rc_report_rule_RuleID_RuleName/" for rules help reports
* "$PROJECT_ROOT/rule_checker/reporting/rule" for sonarqube and rules synthesis reports
* "$PROJECT_ROOT/rule_checker/reporting/tool/rc_report_tool_RuleID_RuleName/" for tools reports
* "$PROJECT_ROOT/rule_checker/reporting/tool" for tools synthesis report

Reports are named rc_report_tool/_`RuleID`/_`RuleName`.xml for tools selector execution and rc_report_rule/_`RuleID`/_`RuleName`.xml for rules (algo and help) selector execution.

The synthesis reports are named rc_report_tool.xml, rc_report_rule.xml and rc_sonarqube_rule_report.xml

All XML report files are based on xsd schemas that are available in the delivery: 
* [rc_report_tool.xsd](https://github.com/VHDLTool/Zamiacad-Rulechecker/tree/ruleChecker/share/schemas/rc_report_tool.xsd) validates the tools reports  
* [rc_report_rule.xsd](https://github.com/VHDLTool/Zamiacad-Rulechecker/tree/ruleChecker/share/schemas/rc_report_rule.xsd) validates the rules reports
* [rc_synthesis_tool.xsd](https://github.com/VHDLTool/Zamiacad-Rulechecker/tree/ruleChecker/share/schemas/rc_synthesis_tool.xsd) validates the tools synthesis report  
* [rc_synthesis_rule.xsd](https://github.com/VHDLTool/Zamiacad-Rulechecker/tree/ruleChecker/share/schemas/rc_synthesis_rule.xsd) validates the rules synthesys report

The rulechecker also generates an XML synthesis report for the rules that is compatible to the *SonarQube Test Coverage* plugin. The xsd schema is the following: [rc_sonarqube_rule_report.xsd](https://github.com/VHDLTool/Zamiacad-Rulechecker/tree/ruleChecker/share/schemas/rc_sonarqube_rule_report.xsd)

# LibreOffice Calc usage

The XML report files can be opened and operated using MS Excel as well as LibreOffice Calc. To be able to display them properly in Calc you have to setup the corresponding xslt import scripts, [ImportRules.xsl](https://github.com/VHDLTool/Zamiacad-Rulechecker/tree/ruleChecker/share/schemas/ImportRules.xsl), [ImportTools.xsl](https://github.com/VHDLTool/Zamiacad-Rulechecker/tree/ruleChecker/share/schemas/ImportTools.xsl), [ImportRuleSynthesis.xsl](https://github.com/VHDLTool/Zamiacad-Rulechecker/tree/ruleChecker/share/schemas/ImportRuleSynthesis.xsl) and [ImportToolSynthesis.xsl](https://github.com/VHDLTool/Zamiacad-Rulechecker/tree/ruleChecker/share/schemas/ImportToolSynthesis.xsl).

To add an xslt import filter in LibreOffice Calc please do the following:
* Open the Tool menu then select "XML Filer Settings"

[[/usage/resources/features/RCXMLFilters.png]]

* In the popup create a New filter

[[/usage/resources/features/RCXMLFiltersNew.png]]

* Fill the "General" part by setting a name, the type of file and application used (LibreOffice Calc .ods)

[[/usage/resources/features/RCImportRulesGeneral.png]]

* Fill the "Transformation" part by setting the docType (xml) and select your xslt import script

[[/usage/resources/features/RCImportRulesTransfo.png]]

* Close the popup, you can now open the log files with LibreOffice Calc 

