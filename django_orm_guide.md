# Django ORM Interview Guide
## select_related, prefetch_related, and annotate

---

## Table of Contents
1. select_related
2. prefetch_related
3. annotate
4. Comparison Table
5. Common Interview Questions

---

## 1. select_related

### What is it?
`select_related` is a performance optimization that creates SQL JOIN statements and retrieves related objects in a **single database query**.

### When to use?
- **ForeignKey** relationships (many-to-one)
- **OneToOneField** relationships
- When you know you'll need the related object

### How it works
Uses SQL JOIN to fetch related data in one query, reducing database hits.

### Example Model
```python
class Author(models.Model):
    name = models.CharField(max_length=100)
    country = models.CharField(max_length=50)

class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
    published_date = models.DateField()
```

### Without select_related (N+1 Problem)
```python
# This causes N+1 queries
books = Book.objects.all()
for book in books:
    print(book.author.name)  # New query for EACH book!

# If 100 books: 1 query for books + 100 queries for authors = 101 queries
```

### With select_related
```python
# Single query with JOIN
books = Book.objects.select_related('author').all()
for book in books:
    print(book.author.name)  # No additional query!

# Only 1 query regardless of number of books
```

### SQL Generated
```sql
SELECT book.*, author.* 
FROM book 
INNER JOIN author ON book.author_id = author.id
```

### Chaining Multiple Relations
```python
# Multiple levels
books = Book.objects.select_related('author', 'publisher', 'category')

# Nested relations
comments = Comment.objects.select_related('post__author')
```

---

## 2. prefetch_related

### What is it?
`prefetch_related` performs **separate queries** for each relationship and does the joining in Python.

### When to use?
- **ManyToManyField** relationships
- **Reverse ForeignKey** relationships (one-to-many)
- When `select_related` won't work

### How it works
Makes separate queries and combines results in Python using efficient lookups.

### Example Model
```python
class Author(models.Model):
    name = models.CharField(max_length=100)

class Book(models.Model):
    title = models.CharField(max_length=200)
    authors = models.ManyToManyField(Author)  # Many-to-Many

class Review(models.Model):
    book = models.ForeignKey(Book, on_delete=models.CASCADE)
    rating = models.IntegerField()
```

### Without prefetch_related
```python
# N+1 problem with reverse relation
books = Book.objects.all()
for book in books:
    print(book.review_set.all())  # New query for EACH book!
```

### With prefetch_related
```python
# 2 queries total
books = Book.objects.prefetch_related('review_set').all()
for book in books:
    print(book.review_set.all())  # No additional query!

# Query 1: Get all books
# Query 2: Get all related reviews in one go
```

### ManyToMany Example
```python
# Without prefetch_related
books = Book.objects.all()
for book in books:
    print(book.authors.all())  # Query for each book

# With prefetch_related
books = Book.objects.prefetch_related('authors').all()
for book in books:
    print(book.authors.all())  # No extra queries!
```

### Advanced: Prefetch Object
```python
from django.db.models import Prefetch

# Custom filtering on prefetch
books = Book.objects.prefetch_related(
    Prefetch(
        'review_set',
        queryset=Review.objects.filter(rating__gte=4),
        to_attr='high_reviews'
    )
)

for book in books:
    print(book.high_reviews)  # Only reviews with rating >= 4
```

---

## 3. annotate

### What is it?
`annotate` adds computed fields to each object in a QuerySet using aggregation functions.

### When to use?
- Calculating aggregates (count, sum, avg, max, min)
- Adding computed fields to query results
- Avoiding additional queries for calculations

### Common Aggregation Functions
- `Count()` - Count related objects
- `Sum()` - Sum numeric values
- `Avg()` - Calculate average
- `Max()` / `Min()` - Find maximum/minimum
- `F()` - Reference field values
- `Q()` - Complex conditions

### Example Model
```python
class Author(models.Model):
    name = models.CharField(max_length=100)

class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    pages = models.IntegerField()
```

### Count Example
```python
from django.db.models import Count

# Add book count to each author
authors = Author.objects.annotate(book_count=Count('book'))

for author in authors:
    print(f"{author.name}: {author.book_count} books")
```

### Multiple Annotations
```python
from django.db.models import Count, Avg, Sum

authors = Author.objects.annotate(
    book_count=Count('book'),
    avg_price=Avg('book__price'),
    total_pages=Sum('book__pages')
)

for author in authors:
    print(f"{author.name}:")
    print(f"  Books: {author.book_count}")
    print(f"  Avg Price: ${author.avg_price}")
    print(f"  Total Pages: {author.total_pages}")
```

