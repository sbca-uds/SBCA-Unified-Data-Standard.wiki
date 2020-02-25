## Reading a UDS File

``` 
var udsStream = Resources.GetResourceAsStream("TestFile.uds");
var udsArchive = new ZipArchive(udsStream, ZipArchiveMode.Read);
var uds = UnifiedDataStandardFile.Read(udsArchive);

foreach (var component in uds.ComponentFiles)
{
    // do stuff
}

foreach (var qcFile in uds.QualityControlFiles)
{
    var componentBeingInspected = qcFile.Component;

    foreach (var plateQualityControlData in qcFile.PlateQualityControlDatas)
    {
        // do stuff
    }
}
```

## Writing a UDS File

```
var outputFileBytes = uds.Write();
var directory = Environment.GetFolderPath(System.Environment.SpecialFolder.DesktopDirectory);
string outputFilePath = $@"{directory}\TestFile.uds";
File.WriteAllBytes(outputFilePath, outputFileBytes);
```