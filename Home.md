 using (var client = new HttpClient())
        {
            client.BaseAddress = new Uri(BaseUrl);
            client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", accessToken);
            client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));

            var project = new
            {
                Name = projectName,
                Description = description,
                ProjectType = "Import" // Może być "Import" lub "Export"
            };

            var content = new StringContent(JsonConvert.SerializeObject(project), Encoding.UTF8, "application/json");
            var response = await client.PostAsync("data/DataProjects", content);

            if (!response.IsSuccessStatusCode)
            {
                var errorContent = await response.Content.ReadAsStringAsync();
                throw new Exception($"Błąd podczas tworzenia projektu: {response.StatusCode} - {errorContent}");
            }
        }