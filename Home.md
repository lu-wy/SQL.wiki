using System;
using System.IO;
using System.IO.Compression;

class Program
{
    static void Main()
    {
        // 1. Ścieżki do plików źródłowych i folderu docelowego
        string sourceFile1 = @"C:\Temp\file1.txt";
        string sourceFile2 = @"C:\Temp\file2.txt";
        string destinationFolder = @"C:\Temp\NewFolder";
        string zipPath = @"C:\Temp\Archive.zip";

        try
        {
            // 2. Utwórz folder, jeśli nie istnieje
            Directory.CreateDirectory(destinationFolder);

            // 3. Skopiuj pliki do nowego folderu
            File.Copy(sourceFile1, Path.Combine(destinationFolder, Path.GetFileName(sourceFile1)), true);
            File.Copy(sourceFile2, Path.Combine(destinationFolder, Path.GetFileName(sourceFile2)), true);

            // 4. Spakuj folder do ZIP
            ZipFile.CreateFromDirectory(destinationFolder, zipPath);

            Console.WriteLine("Operacja zakończona pomyślnie!");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Błąd: {ex.Message}");
        }
    }
}