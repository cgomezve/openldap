==========================================================
OpenLDAP Multi-Master + SUDO Centralizado en Rocky Linux 9.9
Guía completa con buenas prácticas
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
|                            | ``entryCSN``               | típicas + ``sudoUser``                   |
+----------------------------+----------------------------+------------------------------------------+
| ``olcTLSProtocolMin``      | No especificado            | ``3.3`` (TLS 1.2 mínimo)                 |
+----------------------------+----------------------------+------------------------------------------+
| ``olcTLSCipherSuite``      | No especificado            | ``HIGH:!aNULL:!MD5:!3DES:!RC4``          |
+----------------------------+----------------------------+------------------------------------------+
| Sincronización de reloj    | No mencionada              | NTP obligatorio (chrony)                 |
+----------------------------+----------------------------+------------------------------------------+
| ``slapadd`` con SID        | No mencionado              | Usar ``-S`` con SID válido               |
+----------------------------+----------------------------+------------------------------------------+
| Schema SUDO                | Conversión manual          | Importar ``schema.olcSudo`` incluido     |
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
    add: olcDbIndex
    olcDbIndex: sudoUser eq
    -
    add: olcMultiProvider
    olcMultiProvider: TRUE

.. note::

   **Índices**: Solo ``entryUUID`` y ``entryCSN`` son insuficientes para
   un directorio en producción. Se agregan índices para los atributos de
   búsqueda más comunes. El índice ``sudoUser`` es **obligatorio** para
   que las consultas sudo sean eficientes.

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

5.1 Cargar esquemas base
------------------------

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


6. Integración de SUDO centralizado vía OpenLDAP
================================================

6.1 Importar el schema SUDO (método recomendado)
------------------------------------------------

El paquete ``sudo`` en Rocky Linux 9.9 incluye el archivo de schema en
formato OLC. Verificar primero::

    rpm -ql sudo | grep -i schema

Si existe ``/usr/share/doc/sudo/schema.olcSudo``, importarlo
directamente::

    ldapadd -Y EXTERNAL -H ldapi:/// -f /usr/share/doc/sudo/schema.olcSudo

Salida esperada::

    adding new entry "cn=sudo,cn=schema,cn=config"

Verificar la carga del schema::

    ldapsearch -Y EXTERNAL -H ldapi:/// -b "cn=schema,cn=config" "(cn=*sudo*)" dn

Debe devolver ``cn=sudo,cn=schema,cn=config``.

.. note::

   **Método alternativo** (solo si ``schema.olcSudo`` no existe): convertir
   ``schema.OpenLDAP`` usando ``slaptest``. El procedimiento completo está
   documentado en la sección 6.7 de esta guía.

6.2 Crear la unidad organizativa SUDOers
----------------------------------------

::

    dn: ou=SUDOers,dc=dominio,dc=local
    objectClass: top
    objectClass: organizationalUnit
    ou: SUDOers
    description: Contenedor de reglas sudo centralizadas

::

    ldapadd -x -W -D "cn=ldapadm,dc=dominio,dc=local" -f sudoersou.ldif

6.3 Crear la entrada defaults
-----------------------------

``sudoers.ldap`` busca primero ``cn=defaults``; si existe, sus
``sudoOption`` se aplican globalmente::

    dn: cn=defaults,ou=SUDOers,dc=dominio,dc=local
    objectClass: top
    objectClass: sudoRole
    cn: defaults
    description: Opciones globales de sudo
    sudoOption: !visiblepw
    sudoOption: always_set_home
    sudoOption: env_reset
    sudoOption: secure_path = /sbin:/bin:/usr/sbin:/usr/bin
    sudoOrder: 1

::

    ldapadd -x -W -D "cn=ldapadm,dc=dominio,dc=local" -f sudoers_defaults.ldif

6.4 Crear reglas de roles de usuario
------------------------------------

**Otorgar a un usuario privilegios sudo completos** (equivalente a
``usuario ALL=(ALL:ALL) ALL``)::

    dn: cn=sudo,ou=SUDOers,dc=dominio,dc=local
    objectClass: top
    objectClass: sudoRole
    cn: sudo
    sudoUser: cgomez
    sudoHost: ALL
    sudoRunAsUser: ALL
    sudoCommand: ALL
    sudoOrder: 10

