Simple DSC configurations can conceivably be authored by hand or by copy snippets from elsewhere.

MIM DSC configurations will probably never be authored by hand because even simple deployments contain too many configuration items when you take into account all of the object types that can be managed:
* **Synchronization Service** (run profile, filter rules, join rules, projection rules, import flow rules, export flow rules, metaverse schema, management agent schema, metaverse precedence rules)
* **Service and Portal** (object type, attribute type, set, workflow definition, management policy rule, email template, rcdc, portal customization, search scope)

To overcome this, a goal of the DSC modules for MIM is to generate DSC configurations from MIM configuration.  Generating DSC configurations from MIM configurations turned out to be really useful for:
* Getting Started - simply generate the configuration and try it out by changing the running MIM configuration
* Testing - crafting test cases is great but limiting.  Generating a DSC configuration from _real_ deployments yields all sorts of crazy stuff; I found a ton of bugs this way when initially developing DSC modules for MIM.

For the Synchronization Service this means reading mv-data and ma-data XML to produce DSC configuration items.  Check out the [Convert-MimSyncConfigToDsc](https://github.com/Microsoft/MIMDSC/blob/master/MimSyncDsc/Functions/Convert-MimSyncConfigToDsc.ps1) function to see how this is done.

For the Service and Portal this means exporting the configuration using the Export-FimConfig command and converting the resulting objects to DSC configuration items.  

# It Depends
DSC configuration items can include a property named ['DependsOn'](https://www.integrationtrench.com/2013/11/powershell-dsc-getting-your-dependson.html).  This simple feature is quite powerful when it comes to using DSC for the Service and Portal configuration because configuration items can depend on other configuration items.  For example, an MPR depends on Sets and Workflow Definitions.  Generating the DSC configuration for just an object type is relatively simple; generating the DSC configuration so that dependencies are working correctly was challenging, but way better than relying on the order of configuration items in the DSC configuration.