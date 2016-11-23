This topic describes how the Rulechecker can be enhanced by adding a new rule.
The zamia-eclipse-plugin project must be modified in the following way:
* Create a new class for the rule named Rule<RULE_ID>.java in the org.zamia.plugin.tool.vhdl.rules.impl.std package for a standard rule and in the org.zamia.plugin.tool.vhdl.rules.impl.gen for a generic rule.
* This class must extend the org.zamia.plugin.tool.vhdl.rules.impl.Rule class by implementing the Launch method which will do the verification.
* In the org.zamia.plugin.tool.vhdl.rules.RuleE enumeration add a value describing the new rule (identifier, class, rule type, name). This allows the Rulechecker to retrieve the rule class to execute from a rule identifier.
* Rebuild the Zamiacad plugin.