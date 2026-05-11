🗺️ Plan Działania Krok po Kroku
Oto jak połączyć wszystkie elementy w działającą całość.

Krok 1: Uruchom Postgres w Dockerze
To jest Twoja baza danych. Stwórz plik docker-compose.yml:

yaml
version: '3.8'
services:
  postgres:
    image: pgvector/pgvector:pg17
    environment:
      POSTGRES_DB: mojabaza      # Nazwa Twojej bazy
      POSTGRES_USER: mojuser      # Nazwa użytkownika
      POSTGRES_PASSWORD: mojehaslo # Hasło
    ports:
      - "5432:5432"               # Mapujemy port
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
Uruchom w terminalu: docker-compose up -d

Krok 2: Wybierz i Skonfiguruj Swój Język
Opcja A: Ścieżka Python (MCP Server)

Sklonuj oficjalne repozytorium Microsoft: git clone https://github.com/Azure-Samples/azure-postgresql-mcp.git

Utwórz i aktywuj wirtualne środowisko Pythona.

Zainstaluj zależności: pip install mcp[cli] psycopg[binary] azure-identity.

Kluczowe: Skonfiguruj zmienne środowiskowe, aby serwer MCP połączył się z Twoim lokalnym Postgresem (uruchomionym w Dockerze):

bash
PGHOST=localhost
PGUSER=mojuser
PGPASSWORD=mojehaslo
PGDATABASE=mojabaza
Uruchom serwer MCP, wskazując mu plik azure_postgresql_mcp.py z repozytorium.

Opcja B: Ścieżka C# (MCP Client)

Utwórz nowy projekt konsolowy .NET: dotnet new console -n MCPHostApp

Dodaj niezbędne pakiety NuGet:

bash
dotnet add package Azure.AI.OpenAI --prerelease
dotnet add package ModelContextProtocol --prerelease
```[citation:7]
Użyj kodu z oficjalnej dokumentacji Microsoftu, który tworzy klienta, łączy się z serwerem MCP i uruchamia pętlę konwersacji z Azure AI. Pamiętaj, aby w kodzie podmienić <your-azure-openai-endpoint> na swój endpoint z Azure AI Foundry.

Krok 3: Połącz z Azure AI Foundry
W portalu Azure AI Foundry, podczas tworzenia Agenta, w sekcji Narzędzia wybierz Dodaj nowe narzędzie -> Azure Database for PostgreSQL.

Jako URL serwera MCP wskaż swój lokalny endpoint (np. jeśli uruchomiłeś serwer w Pythonie, będzie to http://localhost:8000 lub podobny).