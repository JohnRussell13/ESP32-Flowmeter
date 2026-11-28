# ESP32-Flowmeter

Rust firmware for the irrigation flow sensor of [degarden](https://github.com/JohnRussell13/degarden). An ESP32-C6 counts pulses from a flow meter to measure how much water was added to the soil, sends the amount over Wi-Fi to the degarden backend, and returns to light sleep until water flows again.

Rust (no_std, esp-hal). The code is in `esp32c6/`; copy `esp32c6/.env.example` to `.env` and set the backend host and port before building.
