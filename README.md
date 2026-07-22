# ⚡ Лабораторная работа №2: Стандартная многопоточность C++11 (`std::thread`)

<div align="center">

![C++11](https://img.shields.io/badge/C%2B%2B-11-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Threads](https://img.shields.io/badge/std%3A%3Athread-Concurrency-008080?style=for-the-badge)
![BSU](https://img.shields.io/badge/ВГУ-ПММ-0055A5?style=for-the-badge)

*Переход от платформа-зависимого WinAPI к стандартизированной модели многопоточного программирования языка **C++11**.*

</div>

---

## 📌 Описание проекта
Вторая лабораторная работа по дисциплине **"Параллельное программирование"** (ПММ ВГУ). Демонстрирует перенос управления потоками с системных функций ОС на современный кроссплатформенный стандарт C++11.

---

## 🎯 Сравнение с WinAPI
В отличие от использования `_beginthreadex` и низкоуровневых дескрипторов `HANDLE`:
1. Создание потоков выполняется через объект `std::thread`.
2. Передача параметров по ссылке осуществляется с помощью обертки `std::ref`.
3. Синхронизация и ожидание завершения потоков выполняются вызовом метода `.join()`.
4. Идентификация потоков осуществляется с помощью `std::this_thread::get_id()`.

---

## 💻 Пример работы программы

```text
--- Non-parallel ---
Result: 14

--- Parallel (std::thread) ---
Master Thread ID: 14032
Thread ID: 9412 | processes range [0, 27) | and found 4 elements.
Thread ID: 8816 | processes range [27, 54) | and found 3 elements.
Thread ID: 7720 | processes range [54, 81) | and found 3 elements.
Thread ID: 14032 | processes range [81, 110) | and found 4 elements.

Aggregated result: 14

================================
Final comparison:
Non-parallel result = 14
Parallel result     = 14
================================
```

---

<div align="center">
  <sub>Разработано в рамках курса "Параллельное программирование" на факультете ПММ ВГУ.</sub>
</div>
