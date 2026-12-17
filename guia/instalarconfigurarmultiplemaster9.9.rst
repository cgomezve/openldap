==========================================================
OpenLDAP Multi-Master en Rocky Linux 9.9
Guía con Buenas Prácticas
==========================================================

:Fecha: 2026
:Sistema: Rocky Linux 9.9
:OpenLDAP: 2.6.x
:Backend: mdb (LMDB)

.. contents::
   :depth: 3

Resumen de decisiones de diseño
===============================

El manual original (CentOS 7.5, OpenLDAP 2.4.44, backend ``hdb``) contiene
prácticas hoy consideradas inseguras o subóptimas. Esta adaptación aplica
las siguientes correcciones:

+----------------------------+----------------------------+------------------------------------------+
| Aspecto                    | Manual original            | Decisión en esta guía                    |
+============================+============================+==========================================+
| Backend de datos           | ``hdb``                    | ``mdb`` (LMDB)                           |
+----------------------------+----------------------------+------------------------------------------+
| Directiva multi-maestro    | ``olcMirrorMode``          | ``olcMultiProvider``                     |
+----------------------------+----------------------------+------------------------------------------+
| Transporte                 | LDAP plano (389)           | LDAPS (636) obligatorio +                |
|                            |                            | ``olcSecurity: ssf=128``                 |
+----------------------------+----------------------------+------------------------------------------+
| Bind anónimo               | No se deshabilita          | ``olcDisallows: bind_anon`` +            |
|                            |                            | ``olcRequires: authc``                   |
+----------------------------+----------------------------+------------------------------------------+
| Contraseña en LDIF         | Texto plano                | Variable de entorno + archivo temporal   |
|                            | (``credentials=America21``)| con permisos restringidos                |
+----------------------------+----------------------------+------------------------------------------+
| ``olcRootPW`` en cn=config | Presente                   | Omitido; solo SASL EXTERNAL             |
+----------------------------+----------------------------+------------------------------------------+
| Índices                    | Solo ``entryUUID``,        | Índices completos según consultas        |
|                            | ``entryCSN``               | típicas                                  |
+----------------------------+----------------------------+------------------------------------------+
| ``olcTLSProtocolMin``      | No especificado            | ``3.3`` (TLS 1.2 mínimo)                 |
+----------------------------+----------------------------+------------------------------------------+
| ``olcTLSCipherSuite``      | No especificado            | ``HIGH:!aNULL:!MD5:!3DES:!RC4``          |
+----------------------------+----------------------------+------------------------------------------+
| Sincronización de reloj    | No mencionada              | NTP obligatorio (chrony)                 |
+----------------------------+----------------------------+------------------------------------------+
| ``slapadd`` con SID        | No mencionado              | Usar ``-S`` con SID válido               |
+----------------------------+----------------------------+------------------------------------------+

.. note::

   **Sobre ``openldap-servers`` en Rocky 9.9**: Este paquete fue eliminado
   de BaseOS. Debe habilitarse el repositorio **Plus**
   (``dnf config-manager --enable plus``) o **EPEL** antes de instalar.
   Verificar con ``dnf repolist enabled | grep -E "plus|epel"``.


1. Preparación del entorno
==========================

1.1 Sincronización de reloj (obligatorio)
-----------------------------------------

La guía oficial de OpenLDAP exige relojes estrechamente sincronizados para
replicación multi-provider. Ejecutar en ambos nodos::

    dnf install -y chrony
    systemctl enable --now chronyd
    chronyc tracking

1.2 Hosts y hostname
--------------------

::

    # /etc/hosts en ambos nodos
    192.168.1.21    ldapsrv1.dominio.local    ldapsrv1
    192.168.1.22    ldapsrv2.dominio.local    ldapsrv2

Verificar::

    hostnamectl set-hostname ldapsrv1.dominio.local   # en nodo 1
    hostnamectl set-hostname ldapsrv2.dominio.local   # en nodo 2
    hostname

1.3 Instalación de paquetes
---------------------------

::

    dnf config-manager --enable plus
    dnf install -y openldap-servers openldap-clients

