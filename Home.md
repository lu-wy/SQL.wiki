{
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Server=myServerAddress;Database=myDataBase;User=myUsername;Password=myPassword;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "System": "Error"
    },
    "Console": {
      "IncludeScopes": true
    },
    "File": {
      "Path": "logs/",
      "IncludeScopes": true
    },
    "EventLog": {
      "LogLevel": {
        "Default": "Information"
      },
      "LogName": "Application",
      "SourceName": "MyApp"
    }
  }
}
