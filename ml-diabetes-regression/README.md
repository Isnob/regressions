# Diabetes Regression Study

Ноутбук `diabetes_regression.ipynb` — мини-проект по анализу и построению линейной регрессии на датасете Diabetes из `sklearn`.

## Что внутри
- разведочный анализ признаков и целевой переменной;
- исследование корреляций и базовой предобработки (проверка пропусков, типы данных);
- обучение модели `LinearRegression`, оценка метрик `MSE` и `R²`.

## Как запустить
```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas scikit-learn
jupyter notebook diabetes_regression.ipynb
```

Датасет подгружается из `sklearn.datasets.load_diabetes`, поэтому дополнительные файлы не требуются.
