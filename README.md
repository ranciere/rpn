# RPN

A single-file RPN (reverse Polish) calculator for desktop and mobile.
Live: https://ranciere.github.io/rpn/

- Unlimited numbered stack (`#1` = newest, at the bottom)
- Numbers need **Enter**; operators and function codes act immediately
- Prefix-free key codes (`s` sin, `as` asin, `ahs` asinh, `mm` mod, `ox` xor, ...). Press `?` for the full table
- Exact big integers, DEC / HEX / OCT / BIN, bitwise operations, word sizes (8/16/32/64)
- Modulo arithmetic: mod, inverse, power-mod, gcd, lcm, and a modular mode
- Mobile: on-screen keypad with grouped functions; add to home screen from the browser menu

Everything is in `index.html` (no dependencies, no network use). The stack is saved in the browser's local storage.
Design notes and use cases: [SPEC.md](SPEC.md).
