(plonkec:regex)=
# Plonkec za regularne izraze

Regularne izraze smo spoznali v razdelku *Regularni izrazi* [2. poglavja](02-ukazna-vrstica.md).
Tu so zbrani vzorci, ki jih boste najpogosteje potrebovali.

| Vzorec           | Pomen                                         | Primer                                                    |
| ---------------- | --------------------------------------------- | --------------------------------------------------------- |
| `.`              | en poljuben znak                              | `k.ža` se ujema s `kuža` in `koža`                        |
| `[…]`            | en znak izmed naštetih                        | `[0-9]` je števka, `[a-z]` mala črka, `[čšž]` šumnik      |
| `[^…]`           | en znak, ki ni med naštetimi                  | `[^0-9]` je vsak znak razen števke                        |
| `\d`             | števka, enako kot `[0-9]`                     | `\d\d` se ujema z `42`                                    |
| `\w`             | črka, števka ali `_`                          | `\w+` se ujema z `x_1`                                    |
| `\s`             | presledek, tabulator ali prelom vrstice       | `a\s+b` se ujema z `a b`                                  |
| `+`              | ena ali več ponovitev                         | `[0-9]+` se ujema s `7` in `21`                           |
| `*`              | nič ali več ponovitev                         | `[0-9]+,[0-9]*` se ujema s `3,` in `3,14`                 |
| `?`              | nič ali ena ponovitev (neobvezen del)         | `kuž[ae]k?` se ujema s `kuža` in `kužek`                  |
| `{n}`, `{n,m}`   | natanko n ponovitev, od n do m ponovitev      | `[0-9]{4}` je letnica                                     |
| `^`, `$`         | začetek in konec vrstice                      | `^#` se ujema z `#` na začetku vrstice                    |
| `\b`             | meja besede                                   | `\bpes\b` najde `pes`, ne pa `pesa`                       |
| `\|`             | izbira                                        | `pes\|kuža` se ujema z eno ali drugo besedo               |
| `(…)`            | skupina                                       | `(ha)+` se ujema s `ha`, `haha`, `hahaha` …               |
| `\.`, `\(`, `\\` | znak, ki ima sicer poseben pomen              | `3\.14` se ujema samo s `3.14`                            |

Ponovitev velja za en znak ali za skupino v okroglih oklepajih, izbira pa sega do roba izraza ali skupine.

## V urejevalniku VSCode

- Regularne izraze vklopite z ikono `.*` v iskalnem polju (<kbd>Ctrl</kbd>+<kbd>F</kbd>, 🍎 <kbd>Cmd</kbd>+<kbd>F</kbd>) ali v polju za zamenjavo (<kbd>Ctrl</kbd>+<kbd>H</kbd>, 🍎 <kbd>Cmd</kbd>+<kbd>Option</kbd>+<kbd>F</kbd>).
- Pri zamenjavi `$1` pomeni prvo skupino, `$2` drugo in tako naprej: iskanje `(\d+),(\d+)` z zamenjavo `$1.$2` decimalno vejico zamenja s piko.
- `\w` in `\b` šumnikov ne štejeta za črke: `\w+` besedo `muča` razdeli na `mu` in `a`, `\bmož\b` pa najde tudi začetek besede `možje`.

## V ukazni vrstici

- `grep -E "⟨vzorec⟩" ⟨datoteka⟩` izpiše vrstice, v katerih se vzorec ujema. Brez možnosti `-E` `grep` ne pozna izbire `|` in skupin.
- Možnost `-c` izpiše samo število takih vrstic, `-i` pa ne loči velikih in malih črk.
- Vzorca `\d` `grep` ne pozna, zato števke opišite z `[0-9]` (na macOS `\d` sicer deluje).
