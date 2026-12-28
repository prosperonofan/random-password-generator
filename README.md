# Random Password Generator

A simple Python-based password generator that creates random passwords using Python's `secrets` module. Users can specify their preferred password length, and the program generates a password using a selected character set.

## Features

- Generates random passwords of user-defined lengths.
- Uses Python's `secrets` module for secure random selection.
- Validates user input to prevent invalid password lengths.
- Supports letters, numbers and special characters.
- Offers different character-selection implementations.

## Project Files

This repository contains three implementations:

| File | Description |
|---|---|
| `ran_pass_gen.py` | Generates passwords using a manually defined character set. |
| `random_password_generator.py` | Another implementation using the same manually defined character set. |
| `random_password_generator_2.py` | Generates passwords using Python's `string.printable` character set. |

**Note:** The third implementation includes whitespace and control characters, which may make some generated passwords inconvenient to use.

## Requirements

- Python 3.x
- No external packages required.

The project uses Python's built-in `secrets` and `string` modules.

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/prosperonofan/Random-Password-Generator.git
```

### 2. Navigate into the project directory

```bash
cd Random-Password-Generator
```

### 3. Run a script

For example:

```bash
python random_password_generator.py
```

You can also run either of the other implementations:

```bash
python ran_pass_gen.py
```

```bash
python random_password_generator_2.py
```

### 4. Generate a password

Enter your preferred password length when prompted.

The program will generate and display a password of the requested length.

## Example

```text
Welcome to your password generator
How long should your password be? 16
Your password is: [generated password]
```

*The generated password will vary each time the program runs.*

## Security

The project uses Python's `secrets` module, which is designed for generating cryptographically strong random values.

Generated passwords should be stored securely and never shared publicly.

## License

No license has been assigned to this project yet.
