# I don't like using fish as the default terminal. How can I go back to bash?

Put an empty file called `.no-bash-to-fish` in `~/.config/fish/` to disable automatic fish routing.

Do note that starship is only configured for use with fish. You will need to edit your `.bashrc` to use it!

# I don't like using starship. How do I turn it off?

Put an empty file called `starship.fish` in `~/.config/fish/conf.d` to disable starship.