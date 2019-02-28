This resource is for MIM Sync MA Private Configuration.

The DSC resource configuration below validates the MIM Sync configuration by inspecting the XML below.
TODO - include screen shots of the MIM Sync UI

* [DSC Configuration](https://github.com/Microsoft/MIMDSC/wiki/MimSyncMAPrivateConfiguration#dsc-configuration)
* [MIM Sync XML](https://github.com/Microsoft/MIMDSC/wiki/MimSyncMAPrivateConfiguration#mim-sync-xml)
* [DSC Verbose Output](https://github.com/Microsoft/MIMDSC/wiki/MimSyncMAPrivateConfiguration#dsc-verbose-output)

# DSC Configuration 
This is a sample DSC configuration including just the Management Agent data resource type.
``` powershell
Configuration TestMimSyncMAPrivateConfigurationConfig 
{ 
    Import-DscResource -ModuleName MimSyncDsc

    Node (hostname) 
    { 
        MimSyncMAPrivateConfiguration Litware
        {
            ManagementAgentName   = 'Litware'
            ForestName            = 'cmlitware.selfhost.corp.microsoft.com'
            ForestLoginDomain     = 'cmlitware' 
            ForestLoginUser       = 'administrator'
            SignAndSeal           = $true
            SslBind               = $false
            SslBindCrlCheck       = $false
            SimpleBind            = $false
            Ensure                = 'Present'
        }
    }
}  
``` 
# MIM Sync XML
This is the XML exported from the Sync Service, which is what the DSC resource validates.
``` xml
<ma-data>
       <private-configuration>
      <adma-configuration>
        <forest-name>cmlitware.selfhost.corp.microsoft.com</forest-name>
        <forest-login-domain>cmlitware</forest-login-domain>
        <forest-login-user>administrator</forest-login-user>
        <sign-and-seal>1</sign-and-seal>
        <ssl-bind crl-check="0">0</ssl-bind>
        <simple-bind>0</simple-bind>
        <cd-extension>
          <assembly-name>Exch2010Extension.dll</assembly-name>
          <server-name>https://foo</server-name>
          <exchange-version></exchange-version>
          <application-protection>low</application-protection>
          <pre-export>0</pre-export>
          <post-export>1</post-export>
          <pre-import>0</pre-import>
        </cd-extension>
        <enable-unapplied-merge>0</enable-unapplied-merge>
      </adma-configuration>
    </private-configuration>
```

# DSC Verbose Output
This is sample log output showing what DSC does with the resource to validate the configuration.
```
VERBOSE: [CMARTBOOK]: LCM:  [ Start  Set      ]
VERBOSE: [CMARTBOOK]: LCM:  [ Start  Resource ]  [[MimSyncMAPrivateConfiguration]Litware]
VERBOSE: [CMARTBOOK]: LCM:  [ Start  Test     ]  [[MimSyncMAPrivateConfiguration]Litware]
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware] Using CacheLocation: C:\ProgramData\MimSyncDsc\Svrexport
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware] Using CacheAge:      1440 (in minutes)
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware] Cache still valid, leave it
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware] Using CacheLocation: C:\ProgramData\MimSyncDsc\Svrexport
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware] Using CacheAge:      1440 (in minutes)
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware] Cache still valid, leave it
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware] Finding Private Configuration...
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]   Using XPath: //ma-data[name='Litware']/private-configuration/adma-configuration
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware] Management agent found, diffing the properties...
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]   Comparing property 'ForestName'
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From DSC: cmlitware.selfhost.corp.microsoft.com
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From FIM: cmlitware.selfhost.corp.microsoft.com
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]   Comparing property 'ForestLoginDomain'
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From DSC: cmlitware
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From FIM: cmlitware
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]   Comparing property 'ForestLoginUser'
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From DSC: administrator
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From FIM: administrator
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]   Comparing property 'SignAndSeal'
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From DSC: True
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From FIM: True
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]   Comparing property 'SslBind'
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From DSC: False
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From FIM: False
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]   Comparing property 'SslBindCrlCheck'
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From DSC: False
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From FIM: False
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]   Comparing property 'SimpleBind'
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From DSC: False
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware]     From FIM: False
VERBOSE: [CMARTBOOK]:                            [[MimSyncMAPrivateConfiguration]Litware] Returning: True
VERBOSE: [CMARTBOOK]: LCM:  [ End    Test     ]  [[MimSyncMAPrivateConfiguration]Litware]  in 0.4300 seconds.
VERBOSE: [CMARTBOOK]: LCM:  [ Skip   Set      ]  [[MimSyncMAPrivateConfiguration]Litware]
VERBOSE: [CMARTBOOK]: LCM:  [ End    Resource ]  [[MimSyncMAPrivateConfiguration]Litware]
VERBOSE: [CMARTBOOK]: LCM:  [ End    Set      ]
VERBOSE: [CMARTBOOK]: LCM:  [ End    Set      ]    in  0.7840 seconds.
```
