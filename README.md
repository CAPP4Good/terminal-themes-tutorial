# Terminal Themes Quickstart: Colors, Fonts and a Prompt

This is a short follow-up to James's talk, [A More Humane Terminal](https://notes.jpt.sh/talks/humane-terminal/1). The talk gave you better tools: Ghostty, fish, eza, zoxide, ripgrep and a few more. This guide is about how they look. You will pick a color theme, change the font, make a theme of your own, and set up a prompt that shows your git branch.

Every change in this guide is one line in a text file. If you do not like a change, delete the line and it goes away.

It takes about 20 minutes.

## What You Need

- **Ghostty** and **fish**, installed as in James's talk (`brew install --cask ghostty` and `brew install fish`).
- A text editor. [VS Code](https://code.visualstudio.com/) works, and so does `nano` in the terminal. Avoid TextEdit (see [Common Gotchas](#common-gotchas)).

On Windows? Read the [note for Windows users](#a-note-for-windows-users) first.

## How Colors Work in a Terminal

When fish shows an error, it asks the terminal for color 1. When eza lists a folder, it asks for color 4. Your terminal decides what color 1 and color 4 actually look like, using a palette of 16 colors numbered 0 to 15.

So you only change the palette, in one place, and fish, eza, ripgrep, git and your prompt all change with it:

| Slot | Name | Often used for |
|---|---|---|
| 0 | black | Dark backgrounds of some elements |
| 1 | red | Errors, deleted lines in git |
| 2 | green | Added lines in git, line numbers in ripgrep |
| 3 | yellow | Warnings, text in quotes |
| 4 | blue | Folders in eza |
| 5 | magenta | File names in ripgrep results |
| 6 | cyan | The arguments you type in fish |
| 7 | white | Regular text in many programs |
| 8 | bright black | Dim text, like fish's suggestions |
| 9 to 15 | bright versions of 1 to 7 | Bold text and highlights |

Besides the 16 slots, a theme also sets the `background`, the `foreground` (the default text color), the cursor and the selection color.

Colors are written as codes like `#61AFEF`: two characters each for red, green and blue. An online color picker will give you the code for any color you like.

## Step 1: Pick a Theme

Ghostty comes with hundreds of themes. Open Ghostty and run:

```
ghostty +list-themes
```

A preview opens. Move through the list with the arrow keys and the preview changes as you go. Press `/` to search by name and `q` to quit. This only previews themes. Nothing changes until you edit your config.

To get the plain list of names, so you can copy one exactly:

```
ghostty +list-themes --plain
```

Your Ghostty config is a text file at `~/.config/ghostty/config`. If it does not exist yet, create it and open it:

```
mkdir -p ~/.config/ghostty
touch ~/.config/ghostty/config
code ~/.config/ghostty/config
```

(`code` opens VS Code. Use `nano` instead if you prefer. Newer versions of Ghostty also read a file called `config.ghostty` in the same folder, and either name works.)

Add one line with the theme's name, with the same spaces and capital letters:

```
theme = Catppuccin Mocha
```

Save the file, then reload the config: **Ghostty > Reload Configuration** in the menu bar, or `Cmd+Shift+,`. The colors change right away.

Try this: make the theme follow your Mac's light and dark mode, with one theme for each.

```
theme = light:Catppuccin Latte,dark:Catppuccin Mocha
```

## Step 2: Font and Size

Two more lines in the same file:

```
font-family = JetBrains Mono
font-size = 15
```

JetBrains Mono comes with Ghostty, so this works without installing anything. To see every font Ghostty can use on your computer:

```
ghostty +list-fonts
```

Homebrew has most coding fonts. For example:

```
brew install --cask font-ibm-plex-mono
```

Then set `font-family = IBM Plex Mono` and reload. If the new font does not show up, quit Ghostty completely (`Cmd+Q`) and open it again.

The `eza --icons` alias from James's talk needs special icon symbols, usually called a "Nerd Font". Ghostty already has them built in, so the icons work with any font you pick.

## Step 3: Make Your Own Theme

A theme is a plain text file in `~/.config/ghostty/themes/`. The name of the file is the name of the theme.

We will make one called `harbor`. It is also in this repo at [`themes/harbor`](themes/harbor). Create the folder and the file:

```
mkdir -p ~/.config/ghostty/themes
code ~/.config/ghostty/themes/harbor
```

Paste this in and save:

```
background = #10161D
foreground = #C5CDD6
cursor-color = #E5C07B
selection-background = #2A3A4A
selection-foreground = #F2F5F8

palette = 0=#10161D
palette = 1=#E06C75
palette = 2=#7FC8A9
palette = 3=#E5C07B
palette = 4=#61AFEF
palette = 5=#C49BE0
palette = 6=#56C2C9
palette = 7=#C5CDD6
palette = 8=#5A6878
palette = 9=#F08A92
palette = 10=#9FDCC1
palette = 11=#F0D49A
palette = 12=#8CC6F5
palette = 13=#D7B8EE
palette = 14=#7FD8DE
palette = 15=#F2F5F8
```

Then change your config to `theme = harbor` and reload. With the prompt from Step 4, it looks like this:

![The harbor theme with eza, ripgrep, git and a Tide prompt](harbor-preview.png)

Some things that make a theme easy to read:

- A very dark background with light gray text. Pure white on pure black looks sharp at first, but it tires your eyes over a long night of problem sets.
- A dim color in slot 8 that is still readable. fish uses it for suggestions, and they should look different from what you actually typed.
- You do not need 16 different colors. A theme with mostly grays and one or two strong colors can look great.

Try this before you move on: change only `palette = 4` to something loud like `#FF00FF`, reload, and run `eza`. Your folders turn pink and nothing else changes. Changing one slot at a time is the fastest way to learn what each one controls. Put it back when you are done.

If you want a starting point, [iterm2colorschemes.com](https://iterm2colorschemes.com) has previews of the same themes that come with Ghostty. Pick one you almost like, copy its colors into your own file, and change only what bothers you.

## Step 4: A Prompt with Tide

The prompt is the text before your cursor. Tide, one of the honorable mentions at the end of James's talk, replaces fish's default prompt with one that shows your folder, your git branch and how long a slow command took.

First install fisher, a plugin manager for fish, then Tide. Run these inside fish:

```
brew install fisher
fisher install IlanCosman/tide@v6
```

A setup wizard opens. Answer with the number keys and watch the preview change. "Lean" is the simplest style. Most answers are up to you, with one exception:

**Important:** for "Prompt colors", choose **16 colors**. With "True color", Tide uses its own colors and ignores your theme. With "16 colors", it uses your palette, so the prompt always matches the rest of the terminal.

You can run the wizard again at any time:

```
tide configure
```

Inside a git repo, Tide shows something like `main !1 ?2`. That means you are on the branch `main`, 1 file has changes, and 2 files are new and not tracked by git yet. When everything is committed, you only see `main`.

Try this: put your own word at the start of the prompt. Run these one at a time:

```
function _tide_item_me
    _tide_print_item me cappie
end
```

```
funcsave _tide_item_me
set -U tide_me_color brgreen
set -U tide_me_bg_color normal
set -U tide_left_prompt_items me $tide_left_prompt_items
```

Then restart fish with `exec fish`. Change `cappie` to your initials, your name, or anything short. `brgreen` is slot 10 of your palette, so this follows your theme too.

## Step 5: Color What You Type

fish colors your command while you type it: the command, its arguments, anything in quotes, and errors. The easiest way to change these colors is fish's own settings page:

```
fish_config
```

It opens in your browser. Pick a color scheme in the **Colors** tab. If you use Tide, do not pick anything in the **Prompt** tab, because that would replace Tide.

You can also set one color at a time, with the names of your palette's slots (`red`, `green`, `brblue` and so on):

```
set -U fish_color_command yellow
set -U fish_color_param cyan
set -U fish_color_autosuggestion brblack
```

The change shows up right away, and `-U` keeps it for every future fish session.

## Bonus: Make Other Tools Match

### Claude Code

[Claude Code](https://code.claude.com/docs/en/overview) also runs in the terminal, but by default it uses its own colors. To make it use your palette, open Claude Code and run:

```
/theme
```

Choose the dark (or light) option marked **ANSI colors only**. Its text, code and highlights now come from your 16 slots, like everything else.

If it is your first time using it:

- Open it inside a project folder (`cd` into the folder, then run `claude`). That folder is where it works.
- By default it asks before it edits a file or runs a command, so read what it wants to do before you say yes. If the bottom line says **auto mode on**, it will approve some actions by itself. Press `Shift+Tab` until that line goes away.

### An Old-Monitor Effect

Ghostty can run shaders, small programs that add effects like the scanlines and glow of an old CRT monitor. Search GitHub for "ghostty shaders", save a `.glsl` file in `~/.config/ghostty/shaders/`, and add this line to your config:

```
custom-shader = ~/.config/ghostty/shaders/crt.glsl
```

It is only decoration, and it uses a bit more battery.

## Common Gotchas

- `touch: No such file or directory`: the folder does not exist yet. Run `mkdir -p` with the folder's path first.
- You saved the config and nothing changed: reload with **Ghostty > Reload Configuration**. For a new font, quit Ghostty with `Cmd+Q` and open it again.
- Ghostty shows a config error: check the theme name. It has to match `ghostty +list-themes --plain` exactly, spaces and capitals included.
- TextEdit broke the config: TextEdit can save formatted text, and Ghostty cannot read it. Use VS Code or `nano`. If you have to use TextEdit, choose **Format > Make Plain Text** before you save.
- `>` and `>>`: if you add lines to a file from the terminal, `echo 'text' > file` replaces the whole file, and `echo 'text' >> file` adds a line at the end.
- Tide ignores your theme: you chose "True color". Run `tide configure` again and choose "16 colors".
- fisher says there are "conflicting files": you have your own prompt saved in `~/.config/fish/functions/fish_prompt.fish`. Move it out of that folder (or rename it), then install Tide.
- A red `[1]` in your prompt (or `✘ 1` with Tide): your setup is fine. It means the last command failed, and the number is its exit code.
- Paste one command at a time. If you paste several, fish runs them in order, and if one of them fails or opens a new shell, the rest are left waiting.

## A Note for Windows Users

Ghostty does not run on Windows yet. James suggests Alacritty, and Windows Terminal (which comes with Windows 11) works well too. The ideas in this guide are the same:

- Themes: in Windows Terminal, go to **Settings**, open your profile, and choose a **Color scheme** under **Appearance**. To make your own, open the settings JSON file and add a scheme to the `schemes` list. It uses the same 16 colors with different names: `black`, `red`, `green`, `yellow`, `blue`, `purple`, `cyan`, `white`, then `brightBlack` through `brightWhite`, plus `background`, `foreground` and `cursorColor`. The `harbor` colors from Step 3 work there as they are.
- Font: on the same **Appearance** page.
- fish, Tide and Step 5 run inside WSL, so they work exactly as written above.

## Theme Inspo

Here are some ideas to make your terminal your own:

- Colors from your country's flag, your favorite team, or a painting you like.
- A different theme for each project, so you always know which window is which.
- A light theme for the library during the day and a dark one at night (the `light:...,dark:...` line from Step 1).
- Only grays and one accent color.
- The time in your prompt. Tide's wizard asks if you want it.
- Your initials in your prompt (Step 4).

## Next Steps

The talk is based on two posts by James, with more tips for the tools themselves: [part 1](https://www.jpt.sh/posts/like-your-terminal-part-1/) and [part 2](https://www.jpt.sh/posts/like-your-terminal-part-2/).

- [Ghostty documentation](https://ghostty.org/docs) lists every config option, like padding around the text, transparency and keyboard shortcuts.
- [Tide on GitHub](https://github.com/IlanCosman/tide) has every item you can show in your prompt.
- [`config.example`](config.example) in this repo is a full Ghostty config with a comment on every line.

Happy Hacking!
