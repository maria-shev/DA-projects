# Data Analysis & ML Projects

Портфолио прикладных проектов по анализу данных и машинному обучению — от постановки задачи и EDA до построения моделей и интерпретации результатов.

## 📊 Проекты

### [Points Program Analysis](./Maria_Shevtsova_x_Platform_1_Points_Analysis.ipynb)
Разработка механики начисления баллов для программы лояльности на основе анализа поведения ~123 000 пользователей.

**Что внутри:**
- Анализ распределений активности пользователей, выявление сильной скошенности (power-law)
- Сравнение функций компрессии (linear / sqrt / log) для балансировки вознаграждений между активными и рядовыми пользователями
- Детекция аномального поведения (wash trading, leverage abuse) через анализ fee rate
- Итоговая формула начисления баллов с обоснованием весов и порогов

**Инструменты:** Python, Pandas, NumPy, Matplotlib

---

### [IMDB Sentiment Analysis](./imdb_sentiment_analysis.ipynb)
Классификация тональности отзывов о фильмах (бинарная классификация, 50 000 отзывов).

**Что внутри:**
- Baseline: TF-IDF + Logistic Regression
- Улучшенная модель: Gradient Boosting с подбором гиперпараметров (GridSearchCV, Optuna)
- Интерпретация модели через Permutation Importance

**Инструменты:** Python, scikit-learn, Optuna, Pandas

---

## О себе

Бизнес-аналитик с опытом работы на стыке продукта, процессов и данных (FinTech, BioTech, InsurTech). Технический бэкграунд: SQL, Python, работа с API. Магистратура по управлению высокотехнологичным бизнесом (НИУ ИТМО, майноры AI/IoT).

[LinkedIn](https://linkedin.com) · [Telegram](https://t.me/Mmaria_sh)
