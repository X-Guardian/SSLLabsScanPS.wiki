
# Get-SSLLabsScanEndpointData

## SYNOPSIS
Gets the endpoint data for a scan

## SYNTAX

### Default (Default)
```
Get-SSLLabsScanEndpointData -HostName <String> -IPAddress <String[]> [-FromCache] [<CommonParameters>]
```

### HostData
```
Get-SSLLabsScanEndpointData -HostData <PSObject> [-FromCache] [<CommonParameters>]
```

## DESCRIPTION
This function gets the endpoint data for a scan

## EXAMPLES

### EXAMPLE 1
```
Get-SSLLabsScanEndpointData -HostName www.bbc.co.uk -IPAddress 1.1.1.1
```

Gets the endpoint data for a scan on the bbc website for the specified IP address.

## PARAMETERS

### -FromCache
Specifies whether to retrieve the scan from the cache.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -HostData
Specifies the HostData object containing details of the scan

```yaml
Type: System.Management.Automation.PSObject
Parameter Sets: HostData
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HostName
Specifies the hostname of the scan.

```yaml
Type: System.String
Parameter Sets: Default
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IPAddress
Specifies the ip address of the host in the scan.

```yaml
Type: System.String[]
Parameter Sets: Default
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None
## OUTPUTS

### SSLLabsScan.EndPointData
## NOTES

## RELATED LINKS
