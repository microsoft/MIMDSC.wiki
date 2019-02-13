This resource is for MIM Sync filter rules.

The DSC resource configuration below validates the MIM Sync configuration by inspecting the XML below.
TODO - include screen shots of the MIM Sync UI

# DSC Configuration 
``` powershell
Configuration TestMimSyncFilterRule 
{ 
    Import-DscResource -ModuleName MimSyncDsc

    Node (hostname) 
    { 
        FilterRule TestMimSyncFilterRule
        {
           ManagementAgentName = 'TinyHR'
           CDObjectType        = 'person'
           Type                = 'declared'
           ImportFilter        = $false
           Ensure              = 'Present'
           FilterAlternative   = @(
              FilterAlternative{
                 FilterCondition = @(
                    FilterCondition{
                        CDAttribute  = 'FirstName'
                        Operator     = 'equality'
                        Value        = 'Dave'
                    }
                 )
              }
              FilterAlternative{
                 FilterCondition = @(
                    FilterCondition{
                        CDAttribute  = 'FirstName'
                        Operator     = 'equality'
                        Value        = 'Joe'
                    }
                    FilterCondition{
                        CDAttribute  = 'Initial'
                        Operator     = 'inequality'
                        Value        = 'Queue'
                    }
                    FilterCondition{
                        CDAttribute  = 'Title'
                        Operator     = 'present'
                        Value        = ''
                    }
                 )
              }
           )
        }
    }
} 
``` 
# MIM Sync XML
``` xml
<stay-disconnector>    
    <filter-set import-filter="0" cd-object-type="person" type="declared">
        <filter-alternative id="{7F6C8FEB-7007-4A05-AC55-6E0044891848}">
            <condition cd-attribute="FirstName" operator="equality">
                <value>Dave</value>
            </condition>
        </filter-alternative>
        <filter-alternative id="{530D0618-18DE-489B-BCFE-6BE24AAA5533}">
            <condition cd-attribute="FirstName" operator="equality">
                <value>Joe</value>
            </condition>
            <condition cd-attribute="Initial" operator="inequality">
                <value>Queue</value>
            </condition>
            <condition cd-attribute="Title" operator="present">
                <value></value>
            </condition>
        </filter-alternative>
    </filter-set>
</stay-disconnector>
```

