## Building
### Building in sandboxed environment.
Comment out lines  
https://github.com/open-eid/DigiDoc4-Client/blob/master/client/CMakeLists.txt#L3-L10  
Replace line  
https://github.com/open-eid/DigiDoc4-Client/blob/master/client/CMakeLists.txt#L16   
`qt5_add_resources( SOURCES images/images.qrc fonts/fonts.qrc ${CMAKE_CURRENT_BINARY_DIR}/tr.qrc ${CMAKE_CURRENT_BINARY_DIR}/TSL.qrc )`  
with   
`qt5_add_resources( SOURCES images/images.qrc fonts/fonts.qrc ${CMAKE_CURRENT_BINARY_DIR}/tr.qrc TSL.qrc )`

Download latest TSL files to qdigidoc/client   
https://ec.europa.eu/tools/lotl/eu-lotl.xml -> eu-lotl.xml   
https://sr.riik.ee/tsl/estonian-tsl.xml -> EE.xml   
and create file qdigidoc/client/TSL.qrc with content   
`<RCC><qresource prefix="TSL"><file>eu-lotl.xml</file><file>EE.xml</file></qresource></RCC>`


Comment out lines  
https://github.com/open-eid/qt-common/blob/master/CMakeLists.txt#L48-L53  
Replace line  
https://github.com/open-eid/qt-common/blob/master/CMakeLists.txt#L54   
`qt5_add_resources( SOURCES ${CMAKE_CURRENT_BINARY_DIR}/config.qrc )`   
with   
`qt5_add_resources( SOURCES config.qrc )`   

Download latest Config files to qdigidoc/common
- https://id.eesti.ee/config.json
- https://id.eesti.ee/config.rsa
- https://id.eesti.ee/config.pub



## Runtime
`qdigidoc4` needs `opensc-pkcs11.so` library. If you have it installed in not an usual location then provide `LD_LIBRARY_PATH` prefix. For example: `LD_LIBRARY_PATH=/path/to/opensc-pkcs11.so qdigidocclient`.

## Logging
Create qdigidoc4.log file in temp folder (WIN %TEMP%, macOS $TMPDIR (or $TMPDIR/ee.ria.qdigidoc4), Linux $TEMP)
and start application

## Configuration parameters
A detailed description of fallback paths and rules
- http://doc.qt.io/qt-5/qsettings.html#platform-specific-notes
- http://doc.qt.io/qt-5/qsettings.html#fallback-mechanism


| Parameter        | Description
|------------------|------------
| language         | Application language
| showIntro        | Show intro
| DefaultDir       | Target file default directory
| lastPath         | File selection dialog path
| tokenBackend     | Windows only: CNG,CAPI,PKCS11
| cdocwithddoc     | Use always ddoc container in cdoc documents
| LastCheck        | Version check
| AccessCertUsage2020XX | Access cert usage counter
| LDAP-PERSON-URL  | LDAP URL for person certificate search
| LDAP-CORP-URL    | LDAP URL for corporation certificate search
| MobileSettings   | Remember MID
| MobileCode       | MID settings
| MobileNumber     | MID settings
| MID-PROXY-URL    | Mobile-ID URL used when RP-UUID is "null"
| MID-SK-URL       | Mobile-ID URL used when RP-UUID is not "null"
| MIDNAME          | Mobile-ID RP NAME sent to service
| MIDUUID          | Mobile-ID RP UUID sent to service
| SmartIDSettings  | Remember SID
| SmartID          | Smart-ID personal code
| SmartIDCountry   | Smart-ID country
| SID-PROXY-URL    | Smart-ID URL used when RP-UUID is "null"
| SID-SK-URL       | Smart-ID URL used when RP-UUID is not "null"
| SIDNAME          | Smart-ID RP NAME sent to service
| SIDUUID          | Smart-ID RP UUID sent to service
| ShowPrintSummary | Toggles summary dialog
| RoleAddressInfo  | Toggles info dialog
| City             | Signature properties
| Country          | Signature properties
| State            | Signature properties
| Zip              | Signature properties
| Role             | Signature properties
| SIVA-URL         | Digital Signature Validation Service URL
| SIVA-CERT        | Digital Signature Validation Service SSL certificate
| TSA-URL          | Time-Stamping Authority URL
| PKCS12Disable*   | PKCS12 usage option
| TSLOnlineDigest* | Enable online TSL digest verification
| proxyConfig      | 0: Disabled, 1: Auto, 2: Manual
| ProxyHost*       | Network settings
| ProxyPass*       | Network settings
| ProxyPort*       | Network settings
| ProxyUser*       | Network settings
| ProxyTunnelSSL*  | May be used to enable downloading TSL-s in case of HTTPS connections and proxy

\* Location in windows is %APPDATA%/digidocpp/digidocpp.xml and ubuntu is ~/.digidocpp/digidocpp.conf

See also libdigidocpp configuration
http://open-eid.github.io/libdigidocpp/manual.html#parameters

### Windows
- [HKEY_CURRENT_USER\Software\RIA\qdigidoc4] - If the host machine is 32 bit or host machine is 64 and DigiDoc4 binary is 64 bit
- [HKEY_CURRENT_USER\SOFTWARE\WOW6432Node\RIA\qdigidoc4] - If host machine is 64 and DigiDoc4 binary is 32 bit

- [HKEY_LOCAL_MACHINE\Software\RIA\qdigidoc4] - If the host machine is 32 bit or host machine is 64 and DigiDoc4 binary is 64 bit
- [HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\RIA\qdigidoc4] - If the host machine is 64 and DigiDoc4 binary is 32 bit

### macOS
- Command to read/modify settings: defaults read ee.ria.qdigidoc4
- Signed package (AppStore): ~/Library/Containers/ee.ria.qdigidoc4/Data/Library/Preferences/ee.ria.qdigidoc4.plist
- Self build package: ~/Library/Preferences/ee.ria.qdigidoc4.plist

### Linux
- ~/.config/RIA/qdigidoc4.conf

## Other paths

### macOS
TSL cache, crypto certificate history 
- ~/Library/Containers/ee.ria.qdigidoc4/Data/Library/Application Support/RIA/qdigidoc4/