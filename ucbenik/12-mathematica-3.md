# Mathematica 3

`````{admonition} Programska oprema
:class: important
- [Mathematica](namestitev:mathematica)
`````

V tem poglavju boste isti korak izračuna ponovili večkrat, dobljena zaporedja narisali, slikam pa dodali drsnik, s katerim spreminjate parameter.

## Anonimne funkcije

Funkcije, ki ste jih v prejšnjem poglavju podajali funkcijama `Map` in `Select`, so imele ime: bile so vgrajene, kot `PrimeQ`, ali vaše, kot `ostanek1`.
Funkcijo, ki jo potrebujete le enkrat, lahko zapišete tudi brez imena, kot _anonimno funkcijo_ (angl. _pure function_):

```mathematica
In:= Map[x |-> x^2, {1, 2, 3}]
Out= {1, 4, 9}
```

Zapis `x |-> x^2` preberete kot $x \mapsto x^2$: levo od puščice je argument, desno pa vrednost funkcije.
Puščico napišete z znaki `|`, `-` in `>`, Mathematica pa jih združi v `↦`.

V dokumentaciji boste pogosteje srečali krajši zapis, v katerem argument označuje znak `#`, konec funkcije pa znak `&`:

```mathematica
In:= Map[#^2 &, {1, 2, 3}]
Out= {1, 4, 9}

In:= Select[Range[20], Mod[#, 3] == 1 &]
Out= {1, 4, 7, 10, 13, 16, 19}
```

Funkcija z več argumenti jih ima naštete v seznamu, v krajšem zapisu pa so to `#1`, `#2` in tako naprej:

```mathematica
In:= ({a, b} |-> a + 2 b)[3, 4]
Out= 11

In:= (#1 + 2 #2 &)[3, 4]
Out= 11
```

Okrogli oklepaji povedo, kje se anonimna funkcija konča, preden ji podate argumente.

## Ponavljanje koraka

Funkcija `Nest` uporabi funkcijo na začetni vrednosti, nato na rezultatu, nato na novem rezultatu in tako naprej.
Tretji argument pove, kolikokrat.
`NestList` vrne seznam vseh vmesnih rezultatov, od začetne vrednosti naprej:

```mathematica
In:= Nest[x |-> 2 x, 1, 10]
Out= 1024

In:= NestList[x |-> 2 x, 1, 10]
Out= {1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024}
```

Seznam ima enajst elementov: začetno vrednost in deset rezultatov.

### Zaporedje, ki se ustali

V prejšnjem poglavju ste rešitev enačbe $\cos x = x$ poiskali s funkcijo `FindRoot`.
Isto število dobite, če kosinus ponavljate:

```mathematica
In:= NestList[Cos, 1., 10]
Out= {1., 0.540302, 0.857553, 0.65429, 0.79348, 0.701369, 0.76396, 0.722102, 0.750418, 0.731404, 0.744237}
```

Členi zaporedja nihajo okrog rešitve in se ji približujejo, saj je rešitev ravno število, ki ga kosinus ne spremeni.
Funkcija `FixedPoint` korak ponavlja, dokler se rezultat ne neha spreminjati:

```mathematica
In:= FixedPoint[Cos, 1.]
Out= 0.739085
```

Začetna vrednost `1.` ima decimalno piko.
Z natančno vrednostjo `1` Mathematica računa natančno, kot v prvem poglavju o Mathematici, in kosinusa ne izračuna:

```mathematica
In:= Nest[Cos, 1, 3]
Out= Cos[Cos[Cos[1]]]
```

`FixedPoint` z natančno začetno vrednostjo bi zato sestavljal vse daljše izraze in se ne bi ustavil.

### Newtonova metoda

Tudi `FindRoot` rešitev išče s ponavljanjem koraka, z različico Newtonove metode.
Tangenta na graf funkcije $f$ v točki $x$ seka abscisno os v točki $x - f(x)/f'(x)$, ki je običajno bližje ničli kot $x$.
Ta korak ponovite z `NestList`:

```mathematica
In:= f[x_] := x^2 - 2

In:= NestList[x |-> x - f[x]/f'[x], 1., 5]
Out= {1., 1.5, 1.41667, 1.41422, 1.41421, 1.41421}
```

Zaporedje se približuje številu $\sqrt 2$, ničli funkcije `f`.
Z natančno začetno vrednostjo so členi ulomki, ki se približujejo $\sqrt 2$:

```mathematica
In:= NestList[x |-> x - f[x]/f'[x], 1, 3]
Out= {1, 3/2, 17/12, 577/408}
```

### Korak, ki si zapomni več števil

Člen Fibonaccijevega zaporedja je odvisen od dveh prejšnjih, ne le od enega.
Korak zato prestavi par zaporednih členov v naslednji par:

