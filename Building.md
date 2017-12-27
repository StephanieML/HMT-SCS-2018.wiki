
## Key configuration details 

1.  The github repo is configured to serve pages from the `docs` directory
2.  `tut` is configured to read source files in `src/main/tut` and write output to `docs`

## To build the repository web site


1.  edit markdown in `src/main/tut`
1.  start an sbt console: `sbt console`
2.  at the sbt console, run `tut`
3.  the new output is in `docs`; commit and push these files to publish