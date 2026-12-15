# Browser RPN Calculator: Analysis, Specification, Use Cases

Status: **DRAFT for review.** Items marked **[Q#]** are open questions. Each has a proposed default, which I will implement unless you say otherwise.

---

## 1. Analysis of the request

### 1.1 Requirements as stated

| # | Requirement | Interpretation |
|---|---|---|
| R1 | Browser RPN calculator | Reverse Polish Notation, stack based, runs entirely client side |
| R2 | Single HTML file | HTML, CSS and JS inline; no build step, no external libraries, no CDN |
| R3 | PC and mobile | Responsive layout; hardware keyboard on PC, on-screen keypad on touch devices |
| R4 | Add to the mobile home screen | Installable as a web app (standalone, own icon). See risks in 1.3 |
| R5 | Monospaced font | System monospace font stack for everything, including buttons |
| R6 | Infinite stack | No fixed depth (not 4 like HP). The limit is memory only |
| R7 | Stack numbered, newest at the bottom, `#1` | The bottom row is the top of stack and is labelled `#1`. Numbers grow upward, so older items have higher numbers |
| R8 | Numbers need Enter | Typing digits fills an entry buffer. Only Enter pushes it onto the stack |
| R9 | Operators act immediately | `+ - * /` etc. execute on the keypress, with no Enter |
| R10 | Complex functions need no Enter, via prefix codes | See interpretation below |
| R11 | Mobile keypad shows the operators next to digits and Enter; too many operators are grouped | Operators `+ − × ÷ ^ %` and stack keys are always on screen; the other functions sit in tabbed groups (2.9) |
| R12 | Binary and hexadecimal representation | Entry and display in DEC / HEX / OCT / BIN, bitwise operations, word sizes (2.13) |
| R13 | Modulo arithmetic | Modulo operator, plus modular inverse, modular power, gcd/lcm, and a modular mode that reduces every result (2.14) |

### 1.2 Interpretation of R10 (the main design decision)

I read "prefix codes" in the information-theory sense: a **prefix-free code set**. No code is the beginning of another code. A function therefore fires the moment its code is complete, and no terminator key is needed.

- Frequent functions get a single key: `s` = sin, `q` = sqrt.
- Rarer ones use a group key plus a second key: `a` then `s` = asin.
- Because the set is prefix-free, `s` can never be confused with a longer code that starts with `s`.
- After a group key, the UI shows the available second keys, so codes are discoverable and don't have to be memorised.

**Wait-then-fire rule (your `sin` / `san` example).** Suppose a code table contained both `sin` and `san`. Then `s` alone does nothing, because it is only the start of a code. After `a` the typed text is `sa`, which belongs to exactly one operator, so `san` runs. In general, a code fires on the first key after which no other code can still match. The code table is checked at start-up: if one code is a prefix of another, the page refuses to load and reports the clash. This means a clash cannot slip in unnoticed when codes are added. A wrong key leaves nothing half-done: it cancels the pending code with a message, and `Esc` or `Backspace` cancels it deliberately.

On touch devices the same code table is reachable by tapping keys. Group keys open a sub-keypad, so the behaviour is identical to typing.

### 1.3 Risks and constraints

1. **"Single file" and "add to home screen" conflict slightly.**
   - Android Chrome and iOS Safari can install a page as a standalone app. This needs a manifest, an icon and a meta tag.
   - All three can be inlined (data-URI manifest, SVG/PNG icon, `apple-mobile-web-app-capable`).
   - A service worker must be a separate file, so true offline caching is not possible in one file. The browser's normal HTTP cache will still usually allow reuse offline, but it is not guaranteed. The saved stack lives in `localStorage` and is unaffected.
   - The page **must be served over HTTPS** (e.g. GitHub Pages, Netlify, your own server). A `file://` page cannot be added to a phone's home screen. **[Q1]**
2. **Mobile has no hardware keyboard.** A custom on-screen keypad is required. The entry line must not be an `<input>`, otherwise the OS keyboard pops up.
3. **Floating point.** `0.1 + 0.2` must not display as `0.30000000000000004`. **[Q2]**
4. **Unbounded stack** needs a scrollable list. Rendering is cheap enough for tens of thousands of rows; very large stacks may need windowing. Not planned unless needed.

---

## 2. Specification

### 2.1 Screen layout (top to bottom)

```
┌──────────────────────────────┐
│ DEG                  stack:7 │  status bar: angle mode, depth, messages
├──────────────────────────────┤
│ #7              3.14159265   │  scrollable stack, oldest at top
│ #6                      42   │
│  ...                         │
│ #2                    1e-9   │
│ #1                 123.456   │  top of stack, always visible at bottom
├──────────────────────────────┤
│ > 12.5_                      │  entry line (number buffer or pending code)
├──────────────────────────────┤
│  on-screen keypad (touch)    │  hidden/compact on wide PC screens
└──────────────────────────────┘
```

- Numbers are right-aligned. Row labels (`#n`) are left-aligned.
- The stack area scrolls and auto-scrolls to keep `#1` visible.
- All text uses: `ui-monospace, "SF Mono", Menlo, Consolas, "DejaVu Sans Mono", "Liberation Mono", monospace`.
- Dark theme by default, follows `prefers-color-scheme`. Large touch targets (at least 44 px).

### 2.2 Data model

- **Stack:** array of values, unlimited depth. `#1` = last element. A value is either an **Integer** (arbitrary-size `BigInt`, exact) or a **Real** (IEEE-754 double). See 2.13.
- **Base:** DEC / HEX / OCT / BIN (presentation and entry only; never changes a value).
- **Word size and signedness:** ∞ (default), 8, 16, 32 or 64 bits; signed or unsigned. Used by bitwise operations (2.13).
- **Modulus:** none (default) or an integer M ≥ 2 (modular mode, 2.14).
- **Entry buffer:** string being typed (digits, `.`, leading `-`, optional exponent). Empty means "not entering".
- **Code buffer:** pending group key(s), e.g. `a` or `ah`.
- **Settings:** angle mode (DEG/RAD), display format. Persisted.
- **Undo history:** snapshots of the stack before each action. Unlimited, or capped at 1000 steps. **[Q3]**
- **Persistence:** stack, settings and undo history saved to `localStorage` after every action and restored on load.

### 2.3 Number entry

| Key | Effect |
|---|---|
| `0`–`9`, `.` | Append to entry buffer (a second `.` is ignored). Only digits valid in the current base are accepted (BIN: `0 1`; OCT: `0–7`). `.` and exponent are disabled outside DEC |
| `A`–`F` (uppercase, HEX only) | Hex digits. Uppercase is always a digit, lowercase is always a code, so `a` (inverse group) never clashes with hex digit A |
| `e` (when the buffer is non-empty and has no exponent yet) | Start the exponent: `1.5e` then digits, e.g. `1.5e-3` |
| `n` | Negate: toggles the sign of the buffer if entering, otherwise negates `#1` |
| `Backspace` | Delete the last buffer character. If the buffer is empty: drop `#1` |
| `Enter` | Push the buffer onto the stack and clear it. **If the buffer is empty: duplicate `#1`** (HP convention) |
| `Esc` | Cancel the buffer or pending code. If both are empty, nothing happens |

Leading zeros are normalised. `.5` is accepted as `0.5`.

### 2.4 Operators: immediate, no Enter

Binary operators pop `#1` (= y) and `#2` (= x) and push the result, `x op y`.

| Key | Operation | Notes |
|---|---|---|
| `+` `-` `*` `/` | add, subtract, multiply, divide | `/` by 0 → error |
| `^` | `#2` to the power `#1` | |
| `%` | percent: `#2 * #1 / 100` | keeps `#2` as on HP: result pushed, `#2` consumed. **[Q4]** |
| `!` | factorial of `#1` | non-negative integers only; exact (Integer result), up to 5000 |
| `&` `\|` | bitwise AND, OR | Integers only (2.13) |

**Behaviour when the entry buffer is non-empty** and an operator or function is pressed: the buffer is **implicitly entered first**, then the operation runs. So `3 Enter 4 +` and `3 Enter 4+` both give 7. This matches HP calculators. The alternative, an error, is annoying. **[Q5]**

### 2.5 Function codes (prefix-free)

All codes are lowercase letters typed without Enter. The function runs on the last key of the code.

**Single-key codes**

| Code | Function | Code | Function |
|---|---|---|---|
| `s` | sin | `l` | ln |
| `c` | cos | `g` | log10 |
| `t` | tan | `e` | e^x (when not entering a number) |
| `q` | sqrt | `r` | 1/x |
| `w` | x² (square) | `n` | negate |
| `x` | swap `#1` and `#2` | `d` | drop `#1` |
| `u` | undo | | |

**Group `a` (inverse):** `as` asin, `ac` acos, `at` atan; `ahs` asinh, `ahc` acosh, `aht` atanh
**Group `h` (hyperbolic):** `hs` sinh, `hc` cosh, `ht` tanh
**Group `m` (math and modular):** `ma` abs, `mf` floor, `mc` ceil, `mr` round, `mm` modulo (`#2 mod #1`), `mi` modular inverse, `mp` modular power, `mg` gcd, `ml` lcm (details in 2.14)
**Group `b` (base):** `bd` decimal, `bx` hexadecimal, `bo` octal, `bb` binary
**Group `o` (bit operations):** `ox` xor, `on` not, `ol` shift left, `or` shift right, `ou` rotate left, `od` rotate right, `oc` count one-bits
**Group `k` (constants):** `kp` π, `ke` e
**Group `z` (stack):** `zr` roll down, `zu` roll up, `zc` clear all, `zp` pick (the value `#1` = n, push a copy of item `#n`)
**Group `j` (mode):** `jd` degrees, `jr` radians, `jw` cycle word size (∞ → 8 → 16 → 32 → 64 → ∞), `js` toggle signed/unsigned, `jm` modular mode on/off (takes `#1` as the modulus)

**Prefix-free check:** no code above is a prefix of another. The group keys `a h m k z j b o` are not codes by themselves. The single keys are `s c t q w x d u l g e r n`. The only three-key path is `a` → `h` → `s/c/t`, and `ah` is not itself a code. The start-up check described in 1.2 enforces this property automatically.

**Prefix handling rules**

- After a group key, the entry line shows e.g. `a…` and a hint strip lists valid next keys (`s c t h`).
- A key that does not continue a valid code cancels the pending code and shows a short message. The key is not applied.
- `Esc` or `Backspace` cancels the pending code.
- Trig functions use the current angle mode. The default is DEG. **[Q6]**
- The code table is defined as one data structure in the source, so it is easy to change after your review.

### 2.6 Errors

- Stack underflow (e.g. `+` with one item): message `need 2 items`. The stack is unchanged.
- Domain errors (`sqrt(-1)`, `ln(0)`, `1/0`, `asin(2)`, non-integer factorial): message in the status bar. **The operands are left on the stack, unchanged.** No `NaN` or `Infinity` is ever pushed.
- Messages fade after about 2 s or on the next key. Complex numbers are not supported. **[Q7]**

### 2.7 Display

- Default: up to 12 significant digits, trailing zeros trimmed, scientific notation when |x| ≥ 1e12 or < 1e-6 (and ≠ 0).
- Internally the full double is kept; only the display is rounded. A settings toggle for the number of digits (4 to 15) is planned. **[Q2]**
- Tapping or clicking a stack row copies its full-precision value to the clipboard. `Ctrl+C` copies `#1`. `Ctrl+V` pastes a number into the buffer.

### 2.8 Keyboard map (PC)

Digits, `.`, `+ - * / ^ % ! & |` as printed. Uppercase `A–F` are hex digits in HEX base. `Enter`, `Backspace`, `Esc` as above. Lowercase letters as in 2.5. `Ctrl+Z` is undo and `Ctrl+Y` redo. `?` toggles a help overlay with the full code table.

### 2.9 On-screen keypad (touch)

- **Always visible, next to the digits:** `0–9 . ±`, `Enter`, `⌫`, the operators `+ − × ÷ ^ %`, and `swap`, `drop`, `undo`. Nothing frequent is hidden behind a tab. Approximate portrait layout:

```
 #3                     17
 #2                      5
 #1                    ... 
 > 12_
 [TRIG][LOG][BASE][BIT][MOD][STACK][MODE]   <- group tabs
 ┌ panel of the selected tab (2 rows × 5) ─┐
 │ sin   cos   tan   π     e               │
 │ asin  acos  atan  sinh  cosh ...        │
 └─────────────────────────────────────────┘
   A  B  C  D  E  F      <- only in HEX base
   7  8  9  ÷  ⌫
   4  5  6  ×  ^
   1  2  3  −  %
   0  .  ±  +  undo
   [  ENTER (wide) ] swap  drop
```
- **Groups.** Less frequent functions live in tabs: `MATH` (√, x², ^, %, EEX, 1/x, ln, log, eˣ, n!, abs, floor, ceil, round), `TRIG` (sin/cos/tan, inverse, hyperbolic, π), `BASE` (DEC/HEX/OCT/BIN, word size, signed), `BIT` (and, or, xor, not, shifts, rotates, popcount), `MOD` (mod, inverse, power-mod, gcd, lcm, set modulus), `STACK` (roll, pick, clear), `MODE` (deg/rad, digits). The tab strip scrolls sideways if the screen is narrow.
- The panel of the selected tab stays open until you tap another tab or tap the same tab again to collapse it, so repeated use (e.g. several bit operations) needs no extra taps. The digit block and Enter are never covered by a panel.
- A tap on a panel key executes at once, exactly like a typed code. This is the touch equivalent of the prefix codes, and it needs no Enter.
- The `A–F` row appears only in HEX base. In BIN and OCT, digits that are not valid in the base are greyed out and ignored. `.` and exponent are greyed out outside DEC.
- Wide screens (PC) hide the keypad by default, with a toggle to show it.
- Layout is portrait-first. In landscape, the stack moves to the left half and the keypad to the right.
- `touch-action: manipulation`, no double-tap zoom, no text selection, `user-select: none`, safe-area insets respected. Haptic tick via `navigator.vibrate` where available (optional).

### 2.10 Installability and mobile integration

- `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`
- Inline web manifest (data URI): `display: standalone`, theme and background colour, name `RPN`.
- `apple-mobile-web-app-capable`, `apple-mobile-web-app-title`, `apple-touch-icon` (inline PNG data URI), plus an SVG favicon.
- Icon is generated by me (simple monogram), no external assets.

### 2.11 Non-functional

- One file, ideally under 60 KB, no network requests at all.
- Works in current Chrome, Firefox, Safari (desktop, Android, iOS).
- Every action completes in under 50 ms.
- No telemetry or tracking. Data stays in the browser's `localStorage`.

### 2.12 Out of scope (for v1)

Complex numbers, matrices, programming/macros, base conversion, units, variables or memory registers, arbitrary-precision arithmetic, service-worker offline mode, cloud sync.

### 2.13 Integers, bases and bit operations

**Value types**

- A number typed without `.` or exponent is an **Integer** (exact, any size). A number typed with `.` or `e` is a **Real** (double).
- Integer ⊕ Integer stays Integer for `+ − *`, for `^` with a non-negative exponent, for `!`, `mod`, gcd, lcm and all bit operations. `/` gives an Integer if the division is exact, otherwise a Real (`6/3 → 2`, `1/3 → 0.333…`).
- Anything involving a Real, and all of sqrt, trig, ln and so on, gives a Real. A Real that holds a whole number is accepted by integer-only operations as long as it is within ±2⁵³; otherwise: error `needs integers`.
- This makes decimal work exact for big integers (`30 !` shows all 33 digits).

**Bases**

- `bd bx bo bb` set DEC, HEX, OCT, BIN. This changes presentation and entry only, never the value. If the entry buffer is non-empty, it is entered first.
- Integers are shown in the current base: HEX `DEADBEEF` (grouped in fours from the right), BIN `1010 1111`, OCT `377`. A short prefix label (`0x`, `0b`, `0o`) is shown on each row.
- Reals are always shown in decimal and marked `(dec)` when the base is not DEC.
- A line under the stack always shows `#1` in all four bases (DEC, HEX, OCT, BIN) when it is an Integer.
- Pasting `0xFF`, `0b1010` or `0o17` is accepted in any base.

**Word size and sign**

- `jw` cycles the word size ∞ → 8 → 16 → 32 → 64 → ∞. `js` toggles signed (two's complement) / unsigned. Default: ∞, signed.
- With ∞ nothing wraps; `not x` is `−x − 1`, and negative numbers show with a minus sign in every base.
- With a finite word size, every Integer result of `+ − * ^ ! n` and every bit operation is wrapped into that many bits. Negative values in HEX/BIN/OCT are displayed as their bit pattern (e.g. `FF` for −1 in 8-bit signed), while DEC shows the signed or unsigned value. Rotates work only with a finite word size.
- `ol` / `or` shift `#2` by `#1` bits. `or` is arithmetic (sign-preserving) when signed, logical when unsigned.
- The status bar shows the active base, word size and sign, e.g. `HEX 32u`.

### 2.14 Modulo arithmetic

**Operations** (Integers only, exact, work for numbers of any size)

| Code | Operation | Definition |
|---|---|---|
| `mm` | modulo | `#2 mod #1`. The result always has the sign of the divisor, so `−7 mod 3 = 2`. Divisor 0 → error |
| `mi` | modular inverse | `#2⁻¹ mod #1`. Error if gcd ≠ 1 |
| `mp` | modular power | `#3 ^ #2 mod #1`, computed by square-and-multiply (no huge intermediate numbers) |
| `mg` | gcd | greatest common divisor of `#2`, `#1` |
| `ml` | lcm | least common multiple of `#2`, `#1` |

**Modular mode** (arithmetic in ℤ/Mℤ)

- `jm` with no modulus active: pops `#1` as modulus M (must be an Integer ≥ 2) and turns the mode on. The status bar shows `mod M`. `jm` again turns it off. The stack is untouched.
- While on:
  - every Integer **result** is reduced into 0 … M−1. Typed or pasted numbers are kept as typed, because an exponent such as the 10 in `2 ^ 10` must not be reduced mod M;
  - `+ − *`, negation, `^` (exponent ≥ 0, done as power-mod) and `!` give results reduced mod M;
  - `/` means multiplication by the modular inverse, and gives the error `not invertible` if gcd(divisor, M) ≠ 1;
  - negative exponents use the inverse;
  - Reals are rejected with `modular mode needs integers`.
- Modular mode takes precedence over the word size. Word-size wrapping is suspended while it is on.
- The modulus is saved with the settings.

---

## 3. Use cases

Notation: `⏎` = Enter. `#n` = stack position. "Result" shows the stack after the step, `#1` first.

### UC1: Basic arithmetic
**Goal:** compute (3 + 4) × 5.
Steps: `3 ⏎` `4 +` `5 *`
Result: after `3 ⏎` stack = [3]; after `4 +` the buffer 4 is auto-entered and added → [7]; after `5 *` → [35]. Typing `4 +` shows the result at once without a second Enter.

### UC2: Number needs Enter
**Goal:** see that digits alone do not touch the stack.
Steps: `1 2 5` (nothing else).
Result: entry line shows `125`; stack unchanged. Press `⏎` → `#1 = 125`, entry line empty.

### UC3: Operator without Enter
Steps: `8 ⏎ 2 /`
Result: `#1 = 4`. Stack depth 1. No Enter was pressed after `2`.

### UC4: Prefix-code function
**Goal:** sin of 30°, with no Enter.
Steps: `30 ⏎` `s`
Result: `#1 = 0.5` (DEG mode). `s` fired immediately.

### UC5: Two-key code and discovery
**Goal:** asin(0.5) in degrees.
Steps: `0.5 ⏎` then `a`
Result after `a`: entry line shows `a…`, hint strip shows `s c t h`. Then `s` → `#1 = 30`.
Variation: press `a` then `x` → message "no code `ax`", pending code cleared, stack unchanged.

### UC6: Group code, three keys
Steps: `1 ⏎` `a h s`
Result: `#1 = 0.881373587…` (asinh 1), displayed as `0.88137358702`.

### UC7: Unlimited numbered stack
Steps: enter 1 through 50, each with `⏎`.
Result: 50 rows. `#1 = 50` at the bottom, `#50 = 1` at the top. The list scrolls; `#1` stays in view. Depth shows `stack:50`. Pressing `+` once → depth 49, `#1 = 99`.

### UC8: Dup, swap, drop, roll
Steps: `5 ⏎ 7 ⏎` then:
- `x` → [5, 7] reversed: `#1 = 5`, `#2 = 7`
- `⏎` (empty buffer) → `#1 = 5`, `#2 = 5`, `#3 = 7`
- `d` → `#1 = 5`, `#2 = 7`
- `z r` → rolls the stack down: the old `#1` goes to the bottom.

### UC9: Error leaves the stack intact
Steps: `5 ⏎ 0 /`
Result: status shows `division by zero`; stack still `#1 = 0`, `#2 = 5`. Pressing `d` twice removes both.
Variation: stack is empty, press `+` → `need 2 items`.

### UC10: Underflow protection
Steps: `3 ⏎ +`
Result: `need 2 items`; stack still [3].

### UC11: Negative and scientific numbers
Steps: `2.5 e -3 ⏎` → `#1 = 0.0025`. `n` → `#1 = -0.0025`. Typing `7 n ⏎` gives `-7`.

### UC12: Correct a typo
Steps: `1 2 4 ⌫ 5 ⏎`
Result: `#1 = 125`. With an empty buffer, `⌫` drops `#1`.

### UC13: Undo
Steps: `2 ⏎ 3 ⏎ *` → [6]. `u` → [3, 2] restored (`#1 = 3`, `#2 = 2`). `u` again → [2].

### UC14: Constants and chained calculation
**Goal:** circle area with radius 3: π × r².
Steps: `k p` `3 w` `*`
Result: `#1 = 28.2743338823`. (`kp` pushes π; `3 w` auto-enters 3 and squares it.)

### UC15: Percent and factorial
Steps: `200 ⏎ 15 %` → `#1 = 30`. `5 !` → `#1 = 120`.

### UC16: Angle mode
Steps: `j r` (radians), `3.14159265358979 ⏎ s` → `#1 ≈ 0` (displayed as `1.2246e-16` or `0`). `j d` returns to degrees.
Result: the status bar shows `RAD` or `DEG`; the mode survives a page reload.

### UC17: Mobile add to home screen and persistence
1. On the phone, open the HTTPS URL. Android: browser menu → "Add to Home screen" / "Install". iOS: Share → "Add to Home Screen".
2. Launch from the icon: opens full screen, with no browser bar, in portrait.
3. Enter `1 ⏎ 2 ⏎ 3 ⏎`, switch to another app, return (or close and relaunch).
Result: the stack `3, 2, 1` is still there.

### UC18: Mobile entry with the on-screen keypad
Steps (taps): `4` `5` `Enter`, then tap group `inv`, then `sin⁻¹`.
Result: no OS keyboard appears. Tapping `inv` swaps in the sub-pad; tapping `sin⁻¹` executes immediately and returns to the main keypad.

### UC19: Copy and paste values
Tap a stack row, or press `Ctrl+C` for `#1`. The full-precision value goes to the clipboard and a short "copied" message is shown. `Ctrl+V` of `1234.5` puts it into the entry buffer, and `⏎` pushes it.

### UC20: Help
Press `?` (or tap the `?` button). An overlay lists all codes grouped as in 2.5; `Esc` closes it. The stack is untouched.

### UC21: Pending code and the `s` / `san` situation
**Goal:** see wait-then-fire in action.
In the current table `s` is a complete code, because no code begins with `s` and has more letters, so `s` fires sin at once. Now take the group `a`: press `a`.
Result: nothing runs; the entry line shows `a…` and the hint strip lists `s c t h`. Press `s` → asin runs. Press `a` then `x` instead: message "no code `ax`", pending code cleared, stack unchanged. Press `a` then `Esc`: pending code cleared, nothing else happens.
If a future table were to contain both `sin` and `san`, `s` would wait, and `s` `a` would execute `san`. The start-up check makes sure no code is a prefix of another.

### UC22: Hexadecimal entry and arithmetic
Steps: `b x` (HEX), then `FF ⏎` (type uppercase `F F`, or tap the `F` keys), `10 +`
Result: `#1 = 10F` (shown `0x10F`). The all-bases line shows DEC `271`, OCT `417`, BIN `1 0000 1111`. Digit keys beyond `F` do not exist, and `G` is ignored.

### UC23: Binary bit operations
Steps: `b b` (BIN), `1100 ⏎ 1010 &` → `#1 = 1000`. Then `1010 ⏎ 0110 ⏎ o x` → `#1 = 1100`. Then `1 ⏎ 100 o l` (shift 1 left by binary 100 = 4) → `#1 = 1 0000`.
Result: only `0` and `1` are accepted while entering; `2`–`9` are ignored (greyed out on mobile).

### UC24: Word size and two's complement
Steps: `b x`, `j w` (8-bit; status shows `HEX 8s`), `0F ⏎ o n` (not)
Result: `#1 = F0` (bit pattern). Switch with `b d`: `#1 = −16` (signed). Press `j s` (unsigned) → DEC shows `240`.
Variation: `7F ⏎ 1 +` in 8-bit signed wraps to `80` = −128. With `j w` back to ∞, the same sum gives `80` = 128.

### UC25: Converting between bases
Steps: `b d`, `255 ⏎`, `b x`
Result: the value is unchanged, and `#1` now shows `0xFF`. The all-bases line shows DEC `255`, HEX `FF`, OCT `377`, BIN `1111 1111`. Then `b b` shows `1111 1111`.

### UC26: Modulo operator
Steps: `17 ⏎ 5 m m` → `#1 = 2`. `−7`: `7 n ⏎ 3 m m` → `#1 = 2`. `5 ⏎ 0 m m` → error `division by zero`, stack unchanged.

### UC27: Modular mode (arithmetic mod 7)
Steps: `7 j m` (status shows `mod 7`; the 7 is consumed).
- `5 ⏎ 4 *` → `#1 = 6` (20 mod 7).
- `3 ⏎ 5 /` → `#1 = 2` (3 × 5⁻¹ mod 7, and 5⁻¹ = 3).
- `2 ⏎ 10 ^` → `#1 = 2` (1024 mod 7).
- `14 ⏎ 1 +` → `#1 = 1` (the typed 14 is kept; the result of `+` is reduced).
- `3.5 ⏎` → error `modular mode needs integers`.
- `j m` again → status bar shows no modulus; arithmetic is ordinary again.
Variation: with modulus 6, `3 ⏎ 4 /` → error `not invertible` (gcd(4,6) = 2).

### UC28: Modular power, inverse, gcd, lcm
Steps: `4 ⏎ 13 ⏎ 497 m p` → `#1 = 445`. `3 ⏎ 11 m i` → `#1 = 4` (3 × 4 = 12 ≡ 1 mod 11). `48 ⏎ 18 m g` → `6`. `4 ⏎ 6 m l` → `12`.
Result: intermediate values never overflow, since power-mod reduces as it goes, and it works for very large numbers too (e.g. `2 ⏎ 1000000 ⏎ 1000007 m p`).

### UC29: Big exact integers
Steps: `30 !`
Result: `#1 = 265252859812191058636308480000000`, exact. Then `1 ⏎ 3 /` → `#1 = 0.333333333333` (Real). `6 ⏎ 3 /` → `#1 = 2` (Integer).

### UC30: Mobile, grouped operators and hex entry
1. The keypad always shows `+ − × ÷ ^ %`, `Enter`, `⌫`, `swap`, `drop`, `undo` next to the digits.
2. Tap the `BASE` tab. A panel with `DEC HEX OCT BIN` and `word`, `sign` buttons opens. Tap `HEX`: the row `A B C D E F` appears above the digit block.
3. Tap `F` `F` `Enter`, then tap the `BIT` tab and tap `NOT`. Everything happens without the OS keyboard, and the `BIT` panel stays open for further operations.
4. Tap the `BIT` tab again to collapse the panel.

### UC31: Real number in a non-decimal base
Steps: `2.5 ⏎`, `b x`
Result: row shows `2.5 (dec)`. In HEX mode `.` is ignored while typing. Pressing `&` with `#1 = 2.5` → error `needs integers`, stack unchanged. A whole-number Real such as `4.0` is accepted by `&`.

---

## 4. Open questions (summary)

| # | Question | My default |
|---|---|---|
| Q1 | Where will it be hosted (needs HTTPS for home-screen install)? | I build the file; you host it (e.g. GitHub Pages) |
| Q2 | Is IEEE double with 12-digit display acceptable, or do you need exact decimal / big numbers? | double + 12-digit display |
| Q3 | Undo depth | unlimited (capped at 1000) |
| Q4 | `%` semantic (HP style keeps `#2` and pushes `#2·#1/100`, versus consuming both) | HP style: push result, keep `#2` |
| Q5 | Operator pressed with non-empty buffer: implicit Enter, or error? | implicit Enter |
| Q6 | Default angle mode | DEG |
| Q7 | Complex results (`sqrt(-1)`) | error, not supported |
| Q8 | Is my code table in 2.5 acceptable? Please tell me which letters you want changed. | as proposed |
| Q9 | Is "bottom row = `#1` = most recently entered" the right reading of R7? | yes |
| Q10 | Number model: two types (exact BigInt Integers and double Reals) as in 2.13, or doubles only (simpler, but exact only up to 2⁵³, which is too small for 64-bit values and real modular arithmetic)? | two types |
| Q11 | Word-size default (∞, no wrapping) and `jw` cycle; signed by default? | ∞, signed |
| Q12 | By "modulo arithmetic", did you mean the mod operator plus modular inverse/power/gcd, plus a modular mode like 2.14, or only some of it? | all of 2.14 |
| Q13 | Uppercase `A–F` as hex digits on a PC keyboard (lowercase stays as code letters). Acceptable? | yes |
| Q14 | Should the mobile group panel stay open after a tap (my proposal) or close after each operation? | stays open |
| Q15 | Code style: fixed short codes (current table) or mnemonic names such as `sin`, `sqrt` that fire at the first unique prefix? Short codes keep key positions stable when functions are added; mnemonic names need more keystrokes. | fixed short codes |
