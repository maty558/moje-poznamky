\# GitHub CLI – Inštalácia a prihlásenie (krok za krokom)



\## Krok 1: Otvor terminál



| Systém | Ako otvoriť terminál |

|--------|----------------------|

| \*\*Windows\*\* | Stlač `Win + R`, napíš `cmd` a stlač Enter. Alebo hľadaj "Príkazový riadok" / "PowerShell" v štart menu |

| \*\*Mac\*\* | Stlač `Cmd + medzerník`, napíš `Terminal` a stlač Enter |

| \*\*Linux\*\* | Stlač `Ctrl + Alt + T` |



---



\## Krok 2: Skontroluj, či máš `gh` nainštalované



Napíš do terminálu:



```bash

gh --version

```



\### ✅ Ak uvidíš niečo takéto:



```

gh version 2.x.x (2025-xx-xx)

```



GitHub CLI máš nainštalované. Pokračuj na \*\*Krok 3\*\*.



\### ❌ Ak uvidíš niečo takéto:



```

'gh' is not recognized as an internal or external command

```



GitHub CLI nemáš nainštalované. Nainštaluj ho podľa \[inštalačných inštrukcií](https://github.com/cli/cli#installation).



---



\## Krok 3: Skontroluj prihlásenie



```bash

gh auth status

```



\### ✅ Ak uvidíš:



```

github.com

&nbsp; ✓ Logged in to github.com account <tvoje-meno>

```



Si prihlásený a všetko funguje! 🎉



\### ❌ Ak uvidíš:



```

You are not logged into any GitHub hosts. To log in, run: gh auth login

```



Pokračuj na \*\*Krok 4\*\*.



---



\## Krok 4: Prihlás sa do GitHubu



Napíš do terminálu:



```bash

gh auth login

```



\### Otázka 1: Kam sa chceš prihlásiť?



```

? What account do you want to log into?

> GitHub.com

&nbsp; GitHub Enterprise Server

```



Vyber \*\*GitHub.com\*\* a stlač \*\*Enter\*\*.



\### Otázka 2: Aký protokol?



```

? What is your preferred protocol for Git operations on this host?

> HTTPS

&nbsp; SSH

```



Vyber \*\*HTTPS\*\* a stlač \*\*Enter\*\*.



\### Otázka 3: Autentifikácia Git?



```

? Authenticate Git with your GitHub credentials? (Y/n)

```



Napíš \*\*Y\*\* a stlač \*\*Enter\*\*.



\### Otázka 4: Spôsob prihlásenia



```

? How would you like to authenticate GitHub CLI?

> Login with a web browser

&nbsp; Paste an authentication token

```



Vyber \*\*Login with a web browser\*\* a stlač \*\*Enter\*\*.



\### Otázka 5: Kód na overenie



```

! First copy your one-time code: XXXX-XXXX

Press Enter to open github.com in your browser...

```



1\. \*\*Skopíruj si kód\*\* `XXXX-XXXX`

2\. Stlač \*\*Enter\*\* – otvorí sa prehliadač

3\. V prehliadači \*\*vlož kód\*\* a klikni na \*\*Authorize\*\*



\### Výsledok:



```

✓ Authentication complete.

✓ Configured git protocol

✓ Logged in as <tvoje-meno>

```



🎉 \*\*Si prihlásený!\*\*



---



\## Užitočné príkazy na začiatok



```bash

\# Zobrazí zoznam tvojich repozitárov

gh repo list



\# Vytvorí nový repozitár

gh repo create moj-projekt



\# Naklonuje existujúci repozitár do počítača

gh repo clone <tvoje-meno>/nazov-repa



\# Zobrazí pomoc so všetkými príkazmi

gh help

```

