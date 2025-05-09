File Provider Module

This module provides functionality to locate files based on relative paths.
It ensures that the file exists before it is used.

Functions:
- find_file(relative_path): Locates a file relative to the current script directory and returns its absolute path.
  Raises a FileNotFoundError if the file does not exist.

Example:
file_location = find_file("../../../data/bad_test_english/iamdriverp5.wav")