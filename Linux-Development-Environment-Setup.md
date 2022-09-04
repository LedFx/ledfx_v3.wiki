1. `sudo apt install git build-essential pkg-config libportaudio2 portaudio19-dev aubio-tools libasound-dev libportaudio2 libportaudiocpp0 libsamplerate0 libsamplerate0-dev libaubio-dev libaubio-doc`

[Optional, Recommended - install Portaudio with Pulseaudio support]
```
sudo apt-get install libpulse-dev autoconf automake make libtool 
git clone https://github.com/illuusio/portaudio
cd portaudio/
autoreconf -fiv
./configure
sudo make -j4 install
sudo ldconfig
```
2. `git clone https://github.com/ledfx/ledfx_rewrite`
3. `cd ledfx_rewrite`
4. `go run ./cmd/ledfx/`

Note - Difficult to get audio into WSL. Recommended to install to a native linux machine (eg. raspberry pi) and connect via vscode remote ssh.