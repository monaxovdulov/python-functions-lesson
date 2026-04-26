# Учебный разбор: функции в Python для начинающих

Этот документ для русскоговорящих школьников, которые только начинают изучать Python.

Цель урока: взять программу-тренажер слов и показать, зачем нужны функции.

Мы разберем два варианта:

1. Сначала простой вариант: функции без параметров и без `return`.
2. Потом улучшенный вариант для одной функции: `choose_main_mode()` без `global`, но с `return`.

## Зачем вообще нужны функции

Функция позволяет дать имя куску программы.

Без функций программа часто выглядит как один большой текст:

```python
mode_choice = input(...)

while mode_choice not in MODES:
    mode_choice = input(...)

if mode_choice == "перевод":
    ...

if mode_choice == "тренировка":
    ...
```

Когда кода становится много, его сложно читать.

С функциями главная часть программы становится понятнее:

```python
def main():
    choose_main_mode()

    if mode_choice == "перевод":
        translation_mode()

    if mode_choice == "тренировка":
        training_mode()


main()
```

Даже новичок может прочитать это почти как обычный текст:

1. Выбрать главный режим.
2. Если выбран перевод, запустить перевод.
3. Если выбрана тренировка, запустить тренировку.

## Исходная программа

Вот программа, которую мы хотим разбить на функции:

```python
import random
from random import choice

words_for_first_mode = {
    "language": "язык",
    "pattern": "структура",
    "word": "слово",
    "person": "человек",
    "personality": "личность",
    "speed": "скорость",
    "fly": "летать",
    "screen": "экран",
    "wireless": "беспроводной",
    "quickly": "быстро"
}

words_for_second_mode = {
    "язык": "language",
    "структура": "pattern",
    "слово": "word",
    "человек": "person",
    "личность": "personality",
    "быстро": "quickly",
    "скорость": "speed",
    "летать": "fly",
    "экран": "screen",
    "беспроводной": "wireless"
}

MODES = ["тренировка", "перевод"]
mode_choice = input("Режим 'тренировка' или режим 'перевод'?")

while mode_choice not in MODES:
    mode_choice = input("Такого режима нет. Режим перевод или режим тренировка: ")

if mode_choice == "перевод":
    name_mode = input("С русского на английский или с английского на русский? ").lower().strip()

    while name_mode != "с русского на английский" and name_mode != "с английского на русский":
        name_mode = input("Такого режима нет, выбери что-то из этого: ").lower().strip()

    if name_mode == "с английского на русский":
        name_word = input("Введи слово на английском, а программа его переведет на русский: ").lower().strip()

        while name_word not in words_for_first_mode:
            name_word = input("Такого слова нет, введи другое: ").lower().strip()

        print(f"Перевод слова: {words_for_first_mode[name_word]}")

    if name_mode == "с русского на английский":
        name_word = input("Введи слово на русском, а программа его переведет на английский: ").lower().strip()

        while name_word not in words_for_second_mode:
            name_word = input("Такого слова нет, введи другое: ").lower().strip()

        print(f"Перевод слова: {words_for_second_mode[name_word]}")

if mode_choice == "тренировка":
    training = ""
    done = 0
    fail = 0

    while training != "стоп":
        question_word = choice(list(words_for_first_mode.keys()))
        training = input(f"Переведи слово {question_word} на русский язык или напиши 'стоп': ").lower().strip()

        if training == "стоп":
            break

        if words_for_first_mode[question_word] == training:
            print("Правильно!")
            done = done + 1
        else:
            print(f"Неправильно. Правильный перевод: {words_for_first_mode[question_word]}")
            fail = fail + 1

    all_words = fail + done
    print(
        f"Тренировка окончена.\n",
        f"Правильных ответов: {done}\n",
        f"Неправильных ответов: {fail}\n",
        f"Всего слов: {all_words}",
        sep=""
    )
```

## Вариант 1: функции без параметров и без return

