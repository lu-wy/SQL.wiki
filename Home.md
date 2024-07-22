using Microsoft.EntityFrameworkCore;
using NUnit.Framework;

[TestFixture]
public class MineDBContextTests
{
    private DbContextOptions<MineDBContext> CreateNewContextOptions()
    {
        // Tworzenie opcji kontekstowych dla bazy danych w pamięci
        return new DbContextOptionsBuilder<MineDBContext>()
            .UseInMemoryDatabase("TestDatabase")
            .Options;
    }

    [Test]
    public void Test_DatabaseContext_Configuration()
    {
        // Przygotowanie opcji kontekstowych
        var options = CreateNewContextOptions();

        // Tworzenie instancji kontekstu
        using (var context = new MineDBContext(options))
        {
            // Zapewnienie, że baza danych jest utworzona
            context.Database.EnsureCreated();

            // Testowanie istnienia DbSet-ów
            Assert.NotNull(context.Set<Table1>());
            Assert.NotNull(context.Set<Table2>());
            
            // Można także sprawdzić inne aspekty kontekstu
            // Przykład: Sprawdzenie, czy kontekst zawiera oczekiwane konfiguracje
            var model = context.Model;
            var table1Entity = model.FindEntityType(typeof(Table1));
            var table2Entity = model.FindEntityType(typeof(Table2));
            
            Assert.NotNull(table1Entity);
            Assert.NotNull(table2Entity);
        }
    }
}
