This topic describes how the Rulechecker can be enhanced by implementing a rule from the handbook.

To be recognized as "implemented" in the Eclipse plugin HMI, a rule must fulfil the conditions:
* be described in the handbook
* be described in the rc_handbook_parameters.xml
* be declared in the org.zamia.plugin.tool.vhdl.rules.RuleE enumeration that describes the new rule (identifier, class, rule type, name). This allows the Rulechecker to retrieve the rule class to launch from a rule identifier.
* be implemented in a dedicated class for the rule named Rule<RULE_ID>.java in the org.zamia.plugin.tool.vhdl.rules.impl.std package for a standard rule and in the org.zamia.plugin.tool.vhdl.rules.impl.gen for a generic rule. Ex RuleSTD_06800.java

This class must extend the org.zamia.plugin.tool.vhdl.rules.impl.Rule class by implementing the Launch method which will perform the verification.

Then
* Rebuild the Zamiacad plugin from the update-site project.
* Install it as eclipse plugin from the generated zamiacad-update-site.

__Focus on customization of sonarqube messages for failed rules__:

A dedicated class named *SonarQubeRule* groups all *SonarError* and *SonarRemediationMsg* messages for all rules.
The messages may embed some %s or %i to display the parameters computed by every rule.

Regarding the internal implementation:
* Every rule is represented by a class in charge of generating its own report thanks to the ReportFile class.
* Every violation is created and added to the report by:
`Element violation = reportFile.addViolation(location, entity, architecture);`
* For the violation, the tags specific to the rule are added by (example for the tag Process):
`reportFile.addElement(ReportFile.TAG_PROCESS, processLabel, violation);`
* Then the *SonarQube* tag is added: (example rule STD_00300)
`reportFile.addSonarTags(violation, SonarQubeRule.SONAR_ERROR_STD_00300, new Object[] {resetSignal.toString()}, SonarQubeRule.SONAR_MSG_STD_00300, new Object[] {resetSignal.toString(), paramString.toLowerCase()});`

The method __ReportFile.addSonarTag()__ adds the *SonarQube* tag and its parameters:
  * the message *SonarError* is `SonarQubeRule.SONAR_ERROR_STD_00300`
  * the parameter of this message is `resetSignal.toString()`
  * the message *SonarRemediationMsg* is `SonarQubeRule.SONAR_MSG_STD_00300`
  * the parameters of this message are `resetSignal.toString()` and `paramString.toLowerCase()`

Below is the API :
```python
/**
* Adds the SonarQube tags to an XML violation element.
* 
* @param violation The XML element representing the violation
* @param sonarErrorString The message corresponding to the SonarError tag
* @param sonarErrorParams The array of parameters that take place in the SonarError message. The size of the array must correspond to the number of parameters accepted in the SonarError message.
* @param sonarMsgString The message corresponding to the SonarRemediationMsg tag
* @param sonarMsgParams The array of parameters that take place in the SonarRemediationMsg message. The size of the array must correspond to the number of parameters accepted in the SonarRemediationMsg message.
* */
public void addSonarTags(Element violation, String sonarErrorString, Object[] sonarErrorParams, String sonarMsgString, Object[] sonarMsgParams)
```

To modify a SonarQube message:
* In case the modification does not require a change in the parameters:
  * Update the text in the class __SonarQubeRule__
  * Recompile the plugin
* In case the modification requires changes in the parameters:
  * Update the text in the class __SonarQubeRule__ including the %s or %i wherever necessary
  * In the class dedicated to the rule, go to the method `addSonarTags()`
  * Compute the new parameters
  * Update the array of parameters
  * Recompile the plugin
 
