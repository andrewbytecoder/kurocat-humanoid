# Kuro Humanoid

A lightweight humanoid desktop companion built with Go, Wails 3, Vue 3, and Vuetify.

The character floats above other windows in a frameless desktop window. The prototype includes idle breathing, greeting, and mood animations.

## Download

Get the latest Linux and Windows packages from [GitHub Releases](https://github.com/andrewbytecoder/kurocat-humanoid/releases).

### Linux

Download and extract `kurocat-humanoid-linux-amd64.tar.gz`, then run:

```sh
chmod +x kurocat-humanoid
./kurocat-humanoid
```

The Linux build uses GTK 4 and WebKitGTK 6. Install the matching runtime packages for your distribution if they are not already present.

### Windows

Download and extract `kurocat-humanoid-windows-amd64.zip`, then run `kurocat-humanoid.exe`. Microsoft Edge WebView2 Runtime is required.

## Development

Requirements: Go 1.26+, Node.js 22+, npm, and the [Wails 3 CLI](https://v3.wails.io/).

On Linux, install the GTK 4 and WebKitGTK 6 development packages required by Wails 3.

```sh
go install github.com/wailsapp/wails/v3/cmd/wails3@v3.2.0
cd frontend
npm ci
cd ..
wails3 dev
```

Build the application for the current platform with:

```sh
wails3 build
```

## Technology

- Go
- Wails 3
- Vue 3
- Vuetify

## License

Apache License 2.0. See [LICENSE](LICENSE).
