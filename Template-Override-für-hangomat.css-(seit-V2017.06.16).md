Im ZIP-Paket _Hangomat_ befindet sich seit Version `2017.06.16` ein Ordner `/css/` mit Datei `hangomat.css`.

Wenn sich auf Ihrem Server die `hangomat.php` in einem Unterordner von Joomlas `/media/`-Ordner befindet, z.B. im Ordner `/media/php-includes_ghsvs/`, dann kopieren Sie dort den `/css/`-Ordner ebenfalls hinein.

Da die Datei bei einem kommenden Update des Hangomat-Pakets überschrieben werden könnte, sollten Sie, wenn Sie die CSS-Datei ändern wollen, eine Kopie der hangomat.css in Ihrem Templateordner anlegen und diese ändern.

Diese legen Sie im Verzeichnis `/templates/IHRTEMPLATENAME/html/css/HANGOMAT-UNTERORDNER-IN-MEDIA/` an. Mit o.g. Ordnern also:

`/templates/protostar/html/css/php-includes_ghsvs/hangomat.css`