// Ręcznie zbuduj JSON
var json = $"{{\"model\":\"llama3.1:8b\",\"prompt\":\"{prompt.Replace("\"", "\\\"")}\",\"stream\":false}}";
var llmResponse = await httpClient.PostAsync("/api/generate", 
    new StringContent(json, Encoding.UTF8, "application/json"));