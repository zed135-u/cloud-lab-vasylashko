# Аналіз обліку робочого часу IT-команди (Team Time Tracking)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zed135-u/cloud-lab-vasylashko/blob/main/notebooks/lab_ai_cloud_vasylashko.ipynb)

## Опис проєкту
Навчальний проєкт у межах лабораторної роботи № 11 з дисципліни «Хмарні технології».  
Мета: дослідження розподілу трудовитрат інженерної команди над проєктами за типами активностей за допомогою хмарного середовища Google Colab, бібліотек обробки даних `pandas` та візуалізації `matplotlib`, з інтеграцією інструментів AI (Google NotebookLM).

## Структура репозиторію
- `notebooks/` — Jupyter Notebook (`lab_ai_cloud_vasylashko.ipynb`) з повним аналітичним кодом та журналом контролю AI.
- `data/` — навчальний синтетичний набір даних `time_tracking.csv` (32 записи, 5 параметрів).
- `docs/` — графічні матеріали та згенерована діаграма `chart.png`.

## Як запустити
1. Натисніть кнопку **Open in Colab** вище або перейдіть за прямим посиланням на блокнот.
2. У верхньому меню Colab оберіть: `Специфікація середовища (Runtime) -> Виконати все (Run all)`.
3. Дані автоматично завантажуються з репозиторію за прямим Raw URL.

## Дані
Набір даних містить 32 записи за 4 робочі тижні (`W01`–`W04`) за 5 ключовими атрибутами:
- `member` — розробник/учасник команди (`Bohdan`, `Arsen`, `Olena`, `Dmytro`, `Iryna`);
- `activity` — вид діяльності (`Development`, `Testing`, `Bugfixing`, `Code Review`, `Documentation`, `Deployment`);
- `hours` — витрачений час у годинах;
- `week` — робочий тиждень;
- `project` — назва модуля/підсистеми (`Auth Service`, `Billing API`, `Mobile App`, `Cloud Deploy`).

## Результати
Розподіл сумарного витраченого часу команди за основними видами діяльності представлено на діаграмі:

![Розподіл робочого часу](docs/chart.png)

## Автор
- **Студент:** Василашко Богдан 
- **Група:** ІС-25-01/26-02
- **Варіант:** 17
