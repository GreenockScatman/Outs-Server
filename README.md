# Outs Dedicated Server

Download the protocol 10 Linux x86-64 build from [Releases](../../releases).

Extract the archive and start a headless server:

```sh
tar -xzf OUTS-Server-protocol-10-linux-x86_64.tar.gz
./OUTS-Server.x86_64 --headless -- --bind=127.0.0.1 --port=2456
```

Use a protocol 10 Outs client to connect. The example listens locally on UDP
2456. The archive includes checksums and notices for Godot and bundled fonts.
