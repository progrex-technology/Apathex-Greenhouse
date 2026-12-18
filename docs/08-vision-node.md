# 08 · Vision node

[← Dashboard & assistant](07-dashboard-and-assistant.md) · Next: [Tech stack →](09-tech-stack.md)

## The camera cannot control anything

It photographs the greenhouse, and that is all. If every photo were replaced with a picture of a dying plant, nothing would move in response. **The camera observes. A human decides.**

The greenhouse's central promise is that the plants survive without the server. A camera is the opposite kind of component: network-dependent, open to interpretation and sometimes wrong. Letting it act would put exactly that into the path that keeps plants alive.

## What it is

A separate **ESP32-CAM** with its own WiFi connection. It shares only the 5 V supply with the main controller: no data link and no shared pins. It takes one photo a day, plus any a person requests, and uploads it over an encrypted connection with its own device credential.

## The board was not what it claimed to be

The board was sold with an OV2640 sensor, which compresses images in hardware. The sensor actually fitted is a different one that cannot. Instead of waiting for a replacement part, the team measured the alternative:

```text
raw 153,600 B  →  JPEG ~7,200 B   (~21× smaller)   in ~100 ms, memory flat
```

At one frame a day that is about 2.5 MB a year. **The case for replacing the sensor got weaker after measuring, not stronger.**

## Why "Request snapshot" does not fire instantly

The camera sits on a local network with no public address, so nothing on the internet can contact it. It asks the server every few seconds whether a photo has been requested. The dashboard says *"Requested, waiting for the camera to poll"* instead of showing a spinner that would suggest something is already on its way.

## Context saved with every photo

Each image records when it was taken, when it arrived, and **the shade position and grow-light state at that moment**. A photo taken with the shade closed then can never be mistaken for the plants changing.

## Its own credential, kept apart

The camera's password proves *which camera* and nothing more. It works on exactly two endpoints: upload, and "is a photo requested?". It is checked by a module that shares nothing with human login, so over months of changes a device cannot accidentally gain a person's permissions.

## What is next

The dataset exists: daily, consistent and with conditions attached. Growth tracking, leaf-area and canopy-coverage analysis would be built **on top of** it. They are not built yet, and the project does not claim them.
