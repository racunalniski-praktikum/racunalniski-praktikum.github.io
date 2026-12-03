# Mathematica 3

`````{admonition} Programska oprema
:class: important
- [Mathematica](namestitev:mathematica)
`````

## Anonimne funkcije

Funkcije, ki ste jih v prejšnjem poglavju podajali funkcijama `Map` in `Select`, so imele ime.
Funkcijo, ki jo potrebujete le enkrat, lahko zapišete tudi brez imena, kot _anonimno funkcijo_ (angl. _pure function_).
Anonimno funkcijo zapišete s puščico `|->`, ki ustreza puščici $\mapsto$, ki ste je že navajeni iz matematičnih predmetov.
Funkcija $x \mapsto x^2$ je na primer v Mathematici `x |-> x^2`, s spremenljivko na levi strani puščice in predpisom na desni.
Ko napišete znake `|`, `-` in `>`, jih Mathematica združi v `↦`.
Pazite, da te puščice ne zamešate s puščico `->` iz prepisovalnih pravil.
V dokumentaciji boste pogosteje srečali krajši zapis, v katerem spremenljivko označuje znak `#`, konec funkcije pa znak `&`. Če ima funkcija več spremenljivk, jih naštejete v seznamu, v krajšem zapisu pa jih označujejo `#1`, `#2` in tako naprej.

```mathematica
In:= prastevila = Select[Range[50], PrimeQ]
Out= {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47}

In:= Select[prastevila, x |-> Mod[x, 4] == 1]
Out= {5, 13, 17, 29, 37, 41}

In:= Map[x |-> x^2, {1, 2, 3}]
Out= {1, 4, 9}

In:= Map[#^2 &, {1, 2, 3}]
Out= {1, 4, 9}

In:= Select[prastevila, Mod[#, 4] == 1 &]
Out= {5, 13, 17, 29, 37, 41}
```

Anonimno funkcijo lahko pokličete tudi neposredno tako,
da jo postavite med okrogle oklepaje, argumente pa podate v oglatih oklepajih.

```mathematica
In:= ({a, b} |-> a + 2 b)[3, 4]
Out= 11

In:= (#1 + 2 #2 &)[3, 4]
Out= 11
```

## Ponavljanje korakov

Veliko zaporedij nastane tako, da isti korak ponavljate na dosedanjem rezultatu, na primer $x \mapsto 2x$ ali $x \mapsto \cos x$. Za take primere ima Mathematica funkcije, kot so `Nest`, `NestList` in `FixedPoint`, ki kot argument sprejmejo funkcijo, ki naredi en korak.

### `Nest` in `NestList`

Funkcija `Nest` dano funkcijo (prvi argument) uporabi na začetni vrednosti (drugi argument), nato na rezultatu, nato na novem rezultatu in tako naprej, dokler ne naredi podanega števila korakov (tretji argument).
`NestList` vrne seznam vseh vmesnih rezultatov, vključno z začetno vrednostjo.

```mathematica
In:= Nest[x |-> 2 x, 1, 10]
Out= 1024

In:= NestList[x |-> 2 x, 1, 10]
Out= {1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024}
```

Tudi funkcija `FindRoot`, ki ste jo spoznali v prejšnjem poglavju, rešitev išče s ponavljanjem koraka, z različico Newtonove metode.
Tangenta na graf funkcije $f$ v točki z absciso $x$ seka abscisno os pri $x - f(x)/f'(x)$, ki je običajno bližje ničli funkcije $f$ kot $x$.
Ta korak ponavlja funkcija `NestList`:

```mathematica
In:= f[x_] := x^2 - 2

In:= NestList[x |-> x - f[x]/f'[x], 1., 5]
Out= {1., 1.5, 1.41667, 1.41422, 1.41421, 1.41421}

In:= NestList[x |-> x - f[x]/f'[x], 1, 3]
Out= {1, 3/2, 17/12, 577/408}
```

