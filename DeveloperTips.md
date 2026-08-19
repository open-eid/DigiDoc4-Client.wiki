## Building
### Building in a sandboxed environment
Only needed when the build machine has no network access at configure time — normally `common/CMakeLists.txt` and `client/download_tsl.py` fetch these files automatically. (This is a network-sandboxed build environment, e.g. an isolated CI runner — unrelated to the macOS App Sandbox discussed later in this page.) In that case, download the latest TSL files to the `qdigidoc4/client` source folder manually:
- https://ec.europa.eu/tools/lotl/eu-lotl.xml -> `eu-lotl.xml`
- https://sr.riik.ee/tsl/estonian-tsl.xml -> `EE.xml`

Download the latest config files to the `qdigidoc4/common` source folder:
- https://id.eesti.ee/config.json
- https://id.eesti.ee/config.ecc
- https://id.eesti.ee/config.ecpub

## Logging
Create a `qdigidoc4.log` file in the temp folder (Windows `%TEMP%`, macOS `$TMPDIR` (or `$TMPDIR/ee.ria.qdigidoc4`), Linux `$TEMP`)
and start the application.

## Configuration parameters
These are the application's own QSettings/registry values, read via `Settings`/`Application::confValue` — separate from libdigidocpp's own XML configuration file (parameters marked with a single `*` below) and from the signed central configuration service (parameters marked with `**`). A detailed description of QSettings' fallback paths and rules:
- http://doc.qt.io/qt-6/qsettings.html#platform-specific-notes
- http://doc.qt.io/qt-6/qsettings.html#fallback-mechanism


### General

| Parameter        | Description
|------------------|------------
| Language         | Application language.<br> Possible values are: et and en.
| showIntro        | Show introduction.<br> Possible values are: true and false.
| DefaultDir       | Directory where the target file will be saved.<br> By default target file will be written to the same directory where the input file is located.
| lastPath         | Last path used in file selection dialog.
| LastCheck        | Date when the last checking for a newer version of the central configuration file was successfully made.

### LDAP recipient search

| Parameter        | Description
|------------------|------------
| LDAP-PERSON-URLS**| List of LDAP directory addresses for person certificate search.
| LDAP-CORP-URL**  | LDAP directory address for corporation certificate search.
| LDAP-CERTS**     | List of base64-encoded CA certificates used as the trust anchors for the LDAP-PERSON-URLS/LDAP-CORP-URL connections.

### Mobile-ID

| Parameter        | Description
|------------------|------------
| MobileSettings   | Remember mobile-ID settings.<br> Possible values are: true and false.
| MobileCode       | Personal code used for signing with mobile-ID.
| MobileNumber     | Phone number used for signing with mobile-ID.
| MID-PROXY-URL**  | Mobile-ID address used when Relying Party UUID (RPUUID) is "null".
| MID-SK-URL**     | Mobile-ID address used when Relying Party UUID (RPUUID) is not "null".
| MIDNAME          | Relying Party Name (RPNAME) sent to mobile-ID service.
| MIDUUID          | Relying Party UUID (RPUUID) sent to mobile-ID service.

### Smart-ID

| Parameter        | Description
|------------------|------------
| SmartIDSettings  | Remember Smart-ID settings.<br> Possible values are: true and false.
| SmartID          | Personal code used for signing with Smart-ID.
| SmartIDCountry   | Country used for signing with Smart-ID.<br> Possible values are: ee, lv and lt.
| SIDV2-PROXY-URL**  | Smart-ID address used when Relying Party UUID (RPUUID) is "null".
| SIDV2-SK-URL**     | Smart-ID address used when Relying Party UUID (RPUUID) is not "null".
| SIDNAME          | Relying Party Name (RPNAME) sent to Smart-ID service.
| SIDUUID          | Relying Party UUID (RPUUID) sent to Smart-ID service.

### CDoc 2.0 key transfer server

The Settings dialog's encryption page lists the CDOC2-CONF servers by name, plus a "manually specified" entry. Choosing a listed server just switches CDOC2-DEFAULT-KEYSERVER to its UUID and reads its GET/POST addresses from CDOC2-CONF (read-only). Choosing "manually specified" points CDOC2-DEFAULT-KEYSERVER at CDOC2-UUID (a random UUID generated once per install) and lets the user edit CDOC2-GET/CDOC2-POST and pin a certificate via CDOC2-GET-CERT/CDOC2-POST-CERT.

