# Plonkec za Git

Pogled _Source Control_ v stranskem meniju urejevalnika VSCode ima tri dele (ponavadi se ne izpišejo vsi).
Razdelek _Changes_ vsebuje datoteke, ki so se spremenile od zadnjega vnosa spremembe (angl. _commit_),
razdelek _Staged Changes_ pa datoteke, ki bodo vključene v naslednji vnos.
Tretji razdelek, _Merge Changes_, se pokaže samo ob [konfliktih pri združevanju](git:konflikti).

Več o shranjevanju sprememb v Git si lahko preberete v prijaznem povzetku na 
[Atlassian spletni strani](https://www.atlassian.com/git/tutorials/saving-changes),
povezave na dokumentacijo za posamezne ukaze pa so spodaj.

(git:osnovni-ukazi)=
## Osnovni ukazi

- Ukaz [`add`](https://github.com/git-guides/git-add) 
  zbira datoteke s spremembami, ki jih želite vključiti v naslednji vnos spremembe. 
  V ukazno vrstico napišete `git add`, in naštejete datoteke, s spremembami, ki jih želite vključiti, npr.
  `git add README.md`.
  V pogledu _Source Control_ v VSCode to naredite tako, da prestavite datoteke iz _Changes_ v _Staged Changes_
  tako, da kliknete na _+_ poleg imen datotek.
- Ukaz [`commit`](https://github.com/git-guides/git-commit)
  v repozitorij zabeleži spremembe, ki ste jih vključili z `add`.
  Vsak tak vnos spremembe je posnetek stanja v tistem trenutku.
  V ukazno vrstico napišete `git commit -m "⟨sporočilo z opisom spremembe⟩"`.
  Z oznako `-m` ukazu `commit` poveste, da sledi kratko sporočilo.
  Obstajajo tudi drugi načini pisanja teh sporočil, ki presegajo obseg tega plonkca.
  V pogledu _Source Control_ v VSCode pod `Message` napišete kratko sporočilo z opisom spremembe, 
  ter s pritiskom na gumb _Commit_ vnos ustvarite.
- Vnose sprememb pošljete na strežnik z ukazom [`push`](https://github.com/git-guides/git-push).
  V ukazno vrstico napišete `git push`. 
  V VSCode uporabite ukaz _Git: Push_ iz palete ukazov.
  Če se `push` ne izvede, je najbolje, da prosite za pomoč, narobe gre lahko več stvari.
- Vnose sprememb povlečete s strežnika z ukazom [`pull`](https://github.com/git-guides/git-pull).
  V ukazno vrstico napišete `git pull`. 
  V VSCode uporabite ukaz _Git: Pull_ iz palete ukazov.
  Če se `pull` ne izvede, je najbolje, da prosite za pomoč, narobe gre lahko več stvari.

Ukaz `add` med drugim omogoči, da veliko spremembo razdelite na več manjših vnosov
(če ne vključite vseh datotek, ki so se spremenile), kar poenostavi branje zgodovine sprememb. 

Urejevalnik VSCode ima v statusni vrstici tudi gumb za sinhronizacijo, ki kaže število čakajočih vnosov sprememb na obeh straneh,
ob kliku pa uskladi v obe smeri.

(git:init)=
## Priprava novega repozitorija

V večini primerov boste želeli najprej narediti nov repozitorij na GitHubu.
Če veste, da boste repozitorij uporabljali samo lokalno, si poglejte razdelek Postavitev na računalniku (spodaj).

Sledite navodilom v GitHub dokumentaciji na strani 
[Quickstart for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories).
Nato repozitorij klonirajte:
- **v ukazni vrstici** to naredite z ukazom `git clone`, ki mu poveste naslov repozitorija
  (npr. `git clone git@github.com:⟨uporabnisko-ime⟩/⟨ime-repozitorija⟩.git`),
- v VSCode lahko klonirate s pomočjo palete ukazov z ukazom _Git: Clone_, 
  ki vas bo prav tako vprašal za naslov repozitorija
  (npr. `git@github.com:⟨uporabnisko-ime⟩/⟨ime-repozitorija⟩.git`).

### Postavitev na računalniku

V ukazni vrstici poženete ukaz `git init` v imeniku, v katerem želite vzpostaviti repozitorij. 
Če imate imenik odprt v VSCode, lahko repozitorij vzpostavite tudi z ukazom _Git: Initialize repository_ iz palete ukazov.
Tudi če repozitorija nimate namena deliti z nikomer, je lahko koristen - kot varnostna kopija, ali pa za pregled zgodovine.

Tudi če ste repozitorij najprej ustvarili na računalniku, ga lahko kasneje povežete s kopijo na GitHubu:
tam naredite nov repozitorij, vendar bo v tem primeru lažje, če ne izberete možnosti za ustvarjanje `README.md` datoteke.
Potem na računalniku odprete repozitorij v VSCode, v paleti ukazov izberete _Git: Add Remote_ in pogovorno okno prilepite
naslov repozitorija.

(git:gitignore)=
## Datoteka `.gitignore`

V datoteko `.gitignore` naštejemo vse datoteke, ki jim v Gitu ne želimo slediti.
Dober primer tega so datoteke, specifične za naš računalnik, varnostno občutljive datoteke in datoteke, 
ki jih računalnik ustvari sam (in jih zato lahko ustvarimo na novo):

- macOS rad ustvarja datoteke `.DS_Store` in direktorije `__MACOSX`,
- Windowsi ustvarjajo datoteke `Thumbs.db`,
- Python (ki ga boste srečali pri Uvodu v programiranje) ustvari množico datotek v imeniku `__pycache__`, 
- LaTeX ustvari PDF datoteke ter pomožne datoteke s končnicami `.aux`, `.log` in podobno. 

S tem, ko take datoteke izključimo, poskrbimo, da repozitorij ostane čist, pregleden in lažji za delo.
Primer ustrezne datoteke `.gitignore` bi bil:

```sh
# VSCode uporabniške nastavitve
.vscode/

# LaTeX
*.aux
*.bbl
*.blg
*.fdb_latexmk
*.toc
*.fls
*.idx
*.ilg
*.ind
*.log
*.nav
*.out
*.pdf
*.snm
*.synctex.gz
*.synctex(busy)

# Arhivi, iz katerih smo datoteke že odpakirali
*.zip

# MacOS
__MACOSX
.DS_Store

# Windows
Thumbs.db

# Python
__pycache__
*.pyc
```

(git:nastavitve)=
## Nastavitve za `git`

Git morate nastaviti na vsakem računalniku, kjer ga uporabljate, tudi na računalniku na fakulteti.

(git:nastavitve-uporabnika)=
### 0. Uporabniške nastavitve

Najprej [odprite ukazno vrstico v VSCode](bliznjice:vscode-ukazna), nato pa v njej poženite spodnje ukaze.
(To naredite tako, da ukaz kopirate, prilepite v ukazno vrstico, ustrezno popravite, ter izvedete tako, da stisnete vnašalko <kbd>↵</kbd>.)

1. Nastavite svoje ime z ukazom:

   ```shell
   git config --global user.name "⟨vaše ime⟩"
   ```

   Na primer, če vam je ime Emmy Noether, napišite:

   ```shell
   git config --global user.name "Emmy Noether"
   ```

2. Nastavite svojo e-pošto (tisto, ki jo uporabljate za GitHub) z ukazom:

   ```shell
   git config --global user.email ⟨vaša pošta⟩
   ```
   
   Na primer, če je vaša e-pošta en3141@student.uni-lj.si, napišite:

   ```shell
   git config --global user.email en3141@student.uni-lj.si
   ```

3. Nastavite privzeti urejevalnik na nekaj prijaznega (če znate uporabljati `vim`, vam tega seveda ni treba) z ukazom:

   ```shell
   git config --global core.editor nano
   ```

4. Z naslednjim ukazom preverite, ali ste nastavitve uspešno shranili:

   ```shell
   git config --list
   ```
   
   V izpisu bi morali videti nastavitve, ki ste jih pravkar naredili.
   Če je vaše podokno z ukazno vrstico majhno, boste morali morda držati vnašalko, da pridete do konca seznama.
   V tem primeru lahko seznam zaprete s tipko <kbd>q</kbd>.

### 1. Zgenerirajte SSH ključ

Da programu Git omogočite dostop do svojega GitHub računa, morate najprej s programom [`ssh-keygen`](https://en.wikipedia.org/wiki/Ssh-keygen) ustvariti SSH ključ.
V ukazno vrstico napišite:

```shell
ssh-keygen
```

Ko vas program vpraša, kam naj se ključ shrani, s pritiskom na vnašalko potrdite predlagano mesto:
datoteko `id_ed25519` (na starejših sistemih `id_rsa`) v imeniku `.ssh` v vašem domačem imeniku
(npr. `/c/Users/⟨fmf-uporabnisko-ime⟩/` oz. 🍎 `/Users/⟨domace-uporabnisko-ime⟩`).
Vanjo program shrani zasebni ključ, poleg nje pa v datoteko s končnico `.pub` še javnega.
Če program sporoči, da datoteka že obstaja (_already exists. Overwrite (y/n)?_), ključ na tem računalniku že imate: odgovorite `n` in nadaljujte z 2. korakom.
Priporočamo, da si nastavite dobro geslo, še posebej, če ste na računalniku na fakulteti.
Geslo vpišete dvakrat; med tipkanjem se znaki ne izpisujejo.
Gesla ne pozabite, saj ga boste potrebovali pri kloniranju in nalaganju repozitorijev.

Če boste Git uporabljali na več računalnikih, potrebujete na vsakem računalniku svoj ključ.

### 2. Kopirajte javni ključ na odložišče

Vaš SSH ključ se je shranil v imenik `.ssh` v vašem domačem imeniku. Do [domačega imenika](faq:domaci-imenik)
lahko iz ukazne vrstice najenostavneje dostopamo z znakom `~` (tilda).

Z ukazom `ls ~/.ssh` preverite, da se v vašem domačem imeniku nahaja imenik `.ssh` v katerem je spravljen ključ.
V izpisu poiščite datoteko s končnico `.pub`.
Če je ne najdete, prosite za pomoč, če pa jo najdete, si zapomnite ime, tu bomo napisali `⟨datoteka-s-kljucem⟩`.
To bo najverjetneje `id_ed25519.pub` ali `id_rsa.pub`.

Ključ kopirajte na odložišče z ukazom, ki ga ustrezno popravite:

```shell
cat ~/.ssh/⟨datoteka-s-kljucem⟩ | clip
```

(Na macOS namesto `clip` napišite `pbcopy`.)

Program [`cat`](https://en.wikipedia.org/wiki/Cat_(Unix)) ste spoznali v poglavju o ukazni vrstici.
Navpična črta `|` ([pipa, angl. _pipe_](https://en.wikipedia.org/wiki/Pipeline_(Unix)))
preusmeri rezultat programa na levi strani (v tem primeru `cat`) na vhod programa na desni strani črte.
V našem primeru sta to `clip` oz. `pbcopy`, ki skopirata vhod na odložišče (angl. _clipboard_).

### 3. Nastavite javni ključ na svojem GitHub računu

Sledite navodilom v [GitHub dokumentaciji](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account#adding-a-new-ssh-key-to-your-account), točkam 2-8 (v točki 6 izberite "authentication").

Ime ključa nastavite tako, da boste vedeli, na katerem računalniku ste ga naredili.

(git:ssh-preverjanje)=
### 4. Preverite povezavo

V ukazno vrstico napišite `ssh -T git@github.com`.
Ob prvi povezavi vas program vpraša, ali zaupate strežniku (_The authenticity of host 'github.com' can't be established._); napišite `yes` in stisnite vnašalko.
Če je vse v redu, se izpiše `Hi ⟨uporabnisko-ime⟩! You've successfully authenticated, but GitHub does not provide shell access.`
Če se izpiše `Permission denied (publickey)`, ključ na GitHubu ni nastavljen pravilno: ponovite 2. in 3. korak.

<!-- ### 5. Gesla za ključ nočete prepogosto vpisovati

- macOS: sledite navodilom v dokumentaciji, razdelek [Adding your SSH key to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#adding-your-ssh-key-to-the-ssh-agent). -->

(git:vscode)=
## Git, GitHub in VSCode

Pripravite VSCode za delo z Gitom. 
Spodaj levo kliknite na ikono _Accounts_ (nad zobnikom za nastavitve) in izberite _Sign in with GitHub..._. 
Če te možnosti ne vidite, lahko prijavo v vaš GitHub račun poskusite sprožiti s kloniranjem: 
<kbd>Ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> > **Git: Clone**.
Prilepite naslov repozitorija v pogovorno okno.
Če še niste prijavljeni, se bo pojavilo pogovorno okno s sporočilom
"The extension 'GitHub' wants to sign in using GitHub."
Izberite gumb _Allow_. Prestaviti bi vas moralo v brskalnik, kjer se prijavite 
(zna se pojaviti še kako pogovorno okno, ki vas bo spraševalo za dovoljenje).

Ukaz <kbd>Ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> > **Git: Clone** > **Clone from GitHub** 
vam ponudi seznam repozitorijev, do katerih imate dostop.
Ta ukaz repozitorij privzeto klonira s protokolom HTTPS,
pri tem predmetu pa bomo uporabljali protokol SSH.

(git:issues)=
## Vprašanja, naloge, težave: _issues_

_Issue_ je zadeva (težava, naloga, vprašanje, itd.), ki se beleži ob repozitoriju.
Na ta način se lahko beleži razprava, ali pa razrešuje težava ali napaka.
Lahko predstavlja napako v kodi, novo funkcionalnost, vprašanje ali predlog za izboljšavo. Uporabniki lahko odprejo _issue_, dodajo opis, komentirajo in sledijo napredku, dokler ta ni rešen ali zaprt. O tem, kako v repozitoriju odprete novo zadevo, si lahko preberete v 
[GitHub dokumentaciji](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue#creating-an-issue-from-a-repository); 
je pa podobno, kot da bi odprli novo temo na forumu o vašem repozitoriju.

Ko je razprava zaključena, lahko avtorji repozitorija _issue_ zaprejo.
Še posebej, če gre za nekaj, kar se je razrešilo v vnosu, je lepo, da 
se to označi v sporočilu vnosa.
To se naredi tako, da poiščete identifikator zadeve
(to je številka za znakom `#`, ki stoji za naslovom, kot na primer `#14` 
[tule](https://github.com/racunalniski-praktikum/racunalniski-praktikum.github.io/issues/14)). Nato ustvarite vnos s sporočilom, ki vsebuje niz `⟨kljucna-beseda⟩ #⟨id⟩` z eno od ključnih besed `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, `resolved` 
([dokumentacija](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword)),
ki ji sledi id. Primeri ustreznih sporočil: `closes #1`, `Opravljeno, resolve #42` in `fix #8, zdaj pa zares`. Primeri neustreznih sporočil: `zapri #13`, `Tako ne gre, fix #⟨507⟩`, ali `resolved 37`.

(git:pages)=
## Spletna stran z GitHub Pages

Spletno stran lahko postavite kar iz repozitorija na GitHubu: tako je postavljen tudi ta učbenik.
Storitev se imenuje _GitHub Pages_.
Vse spodnje korake naredite v brskalniku, na GitHubu.

1. Naredite nov repozitorij (zgoraj desno kliknite _+_ in izberite _New repository_) z imenom `⟨uporabnisko-ime⟩.github.io`,
   kjer je `⟨uporabnisko-ime⟩` vaše uporabniško ime na GitHubu, zapisano s samimi malimi črkami.
   Repozitorij naj bo _Public_, stikalo _Add README_ pa pustite izklopljeno.
   Če repozitorij poimenujete drugače, bo stran stala na naslovu `https://⟨uporabnisko-ime⟩.github.io/⟨ime-repozitorija⟩`.
2. Na strani novega repozitorija poiščite stavek _Get started by creating a new file or uploading an existing file_
   in kliknite povezavo _creating a new file_.
3. V polje za ime datoteke napišite `index.html`.
   Ime je pomembno: to datoteko GitHub pokaže na naslovu strani.
   V urejevalnik pod imenom prilepite spodnjo predlogo in jo po želji spremenite.
   ```html
   <!DOCTYPE html>
   <html lang="sl">
     <head>
       <meta charset="UTF-8">
       <title>Moja spletna stran</title>
     </head>
     <body>
       <h1>Moja spletna stran</h1>
       <p>Tu lahko kaj napišete.</p>
     </body>
   </html>
   ```
4. Kliknite _Commit changes..._ in v oknu, ki se odpre, še enkrat _Commit changes_.
   Tako datoteko zabeležite neposredno na GitHubu.
5. Odprite zavihek _Settings_ in v stranskem meniju izberite _Pages_.
6. Če v razdelku _Build and deployment_ pod _Branch_ piše _None_, izberite vejo `main` in kliknite _Save_.
   Če je tam že izbrana veja `main`, je stran že vklopljena.
7. Počakajte nekaj minut (lahko tudi do deset) in v brskalniku odprite naslov `https://⟨uporabnisko-ime⟩.github.io`.

Ko v repozitoriju pozneje zabeležite spremembo, se v nekaj minutah posodobi tudi spletna stran.
Če želite stran urejati v VSCode, repozitorij [klonirajte](git:init).

(git:konflikti)=
## Združevanje sprememb in konflikti

Ta razdelek je vključen za primer, če kaj ne bo šlo po načrtu.
Če na repozitoriju dela več ljudi ali delate na več računalnikih, se lahko zgodi, 
da se sprememb ne da enostavno uskladiti. 

Če je na strežniku vnos, ki ga v našem repozitoriju še ni, se lokalnih vnosov ne bo dalo poslati na strežnik. 
Najprej je treba povleči vnose s strežnika na računalnik ter jih združiti (angl. _merge_) z lokalnimi.
Šele nato lahko vse skupaj pošljete na strežnik. 
To najenostavneje naredimo z gumbom za sinhronizacijo, pri čemer Git pazi, da se nobena izmed sprememb ne izgubi. 
Na primer, če je v spremembi na eni strani popravljena vrstica na enem koncu datoteke, 
v spremembi na drugi strani pa vrstica na drugem koncu datoteke, bosta v združeni različici spremenjeni obe vrstici.

Prelepo bi bilo, če bi bilo vedno tako :smile:. 
Če je na obeh straneh spremenjena ista vrstica, nastane konflikt pri združevanju (angl. _merge conflict_), 
ki ga je treba natančno pogledati in razrešiti ročno. 
Git take konflikte označi v datoteki sami in sicer tako, da na mesto konflikta vstavi posebna ločila ter vsebini obeh različic. 

Začnemo s spodnjim besedilom.

```
In der stadt gab es auch ein paar barbaren
Die hatten von Barbaras rabarberbar erfahren
Und da sie fortan jeden tag bei Barbara waren
Nannte man sie bald die "rabarberbar-barbaren"
```

Na eni strani je nekdo opazil, da samostalniki niso napisani z veliko začetnico.

```
In der Stadt gab es auch ein paar Barbaren
Die hatten von Barbaras Rabarberbar erfahren
Und da sie fortan jeden Tag bei Barbara waren
Nannte man sie bald die "Rabarberbar-Barbaren"
```

Na drugi strani pa je nekdo drug opazil, da manjka črka h v _Rhabarberbar_.

```
In der stadt gab es auch ein paar barbaren
Die hatten von Barbaras rhabarberbar erfahren
Und da sie fortan jeden tag bei Barbara waren
Nannte man sie bald die "rhabarberbar-barbaren"
```

Ob združevanju bi prišlo do konflikta, ki bi ga Git v datoteki označil kot:

```
<<<<<<< HEAD
In der Stadt gab es auch ein paar Barbaren
Die hatten von Barbaras Rabarberbar erfahren
Und da sie fortan jeden Tag bei Barbara waren
Nannte man sie bald die "Rabarberbar-Barbaren"
=======
In der stadt gab es auch ein paar barbaren
Die hatten von Barbaras rhabarberbar erfahren
Und da sie fortan jeden tag bei Barbara waren
Nannte man sie bald die "rhabarberbar-barbaren"
>>>>>>> 4b24623835d5ebbfb9288cae00d84f5261889111
```

Urejevalnik VSCode konflikte jasno označi, ponudi možnosti (izberi prvega, izberi drugega, izberi oba, primerjaj, ...). 
Po temeljitem premisleku vidimo, da bo najlažje začeti s prvo spremembo (pobrišemo oznake in drugo spremembo), 
nato pa dodati manjkajoči črki h v obeh ponovitvah besede _Rhabarberbar_.

```
In der Stadt gab es auch ein paar Barbaren
Die hatten von Barbaras Rhabarberbar erfahren
Und da sie fortan jeden Tag bei Barbara waren
Nannte man sie bald die "Rhabarberbar-Barbaren"
```

Nato shranimo datoteko, zabeležimo spremembo, ter združene spremembe pošljemo na strežnik.
