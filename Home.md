https://www.otomoto.pl/osobowe/seg-minivan--seg-suv/od-2015?search%5Bfilter_enum_country_origin%5D=pl&search%5Bfilter_enum_damaged%5D=0&search%5Bfilter_enum_fuel_type%5D%5B0%5D=petrol&search%5Bfilter_enum_fuel_type%5D%5B1%5D=hybrid&search%5Bfilter_enum_fuel_type%5D%5B2%5D=plugin-hybrid&search%5Bfilter_enum_gearbox%5D=manual&search%5Bfilter_enum_no_accident%5D=1&search%5Bfilter_enum_registered%5D=1&search%5Bfilter_float_engine_capacity%3Afrom%5D=1250&search%5Bfilter_float_mileage%3Ato%5D=170000&search%5Bfilter_float_price%3Ato%5D=65000&search%5Border%5D=filter_float_price%3Aasc&search%5Badvanced_search_expanded%5D=true

function Test-Rows {
    param (
        [PSObject[]]$rows
    )

    if ($rows -ne $null -and $rows.Count -gt 0) {
        Write-Host "Kolekcja `$rows zawiera elementy:"
        $rows | ForEach-Object { Write-Host $_ }

        # Zwróć informację o błędzie
        return @{
            HasError = $true
            Message = "Kolekcja `$rows zawiera elementy: $($rows | Out-String)"
        }
    }

    # Jeśli nie ma błędów, zwróć informację o sukcesie
    return @{
        HasError = $false
        Message = "Kolekcja `$rows jest pusta."
    }
}

# Przykładowa kolekcja
$rows = @([PSCustomObject]@{Name="Test"; Value=123}, [PSCustomObject]@{Name="Example"; Value=456})

# Wywołaj funkcję i sprawdź wynik
$result = Test-Rows -rows $rows

# Jeśli funkcja zwróciła błąd, rzuć wyjątek
if ($result.HasError) {
    throw $result.Message
}

# Reszta skryptu
Write-Host "Kolekcja `$rows jest pusta, kontynuuję wykonywanie skryptu."