Для первого знакомства можно сделать функции максимально простыми.

```python
from random import choice

words_for_first_mode = {
    "language": "язык",
    "pattern": "структура",
    "word": "слово",
    "person": "человек",
    "personality": "личность",
    "speed": "скорость",
    "fly": "летать",
    "screen": "экран",
    "wireless": "беспроводной",
    "quickly": "быстро"
}

words_for_second_mode = {
    "язык": "language",
    "структура": "pattern",
    "слово": "word",
    "человек": "person",
    "личность": "personality",
    "быстро": "quickly",
    "скорость": "speed",
    "летать": "fly",
    "экран": "screen",
    "беспроводной": "wireless"
}

MODES = ["тренировка", "перевод"]
mode_choice = ""


def choose_main_mode():
    global mode_choice

    mode_choice = input("Режим 'тренировка' или режим 'перевод'? ").lower().strip()

    while mode_choice not in MODES:
        mode_choice = input("Такого режима нет. Режим перевод или режим тренировка: ").lower().strip()


def translate_from_english_to_russian():
    name_word = input("Введи слово на английском, а программа его переведет на русский: ").lower().strip()

    while name_word not in words_for_first_mode:
        name_word = input("Такого слова нет, введи другое: ").lower().strip()

    print(f"Перевод слова: {words_for_first_mode[name_word]}")


def translate_from_russian_to_english():
    name_word = input("Введи слово на русском, а программа его переведет на английский: ").lower().strip()

    while name_word not in words_for_second_mode:
        name_word = input("Такого слова нет, введи другое: ").lower().strip()

    print(f"Перевод слова: {words_for_second_mode[name_word]}")


def translation_mode():
    name_mode = input("С русского на английский или с английского на русский? ").lower().strip()

    while name_mode != "с русского на английский" and name_mode != "с английского на русский":
        name_mode = input("Такого режима нет, выбери что-то из этого: ").lower().strip()

    if name_mode == "с английского на русский":
        translate_from_english_to_russian()

    if name_mode == "с русского на английский":
        translate_from_russian_to_english()


def training_mode():
    training = ""
    done = 0
    fail = 0

    while training != "стоп":
        question_word = choice(list(words_for_first_mode.keys()))

        training = input(
            f"Переведи слово {question_word} на русский язык или напиши 'стоп': "
        ).lower().strip()

        if training == "стоп":
            break

        if words_for_first_mode[question_word] == training:
            print("Правильно!")
            done = done + 1
        else:
            print(f"Неправильно. Правильный перевод: {words_for_first_mode[question_word]}")
            fail = fail + 1

    all_words = fail + done

    print(
        f"Тренировка окончена.\n"
        f"Правильных ответов: {done}\n"
        f"Неправильных ответов: {fail}\n"
        f"Всего слов: {all_words}"
    )


def main():
    choose_main_mode()

    if mode_choice == "перевод":
        translation_mode()

    if mode_choice == "тренировка":
        training_mode()


main()
```

Главная польза такого варианта: ученик видит, что программа стала состоять из понятных блоков.

Например:

```python
translation_mode()
```

По названию видно, что это режим перевода.

```python
training_mode()
```

По названию видно, что это режим тренировки.

## Что делает mode_choice = ""

Строка:

```python
mode_choice = ""
```

создает переменную `mode_choice` заранее.

Пока пользователь еще ничего не выбрал, в ней лежит пустая строка.

Можно представить это как пустую коробку:

```python
mode_choice = ""
```

Коробка уже есть, но внутри пока ничего полезного нет.

Потом функция `choose_main_mode()` кладет туда ответ пользователя:

```python
mode_choice = input("Режим 'тренировка' или режим 'перевод'? ").lower().strip()
```

После этого в `mode_choice` будет либо `"тренировка"`, либо `"перевод"`.

## Зачем нужен global

В Python есть важное правило:

