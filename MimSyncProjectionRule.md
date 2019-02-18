This resource is for MIM Sync projection rules.

The DSC resource configuration below validates the MIM Sync configuration by inspecting the XML below.
TODO - include screen shots of the MIM Sync UI

* [DSC Configuration](https://github.com/Microsoft/MIMDSC/wiki/MimSyncProjectionRule#dsc-configuration)
* [MIM Sync XML](https://github.com/Microsoft/MIMDSC/wiki/MimSyncProjectionRule#mim-sync-xml)
* [DSC Verbose Output](https://github.com/Microsoft/MIMDSC/wiki/MimSyncProjectionRule#dsc-verbose-output)

# DSC Configuration 
This is a sample DSC configuration including just the Import Attribute Flow Rule resource type.
``` powershell
Configuration TestMimSyncProjectionRule 
{ 
    Import-DscResource -ModuleName MimSyncDsc

    Node (hostname) 
    { 
        ProjectionRule TestMimSyncProjectionRule
        {
            ManagementAgentName    = 'TinyHR'
            CDObjectType           = 'contact'
            Type                   = 'scripted'                   
            Ensure                 = 'Present'                   
        }
    }
} 
``` 
# MIM Sync XML
This is the XML exported from the Sync Service, which is what the DSC resource validates.
``` xml
<ma-data>
    <projection>
        <class-mapping type="scripted" id="{FFFA5355-F079-45BB-8BED-AD0AAC9DEE30}" cd-object-type="contact"></class-mapping>
        <class-mapping type="declared" id="{EF14793A-F3B3-4B55-B3D4-B14613780688}" cd-object-type="person">
            <mv-object-type>SyncObject</mv-object-type>
        </class-mapping>
    </projection>
</ma-data>
```

# DSC Verbose Output
This is sample log output showing what DSC does with the resource to validate the configuration.
```
VERBOSE: [CMARTBOOK]: LCM:  [ Start  Set      ]
VERBOSE: [CMARTBOOK]: LCM:  [ Start  Resource ]  [[ProjectionRule]TestMimSyncProjectionRule]
VERBOSE: [CMARTBOOK]: LCM:  [ Start  Test     ]  [[ProjectionRule]TestMimSyncProjectionRule]
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule] Using CacheLocation: C:\ProgramData\MimSyncDsc\Svrexport
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule] Using CacheAge:      1440 (in minutes)
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule] Cache still valid, leave it
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule] Finding projection rule with a CD object type of 'contact' on management agent 'Tiny
HR'...
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule]   Using XPath: //ma-data[name='TinyHR']/projection/class-mapping[@cd-object-type='co
ntact' and @type !='sync-rule']
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule] Projection Rule found, diffing the properties: C:\ProgramData\MimSyncDsc\Svrexport\M
A-TinyHR.XML
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule]   Comparing property 'type'
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule]     From DSC: declared
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule]     From FIM: scripted
WARNING: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule]   'type' property is not the same.
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule]   Comparing property 'mv-object-type'
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule]     From DSC:
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule]     From FIM:
WARNING: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule]   'mv-object-type' property is not the same.
VERBOSE: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule] Returning: False
VERBOSE: [CMARTBOOK]: LCM:  [ End    Test     ]  [[ProjectionRule]TestMimSyncProjectionRule]  in 0.6230 seconds.
VERBOSE: [CMARTBOOK]: LCM:  [ Start  Set      ]  [[ProjectionRule]TestMimSyncProjectionRule]
WARNING: [CMARTBOOK]:                            [[ProjectionRule]TestMimSyncProjectionRule] DSC resources for the Synchronization Service are not able to update the Synchroniza
tion configuration.
VERBOSE: [CMARTBOOK]: LCM:  [ End    Set      ]  [[ProjectionRule]TestMimSyncProjectionRule]  in 0.0080 seconds.
VERBOSE: [CMARTBOOK]: LCM:  [ End    Resource ]  [[ProjectionRule]TestMimSyncProjectionRule]
VERBOSE: [CMARTBOOK]: LCM:  [ End    Set      ]
VERBOSE: [CMARTBOOK]: LCM:  [ End    Set      ]    in  1.0310 seconds.
```