Funkciji `Nest` in `NestList` lahko uporabljate tudi, kadar je člen odvisen od več prejšnjih členov.
Členi Fibonaccijevega zaporedja so na primer odvisni od dveh prejšnjih.
V takem primeru funkciji `NestList` kot začetno vrednost podate par zaporednih členov, korak pa iz para `p` izračuna naslednji par.
Z `Map[First, pari]` lahko potem iz parov izberete samo člene zaporedja.

```mathematica
In:= pari = NestList[p |-> {p[[2]], p[[1]] + p[[2]]}, {1, 1}, 9]
Out= {{1, 1}, {1, 2}, {2, 3}, {3, 5}, {5, 8}, {8, 13}, {13, 21},
  {21, 34}, {34, 55}, {55, 89}}

In:= Map[First, pari]
Out= {1, 1, 2, 3, 5, 8, 13, 21, 34, 55}
```

Enako zaporedje izračuna definicija `fib` iz prejšnjega poglavja, vendar veliko počasneje.
Prepisovalno pravilo `fib[n_] := fib[n - 1] + fib[n - 2]` prepiše člen v vsoto obeh prejšnjih, vsakega od njiju spet v vsoto njegovih dveh prejšnjih, zato Mathematica iste člene računa znova in znova.
Pri računanju `fib[30]` se `fib` pokliče več kot milijonkrat, `NestList` pa za isti člen naredi 29 korakov.

### `FixedPoint`

V prejšnjem poglavju ste rešitev enačbe $\cos x = x$ poiskali s funkcijo `FindRoot`.
Isto število dobite, če ponavljate korak $x \mapsto \cos x$:

```mathematica
In:= NestList[Cos, 1., 10]
Out= {1., 0.540302, 0.857553, 0.65429, 0.79348, 0.701369,
  0.76396, 0.722102, 0.750418, 0.731404, 0.744237}
```

Členi tega zaporedja se približujejo številu, ki ga kosinus ne spremeni, oz. _negibni točki_ (angl. _fixed point_) kosinusa.
Tako točko lahko izračunate s funkcijo `FixedPoint`, ki sprejme funkcijo in začetno vrednost.
Pomembno je, da začetno vrednost zapišete z decimalno piko, da bo Mathematica računala numerično.
Z natančno začetno vrednostjo `1` kosinusa ne izračuna, ampak sestavlja vse daljše izraze. Ker se ti izrazi nikoli ne ponovijo, se `FixedPoint` z natančno začetno vrednostjo nikoli ne ustavi.

```mathematica
In:= FixedPoint[Cos, 1.]
Out= 0.739085

In:= Nest[Cos, 1, 3]
Out= Cos[Cos[Cos[1]]]
```

## Zlaganje seznamov

Funkcija `Fold` sprejme funkcijo dveh argumentov, začetno vrednost in seznam.
Funkcijo najprej uporabi na začetni vrednosti in prvem elementu seznama, nato na rezultatu in drugem elementu in tako naprej do konca seznama.
Za razliko od `Nest` funkcija torej poleg dosedanjega rezultata dobi še naslednji element seznama.
`FoldList` vrne seznam vseh vmesnih rezultatov, vključno z začetno vrednostjo.
Spodnja klica iz seznama števk sestavita število tako, da anonimna funkcija dosedanjo vrednost `v` pomnoži z 10 in ji prišteje naslednjo števko `c`.
`Fold` vrne končno število, `FoldList` pa seznam vmesnih rezultatov.

```mathematica
In:= Fold[{v, c} |-> 10 v + c, 0, {1, 2, 3}]
Out= 123

In:= FoldList[{v, c} |-> 10 v + c, 0, {1, 2, 3}]
Out= {0, 1, 12, 123}
```

Delne vsote seznama dobite, če dosedanji vsoti prištejete naslednji element. Anonimna funkcija `{s, a} |-> s + a` je seštevanje, ki ga običajno zapišete z znakom `+`, v Mathematici pa ima ime `Plus`. `FoldList` pred delnimi vsotami vrne še začetno vrednost (v spodnjem primeru je to `0`).

