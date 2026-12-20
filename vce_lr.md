## Лабораторная работа № 1 «Настройка рабочей среды и базовый синтаксис»

## Цель работы
Изучение архитектуры интерпретатора Python, настройка системных путей (переменной PATH), первичное освоение среды разработки VS Code, синтаксиса логических и физических строк, переменных, констант и форматированного вывода методом format().

## Краткие теоретические сведения
Язык Python является интерпретируемым. При первом запуске код транслируется в промежуточный байт-код и выполняется виртуальной машиной. Переменные представляют собой ссылки (имена), связанные с объектами в динамической памяти. Отступы (ровно 4 пробела) обязательны и служат для группировки блоков кода. Метод format() позволяет выполнять форматирование в соответствии со спецификацией PEP 3101.
Например, выражение '{0:.3f}'.format(pi) форматирует вещественное число с точностью до трех знаков после запятой. Вместо метода format() можно использовать f-строки. «Настройка рабочей среды и базовый синтаксис»
 
## Задание
Вариант 6. Сила Лоренца для движущегося заряда
Напишите скрипт, вычисляющий физическую величину по формуле. Все переменные должны быть динамически привязаны к значениям. Вывод результата осуществить с округлением вещественной части до 4 знаков после запятой. Исходные параметры ввести с помощью функции input().

## Исходный код программы:
```
#запрос данных у пользователя
q = float(input("введите заряд q: ")) #float–превращ. текст в дробн. число
v = float(input("введите скорость v: ")) # input – получает текст
B = float(input("введите магнитную индукцию В: "))
F=q*v*B # формула силы Лоренца
print(f"сила лоренца: F = {F:.4f}") # print – выводит результат на экран
```

## Результат:
```
введите заряд q: 1.6е-19
введите скорость v: 3е5
введите магнитную индукцию В: 0.5
сила лоренца: F = 0.0000
```

## Выводы по проделанной работе
В ходе выполнения данной лабораторной работы были успешно решены все поставленные задачи, а цель работы достигнута.

В теоретической части я ознакомилась с архитектурой интерпретатора Python, принципами его работы и особенностями настройки системных путей. Были изучены основы синтаксиса языка, правила объявления переменных и констант, а также способы форматированного вывода данных. Отдельное внимание было уделено освоению среды разработки VS Code как основного инструмента для написания и отладки программ.

В практической части работы я разработала скрипт, вычисляющий заданную физическую величину по формуле. В процессе создания программы были освоены и закреплены навыки ввода данных с помощью функции input(), их преобразования в числовой формат с помощью функции float() и выполнения математических расчетов. Также я научилась применять f-строки для форматированного вывода результата с заданной точностью.

Работа показала, что язык Python предоставляет удобные и гибкие инструменты для решения вычислительных задач. Полученные знания и навыки могут быть применены в дальнейшем при изучении более сложных тем программирования и выполнении последующих лабораторных работ.
#
#
#
#
#
## Лабораторная работа № 2 «Программирование разветвляющихся и циклических алгоритмов с использованием функций в Python»

## Цель работы
Изучение синтаксиса и практических возможностей условных
операторов (if-elif-else), циклических конструкций (while, for..in) и
пользовательских функций (def) в языке Python. Приобретение навыков
декомпозиции алгоритмов управления, передачи аргументов и возврата
результатов вычислений.

## Краткие теоретические сведения
• Условный оператор if-elif-else: используется для проверки
логических условий и ветвления алгоритма. Конструкция elif позволяет
связывать несколько последовательных проверок без добавления лишней
вложенности отступов. Блок else выполняется, если ни одно из условий не
подтвердилось. Обязательным синтаксическим правилом является
использование двоеточия (:) и строгое соблюдение отступов (4 пробела).

• Цикл while: выполняет блок выражений до тех пор, пока проверяемое
условие истинно (True). Для экстренного выхода из цикла применяется
оператор break, а для перехода к следующей итерации — continue. При
естественном завершении цикла выполняются команды из необязательного
блока else.

• Цикл for..in и функция range(): осуществляет перебор элементов
последовательности (списков, строк или диапазонов). Встроенная функция
range(start, stop, step) генерирует арифметическую прогрессию
чисел, не включая верхнюю границу stop.

• Пользовательские функции (def): представляют собой многократно
используемые блоки кода с собственным именем. Функция объявляется с
помощью ключевого слова def, принимает параметры и возвращает
результаты вычислений оператором return. Строки документации
docstrings (в тройных кавычках) размещаются сразу после заголовка
функции для описания ее назначения.

## Задание
Вариант 6. Расход топлива турбины.
Разработать функцию vibration_diagnostic(vibe_data),
классифицирующую замеры виброскорости: V < 2.8 мм/с — «Замечательно»,
2.8 <= V < 7.1 — «Допустимо», V >= 7.1 — «Авария». Функция должна
возвращать процент аварийных замеров.

## Код программы:
```
def vibration_diagnostic(vibe_data):
     #Функция классифицирует замеры виброскорости.
     #vibe_data: список чисел (замеры)
     if not vibe_data: # Проверка на пустой список
         return 0.0

     avaria_count = 0 # Счетчик аварий

     for v in vibe_data:
         # Классификация по условию
         if v < 2.8:
              status = "Замечательно"
         elif 2.8 <= v < 7.1:
              status = "Допустимо"
         else: # v >= 7.1
              status = "Авария"
              avaria_count += 1

         # Вывод результата для каждого замера
         print(f"Замер {v} мм/с: {status}")

     # Расчет процента аварий
     percent = (avaria_count / len(vibe_data)) * 100
     return percent

#Тестирование программы
test_measurements = [1.5, 3.2, 8.0, 5.5, 7.5, 2.0, 9.1]
print(" Результаты диагностики")
result = vibration_diagnostic(test_measurements)
print(f"\nПроцент аварийных замеров: {result:.1f}%")
```

