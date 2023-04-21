### ServicesAllowedList usage

[Bluetooth Policy CSP - Windows Client Management | Microsoft Learn](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-bluetooth#servicesallowedlist-usage-guide)

When the **Bluetooth/ServicesAllowedList** policy is provisioned, it will only allow pairing and connections of Windows PCs and phones to explicitly defined Bluetooth profiles and services. It is an allowed list, enabling admins to still allow custom Bluetooth profiles that are not defined by the Bluetooth Special Interests Group (SIG).
To define which profiles and services are allowed, enter the semicolon delimited profile or service Universally Unique Identifiers (UUID). To get a profile UUID, refer to the Service Discovery page on the [Bluetooth SIG website ](https://www.bluetooth.com/specifications/assigned-numbers/service-discovery/). These UUIDs all use the same base UUID with the profile identifiers added to the beginning of the base UUID.


_Example 1: allowing Audio Headsets (Voice)._
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">
<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->
<div style='direction:ltr'>

Description | UUID
-- | --
BASE_UUID | 0x00000000-0000-1000-8000-00805F9B34FB
HFP (Hands Free Profile) | 0x111E
Headset Service Class | 0x1108
PnP Information | 0x1200
Generic Audio Service | 0x1203
</div>

<!--EndFragment-->
</body>
</html>

_Example 2:  allowing Classic Keyboards and Mice._

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->
<div style='direction:ltr'>

Description | UUID
-- | --
BASE_UUID | 0x00000000-0000-1000-8000-00805F9B34FB
HID (Human Interface Device) | 0x1124
PnP Information | 0x1200

</div>
<!--EndFragment-->
</body>
</html>

### PowerShell Script
 
_**Note:** For all device settings, the WMI Bridge client must be executed under local system user._
 
The script example in this section uses the class MDM_Policy_Config01_Bluetooth02:
```
[InPartition("local-system"), dynamic, provider("DMWmiBridgeProv")]
class MDM_Policy_Config01_Bluetooth02
{
  string InstanceID;
  string ParentID;
  sint32 AllowDiscoverableMode;
  string LocalDeviceName;
  sint32 AllowAdvertising;
  string ServicesAllowedList;
  sint32 AllowPrepairing;
};
```

**Example 1: allowing Audio Headsets (Voice)**
```
$namespaceName = 'Root\CIMv2\MDM\DMMap';
$className = 'MDM_Policy_Config01_Bluetooth02';
 
# Create a new instance for MDM_Policy_Config01_Bluetooth02
New-CimInstance -Namespace $namespaceName -ClassName $className -Property @{ParentID="./Vendor/MSFT/Policy/Config";InstanceID="Bluetooth";AllowDiscoverableMode=1;AllowAdvertising=1;ServicesAllowedList="{0000111E-0000-1000-8000-00805F9B34FB};{00001203-0000-1000-8000-00805F9B34FB};{00001108-0000-1000-8000-00805F9B34FB};{00001200-0000-1000-8000-00805F9B34FB}";AllowPrepairing=1}
```

**Example 2:  allowing Classic Keyboards and Mice**
```
$namespaceName = 'Root\CIMv2\MDM\DMMap';
$className = 'MDM_Policy_Config01_Bluetooth02';
 
# Create a new instance for MDM_Policy_Config01_Bluetooth02
New-CimInstance -Namespace $namespaceName -ClassName $className -Property @{ParentID="./Vendor/MSFT/Policy/Config";InstanceID="Bluetooth";AllowDiscoverableMode=1;AllowAdvertising=1;ServicesAllowedList="{00001124-0000-1000-8000-00805F9B34FB};{00001200-0000-1000-8000-00805F9B34FB}";AllowPrepairing=1}
```
 
**Example 3. Modify existing instance (add Classic Keyboards and Mice to already allowed Audio Headsets)**
```
$namespaceName = 'Root\CIMv2\MDM\DMMap';
$className = 'MDM_Policy_Config01_Bluetooth02';
 
$obj = Get-CimInstance -Namespace $namespaceName -ClassName $className -Filter "ParentID='./Vendor/MSFT/Policy/Config' and InstanceID='Bluetooth'"
$obj.ServicesAllowedList={0000111E-0000-1000-8000-00805F9B34FB};{00001203-0000-1000-8000-00805F9B34FB};{00001108-0000-1000-8000-00805F9B34FB};{00001200-0000-1000-8000-00805F9B34FB};{00001124-0000-1000-8000-00805F9B34FB};{00001200-0000-1000-8000-00805F9B34FB}";
Set-CimInstance -CimInstance $obj
```

_**Note:** For AllowDiscoverableMode, AllowAdvertising and AllowPrepairing meaning and possible values, please check the [MDM_Policy_Config01_Bluetooth02](https://docs.microsoft.com/en-us/windows/win32/dmwmibridgeprov/mdm-policy-config01-bluetooth02) class._

**Removing policy and return to original settings**
```
Get-CimInstance  -Namespace $namespaceName -Query 'Select * from MDM_Policy_Config01_Bluetooth02' | Remove-CimInstance
```

After disabling and re-enabling Bluetooth the devices will be blocked. You can see and event with **ID 7** in the event viewer (**Microsoft-Windows-Bluetooth-Policy/Operational**), keyboard for example:
```
Bluetooth has blocked service {00001124-0000-1000-8000-00805f9b34fb} on remote device 0xC0335E031256 due to policy Bluetooth\ServicesAllowedList...
```

For testing customer can also implement the required UUIDs from the Bluetooth Universally Unique Identifier list below to the registry:
 
Apply the following registry and reboot the system.
```
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\PolicyManager\current\device]
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\PolicyManager\current\device\Bluetooth]
"ServicesAllowedList"="{00001108-0000-1000-8000-00805F9B34FB};{0000110B-0000-1000-8000-00805F9B34FB};{0000110E-0000-1000-8000-00805F9B34FB};{0000111E-0000-1000-8000-00805F9B34FB};{00001203-0000-1000-8000-00805F9B34FB};{0000110C-0000-1000-8000-00805F9B34FB};{0000180F-0000-1000-8000-00805F9B34FB};{00001101-0000-1000-8000-00805F9B34FB};"
"ServicesAllowedList_ProviderSet"=dword:00000001
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\PolicyManager\current\device\Connectivity]
"AllowBluetooth"=dword:00000002
"AllowBluetooth_ProviderSet"=dword:00000001
```

The above allows various services for headsets and Bluetooth smartcard readers.

**More Information:** <div> 
[Using PowerShell scripting with the WMI Bridge Provider - Windows Client Management | Microsoft Learn](https://learn.microsoft.com/en-us/windows/client-management/using-powershell-scripting-with-the-wmi-bridge-provider) <div> 
[Bluetooth Policy CSP - Windows Client Management | Microsoft Learn](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-bluetooth#servicesallowedlist-usage-guide) <div> 
[MDM_Policy_Config01_Bluetooth02 class - Win32 apps | Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/dmwmibridgeprov/mdm-policy-config01-bluetooth02) <div> 
[Assigned Numbers | Bluetooth® Technology Website](https://www.bluetooth.com/specifications/assigned-numbers/)


