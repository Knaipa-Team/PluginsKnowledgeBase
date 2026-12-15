# Resto.Front.Api.AutoOpenCafeSession

`Front.API` `ES`



1. [Requirements](https://pyrus.com/t#kb/article/restofrontapiautoopencafesession-JvJJJBnCtex?h=1-requirements)
2. [Description](https://pyrus.com/t#kb/article/restofrontapiautoopencafesession-JvJJJBnCtex?h=2-description)
3. [Initial settings](https://pyrus.com/t#kb/article/restofrontapiautoopencafesession-JvJJJBnCtex?h=3-initial-settings)
4. [Features of work](https://pyrus.com/t#kb/article/restofrontapiautoopencafesession-JvJJJBnCtex?h=7-features-of-work)
5. Common issues and troubleshooting
6. Changelog

### **Requirements**

Syrve must be at version 8.7.7. and higher to use plugin.

### **Description**



### **Initial settings**

#### Installing

1. Turn off the SyrvePOS before deploying plugin;
2. Download the [archive](https://downloads.syrve.online/plugins/Resto%20AutoOpenCafeSessionPlugin/) with plugin;
3. Unzip files from the archive to ..\\Front\\Plugins\\\[CreatedAutoOpenCafeSession\] directory;

#### Modifying the configuration file

The configuration file contains nine parameters. Ensure each is correctly defined:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <configSections>
        <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" >
            <section name="Resto.Front.Api.Syrve.AutoOpenCafeSessionPlugin.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
        </sectionGroup>
    </configSections>
    <applicationSettings>
        <Resto.Front.Api.Syrve.AutoOpenCafeSessionPlugin.Properties.Settings>
            <setting name="DebugMode" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="Auth" serializeAs="String">
                <value>1111</value>
            </setting>
            <setting name="Monday" serializeAs="String">
                <value>17:50</value>
            </setting>
            <setting name="Tuesday" serializeAs="String">
                <value>11:33</value>
            </setting>
            <setting name="Wednesday" serializeAs="String">
                <value>11:33</value>
            </setting>
            <setting name="Thursday" serializeAs="String">
                <value>11:33</value>
            </setting>
            <setting name="Saturday" serializeAs="String">
                <value>11:33</value>
            </setting>
            <setting name="Sunday" serializeAs="String">
                <value>11:33</value>
            </setting>
            <setting name="Friday" serializeAs="String">
                <value>11:46</value>
            </setting>
        </Resto.Front.Api.Syrve.AutoOpenCafeSessionPlugin.Properties.Settings>
    </applicationSettings>
</configuration>
```

| DebugMode | Set it to **false**; Required only during tests; |
| --- | --- |
| Auth | Enter the PIN code of the employee with full rights, created in Syrve Office. |
| Monday - Sunday | Specify the exact time the till shift should be opened for each respective day;<br>**Format:** `HH:MM:SS` |

#### **Setting up the User in Syrve Office** 

Creating a independed user with full permissions and the "for plugins only" option active is recommended. This will help clarify whether a shift was opened by the plugin or by a staff member.

**Sample of user**

<img src="https://files.pyrus.com/services/kb?Id=cd5b932e-5312-41c4-910d-5c17bbc37662" alt="image.png" width="898" height="488">

<img src="https://files.pyrus.com/services/kb?Id=3c5d9e34-0924-4662-81af-7496d6c904be" alt="image.png" width="898" height="488">

| **For plugins only** | Enabling this option prevents the user account from being accessed manually at the SyrvePOS. |
| --- | --- |
| **Position** | Assign the System Administrator role or any role with full permissions to manage till shifts; |
| **PIN** | The assigned PIN must match the exact value defined in the `Auth` field of the configuration file. |

### **Features of work**





