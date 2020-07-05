
# Invoke-SSLLabsScanAssessment

## SYNOPSIS
Invokes an SSL Labs scan assessment of a website

## SYNTAX

### Default (Default)
```
Invoke-SSLLabsScanAssessment -HostName <String> [-Publish] [-All <String>] [-IgnoreMismatch]
 [-PollingInterval <Int32>] [<CommonParameters>]
```

### StartNew
```
Invoke-SSLLabsScanAssessment -HostName <String> [-Publish] [-StartNew] [-All <String>] [-IgnoreMismatch]
 [-PollingInterval <Int32>] [<CommonParameters>]
```

### FromCache
```
Invoke-SSLLabsScanAssessment -HostName <String> [-Publish] [-FromCache] [-MaxAge <Int32>] [-All <String>]
 [-IgnoreMismatch] [-PollingInterval <Int32>] [<CommonParameters>]
```

## DESCRIPTION
This function invokes an SSL Labs scan assessment of a website

## EXAMPLES

### EXAMPLE 1
```
Invoke-SSLLabsScanAssessment -HostName 'www.bbc.co.uk' -StartNew
```

Invokes a new SSL Labs scan assessment of a the bbc web site

## PARAMETERS

### -All
If specified with a value of 'on', full information on individual endpoints will be returned.
If specified with a value of 'done', full information on individual endpoints will only be returned if the
assessment is complete.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -FromCache
Specifies whether to retrieve a scan from the cache

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: FromCache
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -HostName
Specifies the hostname for the scan

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IgnoreMismatch
Specifies whether to ignore mismatches between the server certificate and the assessment hostname.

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

### -MaxAge
Specifies the maximum age in hours of a scan to retrieve from the cache

```yaml
Type: System.Int32
Parameter Sets: FromCache
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -PollingInterval
Specifies the polling interval in seconds between scan status checks.

```yaml
Type: System.Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: 10
Accept pipeline input: False
Accept wildcard characters: False
```

### -Publish
Specifies whether to publish the scan results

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

### -StartNew
Specifies whether to start a new scan

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: StartNew
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None
## OUTPUTS

### SSLLabsScan.HostData
## NOTES

## RELATED LINKS
