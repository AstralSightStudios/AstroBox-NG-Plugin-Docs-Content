---
title: Introduction
---

## About AstroBox Plugins

To offer greater playability and customizability, AstroBox supports loading plugins written in JavaScript. AstroBox plugins provide a rich set of APIs that are simple to use and easy to get started with.

We provide a bundler template based on [Rspack](https://rspack.rs/) for AstroBox plugin development. Rspack is a bundler written in Rust that is nearly 100% compatible with the Webpack ecosystem, allowing any web frontend developer to get started quickly.

## Basic Information

AstroBox stores plugins under `%{appDataDir}/moe.astralsight.astrobox/plugins`. This directory contains multiple subdirectories named after each plugin, and each plugin folder typically contains a `manifest.json` file along with the main plugin files.

A typical plugin folder structure looks like this:

![](/assets/images/docs/plugin-v1/plugin-folder-tree.webp)
