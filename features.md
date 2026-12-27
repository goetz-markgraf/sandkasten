# Sandkasten

This project helps to easily set up an sbx-based Docker Sandbox for a project.
The goal is that with this foundation, a sandbox can be easily set up in a new project that secures an AI agent running inside it.
We use the agent `opencode`.

This directory contains the Sandkasten template, instructions on how to use it, and a plugin that allows opencode to easily access the models you want without having to list them individually in `opencode.json`.

## Feature Overview

The template, the plugin, and the instructions should be able to:

- be easy to set up for different projects
- be usable with different AI model providers
- allow per-project determination of which additional dev tools the agent has available, beyond plain Linux (e.g. node, cargo/rust, jvm, but also gradle, maven, etc.)
- have very restrictive network permissions (including to model providers), only specifically selected endpoints can be reached from the sandbox
- have API keys only outside the sandbox, the environment inside the sandbox does not contain them
- keep the opencode session history outside the sandbox, so it can be analyzed and also survives recreating a sandbox
- dynamically generate the list of possible LLMs depending on the model provider
