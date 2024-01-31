# Handbook
## Instalación de erlang en Mac

Usando homebrew, instala erlang y rebar3 con el siguiente comando.

```bash
brew update
brew install erlang rebar@3
```


## Pruebas unitarias
### Correr pruebas unitarias
Dentro de la carpeta del proyecto, ejecuta el siguiente comando para ejecutar las pruebas unitarias.

```bash
rebar3 eunit
```


# Introducción Erlang
Para comprender qué es Erlang, debemos entender que se trata de un
entorno o plataforma de desarrollo completa. Erlang proporciona no solo
el compilador para poder ejecutar el código, sino que posee también una
colección de herramientas, y una máquina virtual sobre la que ejecutarlo,
por lo tanto existen dos enfoques:
Erlang: el lenguaje
Hay muchas discusiones concernientes a si Erlang es o no un
lenguaje funcional. En principio, está entendido que sí lo es, aunque
tenga elementos que le hagan salirse de la definición pura. Por
ello Erlang podría mejor catalogarse como un lenguaje híbrido, al
tener elementos de tipo funcional, de tipo imperativo, e incluso
algunos rasgos que permiten cierta orientación a objetos, aunque
no completa.
Donde encaja mejor Erlang, al menos desde mi punto de vista, es
como un lenguaje orientado a la concurrencia. Erlang tiene una gran
facilidad para la programación distribuida, paralela y concurrente y
además con mecanismos para la tolerancia a fallos. Fue diseñado
desde un inicio para ejecutarse de forma ininterrumpida. Esto
significa que se puede cambiar el código de sus aplicaciones sin detener su ejecución. 

BEAM: la máquina virtual
Como hemos mencionado antes, Erlang es una plataforma de
desarrollo que proporciona no solo un compilador, sino también
una máquina virtual para su ejecución. A diferencia de otros
lenguajes interpretados como Python, Perl, PHP o Ruby, Erlang se
compila y su máquina virtual le proporciona una importante capa
de abstracción que le dota de la capacidad de manejar y distribuir
procesos entre nodos de forma totalmente transparente (sin el uso
de librerías específicas).

## Tipos de datos
### Atomos
Los átomos tienen como única finalidad ayudar al programador a
identificar estructuras, algoritmos y código específico empleando muy
poca memoria para ello.

```bash
> is_atom(a).
true

> is_atom(1).
false
```
### Números enteros y reales

Sólo existen 2 tipos Integer y Float
```bash
> is_integer(1).
true
> is_integer(1.0).
false
> is_float(1.0).
true
> is_integer(1_000_000).
true
```

La precisión numerica de erlang sorprendente.

```bash
> 17482738723*923848728*937373.
15139891831946638560918312
```

Es posible expresar números con base 2, 8, 16, etc.

`8#124.`
`2#1001.`
`16#1AE3.`

### Variables
El formato de las variables se inicia con una letra mayúscula, seguida de tantas letras, números y subrayados como se necesiten o deseen.

```bash
> Pi = 3.1415.
3.1415
> Telefono = "666555444".
"666555444"
> Depuracion = true.
true

> Base = 2.
2
> Altura = 5.2.
5.2
> Base * Altura.
10.4
```

Si en un momento dado, queremos que Base tenga el valor 3 en lugar del valor 2 inicialmente asignado veríamos lo siguiente:

```bash
> Base = 2.
2
> Base = 3.
** exception error: no match of right hand side value 3
```

Para efectos de prueba podemos eliminar el valor de una variable con la siguiente función.
```bash
> f(Base).
ok
> Base = 3.
3
```

### Listas
Las listas en Erlang son vectores de información heterogénea, es decir, pueden contener información de distintos tipos, ya sean números, átomos, tuplas u otras listas.

```bash
> [ 1, 2, 3, 4, 5 ].
[1,2,3,4,5]
> [ 1, "Hola", 5.0, hola ].
[1,"Hola",5.0,hola]

> [1,2,3] ++ [4].
[1,2,3,4].
> [1,2,3] -- [2].
[1,3]

```
Es posible recorrer una lista tomando valores de la cabecera dejando el resto en una sublista