**Permitir solo comandos específicos**::

    dn: cn=cmdrole,ou=SUDOers,dc=dominio,dc=local
    objectClass: top
    objectClass: sudoRole
    cn: cmdrole
    sudoUser: bgomez
    sudoHost: ALL
    sudoRunAsUser: ALL
    sudoCommand: /usr/sbin/useradd
    sudoOrder: 20

**NOPASSWD (sin contraseña)**::

    dn: cn=lsanche,ou=SUDOers,dc=dominio,dc=local
    objectClass: top
    objectClass: sudoRole
    cn: lsanche
    sudoUser: lsanche
    sudoHost: ALL
    sudoRunAsUser: ALL
    sudoCommand: ALL
    sudoOption: !authenticate
    sudoOrder: 30

.. note::

   ``sudoOption: !authenticate`` es la escritura LDAP de ``NOPASSWD:``.

**Otorgar acceso basado en grupo Unix** (recomendado para gestión
masiva)::

    dn: cn=%sysadmins,ou=SUDOers,dc=dominio,dc=local
    objectClass: top
    objectClass: sudoRole
    cn: %sysadmins
    sudoUser: %sysadmins
    sudoHost: ALL
    sudoRunAsUser: ALL
    sudoRunAsGroup: ALL
    sudoCommand: ALL
    sudoOrder: 40

Aplicar todas las reglas::

    ldapadd -x -W -D "cn=ldapadm,dc=dominio,dc=local" -f sudo_rules.ldif

6.5 Agregar usuarios a un rol existente
---------------------------------------

::

    dn: cn=sudo,ou=SUDOers,dc=dominio,dc=local
    changetype: modify
    add: sudoUser
    sudoUser: jgoncalves

::

    ldapmodify -Y EXTERNAL -H ldapi:/// -f add-user-sudo.ldif

6.6 Verificar las reglas sudo en LDAP
-------------------------------------

::

    export SUDOERS_BASE="ou=SUDOers,dc=dominio,dc=local"
    ldapsearch -x -H ldaps://ldapsrv1.dominio.local \
      -D "cn=ldapadm,dc=dominio,dc=local" -W \
      -b "$SUDOERS_BASE" "(objectClass=sudoRole)" sudoUser sudoCommand sudoOption

6.7 Método alternativo: conversión manual del schema (solo si es necesario)
---------------------------------------------------------------------------

Si ``/usr/share/doc/sudo/schema.olcSudo`` no existe, convertir
``schema.OpenLDAP``::

    # Verificar ubicación del schema
    rpm -ql sudo | grep -i schema
    # Comúnmente: /usr/share/doc/sudo/schema.OpenLDAP

    # Crear configuración de conversión
    cat > /tmp/schema_conv.conf << 'EOF'
    include /usr/share/doc/sudo/schema.OpenLDAP
    EOF

    # Convertir a LDIF
    mkdir -p /tmp/ldif
    slaptest -f /tmp/schema_conv.conf -F /tmp/ldif/

    # Limpiar metadatos generados automáticamente
    sed -e '/^#/d' \
        -e '/^dn: /s/$/,cn=schema,cn=config/g' \
        -e 's/{[[:digit:]]*}//g' \
        -e '/^structuralObjectClass/d' \
        -e '/^entryUUID/d' \
        -e '/^creatorsName/d' \
        -e '/^createTimestamp/d' \
        -e '/^entryCSN/d' \
        -e '/^modifiersName/d' \
        -e '/^modifyTimestamp/d' \
        < /tmp/ldif/cn=config/cn=schema/cn=\{0\}sudo.ldif \
        > /etc/openldap/schema/sudo.ldif

    chown ldap:ldap /etc/openldap/schema/sudo.ldif
    ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/openldap/schema/sudo.ldif


7. Configuración del cliente LDAP para SUDO
===========================================

7.1 Configurar sudo-ldap.conf
-----------------------------

::

    vi /etc/sudo-ldap.conf

Agregar::

    uri ldaps://ldapsrv1.dominio.local
    sudoers_base ou=SUDOers,dc=dominio,dc=local

.. note::

   Si el entorno exige TLS (esta guía ya exige ``ssf=128``), usar
   ``ldaps://``. Si se usa ``ldap://``, se debe configurar StartTLS.

7.2 Configurar nsswitch.conf
----------------------------

::

    vi /etc/nsswitch.conf

Modificar la línea ``sudoers``::

    sudoers: files ldap

