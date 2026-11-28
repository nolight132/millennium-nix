# Millennium for NixOS

Packages the official prebuilt [Millennium](https://github.com/SteamClientHomebrew/Millennium)
release for x86_64-linux, including its 32-bit components. No C++, Rust or
TypeScript compilation is needed.

The archive's SHA-256 is pinned. Packaging sets Nix library paths and ELF
interpreters, then checks all nine binaries with the matching 32/64-bit loaders.

## Build

```sh
nix build github:nolight132/millennium-nix
```

`default`, `millennium` and `millennium-bin` select the binary package.
`millennium-steam` selects Steam with Millennium integrated.

## NixOS

Add the input:

```nix
inputs.millennium.url = "github:nolight132/millennium-nix";
```

Use its overlay and Steam package:

```nix
{ inputs, pkgs, ... }:
{
  nixpkgs.overlays = [ inputs.millennium.overlays.default ];
  programs.steam = {
    enable = true;
    package = pkgs.millennium-steam;
  };
}
```

The flake's nixpkgs remains independently locked so consumers share the same
binary package. The Steam profile disables Millennium's self-updater; versions
are managed by Nix.

## Binary cache

The personal Nix builder publishes this package to `nixpkgs-nolight`:

```nix
nix.settings = {
  extra-substituters = [ "https://nixpkgs-nolight.cachix.org" ];
  extra-trusted-public-keys = [
    "nixpkgs-nolight.cachix.org-1:SBWHxL9ZOy1jY9hGvTJPEifa/v0Fm2Y+qiMrqb8QdKM="
  ];
};
```

## Update

Change `version` and the release archive's SHA-256 in `package.nix`. To update
runtime libraries, run `nix flake update`. Verify with:

```sh
nix flake check --no-build
nix build
```

Commit and push. The builder picks up the new commit on its next pass; consumers
update their Millennium input with `nix flake update millennium`.