```bash
> [H|T] = [1,2,3,4].
[1,2,3,4]
> H.
1
> T.
[2,3,4]
> [H1,H2|T2] = [1,2,3,4].
[1,2,3,4]
> H1.
1
> H2.
2
> T2.
[3,4]
```
De esta forma tan sencilla la implementación de los conocidos algoritmos de push y pop de inserción y extracción en pilas resultan tan triviales como:

```bash
> Lista = [].
[]
> Lista2 = [1|Lista].
[1]
> Lista3 = [2|Lista2].
[2,1]
> [Extrae|Lista2] = Lista3.
[2,1]
> Extrae.
2
> Lista2.
[1]
```

### Cadenas de texto
Las cadenas de texto son un tipo específico de lista. Se trata de una lista homogénea de elementos representables como caracteres. Erlang detecta que si una lista en su totalidad cumple con esta premisa, es una cadena de caracteres.

```bash
> "Hola" = [72, 111, 108, 97].
"Hola"

> "Hola, " ++ "mundo!".
"Hola, mundo!"

```
Una de las ventajas de la asignación única de Erlang es que si encuentra una variable no enlazada a ningún valor, automáticamente se enlaza al valor necesario para hacer cierta la ecuación. Erlang intenta hacer siempre iguales los elementos a ambos lados del signo de asignación.

```bash
> "Hola, " ++ A = "Hola, mundo!".
"Hola, mundo!"
> A.
"mundo!"
```

### Listas binarias
Las cadenas de caracteres se forman por conjuntos de enteros, es decir, se consume el doble de memoria para una cadena de caracteres almacenada en una lista en Erlang que si empleásemos una cadena de datos binarios.

```bash
> <<"Hola">>.
<<"Hola">>
> <<72, 111, $l, $a>>.
<<"Hola">>

> <<H:1/binary, T/binary>> = <<"Hola">>.
<<"Hola">>
> H.
<<"H">>
> T.
<<"ola">>


> A = <<"Hola ">>.
<<"Hola ">>
> B = <<"mundo!">>.
<<"mundo!">>
> C = <<A/binary, B/binary>>.
<<"Hola mundo!">>

> byte_size(A).
5
> byte_size(B).
6
> byte_size(C).
11

```
### Tuplas

```bash
{ "/home/yo", "texto.txt", 120, {{2011, 11, 20}, {0, 0, 0}} }.

{date(), time()}.
{{2011,12,6},{22,5,17}}

```
#### Funciones para tuplas.
```bash
> setelement(2, {a, b, c}, 'B').
{a,'B',c}

> erlang:append_element({a, b, c}, d).
{a,b,c,d}

> element(1, {a, b, c}).
a

> erlang:delete_element(2,{a,b,c}).
{a,c}

```
### Listas de Propiedades
Una lista de propiedades es una lista de tuplas de dos elementos: clave y valor. O tan solo clave para indicar la existencia de ese valor como booleano. Se gestiona mediante la librería proplists. Las listas de propiedades son muy usadas para almacenar configuraciones o en general cualquier información variable que se requiera almacenar.

```bash
A = [{path, "/"}, debug, {days, 7}].

> proplists:get_value(debug, A).
true

proplists:get_bool(debug, A).
true
> proplists:get_bool(days, A).
false


> Meses = [
{enero, 31}, {febrero, 28}, {marzo, 31},
{abril, 30}, {mayo, 31}, {junio, 30},
{julio, 31}, {agosto, 31}, {septiembre, 30},
{octubre, 31}, {noviembre, 30}, {diciembre, 31}
].
> proplists:get_value(enero, Meses).
31
> proplists:get_value(junio, Meses).
30
```

### Registros
Los registros son un tipo específico de tupla que facilita el acceso a
los datos individuales dentro de la misma mediante un nombre y una
sintaxis de acceso mucho más cómoda para el programador. Por ejemplo,
el preprocesador puede proporcionarnos información en caso de escribir
el nombre de un campo no existente para el registro a través de un fallo
de compilación.

