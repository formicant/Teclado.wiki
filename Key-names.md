# Имена скан-кодов, виртуальных клавиш и кнопок мыши

## Имена, основанные на кодах

`K`*xx*, где *xx* — двузначное шестнадцатиричное число, — скан-код с номером *xx*.

`k`*xx*, где *xx* — двузначное шестнадцатиричное число, — виртуальная клавиша с номером *xx*.

При этом номер скан-кода представляет собой число, младшие 7 бит которого соответствуют младшим 7 битам младшего байта скан-кода, а страший бит — наличию префикса `E0`.

## Имена, основанные на названиях клавиш

Скан-коды клавиш стандартной 101/102+3-клавишной клавиатуры и соответствующие им обычно виртуальные клавиши имеют также имена, основанные на названиях клавиш.

Одна клавиша может иметь несколько допустимых вариантов имени.

Имена скан-кодов начинаются с заглавной буквы, а виртуальных клавиш — со строчной. Регистр остальных букв имени игнорируется. В таблице ниже приведены имена скан-кодов. Имена соответствующих виртуальных клавиш получаются изменением регистра первой буквы.

| скан-код  | вирт. кл. | допустимые имена |
|:---------:|:---------:|:-----------------|
|   `K01`   |   `k1B`   | `Escape`, `Esc` |
|   `K3B`   |   `k70`   | `F1` |
|   `K3C`   |   `k71`   | `F2` |
|   `K3D`   |   `k72`   | `F3` |
|   `K3E`   |   `k73`   | `F4` |
|   `K3F`   |   `k74`   | `F5` |
|   `K40`   |   `k75`   | `F6` |
|   `K41`   |   `k76`   | `F7` |
|   `K42`   |   `k77`   | `F8` |
|   `K43`   |   `k78`   | `F9` |
|   `K44`   |   `k79`   | `F10` |
|   `K57`   |   `k7A`   | `F11` |
|   `K58`   |   `k7B`   | `F12` |
|   `K29`   |   `kC0`   | `Grave`, `Backtick` |
|   `K02`   |   `k31`   | `Digit1`, `D1`, `One` |
|   `K03`   |   `k32`   | `Digit2`, `D2`, `Two` |
|   `K04`   |   `k33`   | `Digit3`, `D3`, `Three` |
|   `K05`   |   `k34`   | `Digit4`, `D4`, `Four` |
|   `K06`   |   `k35`   | `Digit5`, `D5`, `Five` |
|   `K07`   |   `k36`   | `Digit6`, `D6`, `Six` |
|   `K08`   |   `k37`   | `Digit7`, `D7`, `Seven` |
|   `K09`   |   `k38`   | `Digit8`, `D8`, `Eight` |
|   `K0A`   |   `k39`   | `Digit9`, `D9`, `Nine` |
|   `K0B`   |   `k30`   | `Digit0`, `D0`, `Zero` |
|   `K0C`   |   `kBD`   | `Minus`, `Hyphen` |
|   `K0D`   |   `kBB`   | `Equals`, `Plus` |
|   `K0E`   |   `k08`   | `BackSpace`, `BackSp`, `BkSpace`, `BkSp` |
|   `K0F`   |   `k09`   | `Tab` |
|   `K10`   |   `k51`   | `Q` |
|   `K11`   |   `k57`   | `W` |
|   `K12`   |   `k45`   | `E` |
|   `K13`   |   `k52`   | `R` |
|   `K14`   |   `k54`   | `T` |
|   `K15`   |   `k59`   | `Y` |
|   `K16`   |   `k55`   | `U` |
|   `K17`   |   `k49`   | `I` |
|   `K18`   |   `k4F`   | `O` |
|   `K19`   |   `k50`   | `P` |
|   `K1A`   |   `kDB`   | `LeftBracket`, `LBracket`, `LeftBrk`, `LBrk` |
|   `K1B`   |   `kDD`   | `RightBracket`, `RBracket`, `RightBrk`, `RBrk` |
|   `K2B`   |   `kDC`   | `Backslash`, `BSlash` |
|   `K3A`   |   `k14`   | `CapsLock`, `Caps` |
|   `K1E`   |   `k41`   | `A` |
|   `K1F`   |   `k53`   | `S` |
|   `K20`   |   `k44`   | `D` |
|   `K21`   |   `k46`   | `F` |
|   `K22`   |   `k47`   | `G` |
|   `K23`   |   `k48`   | `H` |
|   `K24`   |   `k4A`   | `J` |
|   `K25`   |   `k4B`   | `K` |
|   `K26`   |   `k4C`   | `L` |
|   `K27`   |   `kBA`   | `Semicolon`, `Colon` |
|   `K28`   |   `kDE`   | `Apostrophe`, `Quote` |
|   `K1C`   |   `k0D`   | `Enter`, `Ent` |
|   `K2A`   |   `kA0`   | `LeftShift`, `LShift` |
|   `K56`   |   `kE2`   | `Oem102`, `Key102` |
|   `K2C`   |   `k5A`   | `Z` |
|   `K2D`   |   `k58`   | `X` |
|   `K2E`   |   `k43`   | `C` |
|   `K2F`   |   `k56`   | `V` |
|   `K30`   |   `k42`   | `B` |
|   `K31`   |   `k4E`   | `N` |
|   `K32`   |   `k4D`   | `M` |
|   `K33`   |   `kBC`   | `Comma` |
|   `K34`   |   `kBE`   | `Period`, `Dot` |
|   `K35`   |   `kBF`   | `Divide`, `Div`, `Slash` |
|   `KB6`   |   `kA1`   | `RightShift`, `RShift` |
|   `K1D`   |   `kA2`   | `LeftCtrl`, `LCtrl` |
|   `KDB`   |   `k5B`   | `LeftWin`, `LWin` |
|   `K38`   |   `kA4`   | `LeftAlt`, `LAlt` |
|   `K39`   |   `k20`   | `Space` |
|   `KB8`   |   `kA5`   | `RightAlt`, `RAlt` |
|   `KDC`   |   `k5C`   | `RightWin`, `RWin` |
|   `KDD`   |   `k5D`   | `Application`, `App` |
|   `K9D`   |   `kA3`   | `RightCtrl`, `RCtrl` |
|   `KB7`   |   `k2C`   | `PrintScreen`, `PrtScr`, `PrtSc`, `PrScr`, `PrSc` |
|   `K46`   |   `k91`   | `ScrollLock`, `Scroll` |
|   `K45`   |   `k13`   | `Pause`, `Break` |
|   `KD2`   |   `k2D`   | `Insert` |
|   `KC7`   |   `k24`   | `Home` |
|   `KC9`   |   `k21`   | `PageUp`, `PgUp` |
|   `KD3`   |   `k2E`   | `Delete`, `Del` |
|   `KCF`   |   `k23`   | `End` |
|   `KD1`   |   `k22`   | `PageDown`, `PgDown`, `PageDn`, `PgDn` |
|   `KC8`   |   `k26`   | `UpArrow`, `Up` |
|   `KCB`   |   `k25`   | `LeftArrow`, `Left`, `Lf`, `Lt` |
|   `KD0`   |   `k28`   | `DownArrow`, `Down`, `Dn` |
|   `KCD`   |   `k27`   | `RightArrow`, `Right`, `Rt` |
|   `KC5`   |   `k90`   | `NumLock`, `Num` |
|   `KB5`   |   `k6F`   | `NumDivide`, `NumDiv`, `NDivide`, `NDiv` |
|   `K37`   |   `k6A`   | `NumMultiply`, `NumMult`, `NMultiply`, `NMult` |
|   `K4A`   |   `k6D`   | `NumMinus`, `NMinus` |
|   `K47`   |   `k67`   | `Num7`, `N7`, `NumSeven`, `NSeven` |
|   `K48`   |   `k68`   | `Num8`, `N8`, `NumEight`, `NEight` |
|   `K49`   |   `k69`   | `Num9`, `N9`, `NumNine`, `NNine` |
|   `K4E`   |   `k6B`   | `NumPlus`, `NPlus` |
|   `K4B`   |   `k64`   | `Num4`, `N4`, `NumFour`, `NFour` |
|   `K4C`   |   `k65`   | `Num5`, `N5`, `NumFive`, `NFive` |
|   `K4D`   |   `k66`   | `Num6`, `N6`, `NumSix`, `NSix` |
|   `K4F`   |   `k61`   | `Num1`, `N1`, `NumOne`, `NOne` |
|   `K50`   |   `k62`   | `Num2`, `N2`, `NumTwo`, `NTwo` |
|   `K51`   |   `k63`   | `Num3`, `N3`, `NumThree`, `NThree` |
|   `K9C`   |   `k0D`   | `NumEnter`, `NumEnt`, `NEnter`, `NEnt` |
|   `K52`   |   `k60`   | `Num0`, `N0`, `NumZero`, `NZero` |
|   `K53`   |   `k6E`   | `NumPeriod`, `NumDot`, `NPeriod`, `NDot` |
|           |   `k10`   | `shift` |
|           |   `k11`   | `ctrl` |
|           |   `k12`   | `alt` |

## Имена кнопок мыши

|    кнопка мыши | вирт. кл. | допустимые имена |
|---------------:|:---------:|:-----------------|
|   левая кнопка |   `k01`   | `MouseButtonLeft`, `MbLeft`, `MbL` |
|  правая кнопка |   `k02`   | `MouseButtonRight`, `MbRight`, `MbR` |
| средняя кнопка |   `k04`   | `MouseButtonMiddle`, `MbMiddle`, `MbM` |
|      кнопка X1 |   `k05`   | `MouseButtonX1`, `MbX1` |
|      кнопка X2 |   `k06`   | `MouseButtonX2`, `MbX2` |
| колёсико вверх |           | `MouseWheelUp`, `MwUp` |
|  колёсико вниз |           | `MouseWheelDown`, `MwDown`, `MwDn` |