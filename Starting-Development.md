In case you want to get started with developing on OyasumiVR, you're in the right place! On this page you will find instructions on how to set up the project, as well as various details regarding tthe project that might come in useful.

## Setting up your environment

### Installing Prerequisites

#### NodeJS
Start by installing [NodeJS](https://nodejs.org/en/download/). This is necessary for building the web frontend for the main UI, and running most of OyasumiVR's build scripts.

#### Install Rust & Tauri

Next, follow Tauri's [prerequisites](https://tauri.app/v1/guides/getting-started/prerequisites). Tauri is the Rust-based desktop framework that OyasumiVR is built with, so you need its development tools to get started.

After you've followed their prerequisites, verify you have at least the following tools installed:
- VS C++ Build tools
- WebView2
- Rust Stable
- The Tauri CLI

#### Install Clang
Next, you need to [install clang](https://rust-lang.github.io/rust-bindgen/requirements.html#windows). This is required for generating the bindings to OpenVR.

Following the linked guide, make sure to:
1. Install Clang (e.g. through `winget install LLVM.LLVM`)
2. Set the `LIBCLANG_PATH` environment variable to the `bin` directory of your LLVM install.

#### Install the .NET 7 SDK
Install the [.NET 7 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/7.0). This is required for building the SteamVR overlay sidecar.

### Initializing the project
Now that you've got all the prerequisites installed, we can start by setting up the project:

1. Check out Oyasumi somewhyere on your machine: `git clone https://github.com/Raphiiko/OyasumiVR.git`
2. Change into the new project directory: `cd OyasumiVR`
3. Run the initialization script with `npm run init`. This will install all required npm packages for both the main UI and the overlay UI, and move the necessary files into places where they need to go.
4. Now run `npm run build:pre`. 

Now you're all set up! From here on, you can run `npm run start` or `npm run dev` to start OyasumiVR. Check out the [NPM Scripts](#npm-scripts) section for the difference between these two.

## NPM Scripts

In this section I've documented some of the more notable NPM scripts and what they do.

<table>
<tr>
<th>Script</th>
<th>Description</th>
</tr>

<tr>
<td><code>npm run start</code></td>
<td>
Runs Oyasumi in 'Release' mode.
<br><br>
This has the following effects:
- Ports for gRPC are randomly allocated on the core and overlay sidecar.
- OyasumiVR will launch the most recently built overlay sidecar.
</td>
</tr>

<tr>
<td><code>npm run start</code></td>
<td>
Runs Oyasumi in 'Release' mode.
<br><br>
This has the following effects:
- Ports for gRPC are randomly allocated on the core and overlay sidecar.
- OyasumiVR will launch the most recently built overlay sidecar.
</td>
</tr>

</table>

## Development Ports

