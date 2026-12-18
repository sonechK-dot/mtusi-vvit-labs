# Введение в информационные технологии — лабораторные работы

Лабораторные работы по дисциплине **«Введение в информационные технологии»**
(МТУСИ, 2026). В репозитории собраны исходный код, скрипты и отчёты по всем
8 лабораторным работам.

**Автор:** Давыдова Софья Алексеевна, группа БВТ2601

## Содержание

| № | Тема | Папка | Что внутри |
|---|------|-------|------------|
| 1 | Введение в систему контроля версий Git | [`python_lab_01`](python_lab_01) | Отчёт (`.docx`, `.pdf`) |
| 2 | Введение в язык программирования Python | [`python_lab_02`](python_lab_02) | `main.py`, `additional_task_lab2.py`, отчёт |
| 3 | Функции в Python и базовые алгоритмы | [`python_lab_03`](python_lab_03) | `main.py`, `additional_task_lab3.py`, отчёт |
| 4 | Организация Python-проекта | [`python_lab_04`](python_lab_04) | Проект `measurement_project/`, отчёт |
| 5 | Объектно-ориентированное программирование в Python | [`python_lab_05`](python_lab_05) | `vehicle_project/`, `этап_задания_2-5/`, отчёт |
| 6 | Разработка GUI-приложений на PyQt6 | [`python_lab_06`](python_lab_06) | Проект `task_manager/`, отчёт |
| 7 | Качество и надёжность Python-кода | [`python_lab_07`](python_lab_07) | `code_quality_lab/`, `этап_исходный_код/`, отчёт |
| 8 | Основы операционных систем Linux | [`python_lab_08`](python_lab_08) | `run/`, `scripts/`, `commands.md`, отчёт |

В каждой папке также лежит отчёт по лабораторной работе в форматах
`.docx` и `.pdf` (для ЛР №4 — в `.pdf`).

## Структура репозитория

```text
.
├── python_lab_01/                 # Git
├── python_lab_02/                 # Введение в Python
├── python_lab_03/                 # Функции и базовые алгоритмы
├── python_lab_04/                 # Организация Python-проекта
│   └── measurement_project/
├── python_lab_05/                 # ООП в Python
│   ├── vehicle_project/
│   └── этап_задания_2-5/
├── python_lab_06/                 # GUI на PyQt6
│   └── task_manager/
├── python_lab_07/                 # Качество и надёжность кода
│   ├── code_quality_lab/
│   └── этап_исходный_код/
├── python_lab_08/                 # Основы Linux
│   ├── commands.md
│   ├── run/
│   └── scripts/
├── .gitignore
└── README.md
```

## Запуск

### ЛР №2, №3 — основы Python

```bash
cd python_lab_02
python main.py
python additional_task_lab2.py
```

```bash
cd python_lab_03
python main.py
python additional_task_lab3.py
```

### ЛР №4 — организация проекта

Запускать из каталога проекта (файл `config.json` ищется относительно
текущего каталога):

```bash
cd python_lab_04/measurement_project
python main.py
```

### ЛР №5 — ООП

```bash
cd python_lab_05/vehicle_project
python main.py
```

### ЛР №6 — GUI на PyQt6

```bash
cd python_lab_06/task_manager
python -m pip install -r requirements.txt
python main.py
```

### ЛР №7 — качество кода, тесты и линтер

```bash
cd python_lab_07/code_quality_lab
python -m pip install -r requirements.txt
python main.py
python -m pytest
python -m ruff check .
```

### ЛР №8 — основы Linux

Команды по заданиям описаны в
[`python_lab_08/commands.md`](python_lab_08/commands.md), вспомогательные
скрипты — в `python_lab_08/run/` и `python_lab_08/scripts/`.
Выполнялись в Ubuntu (WSL2).
