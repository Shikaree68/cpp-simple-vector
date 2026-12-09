<p align="center"><sub><b>Русский</b> · <a href="#english">English</a></sub></p>

# cpp-simple-vector

[![CI](https://github.com/Shikaree68/cpp-simple-vector/actions/workflows/ci.yml/badge.svg)](https://github.com/Shikaree68/cpp-simple-vector/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Учебная реализация динамического массива `SimpleVector<T>` без
`std::vector`: собственное управление памятью, capacity, reserve, resize,
insert/erase, итераторы и поддержка move-only типов.

## Возможности

- Владеющий указатель `ArrayPtr<T>` с корректным освобождением памяти.
- Конструкторы: размер, размер со значением, `initializer_list`, `Reserve`.
- `GetSize`, `GetCapacity`, `IsEmpty`, `Clear`, `Resize`, `Reserve`.
- `PushBack`, `PopBack`, `Insert`, `Erase`, `At`, `operator[]`.
- Итераторы и range-based for, сравнение, копирование и перемещение.
- Тесты на граничные случаи: пустой вектор, reserve, вставка, удаление,
  перемещение и объекты без копирования.

## Сборка и тесты

```bash
cd simple-vector
g++ -std=c++17 -Wall -Wextra -pedantic main.cpp -o simple_vector_tests
./simple_vector_tests
```

Тесты построены на `assert`; при успехе программа печатает `Done!`.

## Структура

- `simple-vector/array_ptr.h` — владеющий указатель на массив.
- `simple-vector/simple_vector.h` — `SimpleVector<T>`.
- `simple-vector/main.cpp` — тесты.

## English

A study implementation of a dynamic array: `ArrayPtr<T>` ownership, capacity
management, `Reserve`, `Resize`, `PushBack`, `PopBack`, `Insert`, `Erase`,
iterators and move-only element support. Build the assert-based tests with
`cd simple-vector && g++ -std=c++17 main.cpp -o simple_vector_tests`.

## Лицензия

MIT — см. [LICENSE](LICENSE).
