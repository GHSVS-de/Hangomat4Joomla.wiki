Im ZIP-Paket Hangomat findet sich ein Ordner `/css/`.

Wenn sich die `hangomat.php` in einem Unterordner von Joomlas `/media/`-Ordner befindet, z.B. im Ordner `/media/php-includes_ghsvs/`, dann kopieren Sie dort den `/css/`-Ordner ebenfalls hinein.

Hangomat wird dann die darin enthaltene CSS-Datei `hangomat.css` laden.

Da die Datei bei einem kommenden Update des Hangomat-Pakets überschrieben werden könnte, sollten Sie, wenn Sie die CSS-Datei ändern wollen, mit einem Override in Ihrem Templateordner arbeiten.

Diesen legen Sie im Verzeichnis `/templates/IHRTEMPLATENAME/html/css/MEDIA-UNTERORDNER/` an.

Wenn Sie das Template Protostar verwenden und `hangomat.php` im o.g. Unterordner `/media/php-includes_ghsvs/` liegt, also so:

`/templates/protostar/html/css/php-includes_ghsvs/hangomat.css`