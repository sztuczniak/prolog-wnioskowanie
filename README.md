# prolog-wnioskowanie
zad. 1 a) 
X=b 
Nawrót nastąpił kiedy program trafił na q(a), ponieważ nie ma takiego faktu. Dlatego przeszedł do b. 
b)
X=b
W tym wypadku zostałaby jeszcze opcja q(c), gdyby nie !, który kasuje możliwość nawrotu 
zad. 2 a) 
ma_sierc(gepard).
ma_sierc(tygrys).
ma_sierc(zyrafa).

daje_mleko(gepard).
daje_mleko(tygrys).
daje_mleko(zyrafa).

ma_piora(pingwin).
ma_piora(albatros).

lata(albatros).

je_mieso(gepard).
je_mieso(tygrys).
je_mieso(pingwin).     
je_mieso(albatros).     

ma_czarne_pasy(tygrys).

ma_ciemne_cetki(gepard).
ma_ciemne_cetki(zyrafa).

dluga_szyja(zyrafa).
b) 
ssak(X) :- ma_sierc(X).
ssak(X) :- daje_mleko(X).      

ptak(X) :- ma_piora(X).

drapieznik(X) :- je_mieso(X).
c)
jest_to(X, gepard) :-
    ssak(X), drapieznik(X), ma_ciemne_cetki(X).

jest_to(X, tygrys) :-
    ssak(X), drapieznik(X), ma_czarne_pasy(X).

jest_to(X, zyrafa) :-
    ssak(X), dluga_szyja(X), ma_ciemne_cetki(X).

jest_to(X, pingwin) :-
    ptak(X).    

jest_to(X, albatros) :-
    ptak(X), lata(X).
d)
1. Prolog szuka reguły, która pasuje do celu. Pasuje tylko jest_to(X, tygrys). Podcele to: ssak(Z0, drapieznik(Z), ma_czarne_pasy(Z).
2. Pierwszy pasujący fakt ma_siersc(gepard) więc Z=gepard
3. drapieznik(gepard) - je_mieso(gepard) 
4. ma_czarne_pasy(gepard) - nie, więc porażka, nawrót
5. Wraca do ma_sierc(Z) i bierze kolejny fakt, ma_sierc(tygrys), więc Z = tygrys
6. drapieznik(tygrys) - je_mieso(tygrys) - tak
7. ma_czarne_pasy(tygrys) - Sukces: Z = tygrys
zad. 3
a)
:- dynamic fakt/1.
fakt(slonecznie).
fakt(snieg).
fakt(wysoki_budzet).

regula(czytanie_ksiazki, [pada_deszcz, niski_budzet]).
regula(wycieczka_w_gory, [slonecznie, wysoki_budzet]).
regula(spacer_w_lesie, [slonecznie, niski_budzet]).
regula(narty, [snieg, wysoki_budzet]).
regula(zeglowanie, [wietrznie, sredni_budzet]).
b) 
wnioskuj_w_przod(Cel) :-
    fakt(Cel), !,
    write('Cel osiagniety: '), write(Cel), nl.

    wnioskuj_w_przod(Cel) :-
    regula(NowyFakt, Przeslanki),
    \+ fakt(NowyFakt),
    spelnione(Przeslanki), !,
    assertz(fakt(NowyFakt)),
    write('Wyprowadzono nowy fakt: '), write(NowyFakt), nl,
    wnioskuj_w_przod(Cel).

    wnioskuj_w_przod(Cel) :-
    write('Nie udalo sie wyprowadzic celu: '), write(Cel), nl,
    fail.
 
spelnione([]).
spelnione([H|T]) :-
    fakt(H),
    spelnione(T).
zad. 4
a)
W drugiej klauzuli sciezka wywołuje najpierw samą siebie, a dopiero potem sprawdza krawedz. Dla ?- sciezka(a, d). ścieżka do d nie istnieje, więc po niepowodzeniu klauzuli bazowej Prolog tworzy kolejne cele sciezka(a, Z1), sciezka(a, Z2), aż przepełni stos.
b) 
krawedz(a, b).
krawedz(b, c).
krawedz(c, a).

sciezka(X, Y, _) :-
    krawedz(X, Y).

sciezka(X, Y, Odwiedzone) :-
    krawedz(X, Z),
    \+ member(Z, Odwiedzone),
    sciezka(Z, Y, [Z|Odwiedzone]).
