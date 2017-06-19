Seit Version 2017.06.16 liegt dem Paket eine Datei `hangomat-configuration-dist.php` bei.

Zweck ist es, bei Hangomat-Updates in der Datei `hangomat.php` nicht wieder alle Konfigurationen eintragen zu müssen, sondern die alten weiterverwenden zu können.

Benennen Sie die Datei `hangomat-configuration-dist.php` nach `hangomat-configuration.php`um.

Diese muss im selben Ordner liegen wie die `hangomat.php`.

Machen Sie dann in der `hangomat-configuration.php` Ihre Einstellungen, die Sie früher direkt in der `hangomat.php` gemacht haben.

Beachten müssen Sie nur, dass eine Einstellung, die früher z.B. so aussah
```
$createHangomatTables = true;
```
jetzt so geschrieben wird:
```
$hmconfig['createHangomatTables'] = true;
```

Das ist aber alles schon entsprechend vorbereitet.