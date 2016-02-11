### Tworzenie
Treść problemu należy przygotować w pliku PDF. Użytkownika można poprosić o napisane dowolnej metody bądź też uzupełnienie zmiennej. 

### Testowanie
Do każdego problemu można dodać dowolną liczbę testów. Każdy test ma swój osobny limit czasu wykonywania. 

Każdy test musi napisać na wyjście czy zaliczono czy też nie. 
`Print["ACC:YES"];`

`Print["ACC:_NO"];`


Każdy test może zwrócić komentarz użytkownikowi:
`Print["(COMMENT:Tutaj jakaś wiadomość:COMMENT)"]`;

Aby zabezpieczyć metody i zmienne testujące przed ingerencją użytkownika należy dopisać do nich TIK, na przykład
`TestTIK[x_]:=If[Mod[f[x],2]==0, Print["ACC:YES"], Print["ACC:_NO"]];`

(więcej o tym w stronie o zabezpieczeniach )
