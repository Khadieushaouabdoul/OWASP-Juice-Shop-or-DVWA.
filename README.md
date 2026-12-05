# OWASP-Juice-Shop-or-DVWA.
Isolate Lab
+-------------------------------------------------------------------+
|                        HOST MACHINE (OS)                          |
|                                                                   |
|  +-----------------------------+    +--------------------------+  |
|  |   Testing Environment       |    |   Target Environment     |  |
|  |   (Browser / Burp Suite /   |    |   (Docker Container / VM) |  |
|  |    Kali Linux VM)           |    |                          |  |
|  |                             |    |   App: OWASP Juice Shop  |  |
|  |   IP: 127.0.0.1 /           |    |   Port: 3000             |  |
|  |       192.168.56.101        |    |   Bind: 127.0.0.1:3000   |  |
|  +--------------+--------------+    +------------+-------------+  |
|                 |                                ^                |
|                 +--- Local Loopback / Host-Only -+                |
|                      Network (Isolated)                           |
|                                                                   |
|  [X] Inbound/Outbound Public Internet Bridge: DISABLED            |
+-------------------------------------------------------------------+
