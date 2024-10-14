This feature helps users ensure that the system regularly contacts Stancode to verify whether the current parameter objects in the ParameterListen system are synchronized with those in Stancode.
This process is expected to be carried out by invoking the Stancode API and comparing the 1008 records from Stancode with all parameters in ParameterListen where IsCurrent = TRUE.
We will extend the "Parameter" object with a new attribute called "InStancodeSync" (bit), default=TRUE.
We will also store values to manage:
* StancodeSyncFrequency: How often the stancode service is called (set to 4 hours for now)
* LastStancodeCall: Datetime of when the comparison was last run.
* Issue: String value containing any issue that the service encountered during last call and which meant that the comparison call failed. 

        E.g. API unreachable, request timed out, service returned error {0}, etc.

When showing the parameter list, we will for each record also show the current InStancodeSync value in a "I sync" column. Green when InStancodeSync=TRUE and red when FALSE.

![alt text](image-3.png)


For comparison, we will loop through all IsCurrent=TRUE parameter records and see that each of the following attributes are exactly the same:

Parameterlisten:CSV map

NOTE: to get this file user should go to the https://dce.au.dk/overvaagning/stancode/stancodelister/ 
select the paramter 1008 on the list
![alt text](image-1.png)
Click on Download button 
![alt text](image-2.png)

After we could user data on this cvs file for comparing the data on parameter database with this mapping:
- Parameter.StancodeKey: compare with Stancode attribute "ScCode"
- Parameter.OriginalName: compare with Stancode attribute "DescriptionText"
- Parameter.StancodeGUID: compare with Stancode attribute "StancodeGUIDKey"
- Parameter.ParameterState: compare with Stancode attribute "ReferenceTypeName"
- [RULE CURRENTLY NOT ACTIVATED] ParameterVersion.OfficialName: compare with Stancode attribute "DescriptionText"
- ParameterVersion.CasNumber: compare with Stancode attribute "CASnr"
- [RULE CURRENTLY NOT ACTIVATED] ParameterVersion.CreatedPrincipalName: compare with Stancode attribute "ApplicantIdentificationText"
- ParameterVersion.IsObsolete: If TRUE the check that Stancode attribute ReferenceTypeName="Obsolete"
- ParameterVersion.MergedParameterFK: compare with Stancode attribute "CodeReference"
- ParameterVersion.ObsoleteDate: compare with Stancode attribute "ObsolescenceDate"

If any of the above are not the same, we will set InStancodeSync=FALSE

If all of the above are the same, we will set InStancodeSync=TRUE
