# Multivariate Regression Lab

Ноутбук `ML1.2-multivariate.ipynb` посвящён расширению линейной регрессии на многомерные признаки.

## Основные этапы
- загрузка тренировочных и тестовых данных напрямую из репозитория курса;
- обучение `LinearRegression` на нескольких наборах признаков;
- исследование полиномиальных признаков (`PolynomialFeatures`), оценка `MAE`, `MSE`, `R²`;
- визуализация влияния числа признаков на качество модели.

## Запуск
```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib scikit-learn
jupyter notebook ML1.2-multivariate.ipynb
```

Все датасеты подтягиваются по HTTP внутри ноутбука, поэтому дополнительных файлов в репозитории не требуется.