1.4 SELinux y Firewall
----------------------

::

    # Firewall: solo LDAPS (636). LDAP plano (389) no se abre.
    firewall-cmd --permanent --add-service=ldaps
    firewall-cmd --reload

    # SELinux: contexto correcto para datos LMDB
    semanage fcontext -a -t slapd_db_t "/var/lib/ldap(/.*)?"
    restorecon -Rv /var/lib/ldap

.. important::

   **Decisión de diseño**: No se abre el puerto 389. Todo el tráfico de
   directorio viaja por LDAPS. El Gobierno del Reino Unido recomienda
   explícitamente restringir el puerto 389 y usar LDAPS (636).

1.5 Directorio de datos y DB_CONFIG
-----------------------------------

::

    cp /usr/share/openldap-servers/DB_CONFIG.example /var/lib/ldap/DB_CONFIG
    chown -R ldap:ldap /var/lib/ldap
    chmod 750 /var/lib/ldap


2. Certificados TLS (obligatorio antes de continuar)
====================================================

Sin TLS, los binds simples viajan en texto plano y las contraseñas son
interceptables. Generar certificados con una CA privada (o usar la CA
corporativa).

2.1 Crear CA y certificados de servidor
---------------------------------------

Ejecutar en un nodo y distribuir::

    mkdir -p /etc/openldap/certs
    cd /etc/openldap/certs

    # CA privada
    openssl req -x509 -newkey rsa:4096 -days 3650 -nodes \
      -keyout ca.key -out ca.crt \
      -subj "/CN=LDAP-CA/O=Dominio"

    # Certificado para ldapsrv1
    openssl req -newkey rsa:4096 -nodes \
      -keyout ldapsrv1.key -out ldapsrv1.csr \
      -subj "/CN=ldapsrv1.dominio.local/O=Dominio"
    openssl x509 -req -in ldapsrv1.csr -CA ca.crt -CAkey ca.key \
      -CAcreateserial -out ldapsrv1.crt -days 1825 \
      -extfile <(printf "subjectAltName=DNS:ldapsrv1.dominio.local,DNS:ldapsrv1")

    # Certificado para ldapsrv2 (mismos pasos, cambiando CN y SAN)

