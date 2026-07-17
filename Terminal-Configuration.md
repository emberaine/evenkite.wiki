# I don't like using fish as the default terminal. How can I go back to bash?

Put an empty file called `.no-bash-to-fish` in `~/.config/fish/` to disable automatic fish routing.

Do note that oh-my-posh is only configured for use with fish. You will need to edit your `.bashrc` to use it!

# I don't like using oh-my-posh. How do I turn it off?

Put an empty file called `oh-my-posh.fish` in `~/.config/fish/conf.d` to disable oh-my-posh.

# I want to use a custom oh-my-posh theme. How do I do that?

Put a file called `oh-my-posh.fish` in `~/.config/fish/conf.d` and add:

```sh
oh-my-posh init fish --config ~/.config/theme.omp.json | source
```

From there, you can create a `theme.omp.json` in your `.config` folder with the theme you want.

> [!NOTE]
> You can find themes for oh-my-posh [here](https://ohmyposh.dev/docs/themes).