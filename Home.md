<img width="620" height="335" alt="image" src="https://github.com/user-attachments/assets/b4d2abc1-d1d8-4652-9071-4899997c8b7a" />

<img width="936" height="522" alt="image" src="https://github.com/user-attachments/assets/163efc3a-ae9a-49a0-a732-8822fd2e149a" />

----

<html>
<body>
<!--StartFragment--><h2 style="font: 700 22px / 32px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin-top: 0px !important; margin-right: 0px; margin-bottom: 16px; margin-left: 0px; color: rgb(249, 250, 251); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">PostgMem - szczegółowy opis</span></h2><p class="ds-markdown-paragraph" style="margin: 16px 0px; color: rgb(249, 250, 251); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="font-weight: 600;"><span class="">PostgMem</span></strong><span class=""><span> </span>to serwer MCP (Model Context Protocol) napisany w .NET 9.0, który umożliwia sztucznej inteligencji (AI) przechowywanie, wyszukiwanie i zarządzanie "pamięcią" (memory) z wykorzystaniem wektorowych baz danych – konkretnie PostgreSQL z rozszerzeniem<span> </span></span><code style="box-sizing: border-box; font-style: normal; font-variant: normal; font-weight: 400; font-stretch: 100%; line-height: 22px; font-optical-sizing: auto; font-size-adjust: none; font-kerning: auto; font-feature-settings: normal; font-variation-settings: normal; font-language-override: normal; font-family: Menlo, Monaco, Consolas, &quot;Cascadia Mono&quot;, &quot;Ubuntu Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Liberation Mono&quot;, &quot;JetBrains Mono&quot;, &quot;Fira Code&quot;, Cousine, &quot;Roboto Mono&quot;, &quot;Courier New&quot;, Courier, sans-serif, system-ui; background-color: rgb(44, 44, 46); border-radius: 6px; align-items: center; padding: 0px 5px; display: inline-flex; font-size: 0.875em !important;">pgvector</code><a href="http://mcpgrep.com/ko/server/postg-mem" target="_blank" rel="noreferrer" style="color: rgb(103, 158, 254); transition: box-shadow 0.2s cubic-bezier(0.4, 0, 0.2, 1); border-width: 1.6px 2.4px; border-style: solid; border-color: rgba(255, 255, 255, 0); margin-left: -3px; margin-right: -3px; text-decoration: none; position: relative; cursor: default;"></a><a href="https://cursormcp.net/en/mcpserver/dariogriffo-postg-mem" target="_blank" rel="noreferrer" style="color: rgb(103, 158, 254); transition: box-shadow 0.2s cubic-bezier(0.4, 0, 0.2, 1); border-width: 1.6px 2.4px; border-style: solid; border-color: rgba(255, 255, 255, 0); margin-left: -3px; margin-right: -3px; text-decoration: none; position: relative; cursor: default;"></a><span class="">.</span></p><p class="ds-markdown-paragraph" style="margin: 16px 0px; color: rgb(249, 250, 251); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">Innymi słowy: to gotowy "łącznik" między Twoim chatbotem (.NET) a bazą wektorową, realizujący dokładnie to, czego potrzebujesz – semantic search z możliwością filtrowania.</span></p><h3 style="font: 700 20px / 30px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(249, 250, 251); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">🧠 Podstawowa idea</span></h3><p class="ds-markdown-paragraph" style="margin: 16px 0px; color: rgb(249, 250, 251); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">W dużym uproszczeniu PostgMem działa tak:</span></p><ol start="1" style="margin: 16px 0px; padding-left: 18px; color: rgb(249, 250, 251); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li><p class="ds-markdown-paragraph" style="margin-top: 0px !important; margin-right: 0px; margin-bottom: 0px; margin-left: 0px;"><strong style="font-weight: 600;"><span class="">Strukturyzuje wiedzę</span></strong><span class=""><span> </span>– każdy fragment informacji (np. definicja miary, wymiaru, modelu) to<span> </span></span><em><span class="">memory</span></em><span class=""><span> </span>(wpis).</span></p></li><li style="margin-top: 6px;"><p class="ds-markdown-paragraph" style="margin-top: 0px !important; margin-right: 0px; margin-bottom: 0px; margin-left: 0px;"><strong style="font-weight: 600;"><span class="">Generuje embedding</span></strong><span class=""><span> </span>– dla każdego wpisu tworzy reprezentację wektorową (domyślnie przez API Ollama).</span></p></li><li style="margin-top: 6px;"><p class="ds-markdown-paragraph" style="margin-top: 0px !important; margin-right: 0px; margin-bottom: 0px; margin-left: 0px;"><strong style="font-weight: 600;"><span class="">Przechowuje w PostgreSQL</span></strong><span class=""><span> </span>– wraz z metadanymi (tagi, źródło, typ, pewność).</span></p></li><li style="margin-top: 6px;"><p class="ds-markdown-paragraph" style="margin-top: 0px !important; margin-right: 0px; margin-bottom: 0px; margin-left: 0px;"><strong style="font-weight: 600;"><span class="">Umożliwia semantic search</span></strong><span class=""><span> </span>– na podstawie zapytania użytkownika znajduje najbardziej<span> </span></span><em><span class="">znaczeniowo podobne</span></em><span class=""><span> </span>wpisy.</span></p></li><li style="margin-top: 6px;"><p class="ds-markdown-paragraph" style="margin-top: 0px !important; margin-right: 0px; margin-bottom: 0px; margin-left: 0px;"><strong style="font-weight: 600;"><span class="">Filtruje</span></strong><span class=""><span> </span>– po tagach, typie czy źródle (to kluczowe dla Ciebie).</span></p></li></ol><h3 style="font: 700 20px / 30px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(249, 250, 251); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">⚙️ Technologie</span></h3><div class="ds-scroll-area ds-scroll-area--show-on-focus-within _1210dd7 c03cafe9" style="z-index: 0; --ds-scroll-area-gutters-disappear-delay: 1s; position: relative; overflow-x: auto; scrollbar-width: none; color: rgb(249, 250, 251); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="ds-scroll-area__gutters" style="--scrollbar-bg: #3c3c3d; --scrollbar-hover: #545557; pointer-events: none; z-index: 1000; display: block; transition: opacity 0.1s ease-out 1s; opacity: 1 !important; --container-height: 321px; position: sticky; top: 0px; left: 0px; right: 0px; width: 752px; height: 0px;"><div class="ds-scroll-area__horizontal-gutter" style="position: absolute; padding: 2px 0px; left: 0px; right: 0px; display: block; top: 307px; height: 10px;"></div><div class="ds-scroll-area__vertical-gutter" style="position: absolute; padding: 0px 2px; right: 0px; top: 8px; bottom: -313px; width: 10px;"></div></div>
Komponent | Technologia
-- | --
Język | .NET 9.0
Baza danych | PostgreSQL + pgvector
Protokół | MCP (Model Context Protocol)
Embeddingi | Ollama (domyślnie) lub inne API
Framework | ASP.NET Core
Connectivity | Npgsql

