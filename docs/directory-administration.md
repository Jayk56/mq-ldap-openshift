# Administering the MQ directory on OpenShift

Give each Tomcat deployment its own starting branch. The application can look up `OrdersIn` in every environment and get the appropriate MQ queue. A designated MQ publisher maintains the aliases in each branch. Messages go directly from Tomcat to MQ.

## Proposed directory tree

```text
dc=org,dc=parent,dc=root
├── ou=services       LDAP accounts for readers and publishers
└── ou=jms
    ├── ou=dev        cn=OrdersCF, cn=OrdersIn
    ├── ou=test       cn=OrdersCF, cn=OrdersIn
    └── ou=prod       cn=OrdersCF, cn=OrdersIn
```

The full top name is the **suffix**. The `ou` entries are organizational units. Each `cn` entry names a connection factory or destination. These branches share one administrator, volume and recovery process. Use a separate production instance and volume if production needs independent administration or restoration. [Directory databases and suffixes](https://docs.redhat.com/en/documentation/red_hat_directory_server/13/html/management_configuration_and_operations/configuring-directory-databases-in-ds)

**Release boundary.** v0.2.0 creates the `mqcatalog` database for `dc=messaging`. Its loader accepts aliases directly under `ou=mq,dc=messaging`. Changing `DS_SUFFIX_NAME` or the client URL alone cannot move the catalog. For the proposed tree, create a separately named database for the new suffix and apply the example LDIF once while that database is empty. Both catalogs can run during the transition. Use JMS30Admin to publish in the new branches. Using the v0.2.0 loader for them requires changes to its validation and bootstrap. [Tested tree and access rules](../examples/jndi-environments/tree.ldif) · [Released loader](https://github.com/Jayk56/mq-ldap-openshift/blob/v0.2.0/base/ldap/directory.py)

If an existing directory already owns the suffix and supports the Java schema, ask its owner to delegate `ou=jms`. Apply only the missing entries and review inherited permissions there. The example access rules use 389 DS syntax.

### 1. Is the Java schema installed?

Yes. The released image ships `/usr/share/dirsrv/schema/25java-object.ldif`. A live query returned `javaContainer` and `javaNamingReference`. The commands below let the directory owner repeat that check against the work image. [389 DS schema file](https://github.com/389ds/389-ds-base/blob/main/ldap/schema/25java-object.ldif) · [RFC 2713](https://www.rfc-editor.org/rfc/rfc2713)

### 2. Is there a Directory Server web console?

The upstream Cockpit console is available for host installations. Our image omits Cockpit. The platform operator can restart 389 DS with `dir_oc rollout restart statefulset/mq-ldap`. For a planned stop and start, set replicas to zero and back to one through the usual OpenShift deployment process. A restart briefly interrupts lookups. [389 DS container administration](https://www.port389.org/docs/389ds/design/docker.html) · [Red Hat web console](https://docs.redhat.com/en/documentation/red_hat_directory_server/13/html/installing_red_hat_directory_server/setting-up-a-new-instance-using-the-web-console)

### 3. Do we need SSH or sudo?

Routine work needs an authorized LDAP account. Use **`dsconf`** for server settings and **`dsidm`** for entries such as accounts and groups. Both can run remotely over trusted LDAPS. Both are also installed in the pod, which has no SSH server. Reserve `oc exec` for trusted directory operators because it gives access to the Directory Manager credential. [389 DS command guide](https://www.port389.org/docs/389ds/howto/quickstart.html)

For a read-only check in the work cluster, select your directory context and project. The password stays in its mounted file.

```sh
DIRECTORY_CONTEXT=your-directory-context
DIRECTORY_PROJECT=mq-directory
dir_oc() { oc --context="${DIRECTORY_CONTEXT:?}" -n "${DIRECTORY_PROJECT:?}" "$@"; }
LDAP_SOCKET='ldapi://%2Fdata%2Frun%2Fslapd-localhost.socket'
directory_conf() {
  dir_oc exec mq-ldap-0 -- dsconf -D 'cn=Directory Manager' \
    -y /etc/mq-ldap-admin/password "$LDAP_SOCKET" "$@"
}
directory_conf schema objectclasses query javaNamingReference
directory_conf backend suffix list
```

### 4. Who configures the repository, suffix and bind users?

Ask the **directory service owner**, usually the LDAP or identity team, to approve the suffix and provision the branches, permissions and six bind accounts named in the example. Each environment gets one reader and one publisher, with credentials supplied through your vault. OpenShift admins own storage, TLS and pod access. MQ admins own the actual queues and channels. The Tomcat owner supplies the reader login and the application's separate MQ credentials.

For a new suffix on this 389 DS instance, first confirm that both the suffix and database name are available. From the repository root, the owner can then create the database and load the tree.

```sh
directory_conf backend create --suffix 'dc=org,dc=parent,dc=root' --be-name sitejms
dir_oc exec -i mq-ldap-0 -- ldapadd -x -H "$LDAP_SOCKET" \
  -D 'cn=Directory Manager' -y /etc/mq-ldap-admin/password \
  < examples/jndi-environments/tree.ldif
```

The provider URL selects the branch. A dev example through a private passthrough Route is `ldaps://ldap.internal.example:443/ou=dev,ou=jms,dc=org,dc=parent,dc=root`. Use the hostname on the certificate. Same-cluster clients can use the Service on port 636. Set Tomcat's `providerUrl` and `bindDn` for its reader. Set JMS30Admin's `PROVIDER_URL` and `PROVIDER_USERDN` for its publisher. Keep `NAME_PREFIX=cn=` for aliases. [Tomcat resource](https://github.com/Jayk56/mq-ldap-openshift/blob/v0.2.0/tomcat/context.xml) · [IBM tool configuration](https://www.ibm.com/docs/en/ibm-mq/9.4.x?topic=tools-configuring-jmsadmin-jms30admin)

### 5. What should a Windows operator use?

For daily MQ changes, use IBM's **`JMS30Admin.bat`** with an environment-specific profile and Java trust for the directory issuer. Run `JMS30Admin.bat -cfg C:\mq\dev.config`, enter `DISPLAY CTX` to list aliases, then `END`. [IBM Windows launcher](https://www.ibm.com/docs/en/ibm-mq/9.4.x?topic=umcjm-obtaining-mq-classes-jms-mq-classes-jakarta-messaging-separately) · [Workstation setup](https://github.com/Jayk56/mq-ldap-openshift/blob/v0.2.0/README.md#manage-names-from-a-workstation)

For LDAP administration on x64 Windows, `pacman -S mingw-w64-ucrt-x86_64-openldap` in an approved **MSYS2 UCRT64** installation provides `ldapsearch.exe`, `ldapadd.exe` and `ldapmodify.exe`. Use `ldapadd.exe` with the owner's account and trusted LDAPS to import the tree. For a graphical check, Microsoft's **`ldp.exe`** is available with RSAT. Select SSL, connect to the certificate's hostname and bind with the account's full LDAP name. [MSYS2 package and files](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-openldap) · [Microsoft Ldp guide](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc771022%28v%3Dws.11%29)

**Verification.** In a local instance of the release, the Tomcat lookup helper returned the correct IBM queue and connection factory in all three environments. IBM's JMS30Admin displayed all three catalogs and created, changed and deleted a dev alias. Reader writes and cross-environment reads and writes were denied. Repeat the lookup and edit check from the work Tomcat clusters and Windows workstation to confirm their network path, CA trust and effective permissions. [389 DS access rules](https://docs.redhat.com/en/documentation/red_hat_directory_server/13/html/security_and_access_control/managing-access-control)
