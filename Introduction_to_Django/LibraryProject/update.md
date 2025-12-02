
---

# 📄 **update.md**

```md
# Update Operation

## Command
```python
from bookshelf.models import Book

book = Book.objects.get(id=book.id)
book.title = "Nineteen Eighty-Four"
book.save()
book
'''