```bash
rd(agenda, {nombre, apellidos, telefono}).

rd(agenda, {nombre, apellidos="", telefono}).

#agenda{}.
#agenda{nombre=undefined, appellidos=[], telefono=undefined}

#agenda{_=nodefinido}.
#agenda{nombre=nodefinido, apellidos=nodefinido, telefono=nodefinido}
> #agenda{nombre="Manuel",_=no}
#agenda{nombre = "Manuel",apellidos = no,telefono = no}
```
Veamos con una pequeña prueba que si creamos una tupla A, Erlang
la reconoce como tupla de cuatro elementos. Si cargamos después el
archivo registros.hrl cuyo contenido es la definición del registro
agenda el tratamiento de la tupla se modifica automáticamente y
ya podemos emplear la notación para registros de los ejemplos
subsiguientes:

```bash
> A = {agenda, "Manuel", "Rubio", 666666666}.
{agenda,"Manuel","Rubio",666666666}
> rr("registros.hrl").
[agenda]
> A.
#agenda{nombre = "Manuel",apellidos = "Rubio",
telefono = 666666666}


> A#agenda.nombre.
"Manuel"
> A#agenda.telefono.
666666666
> A#agenda{telefono = 911232323}.
#agenda{nombre = "Manuel",apellidos = "Rubio",
telefono = 911232323}
> #agenda{nombre = "Juan Antonio", apellidos = "Rubio"}.
#agenda{nombre = "Juan Antonio",apellidos = "Rubio",
telefono = undefined}


```

### Mapas
Los mapas son estructuras de datos. Cada elemento se almacena bajo un
índice o clave y contiene un valor. El índice puede ser de cualquier tipo al
igual que su contenido. 

```bash
> M = #{ nombre => "Manuel" }.
#{nombre => "Manuel"}

> M2 = M#{ apellido => "Rubio" }.
#{apellido => "Rubio",nombre => "Manuel"}

> M3 = M2#{ nombre := "Juan" }.
#{apellido => "Rubio",nombre => "Juan"}
> M4 = M3#{ telefono := 666555444 }.
** exception error: bad key: telefono
in function maps:update/3
called as maps:update(telefono,666555444,#{apellido
=> "Rubio",nombre => "Juan"})
*** argument 3: not a map


> #{ nombre := Nombre } = M3.
#{apellido => "Rubio",nombre => "Juan"}
> Nombre.
"Juan"

```
#### Funciones de Maps

```bash
> maps:remove(nombre, M3).
#{apellido => "Rubio"}
> maps:get(nombre, M3).
"Juan"
> is_map(M3).
true
> map_size(M3).
2
> maps:keys(M3)
[apellido,nombre]
> is_map_key(nombre, M3).
true
```

### Conversión de datos

```bash
> list_to_integer(101).
101
> list_to_integer("101", 2).
5
> list_to_integer("101", 8).
65
> list_to_integer("101", 16).
257
> list_to_integer("101", 36).
1297
> list_to_integer("101", 64).
** exception error: bad argument
in function list_to_integer/2
called as list_to_integer("101",64)
*** argument 2: not an integer in the range 2 through 36

```
También existen otras funciones como las siguientes.

`atom_to_list/1`
`atom_to_binary/2`
`binary_to_atom/2`
`binary_to_float/1`
`binary_to_integer/1-2`
`binary_to_list/1-3`
`list_to_atom/1` 
`list_to_binary/1`
`list_to_float/1`
`list_to_integer/1-2`
`list_to_pid/1`
`integer_to_binary/1-2` 
`integer_to_list/1-2`
`float_to_binary/1-2`
`float_to_list/1-2`
`list_to_tuple/1` 
`tuple_to_list/1`
`maps:to_list/1` 
`maps:from_list/1`

### Imprimiendo pantalla

