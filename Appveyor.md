```
version: 4.2.0.{build}
platform:
- x86
- x64
clone_folder: C:\projects\qdigidoc4
environment:
  BUILD_NUMBER: '%APPVEYOR_BUILD_NUMBER'
install:
- ps: >-
    git submodule -q update --init --recursive


    $apiUrl = 'https://ci.appveyor.com/api'

    $project = Invoke-RestMethod -Method Get -Uri "$apiUrl/projects/open-eid/libdigidocpp/branch/master"

    if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
       $jobId = $project.build.jobs[0].jobId
    } else {
       $jobId = $project.build.jobs[1].jobId
    }

    $artifacts = Invoke-RestMethod -Method Get -Uri "$apiUrl/buildjobs/$jobId/artifacts"

    Invoke-RestMethod -Method Get -Uri "$apiUrl/buildjobs/$jobId/artifacts/$($artifacts[0].fileName)" -OutFile "libdigidocpp.msi"

    & msiexec /qn /a libdigidocpp.msi "TARGETDIR=$($pwd.Path)\libs"
build_script:
- ps: >-
    if ( Test-Path "C:\Program Files (x86)\MSBuild\14.0\bin\msbuild.exe" ) {
      $sdk="$env:VS140COMNTOOLS\..\..\VC\vcvarsall.bat"
      $qtsdk="C:\Qt\5.9\msvc2015"
    } Else {
      $sdk="$env:VS120COMNTOOLS\..\..\VC\vcvarsall.bat"
      $qtsdk="C:\Qt\5.8\msvc2013"
    }


    If ($env:Platform -Match "x86") {
      & $sdk x86 "&&" cmake "-GNMake Makefiles" -Wno-dev `
        "-DCMAKE_BUILD_TYPE=Release" `
        "-DOPENSSL_ROOT_DIR=C:\OpenSSL-Win32" `
        "-DQt5_DIR=$qtsdk\lib\cmake\Qt5" `
        "-DLIBDIGIDOCPP_LIBRARY=libs\libdigidocpp\x86\digidocpp.lib" `
        "-DLIBDIGIDOCPP_INCLUDE_DIR=libs\libdigidocpp\include" "&&" nmake /nologo msi
    } Else {
      $env:Path = $env:Path + ";C:\OpenSSL-Win64\bin"
      & $sdk amd64 "&&" cmake "-GNMake Makefiles" -Wno-dev `
        "-DCMAKE_BUILD_TYPE=Release" `
        "-DOPENSSL_ROOT_DIR=C:\OpenSSL-Win64" `
        "-DQt5_DIR=$($qtsdk)_64\lib\cmake\Qt5" `
        "-DLIBDIGIDOCPP_LIBRARY=libs\libdigidocpp\x64\digidocpp.lib" `
        "-DLIBDIGIDOCPP_INCLUDE_DIR=libs\libdigidocpp\include" "&&" nmake /nologo msi
    }
artifacts:
- path: DigiDoc4*.msi
  name: MSI
```