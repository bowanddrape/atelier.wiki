Steps:
* **check errors / error log** server errors are forwarded to #tech slack channel, client errors will be in the javascript console log
* **check loadbalancer** does the loadbalancer have healthy instances attached? Is the DNS properly resolving to the loadbalancer?
* **check individual webserver instance** is the server running? what is the system load? is the disk full? is the db replication working?
* **check db** is it running? is the server low on space or file handles?
* **check metrics** http://ec2-34-229-74-68.compute-1.amazonaws.com:3000/dashboard/db/dashboard?orgId=1 admin, admin

The devops access key is
```
-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEAosDSpIz+T7KUUOWzxlZ/Jy6/dprOg8aLxTgX0Nhae6e/CerwLSOfNZrDqgwo
VBNk7ToSxT0pEITFdUW1GYARgc4utPQzHvxPNFA5o3ViS9rbh++rMsqg461d8tdz+30N4ir/sQSj
X/4LlMm8G90wrXrJjjdZoBBObw3kkXAnJ3sSRUPyJN/ISLqIjvU7uJR8t+0o2dDUjPaw0TYivIVr
4qaq3ISSIlwu2BNyChcYD0GlzMnj5fw+R9LtfhXUPcVWj8ugkfFtXxhi2JCsc3fIqREw65o9h9lj
0Eu+V0xEPbE4jjKEhMjR0FZWQOJnOAFvhpDktmkbHvjWtqcJEDw9KwIDAQABAoIBAHvWD/DYvyBR
Fv0+6j09z142+cP7IqutxOf5OFXWaXKxPnEDbGBMPHYDHmIjAgSHBUJj76hYUwiYnc4Pji6q/acx
BOT28nbfMDzz1geD55kkG+og+Lia6TST02pVeZCfpJK0eP1uNAl0OceqgBELimBVj0tA3lcmUSe7
AHGRTpmAl37znVGkEi1q/7pu80YBfFiS3PkQctT+MsBlNjHja+rDssqDBe9medsugB0gTNk2IUpU
IXK280/A8TDUDLR19l+UwqG4+z9vD+gCDAqszfPZJZyoFNZEaktWF9q1xxzwCADQksaDN/4y/ED3
XfQ4ZfpB1hh++N4OQf59PcoKnyECgYEA7Eh54bxzRjiBFgQ7TetK85VaE2HumoAbeABrlYEz/aGm
0ilWCsXiG7NF3ZaZ4k491f6g5zA2YNNlctWb3vpV4OKpXXE9lznr0IHF+nR9jd+x/C4cmGY6HqUW
NQI+tI1IahuiOH73XZ64OC7oMPt6fiQ7OauykZpbbwBYlgZMB3MCgYEAsFWWXaI7rTsLT0FfJSDu
zMGxvrfqNyW6r3wIdjdwXiII19Yc4GjD1IYgg6UmpQkrg36pZNQfJBd5eh136C4TVdGMAZu1llc6
BoVQa0+K1YkHrZ7lKi0QYnFYNCi4P9hf/fi0r+jqRzRdQ/fG0XZ+5wVVGgLvXwP3pWVCMuQcVWkC
gYEAusrpH939O4w78I3T3Fug20Q8+4m2OYoBLTMX2g9UbLQ4z3hCPy4E/GUTXIRMjy3PkLdFuL7S
nmVAlDHuka5R6gEGZ4q4aC8wD5woSUGCaIBpkrVZgdl/JO7ZyXpG3DG9B7Vk30jwgaCSfkgG44JL
aiF2eLcV6imfEvexEJlVzaUCgYBDCgcEyi0OCyidlSjrIL4pMmq1K47sMHftR6af6yvZXe8mv8xy
tOHe5q9t3Vf33qigcYNNRiggvJv+hT2VFA9dzTEBW4WKBteUqxKL+c26qUI2C/bsNf3Ir3btPZ3v
CABWujtXtaF8OLhMouL/t6E/i5NzNDJ1WTjJtNmaJ4duIQKBgQChmN2+0GAKiaLukGPKTagv48ep
a309yoM65cmWSwmgeeHykbZlAkyKSwtpaNLkRhLjyGapRQunsH/shdundD+dcMy7oJtqSwxMJ+CH
VdPCAc6LcI+NOcTdKfd3rUs+7hhlLNvN+jjrFtQeB0hE7tzxPrh5m6sCO1Os3cfpaGy1iA==
-----END RSA PRIVATE KEY-----
```

Use this key in an emergency only (use your normal key under normal circumstances)