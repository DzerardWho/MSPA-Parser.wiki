# Formatowanie w MSPA-Parser

Strona ta ma za zadanie zademonstrowanie tagów oraz ich wykorzystania.

[Formatowanie w MSPA-Parser](#formatowanie-w-mspa-parser)
 * [Podstawy](#podstawy)
 * [Parametry](#parametry)
   + [img](#img-lt-link-gt-)
   + [url](#url-lt-link-gt-)
   + [id](#id-tekst-)
   + [style](#style-w-asno-ci-css-)
   + [quirk](#quirk-nazwa-lub-index-)
   + [Klasy](#klasy)
   + [Makra](#makra)
   + [html](#html)
   + [To jest przykładowy tekst w htmlu](#to-jest-przyk-adowy-tekst-w-htmlu)
   + [def](#def-nazwa-)



## Podstawy

Każdy tag jest w formie `<parametry: tekst lub kolejne tagi>` lub `<parametry>`, gdy tag nie posiada tekstu.

Gdy w tagu występuje więcej niż jeden parametr, muszą one być oddzielone przecinkiem. Przykład:

```
<parametr1, parametr2, parametr3: tekst>
```

Niektóre parametry posiadają opcjonalne/wymagane argumenty. Aby przekazać argument do parametru, należy po nazwie parametru podać go pomiędzy `<` i `>`. Przykład:

```
<parametr1<argument>, parametr2<argument>, parametr3<argument>: tekst>
```

Jako że `<` i `>` oznaczają odpowiednio początek i koniec tagu/argumentu, aby użyć ich w tekście należy je poprzedzić `\` lub `/`. Przykład:

```
Ten > tekst < wywoła błąd.
Ten \> tekst /< nie wywoła błędu.
```

## Parametry

### img&lt;link&gt;

Parametr ten pozwala osadzić obraz wewnątrz tekstu. Argument `link` jest obowiązkowy. Przykład:

```
Początek tekstu.
<img<https://homestuckproject.s3.amazonaws.com/media/hs/images/00001.gif>>
Koniec tekstu.
```

Poskutkuje wygenerowaniem

> Początek tekstu.
>
> ![](https://homestuckproject.s3.amazonaws.com/media/hs/images/00001.gif)
>
> Koniec tekstu.

### url&lt;link&gt;

Parametr ten doda odnośnik do podanego `link`u. Tekst wewnątrz tagu zostanie wyświetlony jako nazwa odnośnika. Jeżeli tag nie posiada tekstu, tekst `link`u będzie wyświetlony jako jego nazwa. Przykład:

```
<url<https://www.homestuckproject.pl>: Homestuck Project>
<url<https://www.homestuck.com>>
```

Poskutkuje wygenerowaniem

> [Homestuck Project](https://www.homestuckproject.pl)
>
> [https://www.homestuck.com](https://www.homestuck.com)

### id&lt;tekst&gt;

Parametr ten sprawi, że argument `tekst` zostanie na początku każdej nowej lini wewnątrz tagu. Argument `tekst` nie jest obowiązkowy. Przykład:

```
<john: pierwsza linijka
druga linijka>
<john, id<JOHN: >: pierwsza linijka
druga linijka>
```

Poskutkuje wygenerowaniem

> EB: pierwsza linijka
>
> EB: druga linijka
>
> JOHN: pierwsza linijka
>
> JOHN: druga linijka

### style&lt;własności css&gt;

Argument tego parametru zostanie umieszczony w naniesiony na tekst wewnątrz tagu.

### quirk&lt;nazwa lub index&gt;

Parametr ten pozwala na wybranie quirku jaki zostanie naniesiony na tekst wewnątrz tagu. Jeżeli parametr nie posiada argumentu lub podany quirk nie istnieje, tekst pozostanie bez zmian. Przykład:

```
<gamzee, quirk<1>, style<color: green;>: pierwsza linijka
druga linijka
trzecia linijka>

<gamzee, quirk<3>: pierwsza linijka
druga linijka
trzecia linijka>
```

Poskutkuje wygenerowaniem

> TC: pIeRwSzA lInIjKa
> TC: dRuGa LiNiJkA
> TC: tRzEcIa LiNiJkA
>
> TC: pierwsza linijka
> TC: DRUGA LINIJKA
> TC: trzecia linijka

### Klasy

Klasą jest każdy parametr, który nie jest jednym z następujących parametrów:
- `img`
- `quirk`
- `url`
- `id`
- `style`
- `html`
- `def`

Wszystkie klasy zostaną umieszczone na w klasach html każdej linijki tekstu wewnątrz tagu.

Pewne klasy mogą posiadać przypisane funkcje, które mogą nakładać quirki na tekst wewnątrz tagu.

Funkcje nakładania quirków są używane tylko z pierwszej klasy, która posiada takie funkcje.

Pewne klasy mogą posiadać również wartość która działa tak samo jak `id`. Sytuacja jest podobna do funkcji quirków.

### Makra

[Definiowanie makr](#def)

Makra to obiekty, które przechowują parametry razem z ich argumentami.

Zawartość mark jest umieszczana na samym początku listy parametrów.

Aby użyć wcześniej zdefiniowanego makra, należy użyć go w schemacie `#nazwa-nadana-makrowi`

### html

Parametr `html` jest dość nietypowy. Nie posiada on żadnych argumentów, a jako tekst przyjmuje zwykły html. Parametr ten nie może występować z pozostałymi parametrami.

Jako że znaki `<` i `>` są znakami specjalnymi w html, zamknąć tag `html` należy użyć `\>` lub `/>`. Przykład:

```
<html: <h3>To jest przykładowy tekst w htmlu</h3>/>
```

Poskutkuje wygenerowaniem:

> ### To jest przykładowy tekst w htmlu

### def&lt;nazwa&gt;

Podobnie jak `html`, parametr `def` jest dość nietypowy. Jego wymaganym argumentem jest nazwa, pod którą ma być zarejestrowane nowe makro. Parametr ten nie może występować z pozostałymi parametrami.

Zawartością tego tagu muszą być parametry lub klasy, makra zostaną potraktowane jako pozostałe klasy. Przykład:

```
<def<june>: john, id<June: >>
```