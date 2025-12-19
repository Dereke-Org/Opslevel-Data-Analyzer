# Contributing Guidelines

## Code Style

### Indentation

This project uses **tab-based indentation** for all source code files. Please ensure your editor is configured to use tabs instead of spaces.

#### Configuration

The repository includes several configuration files to enforce tab indentation:

- `.editorconfig` - Universal editor configuration
- `.vscode/settings.json` - Visual Studio Code settings
- `.prettierrc.json` - Prettier formatter configuration (JavaScript/TypeScript)
- `.eslintrc.json` - ESLint configuration
- `.pylintrc` - Pylint configuration (Python)
- `pyproject.toml` - Python project configuration

#### Editor Setup

##### Visual Studio Code
The `.vscode/settings.json` file is already configured. VSCode should automatically use tabs.

##### Vim/Neovim
Add to your `.vimrc` or `init.vim`:
```vim
set noexpandtab
set tabstop=4
set shiftwidth=4
```

##### Emacs
Add to your `.emacs` or `init.el`:
```elisp
(setq-default indent-tabs-mode t)
(setq-default tab-width 4)
```

##### Sublime Text
The `.editorconfig` plugin will automatically configure Sublime Text.

#### Guidelines

1. **Use tabs for indentation** - All leading whitespace should be tabs
2. **Use spaces for alignment** - When aligning code after the initial indentation, spaces may be used
3. **Tab width** - The default tab width is 4 spaces (visual representation only)
4. **No mixed indentation** - Never mix tabs and spaces for indentation on the same line

#### Example

```python
def example_function():
"""Example with tab indentation."""
if condition:
do_something()
result = some_long_function(
arg1,  # Tabs for indentation
arg2,  # Spaces may be used for alignment if needed
)
return result
```

### File Types

- **Python files (`.py`)**: Use tabs
- **JavaScript/TypeScript (`.js`, `.ts`)**: Use tabs
- **JSON files (`.json`)**: Use tabs
- **Dockerfile**: Use tabs
- **Shell scripts (`.sh`)**: Use tabs
- **YAML files (`.yml`, `.yaml`)**: Use spaces (2 spaces) - YAML spec recommends spaces
- **Markdown (`.md`)**: No specific indentation requirements

## Pre-commit Checks

Before committing, ensure:
1. Your code uses tab indentation
2. There are no trailing whitespace
3. Files end with a newline character
4. No mixed tabs and spaces in indentation

## Questions?

If you have questions about the code style or contribution process, please open an issue.
