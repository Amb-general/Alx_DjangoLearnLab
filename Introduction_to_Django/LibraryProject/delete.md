
---

# 📄 **delete.md**

```md
# Delete Operation

## Command
```python
from bookshelf.models import Book

book = Book.objects.get(id=book.id)
book.delete()

# Verify deletion
Book.objects.all()
'''
