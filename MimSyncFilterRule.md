This resource is for MIM Sync filter rules.

The DSC resource configuration below validates the MIM Sync configuration by inspecting the XML below.
TODO - include screen shots of the MIM Sync UI

* [DSC Configuration](https://github.com/Microsoft/MIMDSC/wiki/MimSyncFilterRule#dsc-configuration)
* [MIM Sync XML](https://github.com/Microsoft/MIMDSC/wiki/MimSyncFilterRule#mim-sync-xml)
* [DSC Verbose Output](https://github.com/Microsoft/MIMDSC/wiki/MimSyncFilterRule#dsc-verbose-output)

# DSC Configuration 
This is a sample DSC configuration including just the Filter Rule resource type.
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
This is the XML exported from the Sync Service, which is what the DSC resource validates.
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

# DSC Verbose Output
This is sample log output showing what DSC does with the resource to validate the configuration.
```
VERBOSE: [CMVM24043]: LCM:  [ Start  Set      ]
VERBOSE: [CMVM24043]:                            [DSCEngine] Importing the module C:\Program Files\WindowsPowerShell\M
odules\MimSyncDsc\DscResources\MimSyncFilterRule\MimSyncFilterRule.psm1 in force mode.
VERBOSE: [CMVM24043]: LCM:  [ Start  Resource ]  [[FilterRule]TestMimSyncFilterRule]
VERBOSE: [CMVM24043]: LCM:  [ Start  Test     ]  [[FilterRule]TestMimSyncFilterRule]
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule] Importing the module MimSyncFilte
rRule in force mode.
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule] Using CacheLocation: C:\ProgramDa
ta\MimSyncDsc\Svrexport
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule] Using CacheAge:      1440 (in min
utes)
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule] Cache still valid, leave it
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule] Finding filter rule with a CD obj
ect type of 'person' on management agent 'TinyHR'...
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]   Using XPath: //ma-data[name='Ti
nyHR']/stay-disconnector/filter-set[@cd-object-type='person']
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule] Filter Rule found, diffing the pr
operties: C:\ProgramData\MimSyncDsc\Svrexport\MA-{9C3614F6-F975-4F32-9504-C821CBE36471}.XML
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]   Skipping system-owned attribute
: CDObjectType
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]   Skipping system-owned attribute
: ManagementAgentName
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]   Skipping system-owned attribute
: DependsOn
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]   Skipping system-owned attribute
: Ensure
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]   Comparing property FilterAltern
ative using XPath: 'filter-alternative'
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]     From DSC: 2
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]     From MIM: 2
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]        Comparing Filter 0
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]        Comparing Filter 1
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]   Comparing property 'ImportFilte
r' using XPath: 'import-filter'
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]     From DSC: False
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]     From MIM: False
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]   Skipping system-owned attribute
: PsDscRunAsCredential
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]   Comparing property 'Type' using
 XPath: 'type'
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]     From DSC: declared
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule]     From MIM: declared
VERBOSE: [CMVM24043]:                            [[FilterRule]TestMimSyncFilterRule] Returning: True
VERBOSE: [CMVM24043]: LCM:  [ End    Test     ]  [[FilterRule]TestMimSyncFilterRule]  in 1.9840 seconds.
VERBOSE: [CMVM24043]: LCM:  [ Skip   Set      ]  [[FilterRule]TestMimSyncFilterRule]
VERBOSE: [CMVM24043]: LCM:  [ End    Resource ]  [[FilterRule]TestMimSyncFilterRule]
VERBOSE: [CMVM24043]: LCM:  [ End    Set      ]
VERBOSE: [CMVM24043]: LCM:  [ End    Set      ]    in  2.2030 seconds.
VERBOSE: Operation 'Invoke CimMethod' complete.
```
