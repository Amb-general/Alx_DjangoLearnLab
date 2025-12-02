
---

# 📄 **retrieve.md**

```md
# Retrieve Operation

## Commands
```python
from bookshelf.models import Book

# Retrieve all books
Book.objects.all()

# Retrieve the specific book
Book.objects.get(id=book.id)
'''
