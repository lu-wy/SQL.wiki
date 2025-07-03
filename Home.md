[Test]
public async Task DbVsDax_ShouldMatch_WhenSingleRowProvided()
{
    // ARRANGE
    // 1. Mock DB providera - tworzony i konfigurowany bezpośrednio w teście
    var mockDb = new Mock<IDataProvider>();
    mockDb.Setup(x => x.GetDataAsync(It.IsAny<string>()))
         .ReturnsAsync(@"[
            {
                ""Column1"": ""abc"",
                ""Column2"": ""def"",
                ""Column3"": ""2024-01"",
                ""Column4"": 101,
                ""Column5"": 303,
                ""Column6"": ""XYZ123"",
                ""Column7"": 0
            }
        ]");

    // 2. Prawdziwy DAX provider
    var daxProvider = new DaxDataProvider();

    // ACT
    var dbData = await mockDb.Object.GetDataAsync("SELECT * FROM TestTable");
    var daxData = await daxProvider.GetDataAsync("EVALUATE TestTable");

    // ASSERT
    Assert.That(dbData, Is.EqualTo(daxData),
        $"Dane z DB:\n{dbData}\nnie zgadzają się z DAX:\n{daxData}");
}