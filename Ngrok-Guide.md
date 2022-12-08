# Using Ngrok

Using ngrok to "portforward" your socket server, can seem confusing. This guide will show you how to set it up with simple explanations.

1. Signup for ngrok: [NGROK](https://dashboard.ngrok.com/signup)
2. Download for your OS
    - MACOS
        - [AMD64](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-darwin-amd64.zip)
    - LINUX
        - [64-Bit](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-amd64.tgz)
        - [32-Bit](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-386.tgz)
        - [ARM](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-arm.tgz)
        - [ARM64](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-linux-arm64.tgz)
    - WINDOWS
        - [64-Bit](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-windows-amd64.zip)
        - [32-Bit](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-windows-386.zip)
    - FREEBSD
        - [64-Bit](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-freebsd-amd64.tgz)
        - [32-Bit](https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-v3-stable-freebsd-386.tgz)
3. Add your Authentication to your ngrok

**IT WILL LOOK LIKE BELOW IN THE DASHBOARD**
    <img src="https://i.imgur.com/GCUjA8s.png" width="1024">

4. Start a NGROK Tunnel via `ngrok tcp<SERVER_PORT>`
5. Put in the following details into the lines
```py
HOST = x.tcp.ngrok.io # ex: 4.tcp.ngrok.io
PORT = PORT # 17806 (from 4.tcp.ngrok.io:17806)