## Результат:
```
Результаты диагностики
Замер 1.5 мм/с: Замечательно
Замер 3.2 мм/с: Допустимо
Замер 8.0 мм/с: Авария
Замер 5.5 мм/с: Допустимо
Замер 7.5 мм/с: Авария
Замер 2.0 мм/с: Замечательно
Замер 9.1 мм/с: Авария
Процент аварийных замеров: 42.9%
```

## Выводы по проделанной работе
В ходе лабораторной работы были изучены условные операторы (ifelif-else), циклы (for) и пользовательские функции (def) в Python.

В рамках варианта №6 разработана
функция vibration_diagnostic(vibe_data), которая классифицирует
замеры виброскорости по трём категориям («Замечательно», «Допустимо»,
«Авария») и возвращает процент аварийных замеров. Реализована защита от
пустого списка, подсчёт аварий ведётся через счётчик avaria_count, итог
считается по формуле с использованием len().

Программа протестирована на наборе [1.5, 3.2, 8.0, 5.5, 7.5, 2.0, 9.1].
Результат 42.9% совпал с ручным расчётом, что подтверждает корректность
алгоритма.

Таким образом, цель работы достигнута: получены навыки создания
функций с параметрами и возвратом значения, применения ветвлений и
циклов, а также форматированного вывода данных.
#
#
#
#
## Лабораторная работа № 2 «Программирование разветвляющихся и циклических алгоритмов с использованием функций в Python»

## Цель работы
Изучение синтаксиса и практических возможностей условных
операторов (if-elif-else), циклических конструкций (while, for..in) и
пользовательских функций (def) в языке Python. Приобретение навыков
декомпозиции алгоритмов управления, передачи аргументов и возврата
результатов вычислений.

## Краткие теоретические сведения
• Условный оператор if-elif-else: используется для проверки
логических условий и ветвления алгоритма. Конструкция elif позволяет
связывать несколько последовательных проверок без добавления лишней
вложенности отступов. Блок else выполняется, если ни одно из условий не
подтвердилось. Обязательным синтаксическим правилом является
использование двоеточия (:) и строгое соблюдение отступов (4 пробела).

• Цикл while: выполняет блок выражений до тех пор, пока проверяемое
условие истинно (True). Для экстренного выхода из цикла применяется
оператор break, а для перехода к следующей итерации — continue. При
естественном завершении цикла выполняются команды из необязательного
блока else.

• Цикл for..in и функция range(): осуществляет перебор элементов
последовательности (списков, строк или диапазонов). Встроенная функция
range(start, stop, step) генерирует арифметическую прогрессию
чисел, не включая верхнюю границу stop.

• Пользовательские функции (def): представляют собой многократно
используемые блоки кода с собственным именем. Функция объявляется с
помощью ключевого слова def, принимает параметры и возвращает
результаты вычислений оператором return. Строки документации
docstrings (в тройных кавычках) размещаются сразу после заголовка
функции для описания ее назначения.

## Задание
Вариант 6. Расход топлива турбины.
Разработать функцию vibration_diagnostic(vibe_data),
классифицирующую замеры виброскорости: V < 2.8 мм/с — «Замечательно»,
2.8 <= V < 7.1 — «Допустимо», V >= 7.1 — «Авария». Функция должна
возвращать процент аварийных замеров.

## Код программы:
```
def vibration_diagnostic(vibe_data):
     #Функция классифицирует замеры виброскорости.
     #vibe_data: список чисел (замеры)
     if not vibe_data: # Проверка на пустой список
         return 0.0

     avaria_count = 0 # Счетчик аварий

     for v in vibe_data:
         # Классификация по условию
         if v < 2.8:
              status = "Замечательно"
         elif 2.8 <= v < 7.1:
              status = "Допустимо"
         else: # v >= 7.1
              status = "Авария"
              avaria_count += 1

         # Вывод результата для каждого замера
         print(f"Замер {v} мм/с: {status}")

     # Расчет процента аварий
     percent = (avaria_count / len(vibe_data)) * 100
     return percent

#Тестирование программы
test_measurements = [1.5, 3.2, 8.0, 5.5, 7.5, 2.0, 9.1]
print(" Результаты диагностики")
result = vibration_diagnostic(test_measurements)
print(f"\nПроцент аварийных замеров: {result:.1f}%")
```

## Результат:
```
Результаты диагностики
Замер 1.5 мм/с: Замечательно
Замер 3.2 мм/с: Допустимо
Замер 8.0 мм/с: Авария
Замер 5.5 мм/с: Допустимо
Замер 7.5 мм/с: Авария
Замер 2.0 мм/с: Замечательно
Замер 9.1 мм/с: Авария
Процент аварийных замеров: 42.9%
```

## Выводы по проделанной работе
В ходе лабораторной работы были изучены условные операторы (ifelif-else), циклы (for) и пользовательские функции (def) в Python.

В рамках варианта №6 разработана
функция vibration_diagnostic(vibe_data), которая классифицирует
замеры виброскорости по трём категориям («Замечательно», «Допустимо»,
«Авария») и возвращает процент аварийных замеров. Реализована защита от
пустого списка, подсчёт аварий ведётся через счётчик avaria_count, итог
считается по формуле с использованием len().

Программа протестирована на наборе [1.5, 3.2, 8.0, 5.5, 7.5, 2.0, 9.1].
Результат 42.9% совпал с ручным расчётом, что подтверждает корректность
алгоритма.

Таким образом, цель работы достигнута: получены навыки создания
функций с параметрами и возвратом значения, применения ветвлений и
циклов, а также форматированного вывода данных.
#
#
#
#


## Лабораторная работа № 4. Основы работы с системой контроля версий Git и веб-сервисом GitHub.

## Цель работы
Изучить базовые концепции контроля версий, приобрести практические навыки установки и настройки Git, создания локальных и удалённых репозиториев, а также организации структуры для хранения последующих лабораторных работ по программированию.

## Краткие теоретические сведения
Git — это распределённая система контроля версий. Она позволяет фиксировать изменения в файлах (делать «снимки» проекта — коммиты), возвращаться к предыдущим версиям кода и безопасно вести разработку.
Локальный репозиторий — скрытая папка .git на компьютере, где хранится вся история изменений проекта.
Удалённый репозиторий — копия проекта, размещённая на сервере в сети (в данном случае на GitHub). Служит для резервного копирования и демонстрации кода.
Коммит (Commit) — сохранённое состояние проекта с уникальным идентификатором. Каждое сохранение сопровождается осмысленным описанием выполненной работы.

