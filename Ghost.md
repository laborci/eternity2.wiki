# Ghost

Az eternity2 entitásai a **Ghost**-ok. Az eternity a **Database First** megközelítést alkalmazza és gyártja számodra az entitásokat az adatbázisból.

## Ghost config

```yaml
default-database: DefaultDBConnection
generator:
  ~ghost-path: app.ghost
  ghost-namespace: Ghost
```

- `default-database` - A service neve, amin a default adatbáziskapcsolat elérhető
- `generator.ghost-path` - A ghost fájlok elérési újta
- `generator.ghost-namespace` - A generált ghost fájlok php névtere

## Ghost cli

```shell
./phlex ghost [<name>] [<table>] [<database>]
```
 Amennyiben argumentumok nélkül indítod a parancsot, akkor frissíti az összes Ghost-ot az adatbázisból, illetve a Ghost fájlhoz hozzáfűzött dekorátorokból. Minden más esetben új Ghost létrehozása történik.

- `name` - A ghost osztály neve, pl: `ArticleComment`
- `table` - A tábla neve, amiből a ghost származik. Ha származtatható a ghost nevéből, akkor nem kötelező megadni, a fenti példa az `article_comment` táblát fogja keresni.
- `database` - az adatbázis erőforrás neve, ha nem adod meg, akkor a konfigurációban megadott alap adatbázishoz kapcsolódik.

## Ghost files

Egy ghost alapból két fájlból áll. 

- **Helper** : `./app.ghost/Helper/GhostArticleComment.php` Ezt a fájlt a rendszer 100%-ban generálja, ehhez sosem kell (szabad) hozzányúlni
- **Ghost**: `./app.ghost/ArticleComment.php` Ennek a kereteit a rendszer legyártja egyszer, a további módosítások a fejlesztőre vannak bízva.

## Decorating ghosts

Egy ghost osztály alapvetően az alábbiak szerint néz ki:

```php
<?php namespace Ghost;

class ArticleComment extends Helper\GhostArticleComment{

}

ArticleComment::init();
```

Ehhez fűzhetsz hozzá dekorátorokat az `init()` statikus metódus hívását követően.

```php
// adhatsz hozzá fájl attachment kategóriákat:
ArticleComment::$model->hasAttachment('files');

// kapcsolódhat más ghostokhoz
ArticleComment::$model->belongsTo('user', User::class);

// illetve kapcsolódhatnak hozzá más ghostok is
ArticleComment::$modal->hasMany('article', Article::class, 'commentId');

// beállíthatod, hogy a ghost-od csak olvasható legyen
ArticleComment::$model->immutable()

// végül beállíthatsz az egyes fieldekhez settereket, gettereket
ArticleComment::$model->protectField('comment', true, true);
```

## Ghost

### Fields

### Attachments

### Relations

### Ghost static 

### Ghost methods