**Before running TActive server the X509 certificate must be generated.**

Use makecert.exe from installed windows SDK:
* c:\Program Files (x86)\Microsoft SDKs\Windows\v7.1A\Bin\x64\makecert.exe
* c:\Program Files (x86)\Windows Kits\8.0\bin\x64\makecert.exe
* c:\Program Files (x86)\Windows Kits\8.1\bin\x64\makecert.exe
* c:\Program Files (x86)\Microsoft SDKs\Windows\v7.1A\Bin\makecert.exe
* c:\Program Files (x86)\Windows Kits\8.0\bin\x86\makecert.exe
* c:\Program Files (x86)\Windows Kits\8.1\bin\x86\makecert.exe

**Generate certificate**

makecert.exe -sr CurrentUser -ss My -a sha1 -n CN=TActiveServer -sky exchange -pe

Be happy :exclamation:
