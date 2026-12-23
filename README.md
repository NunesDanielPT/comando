# Comando

A web remote for Android TV that runs in the browser of any phone. It talks to the TV over ADB, so it does not depend on Google services or a certified device. Built for LineageOS Android TV on a Raspberry Pi 5.

The interface is in Portuguese.

## Features

- D-pad, OK, back, home, menu, volume and media keys
- Press animation and a light vibration on each key (iPhone with iOS 17.4 or later, and Android)
- Type text on the TV by typing or dictating with the phone keyboard (accents are removed)
- Install APK files from the phone or a computer

## Requirements

- A Docker host on the same network as the TV
- An existing external Docker network called `networksv2026` (or change the name in `docker-compose.yml`)

## Setup

1. **On the TV:** press *Settings > System > About > Build number* seven times, then turn on USB/Android debugging in *Developer options*. Note the TV's IP address.
2. **In Portainer:** *Stacks > Add stack*, paste `docker-compose.yml` and deploy. The first start takes about a minute.
3. **On the phone:** open `http://SERVER_IP:8099`, enter the TV's IP address under *Ligação ao Pi* and tap *Ligar*. Accept the prompt on the TV with "Always allow".
4. In Safari, use *Share > Add to Home Screen* to keep it as an app.

If the connection is refused, open *Developer options > Wireless debugging > Pair device with pairing code* on the TV, enter that port and code under *Emparelhar*, then connect using the port shown on the main Wireless debugging screen.

Give the TV a fixed IP address in the router, so the remote keeps finding it.

## Security

There is no password. Anyone who can reach port 8099 can control the TV and install apps on it. Keep it on the local network and do not forward the port to the internet.

## Status

Tested against a simulated ADB device only, not yet on real hardware.
