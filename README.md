# 📊 Financial Report Analysis — Яндекс (YDEX)

Проект для портфолио **Data Analyst**. Анализ публичной финансовой отчётности компании Яндекс (МСФО) за 2021–2025 годы.

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![Pandas](https://img.shields.io/badge/pandas-2.0+-green.svg)](https://pandas.pydata.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org)

---

## 🎯 Цель проекта

Показать навыки:
- Работы с финансовыми данными
- Расчёта ключевых метрик (P/E, ROE, ROA, маржи, CAGR)
- Визуализации динамики показателей
- Формулирования бизнес-выводов на основе данных

Идеально подходит для демонстрации на собеседовании на позицию **Data Analyst / Junior Financial Analyst**.

---

## 📁 Структура проекта

```
financial-report-analysis/
├── README.md
├── requirements.txt
├── data/
│   ├── yandex_financials.csv          # Исходные данные
│   ├── yandex_financials_enriched.csv # Данные + рассчитанные YoY
│   └── yandex_summary.xlsx            # Сводная таблица (генерируется)
├── images/                            # Графики (генерируются notebook'ом)
│   ├── revenue_profit.png
│   ├── ebitda_op.png
│   ├── margins.png
│   ├── roe_roa.png
│   ├── multiples.png
│   ├── cap_balance.png
│   └── correlation.png
└── notebooks/
    └── financial_analysis.ipynb       # Основной анализ
```

---

## 🚀 Как запустить

### 1. Клонировать репозиторий
```bash
git clone https://github.com/<твой-username>/financial-report-analysis.git
cd financial-report-analysis
```

### 2. Создать виртуальное окружение (рекомендуется)
```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
# или
venv\Scripts\activate      # Windows
```

### 3. Установить зависимости
```bash
pip install -r requirements.txt
```

### 4. Запустить Jupyter
```bash
jupyter notebook notebooks/financial_analysis.ipynb
```

Или через JupyterLab / VS Code.

---

## 📈 Что анализируется

| Метрика | Описание |
|---------|----------|
| **Выручка** | Динамика и CAGR |
| **Чистая прибыль / EBITDA** | Рост и маржинальность |
| **ROE / ROA** | Эффективность капитала и активов |
| **P/E, P/S, EV/EBITDA** | Мультипликаторы оценки |
| **Баланс** | Долг, кэш, собственный капитал |
| **Корреляции** | Связи между показателями |

### Ключевые выводы (спойлер)
- CAGR выручки 2021–2025 ≈ **42%**
- ROE вырос с ~3% до **40%+**
- P/E нормализовался с 200+ до **~13x**
- Компания перешла к **прибыльному росту**

---

## 🛠 Стек технологий

- **Python 3.10+**
- **pandas** — обработка данных
- **matplotlib + seaborn** — визуализация
- **Jupyter Notebook** — интерактивный анализ
- **openpyxl** — экспорт в Excel

---

## 📌 Источники данных

Данные агрегированы на основе:
- Официальной отчётности Яндекса (МСФО)
- [smart-lab.ru](https://smart-lab.ru/q/YDEX/f/y/)
- Публичных материалов для инвесторов

> ⚠️ Данные носят демонстрационный характер. Для реальных инвестиционных решений используйте первоисточники.

---

## ✨ Возможные улучшения

- [ ] Квартальные данные
- [ ] Сравнение с peer-группой (VK, Ozon и др.)
- [ ] Простая DCF-модель
- [ ] Анализ сегментов (Search, RideTech, E-com и т.д.)
- [ ] Автоматическая загрузка отчётов

---

## 👤 Автор

Проект создан как часть портфолио для позиции Data Analyst.

Если проект полезен — поставь ⭐ на GitHub!
""")
