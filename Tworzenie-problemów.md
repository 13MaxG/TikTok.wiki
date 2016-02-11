Treść problemu należy przygotować w pliku PDF. Użytkownika można poprosić o napisane dowolnej metody bądź też uzupełnienie zmiennej. 
### Testowanie
Do każdego problemu można dodać dowolną liczbę testów. Każdy test ma swój osobny limit czasu wykonywania. 

Każdy test musi napisać na wyjście czy zaliczono czy też nie. 
`Print["ACC:YES"];`

`Print["ACC:_NO"];`


Każdy test może zwrócić komentarz użytkownikowi:
`Print["(COMMENT:Tutaj jakaś wiadomość:COMMENT)"]`;

Aby zabezpieczyć metody i zmienne testujące przed ingerencją użytkownika należy dopisać do nich TIK
`TestTIK[x_]:=If[Mod[f[x],2]==0, Print["ACC:YES"], Print["ACC:_NO"]];`

Ponieważ:
```
(* poprawnie f[x_] := 2 x *)
f[x_] :=  Test[y_] := Print["LOL"]; (* złośliwie *)

Test[x_] := If[Mod[f[x], 2] == 0, Print["ACC:YES"], Print["ACC:_NO"]]

Test[1]
Test[2]
```
Daje wynik 
```
If[Mod[Null, 2] == 0, Print["ACC:YES"], Print["ACC:_NO"]]
LOL
```

Każde wystąpienie TIK w teście będzie zamienione na specjalny klucz podczas testowania. 