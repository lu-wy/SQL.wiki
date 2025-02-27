{


# Przekształć wynik w kolekcję wierszy
$rows = $result | ForEach-Object {
    [PSCustomObject]@{
        ID   = $_.ID
        Name = $_.Name
        Age  = $_.Age
    }
}