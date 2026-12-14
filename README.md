# Compilador

Proyecto del curso de Compiladores de la Universidad Católica San Pablo (UCSP). Usa Flex para reconocer los componentes del lenguaje y Bison para analizar expresiones, declaraciones, funciones y estructuras de control. Las acciones de la gramática evalúan algunas expresiones y muestran mensajes al reconocer una construcción.

## Ejemplo

La siguiente entrada declara una función y evalúa una expresión con precedencia de operadores. El token `exit` cierra la entrada del analizador.

```text
fun demo(n: int)
int x = 2 + 3 * 4
return 14
end
exit
```

Salida esperada:

```text
Se asigno un int como 14
se reconocio funcion
```

## Cómo abrirlo

Abre [Flex2.sln](Flex2.sln) en Visual Studio con las herramientas de escritorio para C++. La solución incluye el lexer y el parser generados. Compila el proyecto y ejecuta el binario con el ejemplo por entrada estándar.

Las reglas léxicas están en [calc.l](Flex2/calc.l). La gramática y sus acciones están en [calc.y](Flex2/calc.y).
