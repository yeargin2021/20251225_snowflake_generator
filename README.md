# Snowflake Generator

A simple Python utility for generating symmetrical snowflake patterns from text input.

## Description

This project contains a function that takes a string of characters (crystals) and creates a symmetrical snowflake pattern by mirroring each line horizontally. The function preserves all characters including whitespace and newline characters.

## Usage

```python
from Mod01 import generate_snowflake

# Example usage
crystals = "* \n *\n* "
snowflake = generate_snowflake(crystals)
print(snowflake)
```

Expected output:
```
*  *
 ** 
*  *
```

## How it works

The `generate_snowflake` function:
1. Splits the input string by newlines to process each line separately
2. For each line, creates a mirror by concatenating the line with its reverse
3. Joins all mirrored lines back together with newlines

## Features

- Preserves all characters including spaces, tabs, and special characters
- Handles newline characters properly
- Creates horizontal symmetry for each line independently

## Files

- `Mod01.py` - Main module containing the snowflake generation function
- `LICENSE` - MIT License
- `README.md` - This documentation

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

Copyright (c) 2025 Tommy H. Yeargin, Jr.