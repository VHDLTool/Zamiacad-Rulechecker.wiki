This topic describes how the Rulechecker can be enhanced by implementing a rule from the handbook.

The zamia-eclipse-plugin project must be modified in the following way:
* Create a new class for the rule named Rule<RULE_ID>.java in the org.zamia.plugin.tool.vhdl.rules.impl.std package for a standard rule and in the org.zamia.plugin.tool.vhdl.rules.impl.gen for a generic rule.
* This class must extend the org.zamia.plugin.tool.vhdl.rules.impl.Rule class by implementing the Launch method which will do the verification.
* In the org.zamia.plugin.tool.vhdl.rules.RuleE enumeration add a value describing the new rule (identifier, class, rule type, name). This allows the Rulechecker to retrieve the rule class to launch from a rule identifier.
* Rebuild the Zamiacad plugin from the update-site project.
* Install it as eclipse plugin from the generated zamiacad-update-site.
* Execute the non-regression test _test/TestRuleCheck/CheckRules.cmd and verify that the rule_checker/reporting/rule/sonarqube-rule-report.xml file has not been modified (in CheckRules.cmd the eclipse and project paths must be modified).
* Add the new rule identifier in rule_checker/rc_config_selected_rules.xml and optionally its parameters in rc_handbook_parameters.xml.
* Execute the non-regression test again and verify the reports modified by the new rule. 
* Check-in the modified reports as a new non-regression test fixture.

 