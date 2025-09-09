# Location tests

These tests are for checking that definition location information
is correctly recorded.

Each test consists of a file `x.pom` and a file `x.locations.pom`.
For every key in `x.pom`, there’s a corresponding key in `x.locations.pom`
which is set to the line number where the key was defined in `x.pom`.
