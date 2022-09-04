1. `sudo apt install git build-essential pkg-config libsamplerate0 libsamplerate0-dev aubio-tools libasound-dev libaubio-dev libaubio-doc`

Recommended - install Portaudio with Pulseaudio support:
```
sudo apt-get install libpulse-dev autoconf automake make libtool 
git clone https://github.com/illuusio/portaudio
cd portaudio/
autoreconf -fiv
./configure
sudo make -j4 install
export LD_LIBRARY_PATH='$LD_LIBRARY_PATH:/usr/local/lib'
sudo ldconfig
```

If you would rather install Portaudio without PulseAudio support:
`sudo apt install libportaudio2 portaudio19-dev libportaudiocpp0`

_Note - you cannot have both installations of Portaudio, it will cause errors: https://stackoverflow.com/questions/54968501/how-to-fix-portaudio-error-portaudio-not-initialized_

2. `git clone https://github.com/ledfx/ledfx_rewrite`
3. `cd ledfx_rewrite`
4. `go run ./cmd/ledfx/`

Note - Difficult to get audio into WSL. Recommended to install to a native linux machine (eg. raspberry pi) and connect via vscode remote ssh.