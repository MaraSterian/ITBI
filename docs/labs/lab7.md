# Laboratorul 7: Coding agents

Un coding agent este un asistent AI care scrie și rulează cod, și este în ziua de azi un instrument standard pentru dezvoltarea software.
Este important de făcut distincția între model (LLM-ul propriu-zis),
agent sau "harness" (programul din jurul modelului care îi permite să interacționeze cu lumea externă), 
și provider (serviciul care găzduiește modelul).

Pentru laborator, vom folosi ca exemplu agentul open source `opencode`,
pe care mai întâi va trebui să îl instalați și să îl configurați [opencode](https://opencode.ai/).

## Exercițiul 1: 

Vom folosi ca exemplu dezvoltarea unei aplicații simple de tip TODO list din linia de comandă.
Aplicația va avea un REPL care va suporta comenzi precum crearea unei sarcini, marcarea unei sarcini drept rezolvată,
ștergerea unei sarcini, listarea tuturor sarcinilor dintr-un interval, etc.

Scopul este ca aplicația să fie implementată, cu cât mai puțină intervenție din partea voastră, de către agentul AI.

> **Warning!** Agentul poate executa comenzi arbitrare pe mașina voastră, acesta fiind, evident, un risc important de securitate.
> Vom vedea în cursuri viitoare moduri mai robuste de a izola un astfel de agent, dar
> pentru moment, creați un fișier `opencode.json` în rădăcina directorului proiectului, și adăugați următoarele setări:

```json
{
  "permission": {
    "bash": {
      "*": "ask",
      "git status": "allow",
      "git diff": "allow"
    },
    "edit": { "*": "ask" },
    "webfetch": "deny",
    "external_directory": "deny"
  }
}
```

Fișierul indică permisiunile pentru diverse tipuri de acțiuni.
De exemplu, `"bash": { "*": "ask" }` înseamnă că agentul va cere permisiunea înainte să ruleze orice comandă shell,
pe când `"git status": "allow"` îi permite să ruleze exact comanda `git status` fără să mai întrebe.
Puteți modifica permisiunile după gust.

> **Atenție**: o regulă de forma `"python *": "allow"` pare inofensivă, dar este la fel de permisivă ca `"*": "allow"`
(de ce?)

Verificați cu atenție comenzile pentru care agentul va cere voie să le execute.

Creați un fișier `SPEC.md` în care să specificați cât mai riguros aplicația care trebuie implementată
(ca punct de plecare, deja am dat mai sus o specificație incompletă și mult prea informală).
Apoi, indicați agentului să planifice și apoi să implementeze aplicația descrisă în `SPEC.md`.
Verificați dacă rezultatul corespunde specificației din `SPEC.md`,
și dacă corespunde cu ideea pe care o aveați în minte la început (cu alte cuvinte, dacă intenția din spatele aplicației este
corect capturată în `SPEC.md`)

**Notă**: Va trebui să alegeți un model, prin comanda `/model`. 
Puteți alege unul dintre modelele gratuite disponibile în opencode
(e.g., la momentul scrierii, opțiuni bune sunt `GLM-5.3-Flash` sau `Deepseek V4.1 Flash`).

**Alternativ**: creați un cont pe [openrouter](https://openrouter.ai/), obțineți o cheie API și autentificați-vă în opencode cu aceasta, și alegeți în opencode un model free de la providerul OpenRouter.
Evident, puteți folosi orice alt provider dacă se întâmplă să aveți deja o cheie API (atenție la costuri)

## Exercițiul 2: 

Clonați [itbi-minic](https://github.com/hcheval/itbi-minic), care implementează un interpretor
pentru un mic limbaj asemănător cu C.
Limbajul are variabile de tip `int` și `bool`, `if`/`else`, `while`, `for`, funcții (inclusiv recursive)
și `print`. Exemplu:

```c
int fib(int n) {
    if (n < 2) {
        return n;
    }
    return fib(n - 1) + fib(n - 2);
}

int main() {
    for (int i = 0; i < 10; i = i + 1) {
        print(i, fib(i));
    }
    return 0;
}
```

Un utilizator a raportat o problemă în fișierul `ISSUE.md`: un program care ar trebui să afișeze `33` afișează `16`.
Sarcina voastră este să găsiți și să reparați bug-ul din interpretor. Ca și în exercițiul anterior,
**nu scrieți cod de mână**: toată munca (rularea programelor, citirea codului, scrierea testelor, repararea) o face agentul.
Rolul vostru este doar să îl ghidați și să verificați ce face.

### Pregătire

1. Intrați în directorul clonat (`itbi-minic/`) și citiți `README.md`
(sau nu, si puneti agentul sa vi-l rezume): descrie limbajul,
   structura codului și cum se rulează testele.
2. Rulați testele și exemplele:

   ```sh
   make test                          # rulează toate testele
   make examples                      # rulează programele din examples/
   python3 -m minic examples/fib.mc   # rulează un singur program
   ```

   Observați că **toate testele trec**, deși bug-ul există.
3. Proiectul clonat este deja un repository git, așa că puteți vedea exact ce modifică agentul:
   după fiecare pas, `git diff` vă arată modificările făcute de agent.
4. Creați `opencode.json` ca la exercițiul anterior. Permiteți în plus rularea testelor și a interpretorului
   (`python3 -m minic` poate doar să ruleze programe MiniC, deci regula este sigură):

   ```json
   {
     "permission": {
       "bash": {
         "*": "ask",
         "git status": "allow",
         "git diff": "allow",
         "make test": "allow",
         "python3 -m minic *": "allow"
       },
       "edit": { "*": "ask" },
       "webfetch": "deny",
       "external_directory": "deny"
     }
   }
   ```

### Pași

Parcurgeți pașii de mai jos în ordine, câte o cerere către agent pentru fiecare. 
Nu îi cereți direct „repară bug-ul” 
(cu toate că, în practică, modelele de ultimă generație vor fi capabile să rezolve bug-ul nostru
dintr-un astfel de prompt, creându-și singure un plan similar cu cel de mai jos).

1. **Reproducere.** Cereți agentului să salveze programul din `ISSUE.md` și să îl ruleze. Confirmați că afișează `16`.
2. **Program minimal.** Cereți agentului să reducă programul la cel mai mic program care încă afișează un rezultat greșit.
   Ce s-a putut elimina fără ca bug-ul să dispară? Ce *nu* s-a putut elimina?
3. **Cauza.** Cereți agentului să găsească în cod cauza problemei, *fără să modifice nimic încă*, și să o explice.
   Verificați explicația: deschideți voi fișierul și linia indicate și comparați comportamentul cu ce scrie în `README.md`.
4. **Test de regresie.** Cereți agentului să adauge un test în `tests/programs/` (un fișier `.mc` și fișierul `.expected` corespunzător;
   vedeți secțiunea *Tests* din `README.md`). Rulați `make test`: testul nou trebuie să **pice** înainte de reparare.
5. **Reparare.** Abia acum cereți agentului să repare bug-ul. Rulați `make test`: toate testele, inclusiv cel nou,
   trebuie să treacă. Rulați din nou programul din `ISSUE.md`: trebuie să afișeze `33`.
6. **Verificare.** Uitați-vă la `git diff`. Cât de mare e modificarea? A atins agentul și fișiere pe care nu trebuia
   (de exemplu, a modificat fișierele `.expected` existente sau programul din `ISSUE.md` ca să treacă testele)?