если внутри функции мы присваиваем значение переменной, Python считает эту переменную новой переменной внутри функции.

Например:

```python
def choose_main_mode():
    mode_choice = input("Режим 'тренировка' или режим 'перевод'? ")
```

Без `global` Python думает:

> Это переменная `mode_choice`, которая живет только внутри функции.

А снаружи программы переменная `mode_choice` не изменится.

Поэтому мы пишем:

```python
def choose_main_mode():
    global mode_choice

    mode_choice = input("Режим 'тренировка' или режим 'перевод'? ").lower().strip()
```

Строка:

```python
global mode_choice
```

говорит Python:

> Не создавай новую переменную внутри функции. Используй общую переменную `mode_choice`, которая уже есть снаружи.

Простая аналогия:

- `mode_choice = ""` снаружи функции - это общая коробка;
- `global mode_choice` говорит функции: "Положи ответ пользователя в общую коробку";
- без `global` функция сделала бы свою маленькую коробку, которую остальная программа не видит.

## Ошибка с недописанным if

Если написать так:

```python
def main():
    choose_main_mode()

    if mode_choice == "перевод":


main()
```

то программа не запустится.

После `if` Python обязательно ждет команду с отступом.

Правильно:

```python
def main():
    choose_main_mode()

    if mode_choice == "перевод":
        translation_mode()

    if mode_choice == "тренировка":
        training_mode()


main()
```

После строки:

```python
if mode_choice == "перевод":
```

должна быть команда:

```python
translation_mode()
```

Она говорит программе, что делать, если пользователь выбрал режим перевода.

## Вариант 2: choose_main_mode без global

`global` полезен для первого знакомства, но в реальных программах часто лучше использовать `return`.

Функция может:

1. спросить режим;
2. проверить, что режим правильный;
3. вернуть выбранный режим наружу.

```python
def choose_main_mode():
    mode_choice = input("Режим 'тренировка' или режим 'перевод'? ").lower().strip()

    while mode_choice not in MODES:
        mode_choice = input("Такого режима нет. Режим перевод или режим тренировка: ").lower().strip()

    return mode_choice
```

Теперь в `main()` можно написать:

```python
def main():
    mode_choice = choose_main_mode()

    if mode_choice == "перевод":
        translation_mode()

    if mode_choice == "тренировка":
        training_mode()


main()
```

Строка:

```python
mode_choice = choose_main_mode()
```

значит:

> Запусти функцию `choose_main_mode()`, получи от нее ответ и положи этот ответ в переменную `mode_choice`.

А строка:

```python
return mode_choice
```

значит:

> Верни выбранный режим туда, где функцию вызвали.

В этом варианте уже не нужна общая переменная:

```python
mode_choice = ""
```

Ее можно удалить.

## Чем return лучше global

Для новичка `global` иногда проще, потому что функция просто меняет общую переменную.

Но `return` обычно понятнее для больших программ:

- функция не меняет общие переменные тайно;
- по вызову видно, откуда берется значение;
- функцию проще проверить отдельно;
- меньше риска случайно изменить что-то не там.

Сравнение:

```python
choose_main_mode()
```

Вариант с `global`: функция что-то изменила, но по этой строке не видно, что именно.

```python
mode_choice = choose_main_mode()
```

Вариант с `return`: сразу видно, что функция вернула значение, и мы сохранили его в `mode_choice`.

## Итог

Функции нужны, чтобы программа была понятнее.

Сначала можно учиться на функциях без параметров и без `return`.  
Так проще увидеть главную идею: функция - это названный кусок программы.

Потом можно улучшать код:

- убирать `global`;
- использовать `return`;
- передавать данные через параметры;
- делать функции более самостоятельными.

Главная мысль:

```python
def main():
    mode_choice = choose_main_mode()

    if mode_choice == "перевод":
        translation_mode()

    if mode_choice == "тренировка":
        training_mode()
```

Такой код читается почти как план программы.
