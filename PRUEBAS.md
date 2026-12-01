# Informe de pruebas

Todas las órdenes se ejecutan en mi equipo, desde el directorio `ansible/` del repositorio (salvo que se indique otro), con el escenario ya levantado con `tofu apply` y `ansible-playbook site.yaml`. Las órdenes `ansible` usan el inventario que genera OpenTofu, así que no dependen de las IP. `www.dani.org` apunta en `/etc/hosts` a la IP del balanceador.

## Modificación 1: servidor NAS (NFS)

Qué demuestra: los ficheros de la aplicación no están en los servidores web, sino en `nas`, y los web los montan por NFS. Por eso, si se destruye y se vuelve a crear un servidor web, los datos no se pierden.

### 1.1. Los servidores web montan la aplicación desde nas

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible servidores_web -a "findmnt -n -o SOURCE,FSTYPE /var/www/guestbook"
  ```

* Resultado esperado: para `web` y para `web2` aparece la línea `192.168.100.13:/srv/nfs/guestbook nfs4`, es decir, `/var/www/guestbook` está montado por NFS desde la IP de datos de nas.

### 1.2. Si se destruye y se recrea web, los datos siguen

* Dónde: en mi equipo (la orden de `tofu` en `opentofu/` y las de `ansible` en `ansible/`)
* Orden:

  ```
  ansible web -b -m copy -a "content='dato guardado en nas' dest=/var/www/guestbook/prueba-nas.txt"
  cd ../opentofu
  tofu apply -auto-approve -replace=libvirt_volume.web-disk -replace=libvirt_cloudinit_disk.web-cloudinit -replace=libvirt_domain.web
  cd ../ansible
  ansible-playbook site.yaml --limit web
  ansible web -a "cat /var/www/guestbook/prueba-nas.txt"
  ```

* Resultado esperado: el `tofu apply` termina con `Apply complete! Resources: 4 added, 0 changed, 4 destroyed.` (web es una máquina nueva, con el disco vacío) y, después del playbook, el último comando muestra `dato guardado en nas`: el fichero escrito antes de destruir web sigue ahí porque está en nas.

## Modificación 2: dos servidores web con balanceador HAProxy

Qué demuestra: HAProxy reparte las peticiones entre las dos webs con un reparto estático (`static-rr`) y, si se cae una, la aplicación sigue funcionando con la otra.

### 2.1. HAProxy reparte entre las dos webs

* Dónde: en mi equipo
* Orden:

  ```
  for i in 1 2 3 4; do curl -sI http://www.dani.org | grep -i x-servidor; done
  ```

* Resultado esperado: las respuestas alternan `x-servidor: web1`, `x-servidor: web2`, `x-servidor: web1`, `x-servidor: web2` (el orden en que empieza puede variar, pero siempre alternan).

### 2.2. Si se cae una web, la aplicación sigue

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible web2 -b -a "systemctl stop apache2"
  sleep 8
  for i in 1 2 3 4; do curl -sI http://www.dani.org | grep -iE "^HTTP|x-servidor"; done
  ansible web2 -b -a "systemctl start apache2"
  ```

* Resultado esperado: las cuatro respuestas son `HTTP/1.1 200 OK` con `x-servidor: web1`; ninguna es un `502` ni un `503`. El `sleep 8` da tiempo a que el `check` de HAProxy detecte que web2 está caída. La última orden vuelve a arrancar Apache en web2.

## Modificación 3: copias de seguridad automáticas de la base de datos

Qué demuestra: el rol `backup` hace una copia de la base de datos y la guarda en `nas` (fuera de `bd`), y esa copia sirve para recuperar los mensajes si se pierden.

### 3.1. Se hace la copia y se guarda en nas

* Dónde: en mi equipo, en el directorio `ansible/`
* Orden:

  ```
  ansible bd -b -a "systemctl start copia-guestbook.service"
  ansible nas -b -a "ls -l /srv/nfs/backups"
  ```

* Resultado esperado: la segunda orden muestra en nas un fichero `guestbook-AAAAMMDD-HHMMSS.sql.gz` con la fecha y la hora del momento de la prueba. La copia se lanza a mano con `systemctl start`; es la misma unidad que el timer lanza cada día a las 3:00.

### 3.2. Si se borran los mensajes, la copia los recupera

* Dónde: en el navegador y en mi equipo, en el directorio `ansible/`
* Orden:

  1. En el navegador, en `http://www.dani.org/nuevo`, publicar un mensaje con nombre `Dani` y texto `Prueba backup`.
  2. En mi equipo:

  ```
  ansible bd -b -a "systemctl start copia-guestbook.service"
  ansible bd -b -m shell -a "mysql guestbook -e 'DELETE FROM messages'"
  curl -s http://www.dani.org/api/lista
  ansible bd -b -a "/usr/local/sbin/restaura-guestbook.sh"
  curl -s http://www.dani.org/api/lista | grep "Prueba backup"
  ```

* Resultado esperado: después del `DELETE`, el primer `curl` devuelve `[]` (la aplicación no tiene mensajes). El script de restauración termina con `Restauración completada` y el último `curl` muestra la línea `"message": "Prueba backup",`: el mensaje ha vuelto gracias a la copia guardada en nas.