</div><h3 style="font: 700 20px / 30px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(249, 250, 251); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">🎯 Wniosek</span></h3><p class="ds-markdown-paragraph" style="margin: 16px 0px; color: rgb(249, 250, 251); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="font-weight: 600;"><span class="">PostgMem jest rozwiązaniem "klucz pod klucz" dla Twojego opisanego wcześniej pomysłu.</span></strong><span class=""><span> </span>Nie musisz implementować warstwy MCP od zera – bierzesz gotowy serwer, konfigurujesz go pod swój model embeddingowy i łączysz się z nim ze swojego chatbota w .NET przez MCP.</span></p><p class="ds-markdown-paragraph" style="margin: 16px 0px; color: rgb(249, 250, 251); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">Jedynym brakującym elementem (który zresztą sam zidentyfikowałeś) jest<span> </span></span><strong style="font-weight: 600;"><span class="">pipeline danych</span></strong><span class=""><span> </span>– narzędzie, które pobierze metadane z SQL Server, Jiry, Azure, wygeneruje dla nich embeddingi (używając tego samego modelu co PostgMem!) i zapisze je przez<span> </span></span><code style="box-sizing: border-box; font-style: normal; font-variant: normal; font-weight: 400; font-stretch: 100%; line-height: 22px; font-optical-sizing: auto; font-size-adjust: none; font-kerning: auto; font-feature-settings: normal; font-variation-settings: normal; font-language-override: normal; font-family: Menlo, Monaco, Consolas, &quot;Cascadia Mono&quot;, &quot;Ubuntu Mono&quot;, &quot;DejaVu Sans Mono&quot;, &quot;Liberation Mono&quot;, &quot;JetBrains Mono&quot;, &quot;Fira Code&quot;, Cousine, &quot;Roboto Mono&quot;, &quot;Courier New&quot;, Courier, sans-serif, system-ui; background-color: rgb(44, 44, 46); border-radius: 6px; align-items: center; padding: 0px 5px; display: inline-flex; font-size: 0.875em !important;">Store</code><span class="">. To musisz napisać samodzielnie lub zintegrować z istniejącymi ETL-ami.</span></p><p class="ds-markdown-paragraph" style="margin-top: 16px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; color: rgb(249, 250, 251); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="">PostgMem jest open-source, więc w razie potrzeby możesz go też forkować i dostosować do specyficznych potrzeb<span> </span></span><a href="https://mcp.so/zh/server/postg-mem/dariogriffo" target="_blank" rel="noreferrer" style="color: rgb(103, 158, 254); transition: box-shadow 0.2s cubic-bezier(0.4, 0, 0.2, 1); border-width: 1.6px 2.4px; border-style: solid; border-color: rgba(255, 255, 255, 0); margin-left: -3px; margin-right: -3px; text-decoration: none; position: relative; cursor: default;"></a><span class="">.</span></p><!--EndFragment-->
</body>
</html>PostgMem - szczegółowy opis
PostgMem to serwer MCP (Model Context Protocol) napisany w .NET 9.0, który umożliwia sztucznej inteligencji (AI) przechowywanie, wyszukiwanie i zarządzanie "pamięcią" (memory) z wykorzystaniem wektorowych baz danych – konkretnie PostgreSQL z rozszerzeniem pgvector.

