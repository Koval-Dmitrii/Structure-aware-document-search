# Structure-aware document search

[Ноутбук](analysis.ipynb) сравнивает плоский и структурный поиск по главам 4 и 5 документации PostgreSQL 18.7. На 30 вопросах измеряются Hit@5 и MRR@10.

## Запуск

```bash
python -m pip install jupyterlab numpy pandas sentence-transformers
jupyter lab analysis.ipynb
```

В JupyterLab выберите **Run → Run All Cells**. При первом запуске скачается модель `intfloat/multilingual-e5-small`.
