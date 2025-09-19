# Galactic

_A standard colorscheme to rule the entirety of the Galactic Empire!_

![A demonstration of Galactic in Suckless's st](.github/demo.png)

This is a theme for (Neo)Vim. It is inspired by Solarized, Gruvbox, and Tomorrow
Night. Its color pallete is designed with careful consideration to human
perception using CIELab/LCh color spaces. It is easy on the eyes for lengthy
coding sessions, takes advantage of transparency, and maintains neutral tones
such that it does not clash with other colorschemes.

This colorscheme utilizes true (24-bit) color, and as such requires a terminal
which provides true-colors, though it will attempt to find close colors for
non-24-bit terminals. I recommend checking out [Suckless's st](https://st.suckless.org/).
So you'll need:

- NeoVim with `termguicolors` set, **and**
- [a true-color enabled terminal](https://gist.github.com/XVilka/8346728).

## Options

The following options are inherited from Solarized, although their effects may
be slightly different from those in the original Solarized:

- `g:galactic_visibility`: one of `"normal"` (default), `"low"`, `"high"`;
- `g:galactic_diffmode`: one of `"normal"` (default), `"low"`, `"high"`;
- `g:galactic_termtrans`: make terminal background transparent if set to `1`
  (default: `0`).

The following options were not available in the original Solarized:

- `g:galactic_statusline`: one of `"normal"` (default), `"low"` or `"flat"`;
- `g:galactic_term_italics`: set to `1` to enable italics in the terminal
  (default is `0`).
- `g:galactic_old_cursor_style`: set to `1` if you want to use the original
  Galactic's cursor style (default: `0`). By default, the cursor is orange/red
  in light themes, and blue in dark themes (but please note that your terminal
  may override the cursor's color).
- `g:galactic_extra_hi_groups`: set to `1` to enable Galactic
  filetype-specific syntax highlighting groups (default is `0`). Please be aware
  that there is [a long standing
  issue](https://github.com/altercation/solarized/issues/102) with extra
  highlight groups.
- `g:galactic_use16`: see above.

All these options may be used with any Galactic variant.

## Troubleshooting

**Hey, I do not get the right colors when running Vim inside tmux or in my
favourite true-color enabled terminal!**

It may also be necessary to add the following to your `tmux.conf`:

```
# Add truecolor support
set-option -ga terminal-overrides ",xterm-256color:Tc"
# Default terminal is 256 colors
set -g default-terminal "tmux-256color"
```

See also these threads:

- [Colors are off when running Vim via SSH inside tmux](https://github.com/lifepillar/vim-solarized8/issues/4#issuecomment-985416964)
- [Comments look weird in tmux](https://github.com/lifepillar/vim-solarized8/issues/109)

## Hacking

Do you want to hack the theme? Install
[Colortemplate v2](https://github.com/lifepillar/vim-colortemplate), edit the
`templates/*.colortemplate` files, then rebuild the color schemes.

If you extend or improve Galactic, please consider submitting a pull request!