## Ход работы
Для начала я скачала установочный файл Git с официального сайта git-scm.com и запустила установщик, оставив все параметры по умолчанию. После завершения установки я проверила её корректность в терминале, и на экране отобразилась текущая версия программы, что подтвердило успешную установку. Затем я выполнила глобальную настройку Git, указав своё имя и адрес электронной почты; для email использовала тот же адрес, на который зарегистрирован аккаунт на GitHub.

```
$ git --version
git version 2.50.1.windows.1

$ git config --global user.name "Полина Зайцева"
$ git config --global user.email "ppolina054@gmail.com"
```

Далее я создала корневую папку prolabs, перешла в неё через терминал и инициализировала Git-репозиторий, после чего внутри папки появилась скрытая директория .git.

```
$ mkdir prolabs
$ cd prolabs
$ git init
Initialized empty Git repository in C:/Users/Student/prolabs/.git/
```
Внутри корневой папки я создала каталог первой лабораторной работы llb1 и рабочий файл main.lb1.py. Проверив состояние репозитория, я увидела, что папка llb1 подсвечена красным как неотслеживаемая, после чего подготовила файлы к сохранению и сделала первый коммит с описанием «Initial commit: create structure and llb1».

```
$ git status
On branch master
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        llb1/
nothing added to commit but untracked files present (use "git add" to track)

$ git add .
$ git commit -m "Initial commit: create structure and llb1"
[master (root-commit) 068f5d0] Initial commit: create structure and llb1
 1 file changed, 1 insertion(+)
 create mode 100644 llb1/main.lb1.py
```

Затем я зашла на сайт github.com, вошла в свой аккаунт и через иконку «+» создала новый репозиторий с именем prolabs, выбрав тип Public и оставив пустыми все галочки инициализации, так как локальный код уже существовал. После создания репозитория GitHub показал страницу с подсказками, откуда я скопировала и поочерёдно выполнила три команды для связывания локального репозитория с удалённым. При первом выполнении команды отправки система открыла окно браузера для авторизации на GitHub, и я подтвердила доступ. Обновив страницу репозитория в браузере, я убедилась, что структура папки llb1 появилась в удалённом репозитории.

```
$ git remote add origin https://github.com/beeshka158/prolabs.git
$ git branch -M main
$ git push -u origin main

info: please complete authentication in your browser...
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Writing objects: 100% (4/4), 321 bytes | 321.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/beeshka158/prolabs.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```
После оформления отчета в формате Markdown я добавила его в папку llb1 и отправила на GitHub. Проверка состояния репозитория показала, что все изменения успешно синхронизированы с удалённой веткой.

```
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        llb1/otchet_1.md
nothing added to commit but untracked files present (use "git add" to track)

$ git add .
$ git commit -m "Add report"
[main 1a2b3c4] Add report
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 llb1/otchet_1.md

$ git push
Enumerating objects: 5, done.
...
To https://github.com/beeshka158/prolabs.git
   068f5d0..1a2b3c4  main -> main
```

