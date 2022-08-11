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
and start application from command line.

## Configuration parameters
A detailed description of fallback paths and rules
- http://doc.qt.io/qt-5/qsettings.html#platform-specific-notes
- http://doc.qt.io/qt-5/qsettings.html#fallback-mechanism


| Parameter        | Description
|------------------|------------
| language         | Application language.<br> Possible values are: et, en and ru.
| showIntro        | Show introduction.<br> Possible values are: true and false.
| DefaultDir       | Directory where the target file will be saved.<br> By default target file will be written to the same directory where the input file is located.
| lastPath         | Last path used in file selection dialog.
| tokenBackend     | Windows only: CNG, CAPI, PKCS11.
| cdocwithddoc     | Use always ddoc container in cdoc documents.
| LastCheck        | Date when the last checking for a newer version of the central configuration file was successfully made.
| AccessCertUsage2022XX | Access cert usage counter in base64 format.
| LDAP-PERSON-URL**| LDAP URL for person certificate search.
| LDAP-CORP-URL**  | LDAP URL for corporation certificate search.
| MobileSettings   | Remember mobile-ID settings.<br> Possible values are: true and false.
| MobileCode       | Personal code used for signing with mobile-ID.
| MobileNumber     | Phone number used for signing with mobile-ID.
| MID-PROXY-URL**  | Mobile-ID URL used when Relying Party UUID (RPUUID) is "null".
| MID-SK-URL**     | Mobile-ID URL used when Relying Party UUID (RPUUID) is not "null".
| MIDNAME          | Relying Party Name (RPNAME) sent to mobile-ID service.
| MIDUUID          | Relying Party UUID (RPUUID) sent to mobile-ID service.
| SmartIDSettings  | Remember Smart-ID settings.<br> Possible values are: true and false.
| SmartID          | Personal code used for signing with Smart-ID.
| SmartIDCountry   | Country used for signing with Smart-ID.<br> Possible values are: Estonia, Latvia and Lithuania.
| SID-PROXY-URL**  | Smart-ID URL used when Relying Party UUID (RPUUID) is "null".
| SID-SK-URL**     | Smart-ID URL used when Relying Party UUID (RPUUID) is not "null".
| SIDNAME          | Relying Party Name (RPNAME) sent to Smart-ID service.
| SIDUUID          | Relying Party UUID (RPUUID) sent to Smart-ID service.
| ShowPrintSummary | Show print summary option in the DigiDoc4 Client signature view.<br> Possible values are: true and false.
| RoleAddressInfo  | Ask role and address info on signing.<br> Possible values are: true and false.
| City             | City where the signature is created.
| Country          | Country where the signature is created.
| State            | State or province where the signature is created.
| Zip              | Zip of the signature creation location.
| Role             | Signer’s role(s).
| SIVA-URL**       | Digital Signature Validation Service SiVa URL.
| SIVA-CERT**      | Digital Signature Validation Service SiVa SSL certificate.
| TSA-URL**        | Time-Stamping service URL.
| pkcs12.disable*  | Specifies if the OCSP requests are signed or not. Possible values are:<br> true – OCSP requests are not signed;<br> false – OCSP requests are signed.
| tsl.onlineDigest*| Enable online TSL digest verification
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

### Windows
- [HKEY_CURRENT_USER\Software\RIA\qdigidoc4]
- [HKEY_LOCAL_MACHINE\Software\RIA\qdigidoc4] - use for modifying the ** parameters

### macOS
- Command to read/modify settings: defaults read ee.ria.qdigidoc4
- ~/Library/Containers/ee.ria.qdigidoc4/Data/Library/Preferences/ee.ria.qdigidoc4.plist – use for signed package (App Store)
- ~/Library/Preferences/ee.ria.qdigidoc4.plist – use for self build package and modifying the ** parameters

### Linux
- ~/.config/RIA/qdigidoc4.conf
- /etc/xdg/RIA/qdigidoc4.conf – use for modifying the ** parameters

## Other paths

### macOS
TSL cache, crypto certificate history 
- ~/Library/Containers/ee.ria.qdigidoc4/Data/Library/Application Support/RIA/qdigidoc4/