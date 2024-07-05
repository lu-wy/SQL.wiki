var script = @"
    $modulePath = ""C:\Path\To\Your\Project\packages\Microsoft.EntityFrameworkCore.Tools\5.0.0\tools\EntityFrameworkCore.psm1""
    Import-Module $modulePath

    $connectionString = 'Server=myServerAddress;Database=myDataBase;User Id=myUsername;Password=myPassword;'
    $outputDirectory = 'C:\Path\To\Your\Output\Directory'
    $tables = 'Table1', 'Table2', 'Table3'

    Scaffold-DbContext -ConnectionString $connectionString -Provider Microsoft.EntityFrameworkCore.SqlServer -OutputDir $outputDirectory -Tables $tables
";