```mathematica
In:= NestList[p |-> {p[[2]], p[[1]] + p[[2]]}, {1, 1}, 8]
Out= {{1, 1}, {1, 2}, {2, 3}, {3, 5}, {5, 8}, {8, 13}, {13, 21}, {21, 34}, {34, 55}}

In:= Map[First, NestList[p |-> {p[[2]], p[[1]] + p[[2]]}, {1, 1}, 9]]
Out= {1, 1, 2, 3, 5, 8, 13, 21, 34, 55}
```

Funkcija `First` vrne prvi element seznama, enako kot `[[1]]`.

Enako zaporedje izračuna definicija `fib` iz prejšnjega poglavja, vendar veliko počasneje.
Pravilo `fib[n_] := fib[n - 1] + fib[n - 2]` izračuna oba prejšnja člena posebej, vsakega spet iz njegovih dveh prejšnjih, zato iste člene računa znova in znova.
Za `fib[30]` se `fib` pokliče več kot milijonkrat, `NestList` pa za isti člen naredi 29 korakov.

## Kopičenje

Funkcija `Fold` sprejme funkcijo dveh argumentov, začetno vrednost in seznam.
Funkcijo najprej uporabi na začetni vrednosti in prvem elementu seznama, nato na rezultatu in drugem elementu in tako naprej do konca seznama.
`FoldList` vrne vse vmesne rezultate:

```mathematica
In:= FoldList[Plus, 0, {1, 2, 3, 4}]
Out= {0, 1, 3, 6, 10}

In:= Fold[Plus, 0, {1, 2, 3, 4}]
Out= 10
```

`Plus` je ime funkcije, ki jo običajno zapišete z znakom `+`.
Razlika med `Nest` in `Fold` je v podatkih: `Nest` vedno znova uporabi isti korak, `Fold` pa na vsakem koraku vzame naslednji element seznama.

Funkcija dveh argumentov je lahko tudi anonimna.
Naslednja funkcija iz seznama števk sestavi število: dosedanjo vrednost na vsakem koraku pomnoži z 10 in ji prišteje naslednjo števko.

```mathematica
In:= FoldList[{v, c} |-> 10 v + c, 0, {1, 2, 3}]
Out= {0, 1, 12, 123}
```

### Delne vsote

`FoldList` s funkcijo `Plus` vrne delne vsote seznama.
Ker jih potrebujete pogosto, jih vrne tudi vgrajena funkcija `Accumulate`:

```mathematica
In:= Accumulate[{1, 2, 3, 4}]
Out= {1, 3, 6, 10}

In:= Accumulate[Table[1/k^2, {k, 1, 5}]]
Out= {1, 5/4, 49/36, 205/144, 5269/3600}
```

V prvem poglavju o Mathematici ste izračunali vsoto vrste `Sum[1/k^2, {k, 1, Infinity}]`, ki je `Pi^2/6`, približno `1.64493`.
Delne vsote se ji približujejo počasi: vsota prvih sto členov je šele `1.63498`.

## Risanje zaporedij

Funkcija `ListPlot` nariše seznam števil kot točke: prvi element nad 1, drugi nad 2 in tako naprej.
Narišete lahko tudi seznam točk, ki ga zapišete enako kot v funkciji `Point`.
`ListLinePlot` točke poveže v lomljenko.

```mathematica
In:= delne = Accumulate[Table[1/k^2, {k, 1, 50}]];

In:= ListPlot[delne, Epilog -> {Red, Line[{{0, Pi^2/6}, {50, Pi^2/6}}]}]
```

Rdeča daljica, ki ste jo dodali z nastavitvijo `Epilog` kot v prejšnjem poglavju, kaže vsoto vrste.
Točke se ji približujejo, vendar je ne dosežejo.

% Slika: delne vsote 1/k^2 z rdečo daljico pri Pi^2/6, `slika:delne-vsote`.

Lomljenka iz členov zaporedja pokaže, kako se zaporedje ustali:

```mathematica
In:= ListLinePlot[NestList[Cos, 1., 20]]
```

% Slika: nihanje NestList[Cos, 1., 20] okrog 0.739, `slika:ponavljanje-kosinusa`.

## Drsniki

V prejšnjem poglavju je `Table[Plot[x^n, {x, -1, 1}], {n, 1, 4}]` narisala štiri grafe drugega ob drugem.
Funkcija `Manipulate` nariše en sam graf in pod njim drsnik, s katerim izberete vrednost `n`:

```mathematica
In:= Manipulate[Plot[x^n, {x, -1, 1}], {n, 1, 4, 1}]
```