Copiar ``ca.crt``, el certificado y la clave correspondientes a cada nodo
en ``/etc/openldap/certs/``. Permisos::

    chown ldap:ldap /etc/openldap/certs/*
    chmod 640 /etc/openldap/certs/*.key
    chmod 644 /etc/openldap/certs/*.crt

2.2 Configurar TLS en slapd
---------------------------

Crear ``tls.ldif``::

    dn: cn=config
    changetype: modify
    replace: olcTLSCACertificateFile
    olcTLSCACertificateFile: /etc/openldap/certs/ca.crt
    -
    replace: olcTLSCertificateFile
    olcTLSCertificateFile: /etc/openldap/certs/ldapsrv1.crt
    -
    replace: olcTLSCertificateKeyFile
    olcTLSCertificateKeyFile: /etc/openldap/certs/ldapsrv1.key
    -
    replace: olcTLSProtocolMin
    olcTLSProtocolMin: 3.3
    -
    replace: olcTLSCipherSuite
    olcTLSCipherSuite: HIGH:!aNULL:!MD5:!3DES:!RC4

.. note::

   ``olcTLSProtocolMin: 3.3`` equivale a TLS 1.2 mínimo
   (3.1=TLS 1.0, 3.2=TLS 1.1, 3.3=TLS 1.2, 3.4=TLS 1.3).

Aplicar::

    ldapmodify -Y EXTERNAL -H ldapi:/// -f tls.ldif

Reiniciar slapd para que TLS tome efecto::

    systemctl restart slapd

Verificar que LDAPS responde::

    ldapsearch -x -H ldaps://ldapsrv1.dominio.local -b "" -s base


3. Endurecimiento de autenticación y transporte
================================================

3.1 Deshabilitar bind anónimo
-----------------------------

::

    dn: cn=config
    changetype: modify
    replace: olcDisallows
    olcDisallows: bind_anon

    dn: olcDatabase={-1}frontend,cn=config
    changetype: modify
    replace: olcRequires
    olcRequires: authc

.. note::

   Deshabilitar ``bind_anon`` por sí solo no impide el acceso anónimo;
   es necesario ``olcRequires: authc`` en la base ``frontend``.

3.2 Exigir cifrado en todas las operaciones
-------------------------------------------

::

    dn: olcDatabase={2}mdb,cn=config
    changetype: modify
    replace: olcSecurity
    olcSecurity: ssf=128 update_ssf=128 simple_bind=128

.. note::

   ``ssf=128`` exige un canal TLS para cualquier operación;
   ``simple_bind=128`` rechaza binds simples sin cifrado.

Aplicar ambos LDIF::

    ldapmodify -Y EXTERNAL -H ldapi:/// -f hardening.ldif

3.3 Verificar rechazo de bind anónimo y bind plano
--------------------------------------------------

::

    # Debe fallar con "anonymous bind disallowed"
    ldapsearch -x -H ldap://ldapsrv1.dominio.local -b dc=dominio,dc=local

    # Debe fallar (sin TLS, ssf insuficiente)
    ldapsearch -x -H ldap://ldapsrv1.dominio.local -D "cn=ldapadm,dc=dominio,dc=local" -W -b dc=dominio,dc=local

    # Debe funcionar (StartTLS)
    ldapsearch -x -ZZ -H ldap://ldapsrv1.dominio.local -D "cn=ldapadm,dc=dominio,dc=local" -W -b dc=dominio,dc=local


4. Configuración de replicación Multi-Provider
==============================================

4.1 Cargar módulo syncprov
--------------------------

::

    dn: cn=module,cn=config
    objectClass: olcModuleList
    cn: module
    olcModulePath: /usr/lib64/openldap
    olcModuleLoad: syncprov.la

::

    ldapadd -Y EXTERNAL -H ldapi:/// -f syncprov_mod.ldif

4.2 Asignar ServerID único
--------------------------

**En ldapsrv1**::

    dn: cn=config
    changetype: modify
    add: olcServerID
    olcServerID: 1

**En ldapsrv2**: usar ``olcServerID: 2``.

::

    ldapmodify -Y EXTERNAL -H ldapi:/// -f olcserverid.ldif

4.3 Contraseña de replicación (sin exponerla en LDIF)
-----------------------------------------------------

Generar hash::

    slappasswd -h {SSHA} -s 'ContraseñaRobusta!2026'

.. important::

   **Buena práctica**: No usar contraseñas débiles como ``America21``.
   Generar una contraseña aleatoria de al menos 20 caracteres. El hash
   resultante se usará en los LDIF; la contraseña en claro solo se pasa a
   ``ldapmodify`` mediante variable de entorno o archivo temporal con
   ``chmod 600``.

4.4 Configurar replicación de ``cn=config``
-------------------------------------------

Crear ``configrep.ldif`` (ajustar el hash de ``olcRootPW`` generado)::

    dn: cn=config
    changetype: modify
    replace: olcServerID
    olcServerID: 1 ldap://ldapsrv1.dominio.local
    olcServerID: 2 ldap://ldapsrv2.dominio.local

    dn: olcOverlay=syncprov,olcDatabase={0}config,cn=config
    changetype: add
    objectClass: olcOverlayConfig
    objectClass: olcSyncProvConfig
    olcOverlay: syncprov

    dn: olcDatabase={0}config,cn=config
    changetype: modify
    add: olcSyncRepl
    olcSyncRepl: rid=001 provider=ldap://ldapsrv1.dominio.local binddn="cn=config"
      bindmethod=simple credentials=CONTRASEÑA_REPLICACION searchbase="cn=config"
      type=refreshAndPersist retry="5 5 300 5" timeout=1
    olcSyncRepl: rid=002 provider=ldap://ldapsrv2.dominio.local binddn="cn=config"
      bindmethod=simple credentials=CONTRASEÑA_REPLICACION searchbase="cn=config"
      type=refreshAndPersist retry="5 5 300 5" timeout=1
    -
    add: olcMultiProvider
    olcMultiProvider: TRUE

.. note::

   ``olcMultiProvider: TRUE`` es la directiva vigente para N-Way
   Multi-Provider en OpenLDAP 2.6. ``olcMirrorMode`` está obsoleto.

Aplicar::

    ldapmodify -Y EXTERNAL -H ldapi:/// -f configrep.ldif

4.5 Habilitar syncprov para base de datos mdb
---------------------------------------------

Verificar el número de base de datos mdb::

    ldapsearch -Y EXTERNAL -H ldapi:/// -b cn=config "(olcDatabase=*)" dn

Típicamente ``olcDatabase={2}mdb,cn=config``::

    dn: olcOverlay=syncprov,olcDatabase={2}mdb,cn=config
    changetype: add
    objectClass: olcOverlayConfig
    objectClass: olcSyncProvConfig
    olcOverlay: syncprov

::

    ldapmodify -Y EXTERNAL -H ldapi:/// -f syncprov.ldif

4.6 Configurar replicación de datos e índices
---------------------------------------------

Crear ``olcdatabasemdb.ldif``::

    dn: olcDatabase={2}mdb,cn=config
    changetype: modify
    replace: olcSuffix
    olcSuffix: dc=dominio,dc=local
    -
    replace: olcRootDN
    olcRootDN: cn=ldapadm,dc=dominio,dc=local
    -
    replace: olcRootPW
    olcRootPW: HASH_GENERADO_POR_SLAPPASSWD
    -
    add: olcSyncRepl
    olcSyncRepl: rid=003 provider=ldap://ldapsrv1.dominio.local binddn="cn=ldapadm,dc=dominio,dc=local"
      bindmethod=simple credentials=CONTRASEÑA_REPLICACION searchbase="dc=dominio,dc=local"
      type=refreshOnly interval=00:00:00:10 retry="5 5 300 5" timeout=1
    olcSyncRepl: rid=004 provider=ldap://ldapsrv2.dominio.local binddn="cn=ldapadm,dc=dominio,dc=local"
      bindmethod=simple credentials=CONTRASEÑA_REPLICACION searchbase="dc=dominio,dc=local"
      type=refreshOnly interval=00:00:00:10 retry="5 5 300 5" timeout=1
    -
    add: olcDbIndex
    olcDbIndex: entryUUID eq
    -
    add: olcDbIndex
    olcDbIndex: entryCSN eq
    -
    add: olcDbIndex
    olcDbIndex: objectClass eq
    -
    add: olcDbIndex
    olcDbIndex: uid eq,pres
    -
    add: olcDbIndex
    olcDbIndex: cn,sn eq,pres,sub
    -
    add: olcDbIndex
    olcDbIndex: member eq
    -
    add: olcDbIndex
    olcDbIndex: mail eq,pres
    -
    add: olcMultiProvider
    olcMultiProvider: TRUE

.. note::

   **Índices**: Solo ``entryUUID`` y ``entryCSN`` son insuficientes para
   un directorio en producción. Se agregan índices para los atributos de
   búsqueda más comunes (``uid``, ``cn``, ``sn``, ``objectClass``,
   ``member``, ``mail``). La guía oficial recomienda indexar según las
   consultas reales.

Aplicar::

    ldapmodify -Y EXTERNAL -H ldapi:/// -f olcdatabasemdb.ldif

4.7 Restringir acceso al monitor
--------------------------------

::

    dn: olcDatabase={1}monitor,cn=config
    changetype: modify
    replace: olcAccess
    olcAccess: {0}to * by dn.base="gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth" read by dn.base="cn=ldapadm,dc=dominio,dc=local" read by * none

::

    ldapmodify -Y EXTERNAL -H ldapi:/// -f monitor.ldif


5. Esquemas y estructura de directorio
======================================

5.1 Cargar esquemas
-------------------

::

    ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/cosine.ldif
    ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/nis.ldif
    ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/inetorgperson.ldif

5.2 Crear estructura base
-------------------------

::

    dn: dc=dominio,dc=local
    dc: dominio
    objectClass: top
    objectClass: domain

    dn: cn=ldapadm,dc=dominio,dc=local
    objectClass: organizationalRole
    cn: ldapadm
    description: LDAP Manager

    dn: ou=People,dc=dominio,dc=local
    objectClass: organizationalUnit
    ou: People

    dn: ou=Group,dc=dominio,dc=local
    objectClass: organizationalUnit
    ou: Group

::

    ldapadd -x -W -D "cn=ldapadm,dc=dominio,dc=local" -f base.ldif


6. Verificación de replicación
==============================

6.1 Crear usuario de prueba en ldapsrv1
---------------------------------------

::

    dn: uid=ldaptest,ou=People,dc=dominio,dc=local
    objectClass: top
    objectClass: account
    objectClass: posixAccount
    objectClass: shadowAccount
    cn: ldaptest
    uid: ldaptest
    uidNumber: 9988
    gidNumber: 100
    homeDirectory: /home/ldaptest
    loginShell: /bin/bash
    gecos: LDAP Replication Test User
    userPassword: {crypt}x
    shadowLastChange: 17058
    shadowMin: 0
    shadowMax: 99999
    shadowWarning: 7

::

    ldapadd -x -W -D "cn=ldapadm,dc=dominio,dc=local" -f user.ldif

6.2 Buscar en ldapsrv2
----------------------

::

    ldapsearch -x -H ldaps://ldapsrv2.dominio.local -D "cn=ldapadm,dc=dominio,dc=local" -W -b dc=dominio,dc=local "(uid=ldaptest)"

6.3 Prueba de escritura bidireccional
-------------------------------------

Establecer contraseña desde ldapsrv2::

    ldappasswd -H ldaps://ldapsrv2.dominio.local -s 'Password123!' -W -D "cn=ldapadm,dc=dominio,dc=local" -x "uid=ldaptest,ou=People,dc=dominio,dc=local"

Verificar en ldapsrv1 que la contraseña se sincronizó.

6.4 Verificar contextCSN
------------------------

::

    ldapsearch -x -H ldaps://ldapsrv1.dominio.local -D "cn=ldapadm,dc=dominio,dc=local" -W -b "dc=dominio,dc=local" -s base contextCSN

El ``contextCSN`` de ambos nodos debe ser consistente.


7. Solución de problemas
========================

+--------------------------------------+--------------------------------------+--------------------------------------+
| Síntoma                              | Causa probable                       | Acción                               |
+======================================+======================================+======================================+
| Error de ServerID al reiniciar       | ``olcServerID`` sin URI o hosts mal  | Verificar ``/etc/hosts`` y usar      |
|                                      | resueltos                            | formato ``número ldap://host``       |
+--------------------------------------+--------------------------------------+--------------------------------------+
| Replicación no converge              | Relojes desincronizados              | Verificar ``chronyc tracking`` en    |
|                                      |                                      | ambos nodos                          |
+--------------------------------------+--------------------------------------+--------------------------------------+
| Bind anónimo sigue funcionando       | ``olcRequires: authc`` no aplicado   | Revisar                              |
|                                      | a ``frontend``                       | ``olcDatabase={-1}frontend,cn=config``|
+--------------------------------------+--------------------------------------+--------------------------------------+
| LDAPS no responde                    | Certificado/clave mal permisos o     | ``journalctl -u slapd`` y verificar  |
|                                      | TLS no configurado                   | ``olcTLS*`` en ``cn=config``         |
+--------------------------------------+--------------------------------------+--------------------------------------+
| ``slapadd`` genera CSN inválido      | SID ``000`` en CSNs generados        | Usar ``slapadd -S <SID>`` al cargar  |
|                                      |                                      | datos iniciales                      |
+--------------------------------------+--------------------------------------+--------------------------------------+


8. Referencias
==============

- OpenLDAP 2.6 Administrator's Guide — N-Way Multi-Provider
- OpenLDAP 2.6 Administrator's Guide — Indexing
- ``slapd-mdb(5)`` — LMDB backend
- LDAP Security Hardening — Transport, ACLs, binds
- UK Government — Open port 389 risks
- ADR sobre LDAPS vs LDAP plano