```mathematica
In:= FoldList[{s, a} |-> s + a, 0, {1, 2, 3, 4}]
Out= {0, 1, 3, 6, 10}

In:= FoldList[Plus, 0, {1, 2, 3, 4}]
Out= {0, 1, 3, 6, 10}
```

Ker delne vsote pogosto potrebujete, jih brez začetne vrednosti vrne tudi vgrajena funkcija `Accumulate`:

```mathematica
In:= Accumulate[{1, 2, 3, 4}]
Out= {1, 3, 6, 10}

In:= Accumulate[Table[1/k^2, {k, 1, 5}]]
Out= {1, 5/4, 49/36, 205/144, 5269/3600}
```

## Risanje zaporedij

Funkcija `ListPlot` nariše seznam števil kot točke, tako da prvi element nariše nad 1, drugega nad 2 in tako naprej.
Spodnji klic nariše prvih petdeset delnih vsot vrste $\sum_{k=1}^\infty 1/k^2$ iz prejšnjega razdelka.
Z nastavitvijo `Epilog` kot v prejšnjem poglavju doda rdečo daljico na višini $\pi^2/6$, ki je vsota vrste.
Nastavitev `PlotRange` je tu potrebna, ker Mathematica prikazani del navpične osi izbere samo glede na točke.
Brez nje bi bila daljica nad robom slike, točke daleč od ostalih pa bi Mathematica izpustila.

```mathematica
In:= delne = Accumulate[Table[1/k^2, {k, 1, 50}]];

In:= ListPlot[
  delne,
  Epilog -> {Red, Line[{{0, Pi^2/6}, {50, Pi^2/6}}]},
  PlotRange -> {0.9, 1.7}
]
```

:::{figure-md} slika:delne-vsote
:width: 50%
:align: center
![Prvih petdeset delnih vsot vrste 1/k² kot točke, ki se od spodaj približujejo rdeči daljici na višini π²/6](12-mathematica-3/delne-vsote.png)

&nbsp; Delne vsote se približujejo vsoti vrste, vendar je ne dosežejo
:::

Funkcija `ListLinePlot` točke poveže v lomljenko.
Lomljenka zaporedja iz razdelka o `FixedPoint` pokaže, kako se členi negibni točki kosinusa približujejo izmenično od zgoraj in od spodaj.
Nastavitev `PlotRange -> All` prikaže vse točke, tudi prve tri, ki so daleč od ostalih:

```mathematica
In:= ListLinePlot[NestList[Cos, 1., 20], PlotRange -> All]
```

:::{figure-md} slika:ponavljanje-kosinusa
:width: 50%
:align: center
![Lomljenka skozi prvih enaindvajset členov zaporedja, ki se izmenično nad in pod vrednostjo 0.739 približujejo negibni točki kosinusa](12-mathematica-3/ponavljanje-kosinusa.png)

&nbsp; Členi zaporedja se negibni točki približujejo izmenično od zgoraj in od spodaj
:::

## Animiranje

S funkcijo `Manipulate` lahko grafe in slike animirate.
Poleg grafa ali slike nariše še drsnik, s katerim izberete vrednost parametra.
Prvi argument je graf ali slika, drugi pa seznam, ki pove, kateri parameter spreminjate in v katerih mejah.
Zapišete ga enako kot pri funkciji `Table`.
V spodnjem primeru je to `{n, 1, 4, 1}`, torej `n` teče od `1` do `4` s korakom `1`.
Če želite spreminjati več parametrov, za vsakega dodate svoj seznam.

`Plot` vsakič sproti izbere, kateri del navpične osi bo prikazan.
Pri `x^n` je za liha `n` prikazan interval od `-1` do `1`, za soda pa od `0` do `1`, zato graf ob premiku drsnika poskoči.
Interval določite z nastavitvijo `PlotRange`.

```mathematica
In:= Manipulate[Plot[x^n, {x, -1, 1}], {n, 1, 4, 1}]

In:= Manipulate[Plot[x^n, {x, -1, 1}, PlotRange -> {-1, 1}], {n, 1, 4, 1}]
```