```bash
> io:format("Hola mundo!").
Hola mundo!ok

> io:format("[~c,~5c,~5.3c,~-5.3c]~n", [$a,$b,$c,$d]).
[a,bbbbb, ccc,ddd ]
ok

> io:format("[~c,~5c,~5.1c,~-5.3c]~n", [$a,$b,$c,$d]).
[a,bbbbb,    c,ddd  ]
ok

> io:format("[~7.2e,~7.2f,~7.4g]", [10.1,10.1,10.1]).
[ 1.0e+1, 10.10, 10.10]ok
> Args = [10000.67, 10123.23, 1220.32],
> io:format("~11.7e | ~11.3f | ~11.7g ", Args).
1.000067e+4 | 10123.230 | 1220.320 ok

> Hola = "Hola mundo!",
> io:format("[~s,~-7s,~-7.5s]", [Hola, Hola, Hola]).
[Hola mundo!,Hola mu,Hola ]ok

> Data = [{hola,mundo},10,"hola",mundo],
> io:format("[~w,~w,~w,~w]~n", Data).
[{hola,mundo},10,[104,111,108,97],mundo]
ok

> io:format("[~W]", [[1,2,3,4,5],3]).
[[1,2|...]]ok

> io:format("[~.2b,~.16x,~.16#]", [21,21,"0x",21]).
[10101,0x15,16#15]ok

```
## Tiempo real

### Tipos de Datos de Fechas y Horas

Fecha
> erlang:localtime().
{{2022,8,31},{21,23,14}}

> erlang:time().     
{21,23,20}

> erlang:date().
{2022,8,31}
```
Hay otras funciones como os:timestamp/0 que retornan la fecha y hora actuales en una tupla {MegaSeconds, Seconds, MicroSeconds} en formato POSIX1, con lo que el cálculo de la hora en un solo entero se haría así:

```bash
> {M,S,_} = os:timestamp(), M*1000000+S.
```

Indicar también que las fechas pueden ser convertidas o empleadas en formato UTC (o GMT) con `erlang:localtime_to_universaltime/1` o viceversa `erlang:universaltime_to_localtime/1`

El módulo calendar provee una serie de funciones que permiten averiguar si el año introducido es bisiesto `is_leap_year/1`, el día de la semana de una fecha concreta `iso_week_number/0` e `iso_week_number/1`, el último día del mes `last_day_of_the_month/2` y más aún. Este módulo, además, tiene la capacidad de trabajar con segundos gregorianos en lugar de POSIX. El número obtenido en segundos (para representación interna) es contado desde el año cero, en lugar de 1970. Esto da la posibilidad de dar fechas anteriores a 1970.

### Tiempo monótono

```bash
> erlang:now().
{1661,999421,275628}
````

## Expresiones,Estructuras y Excepciones

### Expresiones aritméticas

```bash
> 2 + 2.
4
> 2 - 2.
0
> 2 * 3.
6
> 10 / 3.
3.3333333333333335
> 10 div 3.
3
> 10 rem 3.
1

> 2 * 3 + 1.
7
> 2 * (3 + 1).
8
> 3 * 3 * 3.
27
```

### Expresiones lógicas

```bash
> 1 bxor 2.
3
> 1 bxor 3.
2
> 3 band 6.
2
> 2#011 bor 2#100.
7
> (bnot 2#101) band 2#11.
2


> C1 = 2 > 1.
true
> C2 = 1 > 2.
false
> C1 and C2.
false
> C1 or C2.
true
> C3 = 3 =:= (1 + 2).
true
> C1 and (C2 or C3).
true

is_list(List) andalso length(List)

```
```bash
Operador Description
: -> Ejecución de funciones
# -> Resolución de registros
+ - bnot not -> Unitarios
/ * div rem band and -> División, Multiplicación e Y lógico.
+ - bor bxor bsl bsr or xor -> Suma, resta y O inclusivo y exclusivo.
++ -- -> Agrega/Sustrae de conjuntos/listas.
== /= =< < >= > =:= =/= -> Comparaciones.
andalso -> Y lógico con evaluación por cortocircuito.
orelse -> O lógico con evaluación por cortocircuito.
= ! -> Asignación y Paso de mensaje.
catch -> Captura de errores.
```

### Concordancia (match)

```bash
[A, B, C] = [1, 2, 3]

{A,_,C} = {1,2,3}

```

### Estructura case

