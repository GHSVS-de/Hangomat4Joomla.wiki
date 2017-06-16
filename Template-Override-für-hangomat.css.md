Im ZIP-Paket _Hangomat_ befindet sich seit Version `2017.06.16` ein Ordner `/css/` mit Datei `hangomat.css`.

Wenn sich auf Ihrem Server die `hangomat.php` in einem Unterordner von Joomlas `/media/`-Ordner befindet, z.B. im Ordner `/media/php-includes_ghsvs/`, dann kopieren Sie dort den `/css/`-Ordner ebenfalls hinein.

Hangomat bzw. Joomla wird dann die darin enthaltene CSS-Datei `hangomat.css` laden.

Da die Datei bei einem kommenden Update des Hangomat-Pakets überschrieben werden könnte, sollten Sie, wenn Sie die CSS-Datei ändern wollen, mit einem Override in Ihrem Templateordner arbeiten.

Diesen legen Sie im Verzeichnis `/templates/IHRTEMPLATENAME/html/css/MEDIA-UNTERORDNER/` an.

Wenn Sie das Template Protostar verwenden und `hangomat.php` im o.g. Unterordner `/media/php-includes_ghsvs/` liegt, also so:

`/templates/protostar/html/css/php-includes_ghsvs/hangomat.css`

Wenn Sie weder o.g. `/css/`-Ordner mit `hangomat.css` anlegen noch die Override-Datei anlegen, enthält `hangomat.php` einen PHP-Code als Fallback unterhalb der Zeile `function addCSSJS($formAction)`, der dann rudimentäre CSS-Anweisungen wie gehabt automatisch einfügt. Ist aber schwerer zu pflegen.