:::{figure-md} slika:drsnik-potence
:width: 50%
:align: center
![Okno Manipulate z drsnikom za n nad grafom funkcije x³ na intervalu od −1 do 1](12-mathematica-3/drsnik-potence.png)

&nbsp; Drsnik nad grafom, z nastavljenim prikazanim intervalom
:::

Če korak izpustite, se drsnik premika zvezno:

```mathematica
In:= Manipulate[Plot[Sin[a x], {x, 0, 2 Pi}], {a, 1, 5}]
```

Gumb s plusom ob drsniku odpre dodatne gumbe, med njimi tistega, ki zažene animacijo.

### Primer: tangenta

Spodnji primer nariše animiran graf funkcije in tangento nanj, tako da lahko točko, v kateri se tangenta dotika grafa, izberete z drsnikom.

Klic funkcije `Manipulate` s sliko iz več delov hitro postane dolg in nepregleden, zato je sliko z drsnikom bolje sestaviti v treh korakih.
Najprej narišete sliko za eno samo vrednost parametra, na primer graf funkcije in tangento nanj v točki z absciso `1`.

```mathematica
In:= g[x_] := x^3 - 2 x + 1

In:= Plot[{g[x], g[1] + g'[1] (x - 1)}, {x, -2, 2}]
```

Nato sliko dopolnite z nastavitvami, kot je `PlotRange`, in z geometrijskimi objekti v nastavitvi `Epilog`.
V spodnjem primeru `Epilog` doda rdečo točko, v kateri se tangenta dotika grafa:

```mathematica
In:= Plot[
  {g[x], g[1] + g'[1] (x - 1)},
  {x, -2, 2},
  PlotRange -> {-4, 6},
  Epilog -> {Red, PointSize[Large], Point[{1, g[1]}]}
]
```

Na koncu število `1` povsod zamenjate s simbolom `a` in sliko animirate z `Manipulate` z drsnikom za `a`:

```mathematica
In:= Manipulate[
  Plot[
    {g[x], g[a] + g'[a] (x - a)},
    {x, -2, 2},
    PlotRange -> {-4, 6},
    Epilog -> {Red, PointSize[Large], Point[{a, g[a]}]}
  ],
  {a, -2, 2}
]
```

Tako se do zadnjega koraka ukvarjate z eno samo sliko, napake pa najdete, še preden dodate drsnik.

:::{figure-md} slika:tangenta
:width: 50%
:align: center
![Okno Manipulate z drsnikom za a nad grafom funkcije x³ − 2x + 1, tangento nanj in rdečo točko dotika pri a = 1](12-mathematica-3/drsnik-tangenta.png)

&nbsp; Tangenta, ki se premika z drsnikom
:::

### Primer: zaporedje z drsnikom

Drsnik lahko spreminja tudi začetno vrednost zaporedja.
Spodnji primer nariše zaporedje Newtonove metode z začetno vrednostjo `x0` za funkcijo $f(x) = x^2 - 2$, ki je že definirana kot `f`:

```mathematica
In:= Manipulate[
  ListLinePlot[
    NestList[x |-> x - f[x]/f'[x], x0, 8],
    PlotRange -> {-3, 3}
  ],
  {x0, -3, 3} (* Pri x0 = 0 je odvod enak 0, zato
    Mathematica javi napako, ker deli z 0. To je v redu. *)
]
```

:::{figure-md} slika:drsnik-newton
:width: 50%
:align: center
![Okno Manipulate z drsnikom za x0 in lomljenko devetih členov Newtonove metode, ki pri x0 = −0.5 skoči na −2.25 in se nato približa −1.414](12-mathematica-3/drsnik-newton.png)

&nbsp; Z negativno začetno vrednostjo se zaporedje približa ničli $-\sqrt 2$
:::

## Naloge

Rešite naloge v [zvezku](12-mathematica-3/mathematica3.nb).