```bash
> TipoImpuesto = irpf,
> Impuesto = case TipoImpuesto of
irpf -> 0.25;
iva -> 0.18;
_ -> 0
end.
0.25

> Resultado = case Fecha of
{D,M,A} ->
integer_to_list(A) ++ "-" ++
integer_to_list(M) ++ "-" ++
integer_to_list(D);
<<Dia:2/binary,"/",Mes:2/binary,"/",Agno:4/binary>> ->
binary_to_list(Agno) ++ "-" ++
binary_to_list(Mes) ++ "-" ++
binary_to_list(Dia);
_ ->
""
end.


case Fecha of
{D,M,A} ->
Resultado = integer_to_list(A) ++ "-" ++
integer_to_list(M) ++ "-" ++
integer_to_list(D);
<<Dia:2/binary,"/",Mes:2/binary,"/",
Agno:4/binary>> ->
Resultado =
binary_to_list(Agno) ++ "-" ++
binary_to_list(Mes) ++ "-" ++
binary_to_list(Dia);
_ ->
Resultado = ""
end.

> Resultado = case Fecha of
{D,M,A} when is_integer(D),
is_integer(M), is_integer(A) ->
integer_to_list(A) ++ "-" ++
integer_to_list(M) ++ "-" ++
integer_to_list(D);
<<Dia:2/binary,"/",Mes:2/binary,"/",Agno:4/binary>> ->
binary_to_list(Agno) ++ "-" ++
binary_to_list(Mes) ++ "-" ++
binary_to_list(Dia);
_ ->
""
end.
```

Para las guardas se pueden emplear tanto "," como and, o andalso, en caso de que se quiera el comportamiento del y lógico; o ";", or o orelse, para conseguir el comportamiento del o inclusivo lógico. La diferencia entre los signos "," y ";" con andalso y orelse es que los signos capturan excepciones. Es decir mediante el uso de los signos de puntuación se ignorarán los fallos que puedan suceder en la evaluación, continuando con la evaluación de lo siguiente. Para aclarar mejor las diferencias veamos tres ejemplos de código similares pero que funcionan de forma bastante diferente:

```bash
> case a of
> _ when (a+1)=:=a or b=:=b -> ok;
> _ -> fail
> end.
* 1: syntax error before: '=:='
> case a of
> _ when (a+1)=:=a orelse b=:=b -> ok;
> _ -> fail
> end.
fail
> case a of
> _ when (a+1)=:=a ; b=:=b -> ok;
> _ -> fail
> end.
ok
```
El uso de or nos da directamente un error de ejecución, ya que estamos sumando 1 a un átomo llamado a, y esa acción origina un error de tipo bad argument in arithmetic expression. Mediante el uso de orelse no obtenemos ningún error, pero la primera comprobación se ignora en su totalidad por ser errónea, pasando a evaluar el siguiente bloque que devuelve fail. Por último, con el signo ;, en lugar de tomar ese resultado como no válido e invalidar toda la comprobación como el caso anterior, solo da como inválida la primera parte y pasa a comprobar el siguiente predicado, considerando que la primera parte retorna false. Es mejor no emplear los signos a menos que sepamos exactamente lo que estamos consiguiendo.

### If

```bash
> Caso = if
> D >= 1 andalso D =< 10 -> caso1;
> D >= 11 andalso D =< 20 -> caso2;
> true -> unknown
> end.
```

### Listas de Comprensión

```bash
> [ X || X <- [1,2,3,4,5], X rem 2 =:= 0 ].
[2,4]
```
Si lo expresamos en lenguaje natural sería: [ Dame X || Donde X es un elemento de la lista <- [1,2,3,4,5], tal que la condición X rem 2 =:= 0 se cumpla ]

```bash
> [ X || <<X/integer>> <= <<1,2,3,4,5>>,
X rem 2 =:= 0 ].
[2,4]

> A = [[1,1],[2,2],[3,3],[4,4],[5,5],[6,6]].
[[1,1],[2,2],[3,3],[4,4],[5,5],[6,6]]
> [ X || [Y, X] <- A, Y rem 2 =:= 0, X >= 4 ].
[4,6]


```
### Listas de comprensión Binarias
El tipo de dato binario también dispone de la posibilidad de emplear listas de compresión que tengan origen binario.

