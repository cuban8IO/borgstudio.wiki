The kinds of repositories BorgStudio offers – local folder, SSH server, Hetzner Storage Box – are **providers**,
and every provider is a plugin. The built-in ones use the same API as external ones.

**Tools → Plugins…** lists the loaded plugins and opens the plugins folder (`plugins/` in the
[data folder](Troubleshooting#where-borgstudio-keeps-its-files)). An external plugin is a .NET assembly placed there;
BorgStudio loads it at startup.

Writing a plugin – the API, an example project and how to install it – is described in
[docs/plugins.md](https://github.com/cuban8IO/borgstudio/blob/main/docs/plugins.md) in the repository.

Only install plugins you trust: a plugin runs inside BorgStudio with your rights.
