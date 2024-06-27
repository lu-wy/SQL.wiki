 var callerInfo = $"(Method: {memberName}, File: {filePath}, Line: {lineNumber})";

        if (exception != null)
        {
            _logger.Log(logLevel, exception, $"{message} {callerInfo}");
        }
        else
        {
            _logger.Log(logLevel, $"{message} {callerInfo}");
        }