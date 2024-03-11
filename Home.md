Vender: Tenda

Firmware Version: <= V15.03.06.60_EN

Exploit Author: [Tenda Routers](https://tenda.com.pk) Integeration

Vendor Homepage: https://tenda.com.pk/


Description
Stack-based buffer overflow in the httpd server of Tenda AC9 V15.03.06.60_EN with hardware version 3 and AC15 V15.03.05.19(9061)_EN allows remote attackers to achieve code execution or denial of service via a malicious POST request to /goform/SetStaticRouteCfg.

Vulnerability Details
This vulnerability occurs because fromSetRouteStatic function retrieves the content sent by the user from the post request, and then using sscanf directly parse content into the stack variable.

Reproduction Steps in Tenda Routers:

Go to your wi-fi router gateway
login with admin
append a number of 'a' into the value of the parameter "list"