Seznam `{n, 1, 4, 1}` zapišete enako kot v funkciji `Table`: `n` teče od `1` do `4` s korakom `1`.
Brez koraka se `n` spreminja zvezno:

```mathematica
In:= Manipulate[Plot[Sin[a x], {x, 0, 2 Pi}], {a, 1, 5}]
```

Gumb s plusom ob drsniku odpre dodatne gumbe, med njimi gumb za animacijo, ki drsnik premika sam.

**Stalna slika.**
`Plot` vsakič sam izbere, kateri del navpične osi bo prikazan.
Pri `x^n` je za liha `n` prikazan interval od `-1` do `1`, za soda pa od `0` do `1`, zato graf ob premiku drsnika poskoči.
Interval določite z nastavitvijo `PlotRange`, kot v prvem poglavju o Mathematici:

```mathematica
In:= Manipulate[Plot[x^n, {x, -1, 1}, PlotRange -> {-1, 1}], {n, 1, 4, 1}]
```

### Tangenta

Drsnik je lahko v sliki, sestavljeni iz več delov.
Spodnja slika kaže graf funkcije, tangento nanj in rdečo točko, v kateri se tangenta dotika grafa:

```mathematica
In:= g[x_] := x^3 - 2 x + 1

In:= Manipulate[
  Plot[
    {g[x], g[a] + g'[a] (x - a)}, {x, -2, 2},
    PlotRange -> {-4, 6},
    Epilog -> {Red, PointSize[Large], Point[{a, g[a]}]}
  ],
  {a, -2, 2}
]
```

Drugi izraz v seznamu je tangenta v točki z absciso `a`, ki jo izberete z drsnikom.

% Slika: posnetek Manipulate s tangento, `slika:tangenta`.

### Zaporedje z drsnikom

Drsnik lahko spreminja tudi začetno vrednost zaporedja.
Spodnja slika kaže Newtonovo metodo za funkcijo `f` od zgoraj z začetno vrednostjo `x0`:

```mathematica
In:= Manipulate[
  ListLinePlot[NestList[x |-> x - f[x]/f'[x], x0, 8], PlotRange -> {-3, 3}],
  {x0, -3, 3}
]
```

Z negativno začetno vrednostjo se zaporedje približa ničli $-\sqrt 2$, s pozitivno pa ničli $\sqrt 2$, zato je pri `FindRoot` pomembno, kateri začetni približek izberete.
Blizu `0` je tangenta skoraj vodoravna in prvi korak skoči daleč: iz `0.01` v `100.005`.
Pri `x0 = 0` je tangenta vodoravna in Mathematica javi deljenje z nič.

## Slika z drsnikom v treh korakih

Klic funkcije `Manipulate` hitro postane dolg in nepregleden.
Sliko z drsnikom zato sestavite postopoma:

1. Narišite sliko za eno samo vrednost parametra, na primer tangento v točki `1`.
   Dolge predpise definirajte posebej, kot `g` zgoraj.
2. Sliko dopolnite z nastavitvami in dodatnimi objekti, kot sta `Epilog` in `PlotRange`.
3. Vrednost parametra povsod zamenjajte z njegovim imenom in sliko ovijte v `Manipulate`.

Tako se do zadnjega koraka ukvarjate z eno samo sliko, napake pa najdete, še preden dodate drsnik.

## Naloge

% Zvezek z nalogami še ni pripravljen. Predlogi:
%
% - Anonimne funkcije: `Select` in `Map` z anonimno funkcijo, na primer števila do 100, ki dajo pri deljenju s 7 ostanek 3.
% - `NestList` in `FixedPoint`: babilonsko zaporedje x ↦ (x + 2/x)/2; primerjava z Newtonovo metodo za x^2 − 2.
% - `Fold`: iz seznama dvojiških števk sestavite število; delne vsote vrste 1 − 1/2 + 1/3 − …, narisane z rdečo daljico pri Log[2] (vsota prvih sto členov je 0.688172).
% - Logistično zaporedje x ↦ r x (1 − x) z drsnikom za r med 2.5 in 4: zaporedje se ustali, niha ali se obnaša kaotično.
% - Tangenta in normala z drsnikom (lanska naloga).
% - Ploščina pod grafom z drsnikom za zgornjo mejo: `Filling` in `Show` iz prejšnjega poglavja.
% - Newtonova metoda z drsnikom za polinom s tremi ničlami; katera začetna vrednost vodi h kateri ničli, primerjava s `FindRoot`.
% - Dodatno: diagram pajčevine za ponavljanje kosinusa, lomljenka skozi točke {x0, x0}, {x0, x1}, {x1, x1}, …
%
% Rešite naloge v [zvezku](12-mathematica-3/mathematica3.nb).
