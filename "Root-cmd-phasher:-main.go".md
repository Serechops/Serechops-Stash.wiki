## `main.go`

This Go file contains the main entry point of a program designed to calculate the perceptual hash (phash) of video files. Here's how it works:

1. The program starts by defining a custom usage function to display usage information.
2. It defines a function `printPhash` to calculate the phash of a given video file.
3. Another function `getPaths` is defined to retrieve the paths of `ffmpeg` and `ffprobe` executables.
4. In the `main` function, command-line flags are defined using the `pflag` package for quiet mode and help.
5. The `main` function then parses command-line flags and arguments.
6. If the help flag is set, the usage information is displayed and the program exits.
7. It iterates over the video file paths provided as arguments and calculates the phash for each file.
8. The calculated phash is printed to standard output.

**Example:**
To change the behavior of the program, you can modify the flags or add additional functionality within the `main` function. For instance, you could add support for additional command-line options, such as specifying a different hashing algorithm or output format. You could also extend the program to process other types of media files or integrate it into a larger application.