| Parameter        | Description
|------------------|------------
| CDOC2-DEFAULT**  | Offer CDoc 2.0 as the default encryption container format instead of CDoc 1.0.<br> Possible values are: true and false.
| CDOC2-USE-KEYSERVER**| Use a CDoc 2.0 key transfer server for encryption.<br> Possible values are: true and false.
| CDOC2-CONF**     | List of available CDoc 2.0 key transfer servers, keyed by UUID, each with a display name and its GET (fetch)/POST addresses.
| CDOC2-DEFAULT-KEYSERVER**| UUID of the selected CDoc 2.0 key transfer server, either one from CDOC2-CONF or the locally generated CDOC2-UUID for a manually specified server.
| CDOC2-UUID       | Locally generated UUID identifying a manually specified CDoc 2.0 key transfer server not listed in CDOC2-CONF.
| CDOC2-GET        | GET (fetch) address of the manually specified CDoc 2.0 key transfer server. In builds without central configuration, this is the only key transfer server address.
| CDOC2-GET-CERT   | Base64-encoded TLS certificate pinned for the manually specified key transfer server's GET address.
| CDOC2-POST       | POST address of the manually specified CDoc 2.0 key transfer server. In builds without central configuration, this is the only key transfer server address.
| CDOC2-POST-CERT  | Base64-encoded TLS certificate pinned for the manually specified key transfer server's POST address.

### Signing

| Parameter        | Description
|------------------|------------
| RoleAddressInfo  | Ask role and address info on signing.<br> Possible values are: true and false.
| City             | City where the signature is created.
| Country          | Country where the signature is created.
| State            | State or province where the signature is created.
| Zip              | Zip of the signature creation location.
| Role             | Signer’s role(s).

### Validation and timestamping services

| Parameter        | Description
|------------------|------------
| ShowPrintSummary | Show the button to print the container's Validity Confirmation Sheet.<br> Possible values are: true and false.
| SIVA-URL**       | Digital Signature Validation Service SiVa address.
| SIVA-CERT**      | Digital Signature Validation Service SiVa SSL certificate.
| TSA-URL**        | Timestamping service address.
| TSA-CERT**        | Timestamping service SSL certificate.
| tsl.onlineDigest*| Enable online TSL digest verification

### Proxy

| Parameter        | Description
|------------------|------------
| proxyConfig      | Possible values are:<br> 0 - No proxy;<br> 1 - Use system proxy settings;<br> 2 - Manual proxy configuration.
| proxy.host*      | Specifies the proxy hostname, e.g. proxy.example.net.
| proxy.port*      | Specifies the proxy port, e.g. 8080.
| proxy.user*      | Specifies the proxy username.
| proxy.pass*      | Specifies the proxy password.
| proxy.tunnelSSL* | May be used to enable downloading TSL-s in case of HTTPS connections and proxy. If enabled, the library tries to download use the proxy tunnel also for the HTTPS session.

\* The parameter can be edited in libdigidocpp configuration file. Default locations for Windows, macOS and Ubuntu can be found here: http://open-eid.github.io/libdigidocpp/manual.html#loading

See also libdigidocpp configuration
http://open-eid.github.io/libdigidocpp/manual.html#parameters

** The parameters in central configuration service [id.eesti.ee/config.json](https://id.eesti.ee/config.json) shall be modified in the machine based area.

### Storage locations

#### Windows
- `HKEY_CURRENT_USER\Software\RIA\qdigidoc4`
- `HKEY_LOCAL_MACHINE\Software\RIA\qdigidoc4` - use for modifying the ** parameters

#### macOS
- Command to read/modify settings: `defaults read ee.ria.qdigidoc4`
- `~/Library/Containers/ee.ria.qdigidoc4/Data/Library/Preferences/ee.ria.qdigidoc4.plist` – use for signed package (App Store)
- `~/Library/Preferences/ee.ria.qdigidoc4.plist` – use for self build package and modifying the ** parameters

#### Linux
- `~/.config/RIA/qdigidoc4.conf`
- `/etc/xdg/RIA/qdigidoc4.conf` – use for modifying the ** parameters

## Other paths

### TSL cache

Default location follows libdigidocpp's own resolution (see http://open-eid.github.io/libdigidocpp/manual.html#loading), except on macOS.

#### macOS
- `~/Library/Group Containers/group.ee.ria.qdigidoc4.tsl`

The macOS build overrides the default and uses this app-group container instead, so it can be shared with the sandboxed DigiDocQL Quick Look extension, which also needs to read the TSL cache to validate a previewed container but does not get the main app's other entitlements.

### Crypto certificate history

#### Windows
- `%APPDATA%\RIA\qdigidoccrypto\certhistory.xml`

#### macOS
- `~/Library/Containers/ee.ria.qdigidoc4/Data/Library/Application Support/RIA/qdigidoc4/certhistory.xml` – signed package (App Store or Developer ID)
- `~/Library/Application Support/RIA/qdigidoc4/certhistory.xml` – unsigned/non-sandboxed self build

#### Linux
- `~/.local/share/RIA/qdigidoc4/certhistory.xml`
