using System;
using System.Collections.Generic;
using System.Text.Json.Serialization;

public class Contract
{
    [JsonPropertyName("packageElementList")]
    public List<PackageElement> PackageElementList { get; set; } = new List<PackageElement>();

    [JsonPropertyName("packageType")]
    public string PackageType { get; set; }
}

public class PackageElement
{
    [JsonPropertyName("dateTime")]
    public DateTime DateTime { get; set; }

    [JsonPropertyName("packageId")]
    public string PackageId { get; set; }

    [JsonPropertyName("packageImportGuid")]
    public string PackageImportGuid { get; set; }
}