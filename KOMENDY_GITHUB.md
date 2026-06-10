# Jak wrzucić pliki do publicznego repozytorium GitHub

Nie wpisuj tych komend w przeglądarce. Wpisz je w terminalu w folderze z projektem. Komendy zakładają, że masz zainstalowany GitHub CLI i jesteś zalogowana przez `gh auth login`.

```bash
cd influencer-marketing-prezentacja
git init
git add README.md KOMENDY_GITHUB.md assets/wykres_typy_influencerow.png
git commit -m "Dodaj tekst prezentacji o influencer marketingu"
gh repo create influencer-marketing-prezentacja --public --source . --remote origin --push
```

Po wykonaniu komend repozytorium będzie publiczne i będzie miało nazwę:

```text
influencer-marketing-prezentacja
```
