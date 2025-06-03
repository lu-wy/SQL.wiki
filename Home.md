$command = "dotnet ef dbcontext scaffold `"$connectionString`" Microsoft.EntityFrameworkCore.SqlServer --project $projectPath -o $outputDir --force"
foreach ($table in $tables) {
    $command += " --table $table"
}
