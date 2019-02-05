- [Django Project Site](https://www.djangoproject.com/)
- [Django Models docs](https://docs.djangoproject.com/en/2.1/topics/db/models/)

Model Syntax
```python
class Country(models.Model):
    name = models.CharField(max_length=255, verbose_name="Наименование")

    def __str__(self):
        return self.name

    class Meta:
        verbose_name = "Страна"
        verbose_name_plural = "Страны"


class Firm(models.Model):
    name = models.CharField(max_length=500, verbose_name="Наименование")
    country = models.ForeignKey(Country, verbose_name="Страна", on_delete=models.DO_NOTHING)

    def __str__(self):
        return self.name

    class Meta:
        verbose_name = "Производитель"
        verbose_name_plural = "Производители"
```

Usage examples

```python
Country.objects.get(pk=1)
Country.objects.filter(name='Russia')
Firm.objects.filter(county__name='Russia')
```