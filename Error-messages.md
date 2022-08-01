Below is a list of various error messages that have been encountered and their suggested fixes.

- `yaml.scanner.ScannerError: mapping values are not allowed here`

   Check formatting of the yaml file, ensuring that there is a space after the colon in each entry.
- `SystemError: Negative size passed to PyBytes_FromStringAndSize`

   Memory error when trying to gather results from many ranks using mpi4py. The easiest fix is to reduce the number of total ranks.