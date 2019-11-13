```
{
    "autosave": false,
    "background": false,
    "colors": true,
    "retries": 5,
    "retry-pause": 5,
    "syslog": false,
    "log-file": null,
    "print-time": 60,
    "av": 0,
    "safe": false,
    "max-cpu-usage": 85,
    "cpu-priority": 3,
    "pools": [
        {
            "algo": "cn/bbc",
            "url": "18.139.37.48:3333",//this is the pool address you will connect to
            "user": "1jtacnnqtrmm6g7n0tphyjrqp0rkapvr49m2qwhx8kt6x8c83mh2c19ds",//this is your wallet address
            "pass": "x",
            "rig-id": "your name",//this is your name
            "nicehash": true,
            "keepalive": true,
            "enabled": true,
            "tls": false,//if you use the port 9999,you should set it as ture,SSL support
            "tls-fingerprint": null
        }
    ],
    "threads": 1,
    "api": {
        "port": 0,
        "access-token": null,
        "worker-id": null
    }
}
```