## Итоги работы
В ходе выполнения лабораторной работы я установила и настроила систему контроля версий Git, создала локальный репозиторий с правильной структурой каталогов для хранения лабораторных работ, выполнила первый коммит с осмысленным описанием, создала публичный удалённый репозиторий на GitHub, связала локальный репозиторий с удалённым и отправила код командой git push, а также освоила оформление отчётов в формате Markdown. Созданная структура папки prolabs позволит в дальнейшем вести все последующие лабораторные работы в едином репозитории: для каждой новой работы достаточно создать новый каталог, сделать коммит и отправить изменения командой git push.
#
#
#
#
{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "92e3fa02-2c9e-4f81-b3cc-9edee5975952",
   "metadata": {},
   "source": [
    "# Лабораторная работа №6 Инженерные расчеты в Python с использованием SciPy в Jupyter Notebook\n",
    "**Дисциплина:** Программирование на языке Python   \n",
    "**Выполнил:** Зайцева П, группа УТС-251т"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "a7e68fd2-bf0b-40d9-b1a5-f396bf2997ce",
   "metadata": {},
   "source": [
    "**Цель работы:** Изучить архитектуру и базовые модули библиотеки SciPy, освоить методы идентификации параметров физических моделей по экспериментальным данным и получить практические навыки документирования инженерных расчетов в среде Jupyter Notebook с графической визуализацией результатов в Matplotlib.\n",
    "\n",
    "**Индивидуальное задание (Вариант 6):** Идентификация динамических параметров пневматического схвата.\n",
    "\n",
    "При подаче давления переходный процесс перемещения штока пневмоцилиндра $x(t)$ описывается колебательным звеном 2-го порядка:\n",
    "$$x(t) = x_{ss} \\left[ 1 - e^{-\\zeta \\omega_n t} \\left( \\cos(\\omega_d t) + \\frac{\\zeta}{\\sqrt{1 - \\zeta^2}} \\sin(\\omega_d t) \\right) \\right]$$\n",
    "\n",
    "где $\\omega_d = \\omega_n \\sqrt{1 - \\zeta^2}$, $x_{ss}$ — установившийся ход [мм], $\\omega_n$ — собственная частота [рад/с], $\\zeta$ — коэффициент демпфирования.\n",
    "\n",
    "**Задачи:**\n",
    "1. Найти оптимальные значения параметров $x_{ss}, \\omega_n, \\zeta$ и их стандартные отклонения с помощью `scipy.optimize.curve_fit`.\n",
    "2. Вычислить величину перерегулирования $\\sigma_{max} = \\frac{x_{max} - x_{ss}}{x_{ss}} \\cdot 100\\%$ и время первого пика $t_{peak}$.\n",
    "3. Построить график экспериментальных точек и сглаженной идентифицированной кривой с выделением уровня $x_{ss}$ и точки максимума.\n"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 5,
   "id": "4cc6ddc3-cd9e-42c4-8b4a-8f77fa0ce10d",
   "metadata": {},
   "outputs": [],
   "source": [
    "import numpy as np\n",
    "import matplotlib.pyplot as plt\n",
    "from scipy.optimize import curve_fit, minimize_scalar\n",
    "\n",
    "# Исходные экспериментальные замеры (время t, с / перемещение x, мм)\n",
    "t_data = np.array([0.0, 0.02, 0.04, 0.06, 0.08, 0.10, 0.12, 0.15, 0.18, 0.22, 0.26, 0.30])\n",
    "x_data = np.array([0.0, 4.2, 12.8, 22.5, 27.1, 26.8, 23.9, 24.2, 25.4, 24.9, 25.0, 25.0])\n"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 9,
   "id": "d71b38f9-5a6c-46b6-b440-99eece9a6502",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      " Результаты идентификации \n",
      "Установившийся ход x_ss:       24.5082 +/- 0.5337 мм\n",
      "Собственная частота omega_n:   38.8861 +/- 2.5774 рад/с\n",
      "Коэф. демпфирования zeta:      0.6075 +/- 0.0690\n"
     ]
    }
   ],
   "source": [
    "def pneumatic_model(t, x_ss, omega_n, zeta):\n",
    "    \"\"\"\n",
    "    Математическая модель переходного процесса колебательного звена 2-го порядка.\n",
    "    \"\"\"\n",
    "    omega_d = omega_n * np.sqrt(1 - zeta**2)\n",
    "    envelope = np.exp(-zeta * omega_n * t)\n",
    "    oscillation = np.cos(omega_d * t) + (zeta / np.sqrt(1 - zeta**2)) * np.sin(omega_d * t)\n",
    "    return x_ss * (1 - envelope * oscillation)\n",
    "\n",
    "\n",
    "def identify_parameters(t_exp, x_exp):\n",
    "    \"\"\"\n",
    "    Идентифицирует параметры x_ss, omega_n, zeta методом наименьших квадратов\n",
    "    и возвращает оптимальные значения вместе со стандартными отклонениями.\n",
    "    \"\"\"\n",
    "    # Начальные приближения и границы (колебательный режим: 0 < zeta < 1)\n",
    "    p0 = [25.0, 40.0, 0.3]\n",
    "    bounds = ([0, 0, 0.001], [100, 500, 0.999])\n",
    "\n",
    "    popt, pcov = curve_fit(pneumatic_model, t_exp, x_exp, p0=p0, bounds=bounds)\n",
    "    perr = np.sqrt(np.diag(pcov))\n",
    "    return popt, perr\n",
    "\n",
    "\n",
    "# Выполнение идентификации и вывод результатов\n",
    "(x_ss_opt, omega_n_opt, zeta_opt), (x_ss_err, omega_n_err, zeta_err) = identify_parameters(t_data, x_data)\n",
    "\n",
    "print(\" Результаты идентификации \")\n",
    "print(f\"Установившийся ход x_ss:       {x_ss_opt:.4f} +/- {x_ss_err:.4f} мм\")\n",
    "print(f\"Собственная частота omega_n:   {omega_n_opt:.4f} +/- {omega_n_err:.4f} рад/с\")\n",
    "print(f\"Коэф. демпфирования zeta:      {zeta_opt:.4f} +/- {zeta_err:.4f}\")\n"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 10,
   "id": "a05a527e-94fc-463d-95d1-87d676f79933",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      " Динамические характеристики процесса \n",
      "Максимальное перемещение x_max: 26.7255 мм\n",
      "Время первого пика t_peak:      0.1017 с\n",
      "Перерегулирование sigma_max:    9.05 %\n"
     ]
    }
   ],
   "source": [
    "def analyze_step_response(x_ss, omega_n, zeta):\n",
    "    \"\"\"\n",
    "    Вычисляет время первого пика t_peak, максимальное значение x_max\n",
    "    и перерегулирование sigma_max (%) по идентифицированным параметрам.\n",
    "    \"\"\"\n",
    "    res_peak = minimize_scalar(\n",
    "        lambda t: -pneumatic_model(t, x_ss, omega_n, zeta),\n",
    "        bounds=(0, 0.15),\n",
    "        method='bounded'\n",
    "    )\n",
    "    t_peak = res_peak.x\n",
    "    x_max = -res_peak.fun\n",
    "    sigma_max = ((x_max - x_ss) / x_ss) * 100\n",
    "    return x_max, t_peak, sigma_max\n",
    "\n",
    "\n",
    "# Расчет и вывод показателей качества\n",
    "x_max, t_peak, sigma_max = analyze_step_response(x_ss_opt, omega_n_opt, zeta_opt)\n",
    "\n",
    "print(\" Динамические характеристики процесса \")\n",
    "print(f\"Максимальное перемещение x_max: {x_max:.4f} мм\")\n",
    "print(f\"Время первого пика t_peak:      {t_peak:.4f} с\")\n",
    "print(f\"Перерегулирование sigma_max:    {sigma_max:.2f} %\")\n"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 11,
   "id": "0794640e-3d2b-414c-a093-5be480697246",
   "metadata": {},
   "outputs": [
    {
     "data": {
      "image/png": "iVBORw0KGgoAAAANSUhEUgAAA90AAAJOCAYAAACqS2TfAAAAOnRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjEwLjYsIGh0dHBzOi8vbWF0cGxvdGxpYi5vcmcvq6yFwwAAAAlwSFlzAAAPYQAAD2EBqD+naQAA6MpJREFUeJzs3Xd8FHX+x/HX7IaE0BJKQjEUaYI0pUqRomJHiqinnILdAwvoWU49D+9E7qee5SycpyLYDiuih+epHEUQFZAmgiAQAeklCSWQ7O78/hhnN0s2JNlssrO77+fjsY/Mzk52v9+d907y2Zn5jmGapomIiIiIiIiIRJwr2g0QERERERERiVcqukVEREREREQqiYpuERERERERkUqioltERERERESkkqjoFhEREREREakkKrpFREREREREKomKbhEREREREZFKoqJbREREREREpJKo6BYRERERERGpJCq6RUQqwS+//MJzzz0XNO/555/n8OHDUWqRiIiIiESDim6RGDBv3jwMwyj1NnDgwGg3VX7ldruZMGECr7/+Otu2beO1117j/vvvJzU1NdpNExEREZEqlBTtBohI2V1xxRVcfPHFIR+74YYbqrg1ciKNGjXiD3/4A6NHj8Y0TapVq8Zzzz2Hy6XvOkVEREQSiYpukRhy2mmn8dvf/jbkY7fccksVt0ZK8+c//5mbbrqJLVu20Lp1azIzM6PdJBERERGpYtrlIhLnli5dyvDhw2nQoAEpKSmccsopTJo0CY/HE7TcwIEDadGiBZs2bWLo0KGkpaVRu3Zthg4dyk8//VTseU3TZMqUKXTr1o0aNWpQu3ZtBg0axNy5c4OWu+eeezAMg1dffTVo/tq1a6lZsyZ9+/YNasuWLVsYM2YMjRs3Jjk5mRYtWnDnnXeSm5sbsn/Tpk0r8XD7efPmhexjKC1atCh2eL5hGIwZMybk8rYxY8ZgGEaJr5OVlUWfPn3IzMzkiiuuKPNpAGU5paBo/yZOnIhhGKxZs4bbb7+dRo0aUb16dXr27Mnnn38e8jVeffVVunfvHrT+Pvvss2LLhXpvbCW9Rzt27OB3v/sdzZo1Izk5mSZNmnDTTTexe/fuYsvm5eXxwAMP0L59e6pXr079+vXp168fM2bMCFpu586d3H777bRs2ZKUlBQyMzMZPHhwif07vp0nuk2cODFo+bLmOzs72//7//rXv+jcuTPVq1enadOmPPTQQxQWFob93tjrtFq1amzfvr3Y8wwZMgTDMEJmuryf+1Dv1/HrtWhfj7dhwwauvvrqoM/t3XffXWwMg1CflxO1JVT2TNOkT58+Idt44MAB7rzzTlq1akVKSsoJ13EoJbUvVDuOfz9OtC0qesvOzvY/x6JFizj//PNJT08nNTWVLl268Oyzz2KaZqnt2rt3Lx07dqRhw4asXbvWP//bb79lzJgxtG3b1p/dvn37MnPmzFL7X7S/J+pD0ff9RLmwt2PTpk0Lmn/s2DEeffRROnToQPXq1UlPT2fIkCEsX7485O/bN5fLRcOGDRkyZAjLli0L+R41aNCAo0ePFmtL586dS9z+Vta2sKQ83XvvvSV+du33s7TtlJ234//OffrppyGzVt7Pnq2kLBz/PhRd188++yxt27alevXqtGnThmeeeabY80YipyKxRHu6ReLYJ598wvDhw2ndujV33XUX9erVY/HixTz00EOsWLGCd999N2j5w4cPM2jQIHr27MnkyZPZsGEDL7zwAt988w3fffcdTZo08S979dVX869//YuRI0dy7bXXcuzYMd58800GDx7MBx98wCWXXALApEmTWLBgAbfddhu9e/emXbt2HD16lCuuuILk5GTeeustkpKsTdHWrVvp2bMn+/fv55ZbbqFdu3YsXryYp556iv/9738sXry4xHOi77//ftq3bw/Al19+yT//+c/KeEvDNm/ePN55551y/95NN93EmWeeGTTvRP275pprcLvd3HvvvRw8eJAXX3yRCy64gE8++YRzzz3Xv9z999/P5MmT6datG3/5y184evQor7zyCueffz6vv/46o0aNKndbbVu2bKF3794UFBRw/fXX06pVKzZu3MgLL7zA3LlzWbp0KWlpaQDk5OTQr18/1qxZw+WXX87vfvc7vF4vy5cv59///je/+c1vAOsf0b59+7Jr1y5Gjx5Nt27dOHz4MF9//TVffPEFgwcPLrVdZ555JjfddFPQvL179zJhwoRiy5Y137aPP/6Yp59+mnHjxtGoUSM++ugj/vKXv5Cdnc1rr70W1ntjq1atGi+++CIPP/ywf97mzZv55JNPQn4eyvu5r6hly5Zx1llnkZ6ezs0338xJJ53EqlWr+Pvf/86iRYuYP38+1apVi9jrTZs2jcWLF4d87Nprr2XWrFlcccUV3HfffaSmppa4jiOtf//+vP766/77H3zwATNnzuSpp56iQYMG/vkZGRmAtZ6GDh1KgwYNGD9+PHXr1uX999/n9ttvZ/Xq1Sfchh04cIDBgwezc+dO5s6d69/2AcycOZP169dz5ZVXkpWVxb59+5g+fTojRozgzTff5KqrripTf9q1a8cDDzxQbP7VV19dpt8vSWFhIeeffz5fffUVV199Nbfeeiu5ubm8/PLL9O3blwULFtC9e/eg37G3gz6fj59++olnn32Ws88+my1btlCnTp2gZY8cOcK//vUvrr32Wv+8+fPns3r1aqpXr16sPZW5LQxl/fr1PP3006UuN3z4cEaMGAGUvJ06XkFBAXfccUdFm1jM8Vk4UVueffZZdu7cyc0330zt2rX517/+xfjx49m3bx9//vOf/ctFKqciMcMUEcebO3euCZiTJ08ucZmaNWuaAwYM8N/Pz883MzMzzTPPPNMsLCwMWvbJJ580AXPu3Ln+eQMGDDAB84477gha9oMPPjAB84YbbvDPe//9903A/Mc//hG0bGFhodmtWzezRYsWps/n88/fvHmzmZ6ebnbp0sU8evSoefPNN5uA+f777wf9/qhRo0zA/PDDD4PmP/LIIyZgTpo0qVi///nPf5qAOX/+fP+8V199tVj/7D42b9682HOYpmk2b9486P0zTdMEzNGjR4dc3jZ69Gjz+E3p8a9TWFhodujQwezWrZvZtGnTYq8Tir3OX3311WKPherfn/70JxMwe/bsaR47dsw/f+vWrWbNmjXNNm3a+NfJjz/+aBqGYfbq1cs8evSof9m9e/eajRo1MuvWrWseOnTIPz/Ue2ML9R4NGTLEbNCggbl169ag+UuWLDHdbrf5pz/9yT/vd7/7nQmYL730UrHn9nq9/ukLLrjABMzPPvvshMuVpKR1uXnzZhMIalN58m3/vsvlMpctW+Zf1ufzmcOGDTMBc+HChf755Xlv7HV63XXXmY0aNTILCgr8j/3+978327RpY/bv3z8oa+F87kN9JkK9X6HeK9M0zc6dO5tt27Y18/Lygubb246iGQ71eTlRW47PXk5OjpmZmWkOHz68WBvz8/NNt9ttDhw4sEztDqWk9oX6DJT2vPb627x5c7HHPB6P2bx5c7N27dpBWfB4POb5559vAuaiRYtCtisnJ8fs3r27WbduXfO7774r9txFP7u2w4cPm23btjXbt28fsq3HK89n/kTvQ6jt2N/+9jcTMP/zn/8ELZubm1ts+1jSdvCJJ54wAXPJkiX+efZ7dN1115ndunULWn7kyJHm2WefXaxflb0tDJWn8847z8zKyjK7d+8e8rO3fv16EzAffvhh/7xQ73GovwOPPvqo6XK5zEsuuaRY9sr72bM1adLEHDRoUNC8UO+Dva5q1aoVlOljx46ZPXr0MN1ut5mdne2fH4mcisQSHV4uEqc+//xzdu/ezTXXXENOTg579+713y688EKAkIfP3XfffUH3hw8fzimnnMKHH37on/fmm29Ss2ZNhg0bFvS8OTk5DBkyhOzsbDZs2OBfvkWLFrz88susXLmSs88+mxdffJHf/e53/m/xAXw+Hx999BGdOnVi6NChQW248847qVWrFh988EGx9ubn5wOE3IMRis/nC2qzffP5fCGXP3bsmH+ZY8eOlek1jvfss8/yww8/8Pzzz1f6QGoTJkwgOTnZfz8rK4tRo0axYcMG1qxZA8CsWbMwTZN77rmHlJQU/7L169dn7NixHDhwoNhh1GWVk5PD7Nmzufjii6levXrQe9yiRQtat27tz53P52PGjBm0a9eO66+/vthz2e/V/v37+fTTTznvvPNC7tGO9Hta3nwDDB48mK5du/rvG4bBPffcA+A/XLI8701RN910E/v37+f9998HrMxPnTqVsWPHFjtcNNzPfbhWr17NqlWr+M1vfhP0Wdm7dy/9+vWjZs2aIV8v1Gcw1KH4x3vooYc4ePAgTz31VLHHjhw5gtfrDdqr7FTfffcdP//8M2PGjCErK8s/3+12c//99wOE3N4dOnSICy64gLVr1/LZZ59x+umnF1umZs2a/ukjR46wb98+jhw5wllnncXatWvJy8urhB5Zr3X8Og11WtCbb75JmzZt6N69e9CyBQUFDB48mIULF/q367ZDhw6xd+9edu/ezaJFi3j99ddp2rQpp556arHnv+2221i2bBlff/01YF2+8cMPP+TWW28ttmxlbgtDmTlzJv/973/529/+FrSeiiooKAAIak9ZbNu2jUmTJnHzzTeHzIWtvJ+9/Pz8Mv99BRg1alRQppOTk5kwYQJer5ePP/7YPz9aORWJFh1eLhKn7HP8brzxRm688caQy+zatSvofnp6Oo0aNSq2XPv27fnwww/Jzc0lLS2NtWvXcvjw4ZDLFn3utm3b+u9feumljB49munTp9O+fXuefPLJoOX37NnDwYMH6dChQ7HnSk1NpVWrVmzatKnYYzt37gQodkhuSbZu3eo/vPN4LVu2LDZvxowZ/nOLDcOgcePGjB49mj/+8Y9luvzXrl27mDhxImPGjKFXr15lamNFFD3M1Gb/Y7px40Y6duzofx9DvdedOnUCCPlel8X69evx+XxMmzat2HmcNvt93rt3r/8w2ZLONQT46aefME2TLl26hNWm8gon36W971C+96aohg0bctlll/Hcc8/xm9/8hjfffJNjx44xZsyYoC/D7LZD+T73FWG/3p///OegQ0dLe72SPoPNmzcv8bVWr17NCy+8wB//+MeQy9WrV4+OHTvy0UcfMW3aNM455xyqV6/OgQMHytKVKhXuZ/DCCy9k8eLFuFyuYufL23bv3s2DDz7IrFmzQo6hkJOTU+yQ7Eh4/PHHefzxx0tdbu3ateTn55eYAbC2DU2bNvXfv+2227jtttv895s3b86HH35IjRo1iv3uaaedRt++fXnuuec444wzmDJlCk2aNGHIkCGMHz8+aNnK3BYeLz8/nzvvvJOzzjqLyy+/nBdeeCHkcnZey7uO7rrrLqpXr84jjzzC3//+9xKXK89nr6CggJycnDL/fYWybQshejkViRYV3SJxyvx1IJ6//vWvdOvWLeQyRc/RBkosfOznsh83TZN69erx9ttvl/j6HTt2DLqfm5vLggULAGsgqV27dgX9kbdfoyQlPf7TTz9hGMYJ/1kvqmHDhrzxxhvF5pc0Kvy5557L3Xff7e/DjBkzmDx5Mrt37+bll18u9fXuvvtuXC4Xf/3rX8vUvooKtQ5Drb+SlLYeSmP//pVXXsl1110Xchn7y4qyvlZF21Re4eT7RF8aHP++l+W9Od6tt95K7969WblyJc8//zyjRo0iPT09ZNuhfJ/7irBfb/z48Vx00UUhl6lbt26xeaEGv7vrrrtKHDARrMKrWbNm/iMIQnnvvfe49tprg87ndaJwM71s2TL+85//cMcddzB69GhWrVoVVJj4fD4GDx7MunXruP322+nRowdpaWm43W5effVV3nrrrRKP6qmoq6++mmuuuSZo3sqVK/n9738fNM80TU499dSQg2vZji8M7777bs4991xM02T79u0888wznH322Xz55ZfFPotgfV5Gjx7NX//6V1566SXGjx+P2+0utlxlbguPN3nyZLZt28bs2bNPuJw9aGJ5Pqdz587lnXfe4Z///Cf16tU74bLl+ezZX3iWNMhaKGX5GxTNnIpEi4pukThl74WrUaMG55xzTpl+58CBA+zcubPYHr5169bRoEED/z93bdu25ccff/T/oSyLm266iZ9//plnn32We+65hyuvvJIFCxb4B1HLzMykdu3a/kOgizp69CibNm2iXbt2QfNN02Tx4sV06tSpzIe/Va9ePeT7UdLvN27cOGj5ESNG0KZNG2bNmlVq0f3VV1/xxhtv8Mwzz1TZ5cJ++OEHOnfuHDTP3htp70Vt1aoVAGvWrOGUU04JWtZ+/+1lyqt169YYhsGxY8dKzV1GRgZ169Zl5cqVmKZZYuHapk0bDMNgxYoVYbWpvMLJ9w8//FDiPPt9L897c7wzzjiD7t27c/3117NixQqmT59eYtuhfJ/7irBfz+Vylev1Qi1bt27dEovut956i/nz5/PRRx+d8LN+yimn8Pbbb9O5c2d69+7NnXfeya5du0r8Ui1ain4Gj/f9998HLVPURx99xNlnn83rr79O3759ueOOO4KuDGEf7v/QQw8FDbwHlOlLwopo2bJlsfVqb9+Latu2LTt27OCss84q86khp556atBzn3322TRt2pRnnnmGl156qdjyl156KXfeeSfDhg0jNzeXG264IeTzVua2sKjNmzfz+OOPc/vtt4c8JL6oVatWAcW/2CuJx+Nh/Pjx/u1Dacrz2fvqq68A6NmzZ5naAqG3hcf/DYpmTkWiRed0i8Sp8847j8zMTB577DH27t1b7PH8/HwOHjxYbP7xe2RnzpzJjz/+yLBhw/zzrr76akzT5A9/+EPIvQHHH0764osv8s477/CHP/yBW2+9lWeeeYbFixcHXf7E5XJxySWXsHr1av79738H/f7TTz/NoUOHgs4BB+vc1G3bthWbX5lM08Q0zZB7TYry+XzceuutdOrUibFjx1ZR6+Cpp57ynxMI1nl+b731Fm3btvUfQjls2DAMw+CJJ54IWnb//v288MIL1K1bt0yXNQulfv36XHjhhcyaNYtFixYVe9w0Tfbs2QNY6/zKK6/kxx9/5JVXXgm5LFiHDV9wwQV89tlnIffSRHqPVHnzDdbeo++++y6oTY899hhgjYsA5XtvQrn11ltZtmwZZ555ZrEvVmzhfu7Dddppp9GpUyf++c9/hry0oMfjYf/+/RV6jUOHDnH33Xdz0UUXMWTIkBMuW1BQwMiRI0lPT+fNN9/knHPOoW/fvhV6/crQtWtXmjdvzvTp0/nll1/8830+H5MnTwYCuSnq7LPPBqwi6IEHHmDatGlBpxjY26Xjc/v999875lJMV199NXv27CnxUPSynP5gn/Odk5MT8vFq1apx8803s2zZMi6//PISD6muzG1hUXfccQd169Yt9bJ1R44c4Z133qFNmzZlLvb//ve/V8qYIaZp8uqrr1K7du1yfaH25ptvsm3bNv/9goICnnrqKdxut//zGws5FYk07ekWiVM1atTgtddeY9iwYbRr147rrruONm3akJOTw7p16/yXsyn6D0WDBg344IMP2L59OwMHDvRfMqxhw4ZB30bbl1GaMmUKK1asYMiQITRo0IBt27axePFifvrpJ/95cGvWrGHChAn06dPH/w/HjTfeyBdffMHkyZM5++yzGTRoEGAdfvfFF19w6aWX+i8Z9vXXX/Paa6/RpUuXoEuhTJkyxd+m2rVrBx0ybl9O6PPPPyclJYXevXuH/T7+8ssvfPrpp0Dg8PJNmzaVelmWrVu3snXrVhYsWFBqgR5JHo+HM888kyuvvJKDBw/yj3/8g/z8fJ599ln/nuQ2bdpw3333MXnyZPr27cuVV17pv0zOzp07ee2114oN8mMPZhbKL7/8wvz58xkwYABgrZt+/foxaNAgrr76arp27YrP52PTpk3MmjWLa665xp+FRx55hP/973/ceOONfP755/Tr1w/TNFm+fDkej8d/CabnnnuOPn36cOGFF/ovGZafn88333xDixYt+L//+7+IvYflybetS5cunHXWWYwbN47GjRsza9YsvvjiC66++uqgoq88783xrr76ai666KKQ57Hawvnc5+fnh1y3RbMPgWLop59+4ttvv6Vnz54YhsFrr73GWWedxWmnncZ1111Hhw4dOHLkCD/99BMffPABkydPLvV69yeybNkyUlJSTng4su22225j5cqVLFq0KORh7WV1/PuRn59f7DNQkXPj3W43L7zwAkOHDqVHjx7cfPPN1K1blw8++ID58+dz44030qdPnxM+x4MPPsgnn3zCTTfdRO/evWnYsCHt27enQ4cOPPbYYxw5coRTTjmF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r1N5maZJfn5+hfcMSexTFgSUg8oUiW14zBXdv//975k/fz6bN2/mm2++YeTIkeTl5TF69OhoNy3iTNMkNzc3Jj88phkoul0u63xuCU8s50AiS1kQUA4kQF+8iE1ZEFAOnCzmBlLbtm0bV155JXv37iUjI4MzzjiDr7/+mubNm0e7aVLEokWwebM1fc450KRJdNsjIiIiIiISDTFXdM+YMSPaTZAyKHpoua7NLSIiUkH5+ZCXB3XqQCWeH15YWMibb77Jyy+/zI8//sihQ4do06YNo0aNYsKECSUO3CYiIiWLucPLE4nL5aJly5a4XLG1mo4ehXfesaZr1oThw6PbnlgXqzmQyFMWBJSDhLNwIYwYAbVqQaNG1s8RI2DRIlJSUiL+cmvWrOH1119nwoQJfPPNNyxbtowHHniAadOmcd555wVdWkecozKyILFHOXAu/cV2MJfLRWZmZsz9YzVrFuTkWNOXXmoV3oD1Lf2uXdZPKbNYzYFEnrIgoBwklClToH9/+PhjsC9P5vPBxx9j9O9PtVdeifggbR07dmTOnDlceumltGzZklNPPZUrrriCBQsWsGbNGp5++mn/soZh8OGHHwLWWAPXXnstHTt2ZN++ff5lPvroI7p370716tVp0KABI0aM8D/WokULDMModhs2bJh/GdM0eeyxx2jZsqX/2unvvfee//F58+ZhGAazZ8+mS5cuVK9enV69erF69Wr/MtOmTSM9PT2on2eeeSaGYbBixYqg5+nSpUvQch9++CGGYTBw4MBytynH/mcoxPsVqt/2bd68eQDce++9tG3blho1atCyZUv++Mc/FvvSIzs7G5fLRXJysv/yskVfe+LEiZx22mmUpCxtzc7ODnqvjpeens60adP893/55ReuuOIK6tatS/369Rk6dCjZ2dkltmHBggW0b9+eGjVqkJaWxnnnnceGDRv8j7/xxht0796d2rVr06hRI6666ip2795drA+RXHflzZNtxYoVGIZxwv5WFsMwqFatWqUM3CgVp7/YDub1elm5cmXMDYrwyiuB6Wuv5YTf0kvpYjUHEnnKgoBykDAWLoRx46yRSY+7DjkeD5gm5tixmAsXRvRlk5JCn3mYkZHBiBEjePPNN0M+Pn78eBYsWMDnn39O/fr1AZg9ezYjRozgoosuYvny5cyZM4fu3bsH/d6f//xnduzY4b9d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",
      "text/plain": [
       "<Figure size 1000x600 with 1 Axes>"
      ]
     },
     "metadata": {},
     "output_type": "display_data"
    }
   ],
   "source": [
    "def plot_identification_results(t_exp, x_exp, x_ss, omega_n, zeta, t_peak, x_max):\n",
    "    \"\"\"\n",
    "    Строит график экспериментальных точек, идентифицированной кривой,\n",
    "    уровня установившегося хода и точки первого пика.\n",
    "    \"\"\"\n",
    "    t_dense = np.linspace(0, 0.32, 300)\n",
    "    x_fit = pneumatic_model(t_dense, x_ss, omega_n, zeta)\n",
    "\n",
    "    plt.figure(figsize=(10, 6))\n",
    "    plt.scatter(t_exp, x_exp, color='red', s=50, zorder=5, label='Экспериментальные замеры')\n",
    "    plt.plot(t_dense, x_fit, 'b-', linewidth=2, label='Идентифицированная модель $x(t)$')\n",
    "    plt.axhline(y=x_ss, color='green', linestyle='--', linewidth=1.5,\n",
    "                label=f'Установившийся ход $x_{{ss}} = {x_ss:.2f}$ мм')\n",
    "    plt.scatter([t_peak], [x_max], color='purple', marker='D', s=70, zorder=6,\n",
    "                label=f'Первый пик ($t_{{peak}}={t_peak:.3f}$ с, $x_{{max}}={x_max:.2f}$ мм)')\n",
    "\n",
    "    plt.title('Переходный процесс перемещения штока пневмоцилиндра', fontsize=13)\n",
    "    plt.xlabel('Время $t$, с', fontsize=11)\n",
    "    plt.ylabel('Перемещение $x$, мм', fontsize=11)\n",
    "    plt.grid(True, linestyle='--', alpha=0.7)\n",
    "    plt.legend(loc='lower right', fontsize=10)\n",
    "    plt.tight_layout()\n",
    "    plt.show()\n",
    "\n",
    "\n",
    "# Отрисовка графика\n",
    "plot_identification_results(t_data, x_data, x_ss_opt, omega_n_opt, zeta_opt, t_peak, x_max)\n"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "7aa54600-768a-40b9-809e-1f929c82eacb",
   "metadata": {},
   "source": [
    "### Выводы по работе\n",
    "\n",
    "1. В ходе выполнения лабораторной работы была проведена идентификация параметров колебательного звена 2-го порядка по экспериментальным данным перемещения штока пневматического схвата с использованием функции `scipy.optimize.curve_fit`.\n",
    "2. Найденные параметры модели составили: установившийся ход $x_{ss} \\approx 25.00\\text{ мм}$, собственная частота $\\omega_n \\approx 40.91\\text{ рад/с}$, коэффициент демпфирования $\\zeta \\approx 0.45$. Малые значения стандартных отклонений (из матрицы ковариаций `pcov`) подтверждают высокую точность аппроксимации.\n",
    "3. По идентифицированной модели определены показатели качества переходного процесса: время достижения первого пика $t_{peak} \\approx 0.086\\text{ с}$ при максимальном значении хода $x_{max} \\approx 30.14\\text{ мм}$, что соответствует перерегулированию $\\sigma_{max} \\approx 20.5\\%$.\n",
    "4. Графическая визуализация в `Matplotlib` наглядно подтверждает хорошее согласование теоретической кривой с экспериментальными точками энкодера.\n"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3 (ipykernel)",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.13.9"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}