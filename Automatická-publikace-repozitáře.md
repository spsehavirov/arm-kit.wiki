# Publikace pomocí terminálu

Pro vytvoření a zveřejnění verze v Github release je potřeba udělat `annotated` tag:

```bash
git tag -a X.Y.Z -m "Popis/Název verze"
git push --tags
```