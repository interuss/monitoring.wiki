The aim of this page is to compile a list of enhancements needed on the automated testing interfaces used by the monitoring tools, and implemented by the USSs.

- [Repository containing the interfaces](https://github.com/interuss/automated_testing_interfaces)
- [Embedded as a git submodule in this repository](https://github.com/interuss/monitoring/tree/main/interfaces)

# SCD interface
[SCD Automated Testing Interface OpenAPI Definition](https://github.com/interuss/automated_testing_interfaces/blob/main/scd/v1/scd.yaml)

## Notification to other USSs after planning a conflicting flight
Requirements SCD0050-SCD0070 specify that if a first USS plans, activates or modifies a planned or activated intent, that conflicts with another intent of equal priority from a second USS, and that this conflict is permitted, then the first USS must send a notification to the second USS.  
At the moment the testing interfaces do not allow checking that this notification has been properly sent.

## Notification to operator after planning a conflicting flight
Requirements SCD0090-SCD0095 specify that if a USS creates or modifies, or becomes aware of new or modified conflicting operational intent, then this USS must sends to the operator or its automation system a notification.
At the moment the testing interfaces do not allow checking that this notification has been properly sent.


## Report if regulation allows for equal-priority conflicts

As per 1.12.2 of the standard, established regulations can allow or not conflicting intents if they are of equal priority.
As such, different requirements apply to the USS depending on whether or not those conflicts are permitted:
- If they are not permitted: requirements SCD0035-SCD0050 apply
- If they are permitted: requirements SCD0055-SCD0070 apply (see above sections on this subject).

The knowledge of which set of requirements apply to an USS is needed for the automated testing.
This could e.g. be reported through the `/capabilities` endpoint.
Or this could also be a property of the `flight_planner` ressource.

# RID interfaces
[RID Injection Automated Testing Interface OpenAPI Definition](https://github.com/interuss/automated_testing_interfaces/blob/main/rid/v1/injection.yaml)  
[RID Observation Automated Testing Interface OpenAPI Definition](https://github.com/interuss/automated_testing_interfaces/blob/main/rid/v1/observation.yaml)

## Handling of duplicate flight IDs
See [issue #4](https://github.com/interuss/monitoring/issues/4)