Innymi słowy: to gotowy "łącznik" między Twoim chatbotem (.NET) a bazą wektorową, realizujący dokładnie to, czego potrzebujesz – semantic search z możliwością filtrowania.

🧠 Podstawowa idea
W dużym uproszczeniu PostgMem działa tak:

Strukturyzuje wiedzę – każdy fragment informacji (np. definicja miary, wymiaru, modelu) to memory (wpis).

Generuje embedding – dla każdego wpisu tworzy reprezentację wektorową (domyślnie przez API Ollama).

Przechowuje w PostgreSQL – wraz z metadanymi (tagi, źródło, typ, pewność).

Umożliwia semantic search – na podstawie zapytania użytkownika znajduje najbardziej znaczeniowo podobne wpisy.

Filtruje – po tagach, typie czy źródle (to kluczowe dla Ciebie).

⚙️ Technologie
Komponent	Technologia
Język	.NET 9.0 
Baza danych	PostgreSQL + pgvector
Protokół	MCP (Model Context Protocol)
Embeddingi	Ollama (domyślnie) lub inne API 
Framework	[ASP.NET](https://asp.net/) Core
Connectivity	Npgsql 
🗃️ Struktura tabeli
PostgMem tworzy w PostgreSQL tabelę memories o następującej strukturze :

Kolumna	Typ	Opis
id	UUID	Unikalny identyfikator
type	TEXT	Typ pamięci (np. 'model', 'measure', 'dimension')
content	JSONB	Właściwa treść (elastyczna struktura!)
source	TEXT	Źródło (SQL Server, Jira, Azure, ...)
embedding	VECTOR(384)	Wektorowa reprezentacja treści
tags	TEXT[]	Tablica tagów do filtrowania
confidence	DOUBLE	Pewność (0.0-1.0)
created_at	TIMESTAMP	Znacznik utworzenia
updated_at	TIMESTAMP	Znacznik aktualizacji
Uwaga: Długość wektora (384) wynika z domyślnego modelu embedding (all-minilm:33m-l12-v2-fp16). Jeśli użyjesz innego modelu (np. Llama 3.1), wymiar może być inny (np. 4096) – to musisz dostosować.

🛠️ Dostępne narzędzia MCP (Tools)
PostgMem udostępnia AI następujące narzędzia :

1. Store – zapisanie nowej wiedzy
json
{
  "type": "measure",
  "content": "{\"name\":\"Łączna sprzedaż\",\"model\":\"Sales\",\"dimension\":\"Data\"}",
  "source": "sql_server",
  "tags": ["sales", "finance"],
  "confidence": 0.95
}
2. Search – wyszukiwanie semantyczne (najważniejsze!)
json
{
  "query": "w jakich modelach występuje miara sprzedaż?",
  "limit": 10,
  "minSimilarity": 0.7,
  "filterTags": ["finance"]
}
To jest kluczowe dla Twojego chatbota: zadajesz pytanie w języku naturalnym, a PostgMem znajduje najbardziej podobne znaczeniowo wpisy.

3. Get – pobranie po ID
json
{ "id": "uuid-here" }
4. Delete – usunięcie
json
{ "id": "uuid-here" }
🔧 Konfiguracja
PostgMem konfiguruje się przez plik .env :

text
ConnectionStrings__Storage="Host=localhost;Database=mcp_memory;Username=postgres;Password=postgres"
Embeddings__ApiUrl=http://localhost:11434/
Embeddings__Model=all-minilm:33m-l12-v2-fp16
ConnectionStrings__Storage – connection string do PostgreSQL z pgvector

Embeddings__ApiUrl – URL API generującego embeddingi (domyślnie Ollama)

Embeddings__Model – model embeddingowy

🚀 Jak uruchomić?
bash
# 1. Przygotuj bazę
createdb mcp_memory
psql -d mcp_memory -c "CREATE EXTENSION vector;"

# 2. Uruchom PostgMem
cd PostgMem
dotnet run
Serwer będzie dostępny domyślnie pod adresem http://localhost:5000 .

✅ Zalety w Twoim przypadku
.NET natywnie – piszesz chatbota w .NET, PostgMem też jest w .NET, integracja będzie bardzo naturalna.

Gotowe narzędzia MCP – nie musisz sam implementować komunikacji między chatbotem a pgvector.

Filtrowanie po tagach/source – możesz łatwo ograniczyć wyszukiwanie tylko do konkretnego źródła (np. tylko SQL Server) lub typu (tylko miary).

Elastyczny JSON w content – możesz przechowywać różne struktury dla różnych typów danych (modele, miary, wymiary, atrybuty).

Działa z Ollama out-of-the-box – pasuje do Twojego stacka .

⚠️ Ograniczenia i uwagi
Rozmiar wektora stały w schemacie – jeśli zmienisz model embedding, musisz zmigrować tabelę.

Brak zaawansowanego indeksowania – na większych zbiorach (>1M wpisów) warto dodać własne indeksy HNSW lub IVFFlat.

Embeddingi generowane przez to samo API co zapytania – to bardzo ważne: embeddingi dla wpisów i dla zapytań muszą pochodzić z tego samego modelu, inaczej wyszukiwanie nie działa. PostgMem to zakłada, ale Ty musisz o to zadbać w pipeline'ie danych .

Brak gotowego ETL – PostgMem nie dostarcza narzędzi do pobierania danych z SQL Server, Jiry czy Azure. Musisz sam napisać pipeline, który wyciągnie dane, wygeneruje embeddingi i wywoła Store.

📊 Podsumowanie – jak pasuje do Twojego pomysłu?
Twój pomysł	PostgMem
PostgreSQL + pgvector	✅ Sercem jest PostgreSQL + pgvector
Model Ollama / Llama 3.1	✅ Domyślnie wspiera Ollama, embeddingi przez to samo API
MCP + .NET	✅ Jest .NET MCP serverem, nie wymaga dodatkowych warstw
Filtrowanie po źródłach (SQL Server, Jira, Azure)	✅ Przez source i tags w tabeli oraz filterTags w search
Przechowywanie różnych typów (miary, wymiary, modele, atrybuty)	✅ Przez type i elastyczny content (JSONB)
🎯 Wniosek
PostgMem jest rozwiązaniem "klucz pod klucz" dla Twojego opisanego wcześniej pomysłu. Nie musisz implementować warstwy MCP od zera – bierzesz gotowy serwer, konfigurujesz go pod swój model embeddingowy i łączysz się z nim ze swojego chatbota w .NET przez MCP.

Jedynym brakującym elementem (który zresztą sam zidentyfikowałeś) jest pipeline danych – narzędzie, które pobierze metadane z SQL Server, Jiry, Azure, wygeneruje dla nich embeddingi (używając tego samego modelu co PostgMem!) i zapisze je przez Store. To musisz napisać samodzielnie lub zintegrować z istniejącymi ETL-ami.

PostgMem jest open-source, więc w razie potrzeby możesz go też forkować i dostosować do specyficznych potrzeb .