.. important::

   **Nota sobre SSSD en RHEL 9**: En Rocky Linux 9.9, si el cliente ya usa
   SSSD para autenticación LDAP, se puede usar ``sudoers: files sss`` y
   SSSD obtiene las reglas sudo de LDAP a través del proveedor ``ldap``.
   Sin embargo, existen reportes de que en RHEL 9 ``files sss`` puede no
   funcionar correctamente para sudo si SSSD no está configurado con
   ``sudo_provider = ldap`` y el servicio ``sudo`` habilitado.
   El método ``files ldap`` depende directamente del módulo ``sudo`` para
   consultar LDAP, sin pasar por SSSD, y es más directo.

   Si se opta por SSSD, la configuración en ``/etc/sssd/sssd.conf`` debe
   incluir::

       [sssd]
       services = nss, pam, sudo
       domains = default

       [domain/default]
       id_provider = ldap
       auth_provider = ldap
       sudo_provider = ldap
       ldap_uri = ldaps://ldapsrv1.dominio.local
       ldap_search_base = dc=dominio,dc=local
       ldap_sudo_search_base = ou=SUDOers,dc=dominio,dc=local

7.3 Verificar en el cliente
---------------------------

Iniciar sesión con un usuario LDAP (como ``cgomez``) y ejecutar::

    sudo -l

Se deben listar los permisos sudo obtenidos de LDAP. Si aparece
``!authenticate``, la ejecución de ``sudo`` no solicitará contraseña.


8. Verificación de replicación
==============================

8.1 Crear usuario de prueba en ldapsrv1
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

8.2 Buscar en ldapsrv2
----------------------

::

    ldapsearch -x -H ldaps://ldapsrv2.dominio.local -D "cn=ldapadm,dc=dominio,dc=local" -W -b dc=dominio,dc=local "(uid=ldaptest)"

8.3 Prueba de escritura bidireccional
-------------------------------------

Establecer contraseña desde ldapsrv2::

    ldappasswd -H ldaps://ldapsrv2.dominio.local -s 'Password123!' -W -D "cn=ldapadm,dc=dominio,dc=local" -x "uid=ldaptest,ou=People,dc=dominio,dc=local"

Verificar en ldapsrv1 que la contraseña se sincronizó.

8.4 Verificar contextCSN
------------------------

::

    ldapsearch -x -H ldaps://ldapsrv1.dominio.local -D "cn=ldapadm,dc=dominio,dc=local" -W -b "dc=dominio,dc=local" -s base contextCSN

El ``contextCSN`` de ambos nodos debe ser consistente.

8.5 Verificar replicación de reglas sudo
----------------------------------------

Crear una regla sudo en ldapsrv1 y buscarla en ldapsrv2::

    ldapsearch -x -H ldaps://ldapsrv2.dominio.local -D "cn=ldapadm,dc=dominio,dc=local" -W -b "ou=SUDOers,dc=dominio,dc=local" "(cn=sudo)"


9. Solución de problemas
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
| Sudo no encuentra reglas en LDAP     | ``sudoUser`` no indexado             | Agregar ``olcDbIndex: sudoUser eq``  |
|                                      |                                      | y reiniciar slapd                    |
+--------------------------------------+--------------------------------------+--------------------------------------+
| Sudo falla con ``files sss``         | SSSD sin ``sudo_provider`` o         | Usar ``sudoers: files ldap`` o       |
|                                      | servicio ``sudo`` deshabilitado      | configurar SSSD correctamente        |
+--------------------------------------+--------------------------------------+--------------------------------------+
| Schema sudo no carga                 | Archivo OLC inexistente o formato    | Usar ``schema.olcSudo`` incluido o   |
|                                      | incorrecto                           | convertir ``schema.OpenLDAP``        |
+--------------------------------------+--------------------------------------+--------------------------------------+


10. Referencias
===============

- OpenLDAP 2.6 Administrator's Guide — N-Way Multi-Provider
- OpenLDAP 2.6 Administrator's Guide — Indexing
- ``slapd-mdb(5)`` — LMDB backend
- ``sudoers.ldap(5)`` — sudo LDAP configuration
- Sudo README.LDAP — schema y configuración
- Guía de integración sudo + OpenLDAP en RHEL
- Conversión de schema sudo a LDIF
- Troubleshooting SSSD sudo en RHEL 9
