
# TP Integrador - Computación Aplicada



Universidad de Palermo



## Integrantes



- Juan Giupponi - Legajo 0162790



## Contenido



Archivos del servidor comprimidos individualmente en formato `.tar.gz`:



- `root.tar.gz` - directorio /root (incluye index.php, logo.png, db.sql y claves SSH)

- `etc.tar.gz` - directorio /etc (configuraciones del sistema)

- `opt.tar.gz` - directorio /opt (script de backup y archivo particion)

- `www_dir.tar.gz` - directorio /www_dir (archivos web servidos por Apache)

- `backup_dir.tar.gz` - directorio /backup_dir (backups generados)

- `var.tar.gz.part_aa`, `var.tar.gz.part_ab` - directorio /var splitteado en partes de 50 MB



## Reconstruir /var



Las partes de /var se reconstruyen concatenandolas y luego se extraen:



    cat var.tar.gz.part_* > var.tar.gz

    tar -xzf var.tar.gz

