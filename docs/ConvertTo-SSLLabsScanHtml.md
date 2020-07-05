
# ConvertTo-SSLLabsScanHtml

## SYNOPSIS
Converts an SSL Labs Scan to an HTML report

## SYNTAX

```
ConvertTo-SSLLabsScanHtml -EndPointData <PSObject[]> [-Path <String>] [<CommonParameters>]
```

## DESCRIPTION
This function converts an SSL Labs Scan to an HTML report

## EXAMPLES

### EXAMPLE 1
```
ConvertTo-SSLLabsScanHtml
```

Converts an SSL Labs Scan to an HTML report

## PARAMETERS

### -EndPointData
Specifies the endpoint data to use for the report.

```yaml
Type: System.Management.Automation.PSObject[]
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Path
Specifies the output path for the report.
If not specified, this defaults to the user's 'Documents' folder,
with a file name of \<hostName\>-SSLLabsScanReport-\<yyyyMMdd-HHmmss\>.html'.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None
## OUTPUTS

### None
## NOTES

## RELATED LINKS