```bash
> << <<A/binary>> || <<A:1/binary>> <= <<"(+34) 91 234 45
68">>,
> A >= <<"0">> andalso A =< <<"9">> orelse A =:= <<"+">>
>>.
<<"+34912344568">>
```
También permite convertir de minúsculas a mayúsculas restando la distancia entre mayúsculas y minúsculas dentro de la tabla ASCII

```bash
> Msg = <<"hola a todos!">>,
> << <<(
> if A >= $a andalso A =< $z ->
> <<(A - 32):8/integer>>;
> true ->
> <<A:8/integer>>
> end)/binary>> || <<A:8/integer>> <= Msg >>.
<<"HOLA A TODOS!>>
```

### Bloques funcionales
Una de las estructuras más curiosa de Erlang es el bloque funcional. Este bloque se crea para aislar un fragmento que queremos resaltar del resto del código por motivos de semántica.

```bash
> A = begin
> {MS,S,MiS} = now(),
> MS * 1000000 + S + MiS / 1000000.0
> end.
1416520054.087643
```

### Excepciones
Erlang es tolerante a fallos. Esto le viene dado por el empleo de procesos en lugar de hilos y por la carencia de un estado global mutable. Si un proceso muere y deja su estado de memoria corrupto no afectará a otros procesos puesto que este estado no está compartido.

```bash
> 1 = a.
** exception error: no match of right hand side value a
> catch 1 = a.
{'EXIT',{{badmatch,a},[{erl_eval,expr,3}]}}
```

```bash
> case catch 1 = a of
> true -> caso1;
> false -> caso2;
> {'EXIT',Error} -> casoError
> end.
casoError
```

#### Lanzar una excepción

Hay veces que en lugar de capturar una excepción conviene provocarla. Por ejemplo para realizar una salida forzada de un algoritmo de alto coste
o finalizar la ejecución de un código que ha encontrado un error fatal pero conocido por parte del programador. Esto se puede hacer de muchas
maneras. Podemos emplear asertos (afirmaciones que se toman como axioma) para generar una excepción en ese punto. 

```bash
> throw({fallo, "Esto ha fallado"}).`
** exception throw: {fallo,"Esto ha fallado"}
```
#### La estructura try...catch

try…catch es la forma correcta de tratar los errores en caso de necesitar hacerlo, siendo más clara y potente que catch. La parte try se antepone a la ejecución ejecución del código a ser controlado u observado por la estructura y en caso del lanzamiento de cualquier excepción o error, podemos atrapar estas excepciones en la sección catch

```bash
> try
> a = 1
> catch
> throw:Term -> Term;
> exit:Razon -> Razon;
> error:Razon -> Razon
> end.
{badmatch,1}
```

```bash
> try
> a = 1
> catch
> error:Razon:Pila -> {Razon, Pila}
> end.
{{badmatch,1},
[{erl_eval,expr,5,[{file,"erl_eval.erl"},{line,450}]},
{erl_eval,try_clauses,8,[{file,"erl_eval.erl"},{line,919}]},
{shell,exprs,7,[{file,"shell.erl"},{line,686}]},
{shell,eval_exprs,7,[{file,"shell.erl"},{line,642}]},
{shell,eval_loop,3,[{file,"shell.erl"},{line,627}]}]}
```
Esta sentencia presenta también una zona en la que poder ejecutar
acciones que se lleven a cabo tanto si el código falla como si no e incluso
si el error no es capturado. Esta sección recibe el nombre de after, y es
un bloque de código que se agrega tras catch

```bash
> try
> a=1
> after
> io:format("Adios~n")
> end.
Adios
** exception error: no match of right hand side value 1
```
Otra forma posible para try…catch es como estructura case. Es decir, si
agregamos una sola expresión y tras ella la palabra clave of podemos
agregar cláusulas de concordancia al estilo de case. 

```bash
> try 1 of
> N when N >= 1 -> uno_o_mayor;
> N when N < 1 -> menor_de_uno
> end.
```