### Using F() expressions
```python
from django.db.models import F

# Calculate price per page
books = Book.objects.annotate(
    price_per_page=F('price') / F('pages')
)
```

### Filtering on Annotations
```python
# Get authors with more than 5 books
prolific_authors = Author.objects.annotate(
    book_count=Count('book')
).filter(book_count__gt=5)
```

### Conditional Annotations
```python
from django.db.models import Count, Q

authors = Author.objects.annotate(
    expensive_books=Count('book', filter=Q(book__price__gt=50)),
    cheap_books=Count('book', filter=Q(book__price__lte=50))
)
```

---

## 4. Comparison Table

| Feature | select_related | prefetch_related | annotate |
|---------|---------------|------------------|----------|
| **Relationship** | ForeignKey, OneToOne | ManyToMany, Reverse FK | Any (for aggregation) |
| **SQL Strategy** | JOIN | Multiple queries | Aggregation in SQL |
| **Queries** | 1 query | 2+ queries | 1 query |
| **Use Case** | Follow FK forward | Reverse relations, M2M | Calculate/count values |
| **Returns** | Related objects | Related objects | Computed values |
| **When to use** | Need related object | Multiple related objects | Need calculations |

---

## 5. Common Interview Questions

### Q1: What's the N+1 query problem?
**Answer:** When you fetch N objects and then make 1 additional query for each object to get related data, resulting in N+1 total queries. Both `select_related` and `prefetch_related` solve this.

### Q2: Can you use select_related and prefetch_related together?
**Answer:** Yes!
```python
books = Book.objects.select_related('author').prefetch_related('reviews')
# Gets author via JOIN, reviews via separate query
```

### Q3: What happens if you chain multiple select_related calls?
**Answer:** They combine (don't override):
```python
Book.objects.select_related('author').select_related('publisher')
# Same as:
Book.objects.select_related('author', 'publisher')
```

### Q4: How do you debug query performance?
**Answer:**
```python
from django.db import connection

# Check number of queries
from django.test.utils import override_settings
from django.db import reset_queries

reset_queries()
# ... your code ...
print(len(connection.queries))

# Or use django-debug-toolbar in development
```

### Q5: Difference between annotate() and aggregate()?
**Answer:**
- `annotate()`: Adds values to **each object** in QuerySet
- `aggregate()`: Calculates values for **entire QuerySet** (returns dict)

```python
# annotate - per object
Author.objects.annotate(book_count=Count('book'))

# aggregate - for all objects
Author.objects.aggregate(total_books=Count('book'))
# Returns: {'total_books': 150}
```

### Q6: Can you filter on annotated fields?
**Answer:** Yes, but order matters:
```python
# Correct
Author.objects.annotate(
    book_count=Count('book')
).filter(book_count__gt=5)

# This won't work
Author.objects.filter(book_count__gt=5).annotate(book_count=Count('book'))
```

### Q7: Performance tip for large datasets?
**Answer:** Use `only()` or `defer()` with select_related:
```python
# Only fetch needed fields
Book.objects.select_related('author').only('title', 'author__name')

# Defer large fields
Book.objects.select_related('author').defer('description')
```

---

## Key Takeaways for Interview

1. **select_related**: Use for FK/OneToOne, creates JOIN, 1 query
2. **prefetch_related**: Use for M2M/Reverse FK, separate queries, Python joining
3. **annotate**: Add calculated fields, use aggregation functions
4. Always think about query optimization in Django
5. Use Django Debug Toolbar to monitor queries in development
6. Understand the N+1 problem and how to solve it

---

## Best Practices

✅ **DO:**
- Use `select_related` for single-valued relationships
- Use `prefetch_related` for multi-valued relationships
- Combine them when needed
- Use `annotate` to avoid Python-level calculations
- Profile queries before optimizing

❌ **DON'T:**
- Use `select_related` on ManyToMany (won't work)
- Over-optimize prematurely
- Forget about `only()` and `defer()` for large models
- Ignore the query count in development

---

*Good luck with your interview!*

---

**To use this file:**
1. Copy all the content above
2. Create a new file named `django_orm_guide.md`
3. Paste the content and save
4. You can view it with any Markdown viewer or convert to PDF using tools like Pandoc, Typora, or online converters