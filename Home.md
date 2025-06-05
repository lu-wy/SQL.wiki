# Konwersja parametru na tablicę (obsługa wszystkich przypadków)
[array]$modelsArray = if ($OmmitedModels -eq "") {
    @()  # Pusta tablica gdy brak wartości
} elseif ($OmmitedModels -notlike "*,*") {
    ,$OmmitedModels  # Pojedyncza wartość jako 1-elementowa tablica
} else {
    $OmmitedModels -split "," | ForEach-Object { $_.Trim() } | Where-Object { $_ -ne "" }
}
