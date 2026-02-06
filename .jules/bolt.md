## 2024-05-22 - Notebook Cell Independence
**Learning:** In Jupyter Notebooks, relying on global imports from previous cells is fragile for batched operations or complex logic introduced in later cells. Always re-import critical modules (like `sys`, `subprocess`) inside the optimized cell to ensure it works even if the kernel state is inconsistent or cells are run out of order.
**Action:** When optimizing notebook cells, explicitly import dependencies within the cell if they are crucial for the optimization logic.

## 2024-05-24 - Pandas Apply Performance
**Learning:** `DataFrame.apply(axis=1)` incurs significant overhead by creating a Series object for each row. For string manipulation tasks, using a list comprehension with `zip(df[col1], df[col2])` was measured to be ~6.6x faster.
**Action:** Replace `apply(axis=1)` with list comprehensions for simple row-wise transformations.

## 2024-05-27 - Double Template Rendering
**Learning:** In Hugging Face transformers, `tokenizer.apply_chat_template` is expensive due to Jinja2 overhead. If you need both the token length and the text, generate the text first with `tokenize=False`, then tokenize the text to get lengths. Avoid calling `apply_chat_template` twice.
**Action:** When filtering datasets by token length, generate the formatted text column first, then tokenize that column.
