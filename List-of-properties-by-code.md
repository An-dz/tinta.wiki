These are all the symbols recognised by _Tinta_ by their codes, this list is mostly a way to make sure the symbol you're using is correct.

For what each code does read the [Wikipedia article][1] and the [ECMA-48 standard][2] (page 61).

Code | prototypes
---- | ----------
0    | `reset`
1    | `bold` `bright`
2    | `faint` `dim`
3    | `italic`
4    | `_` `underline`
5    | `blink` `slow_blink` `blink_slow` `slowBlink` `blinkSlow`
6    | `rapid_blink` `blink_rapid` `fast_blink` `blink_fast` `rapidBlink` `blinkRapid` `fastBlink` `blinkFast`
7    | `reverse` `inverse` `invert` `swap`
8    | `conceal` `hide` `hidden`
9    | `crossed` `crossed_out` `strike` `strikethrough` `strike_through` `crossedOut` `strikeThrough`
10   | `font10` `font0` `font_primary` `primary_font` `font_normal` `normal_font` `fontPrimary` `primaryFont` `fontNormal` `normalFont`
11   | `font11` `font1`
12   | `font12` `font2`
13   | `font13` `font3`
14   | `font14` `font4`
15   | `font15` `font5`
16   | `font16` `font6`
17   | `font17` `font7`
18   | `font18` `font8`
19   | `font19` `font9`
20   | `font20` `fraktur` `gothic`
21   | `__` `underline2` `double_underline` `underline_double` `doubleUnderline` `underlineDouble`
22   | `normal` `normal_color` `color_normal` `normal_intensity` `intensity_normal` `bold_off` `bright_off` `faint_off` `dim_off` `normalColor` `colorNormal` `normalIntensity` `intensityNormal` `boldOff` `brightOff` `faintOff` `dimOff`
23   | `italic_off` `fraktur_off` `gothic_off` `italicOff` `frakturOff` `gothicOff`
24   | `_off` `__off` `underline_off` `underlineOff`
25   | `blink_off` `blinkOff`
26   | No standard, reserved by ECMA-48
27   | `reverse_off` `inverse_off` `invert_off` `swap_off` `reverseOff` `inverseOff` `invertOff` `swapOff`
28   | `reveal` `conceal_off` `hide_off` `hidden_off` `concealOff` `hideOff` `hiddenOff`
29   | `crossed_off` `crossed_out_off` `strike_off` `strikethrough_off` `strike_through_off` `crossedOff` `crossedOutOff` `strikeOff` `strikethroughOff` `strikeThroughOff`
30   | `black` `fg_black` `black_fg` `fgBlack` `blackFg`
31   | `red` `fg_red` `red_fg` `fgRed` `redFg`
32   | `green` `fg_green` `green_fg` `fgGreen` `greenFg`
33   | `yellow` `fg_yellow` `yellow_fg` `fgYellow` `yellowFg`
34   | `blue` `fg_blue` `blue_fg` `fgBlue` `blueFg`
35   | `magenta` `fg_magenta` `magenta_fg` `fgMagenta` `magentaFg`
36   | `cyan` `fg_cyan` `cyan_fg` `fgCyan` `cyanFg`
37   | `white` `fg_white` `white_fg` `fgWhite` `whiteFg`
38   | `fg(r, g, b)` `fg(h, s, l)` `fg(hex)` `fg(index)` `rgb(r, g, b)` `hsl(h, s, l)` `hex(hex)` `palette(index)` `fg_rgb(r, g, b)` `fg_hsl(h, s, l)` `fg_hex(hex)` `fg_palette(index)` `rgb_fg(r, g, b)` `hsl_fg(h, s, l)` `hex_fg(hex)` `palette_fg(index)` `fgRgb(r, g, b)` `fgHsl(h, s, l)` `fgHex(hex)` `fgPalette(index)` `rgbFg(r, g, b)` `hslFg(h, s, l)` `hexFg(hex)` `paletteFg(index)`
39   | `default_fg` `fg_default` `defaultFg` `fgDefault`
40   | `bg_black` `black_bg` `bgBlack` `blackBg`
41   | `bg_red` `red_bg` `bgRed` `redBg`
42   | `bg_green` `green_bg` `bgGreen` `greenBg`
43   | `bg_yellow` `yellow_bg` `bgYellow` `yellowBg`
44   | `bg_blue` `blue_bg` `bgBlue` `blueBg`
45   | `bg_magenta` `magenta_bg` `bgMagenta` `magentaBg`
46   | `bg_cyan` `cyan_bg` `bgCyan` `cyanBg`
47   | `bg_white` `white_bg` `bgWhite` `whiteBg`
48   | `bg(r, g, b)` `bg(h, s, l)` `bg(hex)` `bg(index)` `rgb(r, g, b)` `hsl(h, s, l)` `hex(hex)` `palette(index)` `bg_rgb(r, g, b)` `bg_hsl(h, s, l)` `bg_hex(hex)` `bg_palette(index)` `rgb_bg(r, g, b)` `hsl_bg(h, s, l)` `hex_bg(hex)` `palette_bg(index)` `bgRgb(r, g, b)` `bgHsl(h, s, l)` `bgHex(hex)` `bgPalette(index)` `rgbBg(r, g, b)` `hslBg(h, s, l)` `hexBg(hex)` `paletteBg(index)`
49   | `default_bg` `bg_default` `defaultBg` `bgDefault`
50   | No standard, reserved by ECMA-48
51   | `frame`
52   | `encircle`
53   | `overline`
54   | `frame_off` `encircle_off` `frameOff` `encircleOff`
55   | `overline_off` `overlineOff`
56   | No standard, reserved by ECMA-48
57   | No standard, reserved by ECMA-48
58   | No standard, reserved by ECMA-48
59   | No standard, reserved by ECMA-48
60   | Unused and rarely supported (request if you need this)
61   | Unused and rarely supported (request if you need this)
62   | Unused and rarely supported (request if you need this)
63   | Unused and rarely supported (request if you need this)
64   | Unused and rarely supported (request if you need this)
65   | Unused and rarely supported (request if you need this)
90   | `grey` `gray` `grey_fg` `gray_fg` `fg_grey` `fg_gray` `bright_black` `black_bright` `fg_bright_black` `fg_black_bright` `bright_black_fg` `black_bright_fg` `fgGrey` `fgGray` `greyFg` `grayFg` `brightBlack` `blackBright` `fgBrightBlack` `fgBlackBright` `brightBlackFg` `blackBrightFg`
91   | `bright_red` `red_bright` `fg_bright_red` `fg_red_bright` `bright_red_fg` `red_bright_fg` `brightRed` `redBright` `fgBrightRed` `fgRedBright` `brightRedFg` `redBrightFg`
92   | `bright_green` `green_bright` `fg_bright_green` `fg_green_bright` `bright_green_fg` `green_bright_fg` `brightGreen` `greenBright` `fgBrightGreen` `fgGreenBright` `brightGreenFg` `greenBrightFg`
93   | `bright_yellow` `yellow_bright` `fg_bright_yellow` `fg_yellow_bright` `bright_yellow_fg` `yellow_bright_fg` `brightYellow` `yellowBright` `fgBrightYellow` `fgYellowBright` `brightYellowFg` `yellowBrightFg`
94   | `bright_blue` `blue_bright` `fg_bright_blue` `fg_blue_bright` `bright_blue_fg` `blue_bright_fg` `brightBlue` `blueBright` `fgBrightBlue` `fgBlueBright` `brightBlueFg` `blueBrightFg`
95   | `bright_magenta` `magenta_bright` `fg_bright_magenta` `fg_magenta_bright` `bright_magenta_fg` `magenta_bright_fg` `brightMagenta` `magentaBright` `fgBrightMagenta` `fgMagentaBright` `brightMagentaFg` `magentaBrightFg`
96   | `bright_cyan` `cyan_bright` `fg_bright_cyan` `fg_cyan_bright` `bright_cyan_fg` `cyan_bright_fg` `brightCyan` `cyanBright` `fgBrightCyan` `fgCyanBright` `brightCyanFg` `cyanBrightFg`
97   | `bright_white` `white_bright` `fg_bright_white` `fg_white_bright` `bright_white_fg` `white_bright_fg` `brightWhite` `whiteBright` `fgBrightWhite` `fgWhiteBright` `brightWhiteFg` `whiteBrightFg`
100  | `grey_bg` `gray_bg` `bg_grey` `bg_gray` `bg_bright_black` `bg_black_bright` `bright_black_bg` `black_bright_bg` `bgGrey` `bgGray` `greyBg` `grayBg` `bgBrightBlack` `bgBlackBright` `brightBlackBg` `blackBrightBg`
101  | `bg_bright_red` `bg_red_bright` `bright_red_bg` `red_bright_bg` `bgBrightRed` `bgRedBright` `brightRedBg` `redBrightBg`
102  | `bg_bright_green` `bg_green_bright` `bright_green_bg` `green_bright_bg` `bgBrightGreen` `bgGreenBright` `brightGreenBg` `greenBrightBg`
103  | `bg_bright_yellow` `bg_yellow_bright` `bright_yellow_bg` `yellow_bright_bg` `bgBrightYellow` `bgYellowBright` `brightYellowBg` `yellowBrightBg`
104  | `bg_bright_blue` `bg_blue_bright` `bright_blue_bg` `blue_bright_bg` `bgBrightBlue` `bgBlueBright` `brightBlueBg` `blueBrightBg`
105  | `bg_bright_magenta` `bg_magenta_bright` `bright_magenta_bg` `magenta_bright_bg` `bgBrightMagenta` `bgMagentaBright` `brightMagentaBg` `magentaBrightBg`
106  | `bg_bright_cyan` `bg_cyan_bright` `bright_cyan_bg` `cyan_bright_bg` `bgBrightCyan` `bgCyanBright` `brightCyanBg` `cyanBrightBg`
107  | `bg_bright_white` `bg_white_bright` `bright_white_bg` `white_bright_bg` `bgBrightWhite` `bgWhiteBright` `brightWhiteBg` `whiteBrightBg`

[1]: https://en.wikipedia.org/wiki/ANSI_escape_code
[2]: http://www.ecma-international.org/publications/standards/Ecma-048.htm
