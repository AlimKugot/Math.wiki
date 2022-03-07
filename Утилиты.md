<br>

Дискретная математика:
- [кодирование](#Кодирование)

Алгебра:
- [матрицы](#Матрицы)
- [полиномы](#Полиномы)
- [числа](#Числа)

Утилиты:
- [latex printer](#LatexPrinter)

<br>
<br>
<br>


# Утилиты 

## Latex printer

Для красивого вывода рез-та использую `RegEx`(**от Java**)
и `LaTex`(**JLaTexMath**). После выполнения программы, обрабатывается мапа регулярными выражениями и в конце библиотека
JLatexMath создаёт PNG файл в папке `target`, куда закидывает ответ.

<br> 

Например, из этого:

```java
class Test {
    void print() {
        String latexMatrix =
                "\\begin{pmatrix}" +
                        "1 & 2 & 3 \\\\" +
                        "4 & 5 & 6 \\\\" +
                        "7 & 8 & 9 " +
                "\\end{pmatrix}";

        Latex.printLatex(latexMatrix);
    }
}
```

<br>

Получается такая вот красота:

![latex](https://raw.githubusercontent.com/AlimKugot/HigherMathJava/master/img/printer.png)