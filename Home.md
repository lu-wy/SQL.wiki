 // Budowanie URL do endpointa OData
            var requestUrl = $"{_baseUrl}/data/DataManagementDefinitionGroups/Microsoft.Dynamics.DataEntities.ImportFromPackage";
            
            // Przygotowanie ciała żądania
            var requestBody = new
            {
                packageUrl = packageUrl,
                definitionGroupId = definitionGroupId,
                executionId = executionId ?? string.Empty, // Użyj podanego executionId lub pustego stringa
                execute = execute,
                overwrite = overwrite,
                legalEntityId = legalEntityId
            };

            // Wysłanie żądania POST
            var response = await _httpClient.PostAsync(requestUrl, 
                new StringContent(JsonConvert.SerializeObject(requestBody), Encoding.UTF8, "application/json"));

            // Sprawdzenie czy odpowiedź jest poprawna
            response.EnsureSuccessStatusCode();

            // Odczytanie i deserializacja odpowiedzi
            var responseContent = await response.Content.ReadAsStringAsync();
            var result = JsonConvert.DeserializeObject<ODataResponse<string>>(responseContent);
            
            return result.Value;
        }