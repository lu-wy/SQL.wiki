[TestFixture]
    public class DataComparisonTests
    {
        /// <summary>
        /// Test porównujący dane z dwóch różnych źródeł
        /// </summary>
        /// <param name="actualSource">Źródło danych actual (np. "API")</param>
        /// <param name="actualQuery">Zapytanie dla źródła actual (np. URL)</param>
        /// <param name="expectedSource">Źródło danych expected (np. "DAX")</param>
        /// <param name="expectedQuery">Zapytanie dla źródła expected (np. zapytanie DAX)</param>
        [Test]
        [TestCase("API", "https://api.example.com/data", "DAX", "EVALUATE TableName", 
            TestName = "Porównanie danych z API i DAX - podstawowy scenariusz")]
        [TestCase("API", "https://api.example.com/orders?status=completed", "DAX", 
            "EVALUATE FILTER(Orders, Orders[Status] = \"Completed\")", 
            TestName = "Porównanie zakończonych zamówień")]
        public async Task CompareDataFromDifferentSources_ShouldMatch(
            string actualSource, string actualQuery,
            string expectedSource, string expectedQuery)
        {
            // Arrange
            var actualProvider = DataProviderFactory.Create(actualSource);
            var expectedProvider = DataProviderFactory.Create(expectedSource);
            
            // Act
            var actualData = await actualProvider.GetDataAsync(actualQuery);
            var expectedData = await expectedProvider.GetDataAsync(expectedQuery);
            
            // Assert
            Assert.That(actualData, Is.EqualTo(expectedData),
                $"Dane z {actualProvider.ProviderType} ({actualQuery}) " +
                $"nie zgadzają się z danymi z {expectedProvider.ProviderType} ({expectedQuery})");
        }

        /// <summary>
        /// Test sprawdzający czy provider API poprawnie obsługuje błędy
        /// </summary>
        [Test]
        public void ApiProvider_InvalidUrl_ShouldThrowException()
        {
            // Arrange
            var provider = new ApiDataProvider();
            var invalidUrl = "https://invalid.url/does-not-exist";
            
            // Act & Assert
            Assert.ThrowsAsync<HttpRequestException>(() => provider.GetDataAsync(invalidUrl));
        }
    }