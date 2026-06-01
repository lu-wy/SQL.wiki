UŻYTKOWNIK → KROK 1 (pobranie) → WARSTWA 1 (kompresja) → LLM → WARSTWA 2 (kompresja) → WYNIK

SZCZEGÓŁY:

KROK 1:    .NET → PostgreSQL(pgvector) → 5 dokumentów (5000 tokenów)

WARSTWA 1: Headroom(→1800) | TwoTrim(→2000) | TokenCut(→2500) | Claw(→1500) | lean-ctx(→500) | spaCy(→3000)

LLM:       Llama 3.1 → generuje odpowiedź (1200 tokenów)

WARSTWA 2: TokenCut(→180) | Headroom(→200) | Entroly(→250) | TwoTrim(→300) | SemanticKernel(→400)

WYNIK:     Oszczędność 85-95%

<img width="1388" height="457" alt="image" src="https://github.com/user-attachments/assets/0e6877e7-5a9e-4d86-a6a5-ab4c6b3d41e8" />
