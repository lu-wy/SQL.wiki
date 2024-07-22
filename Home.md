csharp
Copy code
public static class DbContextExtensions
{
    public static void InvokeProtectedOnModelCreating(this DbContext context, ModelBuilder modelBuilder)
    {
        var method = context.GetType().GetMethod("OnModelCreating", BindingFlags.Instance | BindingFlags.NonPublic);
        if (method != null)
        {
            method.Invoke(context, new object[] { modelBuilder });
        }
    }
}
Stwórz MineDBContext, który będzie używać tej metody rozszerzającej:
csharp
Copy code
public class MineDBContext : DbContext
{
    private readonly List<DbContext> _contexts;

    public MineDBContext(DbContextOptions<MineDBContext> options)
        : base(options)
    {
        var dbContextOptions = new DbContextOptionsBuilder()
            .UseSqlServer("Your_Connection_String")
            .Options;

        _contexts = new List<DbContext>
        {
            new Database1Context(dbContextOptions),
            new Database2Context(dbContextOptions)
            // Dodaj więcej kontekstów tutaj
        };
    }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        // Tutaj dodajemy konfigurację jeśli potrzebna
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        foreach (var context in _contexts)
        {
            context.InvokeProtectedOnModelCreating(modelBuilder);
        }

        // Dodaj własne konfiguracje
        // modelBuilder.Entity<YourEntity>().Property(e => e.PropertyName).HasMaxLength(50);
    }

    public override DbSet<TEntity> Set<TEntity>()
    {
        foreach (var context in _contexts)
        {
            try
            {
                var dbSet = context.Set<TEntity>();
                if (dbSet != null)
                {
                    return dbSet;
                }
            }
            catch
            {
                // Ignoruj wyjątki, jeśli dbSet nie istnieje w danym kontekście
            }
        }

        return base.Set<TEntity>();
    }

    public override int SaveChanges()
    {
        foreach (var context in _contexts)
        {
            context.SaveChanges();
        }
        return base.SaveChanges();
    }

    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        foreach (var context in _contexts)
        {
            await context.SaveChangesAsync(cancellationToken);
        }
        return await base.SaveChangesAsync(cancellationToken);
    }
}